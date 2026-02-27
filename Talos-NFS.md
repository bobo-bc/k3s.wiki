# Configuring NFS Storage
Because Talos is an immutable OS, it requires specific extensions to communicate with an NFS server. This guide assumes you have already included siderolabs/nfs-utils in your Talos image.

##1. Prepare the Namespace
NFS mounts often require elevated permissions. Label your target namespace to allow the necessary security context:

```
kubectl create namespace media
kubectl label namespace media pod-security.kubernetes.io/enforce=privileged
```
2. Define the Persistent Volume (PV)
In our Proxmox/NFS context, the NAS (10.0.0.5) exports the root of the data drive. Even if the physical path is /mnt/data, we mount the root / to avoid "No such file or directory" errors (Exit Status 32).

Create nfs-pv.yaml:

```YAML
apiVersion: v1
kind: PersistentVolume
metadata:
  name: nfs-media-pv
spec:
  capacity:
    storage: 500Gi
  accessModes:
    - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  storageClassName: nfs-static
  mountOptions:
    - nfsvers=4.1
    - hard
    - timeo=600
    - retrans=2
  nfs:
    path: "/"  # Use root if /mnt/data fails; map subfolders in the Pod
    server: 10.0.0.5
```
3. Define the Persistent Volume Claim (PVC)
Create nfs-pvc.yaml:

```YAML
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nfs-media-pvc
  namespace: media
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 500Gi
  volumeName: nfs-media-pv
  storageClassName: nfs-static
```
## 4. Run a test

create nfs-test-pod.yaml
```
apiVersion: v1
kind: Pod
metadata:
  name: nfs-test
  namespace: media
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 1000
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: alpine
    image: alpine
    securityContext:
      allowPrivilegeEscalation: false
      capabilities:
        drop:
          - ALL
    command: ["sh", "-c", "echo 'NFS is working' > /data/test.txt && sleep 3600"]
    volumeMounts:
    - name: nfs-storage
      mountPath: /data
  volumes:
  - name: nfs-storage
    persistentVolumeClaim:
      claimName: nfs-media-pvc
```

How to verify:

Run kubectl apply -f nfs-test-pod.yaml.

Check logs: kubectl describe pod nfs-test -n media.

The Big Test: Check your NAS! If you see test.txt in your share, the plumbing is 100% solid.


```
## 5. Troubleshooting
Exit Status 32: Usually means the path in the PV does not match what showmount -e <IP> reports, or the NAS is expecting an NFSv4 root mount (/).

Permission Denied: Ensure the NAS export has no_root_squash enabled and the securityContext in your YAML matches the file owner UIDs.

Stuck Deleting: If a PV hangs during deletion, patch out the finalizers:

```
kubectl patch pv nfs-tvshows -p '{"metadata":{"finalizers":null}}'

```