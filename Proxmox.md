Proxmox Virtual Environment (PVE) is a virtualization platform.

## Enable No Subscription Package Repository

The no-subscription package repository needs to be added to allow updating Proxmox without a paid subscription.

Add the following to `/etc/apt/sources.list`:

```bash
# no subscription
deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription
```

## More Information

- Package Repositories: [https://pve.proxmox.com/wiki/Package\_Repositories](https://pve.proxmox.com/wiki/Package_Repositories)