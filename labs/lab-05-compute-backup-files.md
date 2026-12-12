# Lab 5: Compute, backup and Azure Files (OLY-006)

**Domains:** 3. Deploy and manage compute, 5. Monitor and maintain (backup), 2. Storage (Azure Files)

## Scenario
The finance team needs a Linux app server with invoices on a separate data disk, a shared network drive, nightly backups, and internet access for updates with no public IP. The server must survive a resize.

## What I built
- `vnet-fin` with a private subnet and a **NAT gateway** for outbound access (`apt-get update` worked, unlike Lab 4)
- `vm-fin01`: Ubuntu 24.04, Trusted Launch, no public IP, managed through Run command
- A 4 GiB managed data disk, partitioned, formatted ext4 and mounted at `/data`
- An Azure Files share mounted over SMB, with an fstab entry and a credentials file
- A share snapshot, used to restore a deleted file
- A Recovery Services vault in its own resource group, Enhanced backup policy, first backup completed (snapshot, then transfer to vault, then validation)
- A resize from D2as_v4 to D4as_v4

## What I learned
- Linux `/dev/sdX` names change between boots. Identify disks by size and UUID.
- The temporary disk isn't backed up and is rebuilt on resize. It grew from 16 GB to 32 GB on D4as_v4.
- Resizing a running VM reboots it, and a manual `mount` doesn't survive the reboot. Persist it in `/etc/fstab` by UUID, with `nofail`.
- A new data disk is a blank raw device until you partition, format and mount it.
- Azure Files uses SMB on TCP 445, which many networks block. Storage account names can't have hyphens; share names can.
- Trusted Launch VMs need the Enhanced backup policy. Set the vault's redundancy before protecting anything.
- File-system consistent recovery points need a running VM; a deallocated VM gives crash-consistent points.
- A VM restore needs a Standard general-purpose v2 staging account (LRS or GRS), not a FileStorage account.
- Backup data goes into soft delete for 14 days, so the vault lives in a separate resource group.

## Not finished
The fstab fix wasn't proven with a reboot, and the restore to a new VM wasn't completed (the staging account error was diagnosed but not retried).
