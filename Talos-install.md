

Talos OS is a modern, minimal, and immutable Linux distribution designed specifically for running Kubernetes. Unlike traditional Linux distributions, Talos OS is:

* Minimal and immutable: The entire system is read-only, preventing configuration drift and improving security.
* API-driven: No SSH, no shell, no package manager - everything is managed through APIs.
* Purpose-built for Kubernetes: Designed from the ground up to run Kubernetes efficiently.
* Secure by default: Reduced attack surface with no interactive shell and read-only filesystem.
* Developed by Sidero Labs (formerly Talos Systems), Talos OS represents a paradigm shift in how we deploy and manage Kubernetes infrastructure. This guide will walk you through setting up a complete Kubernetes cluster using Talos OS on Proxmox virtualization platform.

## Prerequisites

Before we begin, ensure you have the following:

A Proxmox server 
At least 8GB of RAM available for the cluster (2GB per node minimum)
At least 40GB of storage space available
Network connectivity between your workstation and the Proxmox server
Administrative access to the Proxmox web interface

## Step 1: Install talosctl on Your Workstation

The talosctl utility is the primary tool for interacting with Talos OS. Install it on your workstation (not on Proxmox) by running the appropriate command for your platform:

For Linux (x86_64)
```
curl -Lo /tmp/talosctl https://github.com/siderolabs/talos/releases/latest/download/talosctl-linux-amd64
chmod +x /tmp/talosctl
sudo mv /tmp/talosctl /usr/local/bin/
```

For macOS
```
curl -Lo /tmp/talosctl https://github.com/siderolabs/talos/releases/latest/download/talosctl-darwin-amd64
chmod +x /tmp/talosctl
sudo mv /tmp/talosctl /usr/local/bin/
```

Verify the installation by running:
```
talosctl version
```
## Step 2: Download Talos OS ISO

