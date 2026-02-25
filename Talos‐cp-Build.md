# Control Plane Setup & Workstation Config

## 1. Talos-CP IP Reservation
1. Start the **talos-cp** VM in Proxmox.
2. Monitor the console until it boots into **Maintenance Mode**.
3. Note the temporary IP assigned by DHCP.
4. In your **Unifi Gateway**, find that MAC address and create a **Fixed IP reservation** (e.g., `10.0.0.60`).
5. Reboot the VM. It should now consistently boot with `10.0.0.60`.

## 2. Configure Workstation
Open the terminal on your MacBook (M1 Air).

### Install talosctl (ARM64)
```
# Ensure you use arm64 for Apple Silicon (M1/M2/M3)
curl -Lo /tmp/talosctl [https://github.com/siderolabs/talos/releases/latest/download/talosctl-darwin-arm64](https://github.com/siderolabs/talos/releases/latest/download/talosctl-darwin-arm64)
chmod +x /tmp/talosctl
sudo mv /tmp/talosctl /usr/local/bin/
```

# Verify installation
```
talosctl version --client
```
### Generate Cluster Configuration

```
mkdir -p ~/talos && cd ~/talos

# Set your Control Plane IP variable
export CONTROL_PLANE_IP=10.0.0.60

# Generate secrets and yaml files
talosctl gen config talos-k8s-cluster https://${CONTROL_PLANE_IP}:6443 --output-dir .
```
Note: The . at the end is critical—it tells Talos to save the generated files (controlplane.yaml, worker.yaml, and talosconfig) into your current folder.

## 3. Apply Configuration to Control Plane
This step sends the configuration to the node and tells it to assume the Control Plane role.

Apply the YAML
```
talosctl apply-config --insecure --endpoints ${CONTROL_PLANE_IP} --nodes ${CONTROL_PLANE_IP} --file controlplane.yaml
```
Wait: The node will process the config and reboot. You can monitor this in the Proxmox console.

Configure Local Client Context
To avoid typing the IP address and config file path for every command, merge the configuration into your local talosctl settings:

```
# Point talosctl to your new cluster
talosctl config endpoint ${CONTROL_PLANE_IP}
talosctl config node ${CONTROL_PLANE_IP}
export TALOSCONFIG=$(pwd)/talosconfig
```

## 4. Bootstrap the Cluster
This is the "Big Bang" moment for your cluster where etcd (the database) initializes. Run this only once.

```
talosctl bootstrap
```
Verify Health
It will take a few minutes for the API to become reachable and the services to start.

```
talosctl health
```
Once you see the health status as OK, the Control Plane is officially ready.

## 5. Post-Install Node Hardening
On the Proxmox Console for talos-cp, you can press F3 to enter the Dashboard. Here you can manually verify:

Node Name: Ensure it reflects talos-cp.

Network: Confirm the IP is locked to 10.0.0.60/24.

Gateway: Confirm it points to your Unifi Gateway IP.



