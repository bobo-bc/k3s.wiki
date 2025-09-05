# Proxmox

Use proxmox installer booting from usb and following prompts

Use proxmox helper scripts to complete post install. 

[proxmox helper scripts community](https://community-scripts.github.io/ProxmoxVE/)

## Prepare NFS

I already have zfs pool called tank from a previous install of truenas. 
this time I am letting proxmox itself manage the volume and will share via nfs for persistent volumes in k3s. 
 
Perfect — if the ZFS pools already exist and you just want Proxmox to recognize them, you don’t need to destroy or recreate anything 👍
 
Here’s what to do:
 
 
 
🔎 1. Check for Existing Pools
 
 
On your Proxmox host:
zpool import
 
If you see your old pool(s) listed (e.g., tank), they’re detected but not yet imported.
 
 
 
 
📥 2. Import the Pool
 
zpool import tank
If you want it to import automatically at boot (recommended):
zpool import -f tank
Check:
zpool status
It should now show tank as ONLINE.
 
 
 
🖥️ 3. Add Pool to Proxmox Storage
 
 
In Proxmox Web UI → Datacenter → Storage → Add → ZFS.
Fill in:
 
ID: whatever name you want to use in Proxmox (usually same as pool name, e.g., tank).
ZFS Pool: tank (dropdown should show it now).
Content: choose what you’ll store (Disk image, Container, Snippets, ISO, etc.).
Nodes: check your node.
 
 
Click Add.
 
 
 
📂 4. If You Just Want Mounts (not VM storage)
 
 
If you don’t want to use ZFS as Proxmox VM storage and just need it as a media directory:
 
Go to Datacenter → Storage → Add → Directory.
Set the path to your dataset, e.g. /tank/media.
Give it an ID like media.
Select content type: VZDump backup file, ISO, or Container template depending on use.
 
 
 
✅ After this, Proxmox will be aware of your existing pool(s) without wiping anything.
 
 
Do you want to use this pool more for VM disks (snapshots, migration, replication) or mainly as a media pool for your k3s/Home Assistant stuff? That’ll decide if we tune the Proxmox storage config or just mount it as plain directories.
 
You have two options, and which one you pick depends on whether you want direct VM access or cluster-wide shared access:
 
2️⃣ Use NFS for shared access
If you want multiple VMs or your k3s cluster nodes to access /tank/media at the same time, you need NFS.
Steps:
Install NFS server on Proxmox host:
 
apt install nfs-kernel-server -y
 
Edit exports:
 
nano /etc/exports
Example:
 
/tank/media 10.0.0.0/24(rw,sync,no_subtree_check,no_root_squash,insecure)
Replace 192.168.1.0/24 with your LAN.
Apply:
 
exportfs -ra
systemctl restart nfs-kernel-server
In your VMs or k3s nodes, mount it:
 
mount -t nfs 10.0.0.5:/tank/media /mnt/media
Or use a PersistentVolume in Kubernetes pointing to the NFS path.
Pros: multiple VMs / k3s nodes can read/write simultaneously
Cons: adds network overhead; need NFS service running
 
✅ Recommendation
 
Single VM / simple home lab: attach the Proxmox directory as a disk → easiest.
Multiple k3s nodes needing the same storage: use NFS → more flexible, cluster-friendly