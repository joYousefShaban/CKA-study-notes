# CKA Storage -- CKAD to CKA

**Suggested filename:** `CKA-Storage-CKAD-to-CKA.md`

This guide focuses on storage topics to review beyond typical CKAD
knowledge: CSI architecture, volume expansion, local volumes, Linux
storage fundamentals, container storage, and troubleshooting.

> Assumption: You already understand PVs, PVCs, StorageClasses, access
> modes, reclaim policies, volume mounts, `emptyDir`, `hostPath`, and
> basic dynamic provisioning.

## 1. CSI (Container Storage Interface)

CSI is a standard interface that lets storage providers integrate their
storage systems with Kubernetes.

Examples: - AWS EBS CSI - Azure Disk CSI - Google Persistent Disk CSI -
Ceph CSI

### Main components

**Controller plugin** - Creates and deletes volumes. - Attaches and
detaches volumes. - Handles volume expansion.

**Node plugin** - Runs on Kubernetes nodes, commonly as a DaemonSet. -
Mounts and unmounts volumes. - Makes storage available to Pods.

Typical deployment: - Controller components: usually a Deployment. -
Node components: usually a DaemonSet.

Common sidecars: - `external-provisioner`: requests volume creation. -
`external-attacher`: handles volume attachment. - `external-resizer`:
handles volume expansion. - `node-driver-registrar`: registers the
driver with kubelet.

### Typical CSI flow

1.  A PVC requests storage.
2.  The provisioner asks the CSI controller to create a volume.
3.  A PV is created and bound to the PVC.
4.  The volume is attached to the node, if required.
5.  The CSI node plugin mounts the volume.
6.  The Pod accesses the mounted storage.

Kubernetes provides the interface and orchestration; the CSI driver
implements provider-specific storage operations.

## 2. CSI-related Kubernetes objects

  Object               Purpose
  -------------------- ----------------------------------------------
  `CSIDriver`          Describes an installed CSI driver.
  `CSINode`            Records CSI drivers available on a node.
  `VolumeAttachment`   Represents attachment of a volume to a node.

Useful commands:

``` bash
kubectl get csidrivers
kubectl get csinodes
kubectl get volumeattachments
```

## 3. Volume expansion

Volume expansion increases an existing PVC's requested capacity.

Requirements: - The StorageClass must have
`allowVolumeExpansion: true`. - The CSI driver and underlying storage
must support expansion. - Filesystem resizing may also be required.

Example StorageClass setting:

``` yaml
allowVolumeExpansion: true
```

Edit the PVC and increase its requested storage:

``` bash
kubectl edit pvc my-pvc
```

For example:

``` yaml
spec:
  resources:
    requests:
      storage: 10Gi
```

Verify:

``` bash
kubectl describe pvc my-pvc
kubectl get pv,pvc
```

Important: - Expansion increases capacity; normal PVC expansion cannot
shrink a volume. - Filesystem resizing may happen online or require
remounting, depending on the driver and filesystem. - Do not manually
edit PV capacity to imitate a successful expansion. - If expansion is
stuck, inspect PVC events and CSI controller/node logs.

## 4. Filesystem vs. raw block volumes

Kubernetes supports two PV volume modes.

**Filesystem** (default): - Storage is formatted with a filesystem, such
as ext4 or XFS. - It is mounted as a directory. - Pods consume it
through `volumeMounts`.

``` yaml
volumeMode: Filesystem
```

**Block**: - Exposes a raw block device. - Kubernetes does not mount a
filesystem on it. - The application must handle the block device. - Pods
consume it through `volumeDevices`, not `volumeMounts`.

``` yaml
volumeDevices:
  - name: data
    devicePath: /dev/mydevice
```

Remember: `Filesystem` is the default volume mode.

## 5. Local Persistent Volumes

A local PV represents storage available on a particular node, such as a
locally attached disk or partition.

Key points: - Local PVs are statically provisioned; Kubernetes does not
dynamically create the local disk. - Local PVs require `nodeAffinity` so
the scheduler places the Pod on the node that has the storage. - The
storage path must already exist on that node. - `WaitForFirstConsumer`
is commonly used so binding considers Pod scheduling constraints.

Example local PV:

``` yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-pv
spec:
  capacity:
    storage: 10Gi
  volumeMode: Filesystem
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-storage
  local:
    path: /mnt/disks/ssd1
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: kubernetes.io/hostname
              operator: In
              values:
                - worker-1
```

Example StorageClass:

``` yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-storage
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
```

### Local PV vs. hostPath

  -----------------------------------------------------------------------
  `hostPath`                          Local PV
  ----------------------------------- -----------------------------------
  Directly references a node path in  Represents node storage through a
  a Pod spec.                         PV.

  Often used for testing or           Provides PV/PVC lifecycle and
  node-level access.                  scheduling integration.

  Does not provide PV node-aware      Uses required node affinity.
  scheduling by itself.               
  -----------------------------------------------------------------------

## 6. Linux storage fundamentals

You do not need to become a Linux storage administrator, but understand
this sequence:

**Disk → Partition → Filesystem → Mount point → Application**

### Disk and device names

Linux exposes block devices under `/dev`, for example:

``` text
/dev/sda
/dev/sdb
```

List disks and partitions:

``` bash
lsblk
```

### Partitions

A disk can be divided into partitions:

``` text
/dev/sdb
└── /dev/sdb1
```

Inspect partition tables:

``` bash
sudo fdisk -l
```

### Filesystems

