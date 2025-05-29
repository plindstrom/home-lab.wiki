The Baseline Linux role contains playbooks used for OS configuration and management of new and existing Linux servers.

# Update

Checks for and installs available updates.  The server is rebooted after packages are updated.

Running the playbook:

```bash
ansible-playbook -i inventory --limit SERVERNAME --tags update baseline-linux.yaml
```