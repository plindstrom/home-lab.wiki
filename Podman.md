Run and manage Docker containers.

## Installation

Run commands to install Podman:

```bash
sudo dnf install podman-docker
sudo dnf install podman docker-compose
```

Create directory for Podman:

```bash
sudo mkdir /srv/podman
```

Enable and start the service:

```bash
sudo systemctl enable podman.socket
sudo systemctl start podman.socket
```