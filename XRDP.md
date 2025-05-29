# XRDP

RDP server for accessing a desktop environment remotely.

* [Installation](#installation)
* [More information](#more-information)

## Installation

Run commands to install XRDP:

```bash
sudo dnf install xrdp tigervnc-server
sudo systemctl enable --now xrdp
systemctl status xrdp
```

If using the firewall, allow port 3389:

```bash
sudo firewall-cmd --add-port=3389/tcp
sudo firewall-cmd --runtime-to-permanent
```

Create new startwm.sh file in home directory:

```bash
vi startwm.sh
```

Copy into startwm.sh for Classic GNOME and MATE desktop environments:

> Note: a bug exists that requires the DBUS\_SESSION\_BUS\_ADDRESS line before mate-session for MATE desktop environments.  For more information, see: [https://bugzilla.redhat.com/show\_bug.cgi?id=1381034](https://bugzilla.redhat.com/show_bug.cgi?id=1381034).

```bash
#!/bin/sh

# GNOME Classic
env GNOME_SHELL_SESSION_MODE=classic dbus-launch --exit-with-session /usr/bin/gnome-session

# MATE
unset DBUS_SESSION_BUS_ADDRESS
mate-session
```

Change permissions on startwm.sh:

```bash
chmod 755 startwm.sh
```

Installation complete.

## More information

Sources:

- [https://www.server-world.info/en/note?os=Fedora\_41&p=desktop&f=6](https://www.server-world.info/en/note?os=Fedora_41&p=desktop&f=6)