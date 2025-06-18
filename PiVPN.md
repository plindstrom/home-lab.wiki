Raspberry Pi VPN server for remote access to the local network.

* [Installation](#installation)
* [Helpful commands](#helpful-commands)
* [More information](#more-information)

# Installation

Install PiVPN:

```bash
curl -L https://install.pivpn.io | bash
```

# Helpful commands

Add a new client certificate:

```bash
pivpn add
```

List client certificates and expiration dates:

```bash
pivpn list
```

List current connections:

```bash
pivpn clients
```

Revoke client certificate:

```bash
pivpn revoke
```

Server config file:

```bash
/etc/openvpn/server.conf
```

# More information

Sources:
- [https://docs.pivpn.io](https://docs.pivpn.io/)