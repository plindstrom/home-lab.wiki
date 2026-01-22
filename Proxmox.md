Proxmox Virtual Environment (PVE) is a virtualization platform.

## Enable No Subscription Package Repository

The no-subscription package repository needs to be added to allow updating Proxmox without a paid subscription.

Add the following to `/etc/apt/sources.list`:

```bash
# no subscription
deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription
```

## Create Template from VM

A template can cloned to create new VMs.  Use the following steps to create a new template from a VM.

First, create a new VM using a VM ID in the 100-199 range and name the VM "template-osversion".  For example, for Fedora Server 43: template-fedoraserver43.

Install and update the operating system:

```bash
dnf check-update
sudo dnf upgrade
sudo dnf clean all
```

Clear log files:

```bash
cat /dev/null > /var/log/audit/audit.log
cat /dev/null > /var/log/wtmp
cat /dev/null > /var/log/lastlog
```

Clear history:

```bash
history -c
```

Shutdown the VM:

```bash
shutdown -h now
```

Convert the VM to a template by right clicking the VM in Proxmox and select "Convert to Template."

## More Information

- Package Repositories: [https://pve.proxmox.com/wiki/Package\_Repositories](https://pve.proxmox.com/wiki/Package_Repositories)