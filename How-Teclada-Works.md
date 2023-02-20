# The Host Daemon

The `teclada` package you install on your machine contains a "host daemon" and a configuration utility. The host daemon works a lot like `sshd` - it allows you to log into a terminal from a remote machine. However, it has one big improvement: like modern remote access software, it connects _outward_, meaning there's no need to set up firewalls, port forwarding, NAT punching, etc.

## Root vs. User Installation

The host daemon can be installed as root or can be manually installed as a non-root user. However, we strongly recommend that Teclada be installed as root, like sshd. The user installation support is mainly intended for nonstandard installations like running in a container, or debugging.

When installed as root, Teclada can be used to access any user (with access control rules you specify) and automatically starts at boot.

When installed as a non-root user, Teclada can only be used to access that user, and unfortunately does not (yet) start automatically on boot - you need to manually run the `teclada` daemon. 

