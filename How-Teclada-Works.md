# The Host Daemon

The `teclada` package you install on your machine contains a "host daemon" and a configuration utility. The host daemon works a lot like `sshd` - it allows you to log into a terminal from a remote machine. However, it has one big improvement: like modern remote access software, it connects _outward_, meaning there's no need to set up firewalls, port forwarding, NAT punching, etc.


