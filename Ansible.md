# Create SSH Keys

New SSH keys for connectivity from Ansible to a remote VM.

```bash
ssh-keygen -q -N "" -C "REMOTE_HOSTNAME ansible" -f ~/.ssh/REMOTE_HOSTNAME
ssh-copy-id -i ~/.ssh/REMOTE_HOSTNAME.pub REMOTE_USER@REMOTE_IP
```