# VKS Worker Node Replacement (VCF 9.2)

Replaces one worker node by deleting its Cluster API Machine. The MachineDeployment then builds a new VM.

> **Worker nodes only.** Control-plane Machines are handled by KCP remediation, which has its own rules.
>
> **Just need a reboot?** Don't delete the Machine. Run this from the Supervisor context:
> ```bash
> kubectl patch vm <vm> -n <ns> --type merge -p '{"spec":{"nextRestartTime":"now"}}'
> ```

## Placeholders

| Placeholder | Meaning |
|---|---|
| `<guest-cluster>` | kubectl context for the VKS guest cluster |
| `<supervisor-ns>` | kubectl context for the Supervisor namespace |
| `<ns>` | Supervisor namespace that holds the cluster |
| `<node>` | Guest-cluster node name (matches the Machine name) |
| `<machine>` | CAPI Machine name |
| `<md>` | MachineDeployment (node pool) name |

---

## 1. Check what's on the node (guest cluster)

```bash
kubectl config use-context <guest-cluster>
kubectl get pods -A -o wide --field-selector spec.nodeName=<node>
kubectl get pdb -A
```

Look for:
- single-replica apps (expect brief downtime)
- PDBs showing `ALLOWED DISRUPTIONS 0` (these will block the drain)
- GPU or pinned pods (nodeSelector/affinity), which stay Pending until a matching node is free

## 2. Make sure other nodes have room

```bash
kubectl top nodes
kubectl describe nodes | grep -A5 "Allocated resources"
```

## 3. Cordon and drain

```bash
kubectl cordon <node>
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data --timeout=10m
```

- If a PDB blocks the drain, scale that workload up or relax the PDB, then run the drain again.
- Bare pods (no controller) need `--force`, and they won't come back.
- `emptyDir` data is lost.

## 4. Confirm the node is empty

```bash
kubectl get pods -A -o wide --field-selector spec.nodeName=<node>
```

DaemonSet pods are fine.

## 5. Switch to the Supervisor and find the Machine

```bash
kubectl config use-context <supervisor-ns>
kubectl get machine -n <ns> -o wide | grep <node>
kubectl get md -n <ns>            # note the replica count
```

## 6. Annotate and delete the Machine

A VKS admission webhook blocks deleting a Machine unless it carries the remediation annotation, so add it first:

```bash
kubectl annotate machine <machine> -n <ns> cluster.x-k8s.io/remediation-machine=""
kubectl delete machine <machine> -n <ns>
```

> Use the exact annotation key from the webhook's error message. This does by hand what MachineHealthCheck does when it remediates a node. Test it on a non-critical node first.

## 7. Watch the replacement come up

```bash
kubectl get machine -n <ns> -w
kubectl get md -n <ns>
```

Wait until the new Machine reaches `Running` and the MachineDeployment's replica count is back to what you noted in step 5.

## 8. Verify in the guest cluster

```bash
kubectl config use-context <guest-cluster>
kubectl get nodes -w                     # new node becomes Ready
kubectl get pods -A | grep -v Running    # anything Pending or stuck?
```

## 9. If it's a GPU node, check the GPU stack

```bash
kubectl get pods -n gpu-operator -o wide | grep <new-node>
kubectl describe node <new-node> | grep nvidia.com/gpu
```

The driver DaemonSet, device plugin and validator should all be Running, and the node should list its `nvidia.com/gpu` capacity.

## 10. Clean up

- Restore anything you changed in step 3 (PDBs, replica counts).
- The old node object usually disappears from the guest cluster by itself. If it's still there and `NotReady`, delete it:

```bash
kubectl delete node <old-node>
```

---

## Other ways to replace nodes

| Method | How | Effect |
|---|---|---|
| Let MHC do it | Power off the VM so the node goes NotReady | MHC waits for its unhealthy timeout, then deletes and replaces the Machine itself |
| Roll the whole pool | `clusterctl alpha rollout restart machinedeployment/<md> -n <ns>` | Replaces **every** node in that pool |
| Power cycle only | Patch the VM's `spec.powerState` to `PoweredOff`, then back to `PoweredOn` | Same VM, hard off/on; no replacement |

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Machine delete is forbidden | Remediation annotation is missing | Step 6 |
| Drain hangs | A PDB allows 0 disruptions | Scale the workload up or relax the PDB |
| Pods stuck Pending | No node matches their GPU request or affinity | Wait for the new node, or free capacity |
| `Multi-Attach` error on a PVC | RWO volume is still attached to the old node | Wait for the detach; check `kubectl get volumeattachment` |
| Old node still `NotReady` | Stale node object | `kubectl delete node <old-node>` |
