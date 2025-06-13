Reverse proxy hosts on the home lab network with SSL.  NPM runs in a container using Podman.

* [Installation](#installation)
* [More information](#more-information)

# Installation

The assumption is that [Podman is installed](https://github.com/plindstrom/home-lab/wiki/Podman#installation) at this point.

Create directories for NPM container:

```bash
sudo mkdir /srv/podman/nginx-proxy-manager
sudo mkdir /srv/podman/nginx-proxy-manager/data
sudo mkdir /srv/podman/nginx-proxy-manager/letsencrypt
```

Create Podman network for NPM if one does not already exist:

```bash
sudo podman network create <<NETWORK_NAME_HERE>>
```

Create docker-compose.yaml file in the /srv/podman/nginx-proxy-manager directory:

```bash
vi /srv/podman/nginx-proxy-manager/docker-compose.yaml
```

Copy into docker-compose.yaml file:

```yaml
services:
  app:
    image: 'jc21/nginx-proxy-manager:latest'
    restart: unless-stopped
    ports:
      - '80:80'
      - '443:443'
      - '81:81'
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
    security_opt:
      - label=disable

networks:
  default:
    external: true
    name: <<NETWORK_NAME_HERE>>
```

Start NPM:

```bash
podman compose -f /srv/podman/nginx-proxy-manager/docker-compose.yml up -d
```

Installation complete.

# More Information

Sources:

- [https://nginxproxymanager.com/setup/](https://nginxproxymanager.com/setup/)
- [https://nginxproxymanager.com/advanced-config/#best-practice-use-a-docker-network](https://nginxproxymanager.com/advanced-config/#best-practice-use-a-docker-network)