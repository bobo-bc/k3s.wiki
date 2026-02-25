



#Longhorn Setup (Talos Specific)
Longhorn on Talos requires a two-step approach: configuring the physical disk via the Machine Config and directing the Helm installation to use Talos-specific binary paths.

##1. Prepare the Worker Disk
Talos needs to format and mount your dedicated 100GB drive (/dev/sdb) so the Longhorn containers can access it.

Create longhorn-setup.yaml:

```YAML
machine:
  disks:
    - device: /dev/sdb
      partitions:
        - mountpoint: /var/lib/longhorn
```
Apply this patch to your workers (repeat for .61 and .62):

```Bash
talosctl patch mc -n 10.0.0.61 -e 10.0.0.61 --patch @longhorn-setup.yaml
```
Note: The node will likely reboot to format the disk and apply the mount.

2. Helm Configuration (longhorn-values.yaml)
Because Talos places system binaries in non-standard locations (under /usr/local/lib), we must tell Longhorn exactly where to find the iSCSI tools provided by the nfs-utils and iscsi-tools extensions.

Create longhorn-values.yaml:

```YAML
defaultSettings:
  # Path to iscsid on Talos (via system extension)
  iscsiIdbmDirectory: /usr/local/lib/iscsi
  # Path to the disk mount we created in Step 1
  defaultDataPath: /var/lib/longhorn

longhornDriver:
  # Talos doesn't use /etc/iscsi; point to the extension path
  iscsiadmPath: /usr/local/lib/iscsi/iscsiadm

longhornManager:
  service:
    type: LoadBalancer # This allows easy access to the Longhorn Dashboard
```

## 3. Installation
Create and Label Namespace: Longhorn requires privileged access to manage host storage.

```Bash
kubectl create namespace longhorn-system
kubectl label namespace longhorn-system pod-security.kubernetes.io/enforce=privileged
```

Install via Helm:

```Bash
helm repo add longhorn https://charts.longhorn.io
helm repo update
helm install longhorn longhorn/longhorn \
  --namespace longhorn-system \
  -f longhorn-values.yaml
```
## 4. Verification
Once the pods are running, you can find the LoadBalancer IP for the Dashboard:
```bash
kubectl get svc -n longhorn-system longhorn-frontend
```
Open that IP in your browser to verify that the 100GB Disk is listed as the primary storage for your worker nodes.

Pro-Tip for your Wiki:
If you ever see "Volume attachment timeout" errors in your logs, verify that the iscsid service is active on the worker node:
talosctl -n 10.0.0.61 services | grep iscsi