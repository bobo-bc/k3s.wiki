# Talos Cluster
This adventure is building a talos cluster. 

## The design:

* Unifi gateway wich handles IP management and DNS
* Proxmox host 10.0.0.5
* nfs share off proxmox host with export at  /mnt/data. ( this is my media library) 
* talos-cp: controlplane @ 10.0.0.60  (2vcpu, 4 Gig ram, 32 Gig HD)
* talos-wk1: worker node @ 10.0.0.61. (4vcpu, 4 Gig ram, 32 Gig HD, 100 Gig longhorn dedicated drive)
* talos-wk2: worker node @ 10.0.0.62. (4vcpu, 4 Gig ram, 32 Gig HD, 100 Gig longhorn dedicated drive)

## Kubernetes components
* metallb
* longhorn (config maps)
* nfs PV (media)
* argoCD


## Install Media
*  [Talos image factory](https://factory.talos.dev)I used a bare metal install, Auto boot loader, and .iso image.
* include the following extensions: 
```customization:
    systemExtensions:
        officialExtensions:
            - siderolabs/iscsi-tools
            - siderolabs/nfs-utils
            - siderolabs/qemu-guest-agent
            - siderolabs/util-linux-tools
```
## To Do's
* download an image from talos image factory
* upload it to proxmox
* create control plane vm in proxmox using iso as install media. **Do not boot **
* create worker vm in proxmox using iso as install media assigning only one hard drive to start **Do not boot **