A filesystem organizes data on a disk or partition. Common Linux
filesystems include ext4 and XFS.

Create an ext4 filesystem:

``` bash
sudo mkfs.ext4 /dev/sdb1
```

**Warning:** Formatting can destroy existing data.

### Mounting

A mount point is a directory through which a filesystem becomes
accessible.

``` bash
sudo mkdir -p /mnt/data
sudo mount /dev/sdb1 /mnt/data
```

Unmount:

``` bash
sudo umount /mnt/data
```

Inspect storage:

``` bash
df -h       # Filesystem capacity and usage
findmnt     # Mounted filesystems and their hierarchy
blkid       # Filesystem type and UUID
du -sh DIR  # Space used by a directory
```

Know what these commands do; advanced partitioning is not the goal.

## 7. Docker and container storage

A container has a writable layer on top of its image layers. Data
written only to that layer is not durable when the container is removed.

### OverlayFS

On Linux, Docker/container runtimes commonly use a layered filesystem
such as OverlayFS.

Know these terms: - **Image layers:** read-only layers shared by
containers. - **Writable layer:** stores changes made by a running
container. - **Copy-on-write:** changes are written to the container's
writable layer rather than changing the original image layer.

Persistent application data should use a volume or another persistent
storage mechanism, not only the container writable layer.

### Docker volumes and bind mounts

Create and use a Docker-managed volume:

``` bash
docker volume create mydata
docker run -v mydata:/data nginx
docker volume ls
docker volume inspect mydata
```

Use a bind mount:

``` bash
docker run -v /host/data:/data nginx
```

-   **Docker volume:** managed by Docker.
-   **Bind mount:** maps an explicit host path into the container.

Docker storage-driver internals and OverlayFS details are useful
background, but are not the main focus of the CKA Storage domain.

## 8. Storage troubleshooting

### PVC stuck in Pending

``` bash
kubectl get pvc
kubectl describe pvc my-pvc
kubectl get pv
kubectl get sc
```

Possible causes: - No matching PV. - Incorrect or missing
StorageClass. - No working dynamic provisioner. - Access mode or
capacity mismatch. - Topology or node constraints. -
`WaitForFirstConsumer` delaying binding until a Pod is scheduled.

### Pod stuck in ContainerCreating

``` bash
kubectl describe pod my-pod
kubectl get events --sort-by=.lastTimestamp
```

Possible causes: - Volume attachment failure. - Mount failure. - Missing
or unhealthy CSI driver. - Node-side filesystem or device problem.

### CSI checks

``` bash
kubectl get pods -A | grep -i csi
kubectl get csidrivers
kubectl get csinodes
kubectl get volumeattachments
```

Inspect relevant CSI Pod logs:

``` bash
kubectl logs -n kube-system <csi-pod>
```

Use `kubectl describe` and events first; then inspect the relevant
controller or node plugin logs.

## 9. Access mode details

  -----------------------------------------------------------------------
  Mode                                Meaning
  ----------------------------------- -----------------------------------
  `ReadWriteOnce` (RWO)               Read/write mounting from one node.
                                      Multiple Pods on that same node may
                                      use it.

  `ReadOnlyMany` (ROX)                Read-only mounting from multiple
                                      nodes.

  `ReadWriteMany` (RWX)               Read/write mounting from multiple
                                      nodes.

  `ReadWriteOncePod` (RWOP)           Read/write mounting by a single
                                      Pod.
  -----------------------------------------------------------------------

Important: - RWO does **not** mean one Pod; it means one node. - RWOP is
the mode that restricts a volume to one Pod. - Support depends on the
volume type and driver. - Access modes are not filesystem permissions.

## 10. Lower-priority topics

Know the basic purpose of these, but do not spend disproportionate study
time on them: - Advanced Linux partitioning. - LVM administration. -
RAID configuration. - Deep Docker storage-driver internals. - OverlayFS
implementation details. - Advanced filesystem administration. - Building
cloud storage infrastructure from scratch.

## Final CKA storage checklist

-   [ ] Explain CSI controller vs. node plugin.
-   [ ] Recognize common CSI sidecars and their purposes.
-   [ ] Inspect `CSIDriver`, `CSINode`, and `VolumeAttachment`.
-   [ ] Explain the CSI provisioning, attachment, and mount flow.
-   [ ] Expand a PVC and verify the result.
-   [ ] Distinguish filesystem and raw block volume modes.
-   [ ] Configure a local PV with node affinity.
-   [ ] Understand `WaitForFirstConsumer`.
-   [ ] Recognize basic Linux disks, partitions, filesystems, and mount
    points.
-   [ ] Troubleshoot Pending PVCs and volume mount/attachment failures.
-   [ ] Understand the difference between RWO and RWOP.

## Official references

-   CKA curriculum: https://github.com/cncf/curriculum
-   Kubernetes Persistent Volumes:
    https://kubernetes.io/docs/concepts/storage/persistent-volumes/
-   Kubernetes StorageClasses:
    https://kubernetes.io/docs/concepts/storage/storage-classes/
-   Kubernetes Volumes:
    https://kubernetes.io/docs/concepts/storage/volumes/
-   Kubernetes CSI: https://kubernetes-csi.github.io/docs/

**Exam focus:** The official CKA Storage domain emphasizes
StorageClasses and dynamic provisioning, volume types/access
modes/reclaim policies, and PV/PVC management. Treat Linux and Docker
internals as supporting knowledge; prioritize hands-on Kubernetes
storage tasks.
