Run and manage containers.

* [Installation](#installation)
* [Helpful commands](#helpful-commands)

# Installation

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
# Helpful commands

List running containers:

```bash
sudo podman container list
-- or --
sudo podman ps -a
```

Start a container:

```bash
sudo podman start <<CONTAINER_NAME_HERE>>
```

Create and start a container with specific docker-compose.yml and in detached mode:

```bash
sudo podman compose -f docker-compose.yml up -d
```

Show information about a Podman container in JSON format:

```bash
sudo podman inspect nginx-proxy-manager-app-1
```

Show running processes in a container:

```bash
sudo podman top <<CONTAINER_NAME_HERE>>
```

List Podman networks:

```bash
sudo podman network list
```

Show information about a Podman network in JSON format:

```bash
sudo podman network inspect <<NETWORK_NAME_HERE>>
```