Download the latest Talos OS ISO image from the official GitHub [releases](https://github.com/siderolabs/talos/releases) page:

curl -Lo talos.iso https://github.com/siderolabs/talos/releases/latest/download/metal-amd64.iso

## Step 3: Upload ISO to Proxmox

Log in to your Proxmox web interface
* Select your Proxmox node in the left sidebar
* Go to Local storage under the node
* Select the Content tab
* Click Upload
* Select ISO Image and click Select File
* Choose the Talos OS ISO you downloaded
* Click Upload
## Step 4: Create Virtual Machines

We’ll create three VMs: one control plane (master) node and two worker nodes. Let’s start with the control plane node:

Create Control Plane Node VM

### Create Control Plane Node VM in Proxmox (Talos OS)

* Create VM → Name: talos-kube-cp → VM ID: default/custom.
* OS: ISO: Talos OS (uploaded) → Storage: local.
* System: VGA default → VirtIO SCSI → Enable Qemu Agent.
* Disk: 20 GB, qcow2, Storage: local-lvm or preferred.
* CPU: 1 socket, 2 cores (min), Type: host.
* Memory: 2048 MB (min).
* Network: Bridge: vmbr0, Model: VirtIO.
* Finish → Start VM.

### Create Worker Node VMs

Repeat the above process to create two worker nodes with the following changes:

Name: talos-wk1 and talos-wk2
You can reduce the disk size to 15 GB for worker nodes if desired

## Step 5: Start the Control Plane Node

Select the talos-kube-cp VM in the Proxmox web interface
Click Start
Open the console to monitor the boot process
Wait for the VM to boot into Talos OS maintenance mode
Note the IP address displayed in the console (we’ll refer to this as CONTROL_PLANE_IP)

## Step 6: Generate Talos Configuration Files

On your workstation, create a directory to store the Talos configuration files:
```
mkdir -p ~/talos-cluster
cd ~/talos-cluster
```
Generate the configuration files using talosctl:

```
export CONTROL_PLANE_IP=<your-control-plane-ip>
talosctl gen config talos-k8s-cluster https://${CONTROL_PLANE_IP}:6443 --output-dir .
```
This command creates several files:

* controlplane.yaml: Configuration for additional control plane nodes
* worker.yaml: Configuration for worker nodes
* talosconfig: Client configuration for talosctl

## Step 7: Apply Configuration to Control Plane Node

Apply the generated configuration to the control plane node:
```
talosctl apply-config --insecure --endpoints ${CONTROL_PLANE_IP} --nodes ${CONTROL_PLANE_IP} --file controlplane.yaml --talosconfig=./talosconfig
```
Note: Talos Linux works best with a static IP for API access. If you rely on DHCP, a reboot can give your node a new IP, making it unreachable. To avoid manual reconfiguration, I use DHCP reservations—binding a fixed IP to the VM’s MAC address in the router—so the VM always gets the same IP without editing Talos configs each time.
This will install Talos OS to disk and configure it as a Kubernetes control plane node. The process takes a few minutes. You can monitor the progress in the Proxmox console.

NOTE: you can check the disk space by running 
```
talosctl get disks --insecure --nodes $CONTROL_PLANE_IP --endpoints ${CONTROL_PLANE_IP}
```
## Step 8: Wait for the Cluster to Initialize

Wait for the Kubernetes control plane to initialize (this may take a few minutes):

```
talosctl bootstrap --nodes ${CONTROL_PLANE_IP} --endpoints ${CONTROL_PLANE_IP}  --talosconfig=./talosconfig
talosctl health
```
You should see output indicating that the cluster is healthy.

## Step9: Start Worker Nodes

Start both worker VMs in the Proxmox web interface
Open the console for each worker node
Note the IP addresses displayed in the console (we’ll refer to these as WORKER_1_IP and WORKER_2_IP)

## Step 10: Apply Configuration to Worker Nodes

Apply the worker configuration to each worker node:
```
export WORKER_1_IP=<your-worker-1-ip>
export WORKER_2_IP=<your-worker-2-ip>
```
```
talosctl apply-config --insecure --nodes ${WORKER_1_IP} --file worker.yaml
talosctl apply-config --insecure --nodes ${WORKER_2_IP} --file worker.yaml
```
## Step 11: Configure talosctl

Configure talosctl to communicate with your Talos cluster:

export TALOSCONFIG=talosconfig
talosctl config endpoint ${CONTROL_PLANE_IP}
talosctl config node ${CONTROL_PLANE_IP}

## Step 12: Retrieve Kubernetes Configuration

Fetch the Kubernetes configuration file:

talosctl kubeconfig --nodes ${CONTROL_PLANE_IP} -f
This will save the kubeconfig to ~/.kube/config by default. If you want to save it to a different location, use:
```
talosctl kubeconfig --nodes ${CONTROL_PLANE_IP} --force -o ~/talos-cluster/kubeconfig
export KUBECONFIG=~/talos-cluster/kubeconfig
```

## Step 13: Verify Cluster Status

Verify that your Kubernetes cluster is up and running:
```
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
kubectl get nodes
```
You should see output similar to this:
```
NAME                STATUS   ROLES                  AGE     VERSION
talos-kube-cp      Ready    control-plane,master   5m      v1.23.5
talos-kube-w1      Ready    <none>                 3m      v1.23.5
talos-kube-w2      Ready    <none>                 3m      v1.23.5
```

Check the status of system pods:
```
kubectl get pods -A
```
## Step 14: Install a CNI Plugin (Optional)

Talos comes with flannel CNI by default, but you can install other [CNI plugins](https://secsys.pages.dev/posts/KubeKickstart/#-kubernetes-networking-model) if desired. For example, to install Cilium:
```
kubectl apply -f https://raw.githubusercontent.com/cilium/cilium/v1.11.0/install/kubernetes/quick-install.yaml
```
## Managing Your Talos Cluster

### Viewing Logs

To view logs from a specific service on a node:
```
talosctl logs -n ${NODE_IP} kubelet
```
Replace kubelet with any other service name to view its logs.

## Restarting a Service

To restart a service on a node:
```
talosctl service restart -n ${NODE_IP} kubelet
```
Upgrading Talos OS

To upgrade Talos OS on all nodes:
```
talosctl upgrade --nodes ${CONTROL_PLANE_IP} --image ghcr.io/siderolabs/installer:v1.0.0
```

Replace v1.0.0 with the version you want to upgrade to.

## Rebooting a Node

To reboot a node:
```
talosctl reboot --nodes ${NODE_IP}
```
## Troubleshooting

### Node Not Joining the Cluster

If a worker node is not joining the cluster, check the kubelet logs:

```
talosctl logs kubelet --nodes ${WORKER_IP}
```
Control Plane Issues

If the control plane is not initializing properly, check the etcd and apiserver logs:

```
talosctl logs etcd --nodes ${CONTROL_PLANE_IP}
talosctl logs kube-apiserver --nodes ${CONTROL_PLANE_IP}
```

Network Connectivity Issues

Verify network connectivity between nodes:
```
talosctl service net-probe --nodes ${NODE_IP} --interface eth0
```

## Best Practices

Backup Your Configuration Files: Keep your Talos configuration files (controlplane.yaml, worker.yaml, and talosconfig) in a secure location.

Use Version Control: Store your configuration files in a Git repository for version control and easy rollback.

Regular Upgrades: Keep your Talos OS and Kubernetes versions up to date to benefit from security patches and new features.

Monitor Resource Usage: Monitor the resource usage of your nodes to ensure they have adequate CPU, memory, and disk space.

High Availability: For production environments, consider deploying multiple control plane nodes for high availability.

Installing Helm on Talos OS

Talos OS does not come with Helm pre-installed, as it’s designed to be minimal and immutable. However, you can easily install Helm on your workstation to manage applications on your Talos Kubernetes cluster.

Installing Helm on Your Workstation

For macOS
```
brew install helm
```


## Conclusion

Congratulations! You’ve successfully set up a Kubernetes cluster using Talos OS on Proxmox. This setup provides a solid foundation for running containerized applications in a secure, immutable, and Kubernetes-native environment.

Talos OS offers significant advantages over traditional Linux distributions for Kubernetes deployments, including improved security, reduced maintenance overhead, and simplified upgrades. As you become more familiar with Talos OS, you’ll appreciate its API-driven approach and purpose-built design for Kubernetes.

## Helpful Links

* [Kubernetes Kickstart Guide](https://secsys.pages.dev/posts/KubeKickstart/)
* [Official Talos OS Website](https://www.talos.dev/)
* [Talos OS Documentation](https://www.talos.dev/docs/latest/)
* [Talos OS GitHub Repository](https://github.com/siderolabs/talos)
* [Talos OS Community Slack](https://slack.dev.talos-systems.io/)
* [Kubernetes Documentation](https://kubernetes.io/docs/home/)