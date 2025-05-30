The Baseline Linux Ansible Role is used for OS configuration and management of new and existing Linux servers.

# Tags

Tags are used to limit what tasks are included, based on your needs.

* [`new_vm`](#new_vm-tag)
* [`update`](#update-tag)

## `new_vm` tag

Configure a new server from a Proxmox template:
1. Sets the servers host name to `vm_hostname`

Required variables:
* `vm_hostname` - Server host name

Running the playbook:

```bash
ansible-playbook -i inventory --limit SERVERNAME --tags new_vm --extra-vars "vm_hostname=SERVERNAME" baseline-linux.yaml
```

## `update` tag

Installs available package updates:
1. Check for available updates
2. If updates are available, install them
3. Reboot server after updates are installed

Required variables: None

Running the playbook:

```bash
ansible-playbook -i inventory --limit SERVERNAME --tags update baseline-linux.yaml
```