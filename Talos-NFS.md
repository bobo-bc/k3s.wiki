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
  name: nfs-tvshows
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
  name: nfs-tvshows
  namespace: media
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 500Gi
  volumeName: nfs-tvshows
  storageClassName: nfs-static
```
## 4. Implementation in Apps (Sonarr/Radarr)
When attaching this volume to an app, use subPath to navigate from the NFS root to the specific media folder. You must also match the UID/GID found on the NAS (in our case, 501:20).

Example Deployment Snippet:

```YAML
spec:
  template:
    spec:
      securityContext:
        runAsUser: 501
        runAsGroup: 20
        fsGroup: 20
      containers:
      - name: sonarr
        volumeMounts:
        - name: nfs-volume
          mountPath: /tv
          subPath: "media/tv" # Navigates to /mnt/data/media/tv on the NAS
      volumes:
      - name: nfs-volume
        persistentVolumeClaim:
          claimName: nfs-tvshows
```
## 5. Troubleshooting
Exit Status 32: Usually means the path in the PV does not match what showmount -e <IP> reports, or the NAS is expecting an NFSv4 root mount (/).

Permission Denied: Ensure the NAS export has no_root_squash enabled and the securityContext in your YAML matches the file owner UIDs.

Stuck Deleting: If a PV hangs during deletion, patch out the finalizers:
```
kubectl patch pv nfs-tvshows -p '{"metadata":{"finalizers":null}}'

```