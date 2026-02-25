# Talos Cluster Build

## The Infrastructure
* **Networking:** Unifi Gateway (DHCP/DNS).
* **Hypervisor:** Proxmox @ `10.0.0.5`.
* **External Storage:** NFS Export @ `10.0.0.5:/mnt/data` (Media Library).

## The Nodes
| Role | Hostname | IP | Specs | Storage |
| :--- | :--- | :--- | :--- | :--- |
| **Control Plane** | `talos-cp` | `10.0.0.60` | 2vCPU, 4GB RAM | 32GB (OS) |
| **Worker 1** | `talos-wk1` | `10.0.0.61` | 4vCPU, 4GB RAM | 32GB (OS), 100GB (Longhorn) |
| **Worker 2** | `talos-wk2` | `10.0.0.62` | 4vCPU, 4GB RAM | 32GB (OS), 100GB (Longhorn) |

## Install Media & Extensions
Generated via [Talos Image Factory](https://factory.talos.dev) (Bare Metal / ISO). 

**Required Extensions:**
* `siderolabs/iscsi-tools` (Required for Longhorn volumes)
* `siderolabs/nfs-utils` (Required for mounting the Media Library)
* `siderolabs/qemu-guest-agent` (Proxmox integration)
* `siderolabs/util-linux-tools`

## Deployment Checklist
1. **ISO Prep:** Upload the custom Talos ISO to Proxmox.
2. **VM Creation:** * Create VMs using the ISO as the boot media.
    * **Crucial:** Only attach the **OS Drive (32GB)** initially to prevent Talos from installing on the wrong disk.
    * **Do not boot yet.**

## In the next section
3. **Provisioning:** * Generate machine configs (`talosctl gen config`).
    * Apply CP config, then Worker configs.
    * Attach 100GB data drives *after* the initial OS installation is complete.