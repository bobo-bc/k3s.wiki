# **Talos-cp ip reservation**

start the talos-cp vm from within proxmox and monitor the console as it boots into maintenance mode.
* Note the IP address in the display console
* Find the newly created server from within your router and assign it a reserved IP address. mine is 10.0.0.60.
* reboot talos-cp vm from within proxmox. It will boot into maintenance mode with the designed IP. 

## Configure workstation
I am using a M1 MacBook Air - terminal.

```
mkdir -p ~/talos
cd ~/talos
```
Install talosctl on your workstation
```
curl -Lo /tmp/talosctl https://github.com/siderolabs/talos/releases/latest/download/talosctl-darwin-amd64
chmod +x /tmp/talosctl
sudo mv /tmp/talosctl /usr/local/bin/
```
then test it
```
talosctl version
```

On your workstation generate talos configuration files
```
export CONTROL_PLANE_IP=<your-control-plane-ip>
talosctl gen config talos-k8s-cluster https://${CONTROL_PLANE_IP}:6443 --output-dir .
```
the dot at the end sets the download to current directory so be sure to include it!

you will see three files created 

* controlplane.yaml: Configuration for additional control plane nodes
* worker.yaml: Configuration for worker nodes
* talosconfig: Client configuration for talosctl

## Apply configuration to Control plane

This tells the control plan its role. 

```
talosctl apply-config --insecure --endpoints ${CONTROL_PLANE_IP} --nodes ${CONTROL_PLANE_IP} --file controlplane.yaml --talosconfig=./talosconfig
```
wait a few minutes for the cluster to initialize. you can view the progress from the Proxmox console. expect a reboot. 

When the cluster initializes you can 
```
talosctl bootstrap --nodes ${CONTROL_PLANE_IP} --endpoints ${CONTROL_PLANE_IP}  --talosconfig=./talosconfig
talosctl health
```
when done you should see a health status output in the terminal. 

you can now F3 and define
* node name
* IP make sure you 10.0.0.60/24
* gateway
then it save. 

The control plan node is ready.
