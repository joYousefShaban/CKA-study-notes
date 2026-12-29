
# CKA Storage – CKAD to CKA

> Assumption: I already know PVs, PVCs, StorageClasses, access modes, reclaim policies, and basic volume mounts from CKAD.

## 1. StorageClass & Dynamic Provisioning

Important fields:

```yaml
provisioner: <provisioner-name>
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
reclaimPolicy: Delete
```

- `Immediate`: Provision/bind as soon as the PVC is created.
- `WaitForFirstConsumer`: Wait until a Pod using the PVC is scheduled. Useful for topology-aware storage.
- `allowVolumeExpansion`: Allows supported PVC expansion.
- `reclaimPolicy`: Usually `Delete` or `Retain`.

Useful commands:

```bash
kubectl get sc
kubectl describe sc <name>
```

## 2. Local PersistentVolumes

A Local PV uses storage physically available on a specific node.

Important:
- Storage must already exist on the node.
- Local PVs are statically provisioned.
- They require `nodeAffinity`.
- Use `kubernetes.io/no-provisioner`.
- Usually use `WaitForFirstConsumer`.

Example:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-pv
spec:
  capacity:
    storage: 5Gi
  volumeMode: Filesystem
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-storage
  local:
    path: /mnt/data
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: kubernetes.io/hostname
              operator: In
              values:
                - worker-1
```

StorageClass:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-storage
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
```

## 3. CSI (Container Storage Interface)

CSI allows external storage providers to integrate with Kubernetes.

Examples:
- AWS EBS CSI
- Azure Disk CSI
- Ceph CSI

### CSI components

**Controller plugin:**
- Creates and deletes volumes.
- Attaches and detaches volumes.
- Handles volume expansion.

**Node plugin:**
- Runs on Kubernetes nodes, usually as a DaemonSet.
- Mounts and unmounts volumes.
- Makes storage available to Pods.

Typical deployment:
- Controller: Deployment.
- Node plugin: DaemonSet.

### Important CSI objects

| Object | Purpose |
|---|---|
| CSIDriver | Describes an installed CSI driver. |
| CSINode | CSI drivers available on a node. |
| VolumeAttachment | Represents volume attachment to a node. |

Commands:

```bash
kubectl get csidrivers
kubectl get csinodes
kubectl get volumeattachments
```

### CSI provisioning flow

1. PVC requests storage.
2. CSI controller provisions the volume.
3. PV is created and bound to PVC.
4. Volume is attached to the node, if required.
5. CSI node plugin mounts the volume.
6. Pod accesses the volume.

Remember:
- Controller handles storage-side operations.
- Node plugin handles node-side mounting operations.

## 4. PVC Volume Expansion

Requirements:
- StorageClass must have `allowVolumeExpansion: true`.
- CSI driver must support expansion.

Edit the PVC:

```bash
kubectl edit pvc <pvc-name>
```

Increase:

```yaml
spec:
  resources:
    requests:
      storage: 10Gi
```

Verify:

```bash
kubectl describe pvc <pvc-name>
kubectl get pv,pvc
```

Important:
- PVCs can be expanded, not shrunk.
- Filesystem resizing may be necessary.
- Resizing support depends on the CSI driver and filesystem.
- Never manually modify PV capacity to simulate expansion.

## 5. Filesystem vs. Block Volumes

Kubernetes supports two volume modes:

**Filesystem (default):**
- Provides a ready-to-use filesystem (e.g., ext4).
- Mounted as a directory inside the container.
- Uses `volumeMounts`.

```yaml
volumeMode: Filesystem
```

**Block:**
- Exposes a raw disk device to the container.
- No filesystem is mounted by Kubernetes.
- Uses `volumeDevices` instead of `volumeMounts`.
- The application manages the raw device.

```yaml
volumeMode: Block
```

Example inside a container spec:

```yaml
volumeDevices:
  - name: data
    devicePath: /dev/data
```

Remember:
- Filesystem = Ready-to-use directory.
- Block = Raw disk device managed by the application.

## 6. Essential Linux Storage Commands

Only learn what these commands do.

| Command | Purpose |
|---|---|
| `lsblk` | List disks and partitions. |
| `df -h` | Show mounted filesystem usage. |
| `mount` | Mount a filesystem. |
| `umount` | Unmount a filesystem. |

Basic storage structure:

```text
Disk -> Partition -> Filesystem -> Mount Point
```

Example:

```bash
lsblk
sudo mount /dev/sdb1 /mnt/data
df -h
```

## 7. Storage Troubleshooting

### PVC stuck in Pending

```bash
kubectl describe pvc <pvc>
kubectl get pv
kubectl get sc
kubectl get events --sort-by=.lastTimestamp
```

Check:
- Available PV capacity.
- StorageClass and provisioner.
- Access modes.
- Volume mode.
- Node affinity and topology.
- WaitForFirstConsumer scheduling.

### Pod stuck in ContainerCreating

```bash
kubectl describe pod <pod>
kubectl get events --sort-by=.lastTimestamp
kubectl get volumeattachments
kubectl get pods -A | grep -i csi
```

Check:
- Volume attachment failures.
- Mount failures.
- Missing or unhealthy CSI driver.
- Node-side storage issues.

## 8. Final CKA Checklist

- [ ] Understand StorageClass and dynamic provisioning.
- [ ] Understand Immediate vs. WaitForFirstConsumer.
- [ ] Configure Local PV with node affinity.
- [ ] Understand CSI controller vs. node plugin.
- [ ] Recognize CSIDriver, CSINode and VolumeAttachment.
- [ ] Expand an existing PVC.
- [ ] Understand Filesystem vs. Block volume modes.
- [ ] Recognize basic Linux disk and mounting commands.
- [ ] Troubleshoot Pending PVCs.
- [ ] Troubleshoot volume attachment and mounting failures.

## Official Documentation

- CKA Curriculum: https://github.com/cncf/curriculum
- Persistent Volumes: https://kubernetes.io/docs/concepts/storage/persistent-volumes/
- StorageClasses: https://kubernetes.io/docs/concepts/storage/storage-classes/
- Kubernetes Volumes: https://kubernetes.io/docs/concepts/storage/volumes/
- CSI Documentation: https://kubernetes-csi.github.io/docs/
