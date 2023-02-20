# Installation Instructions

The Teclada host runtime works like an advanced `sshd`, but is much easier to set up. pick the package manager for your distro:

# Linux

## `apt` (Debian, Ubuntu)

 1. Add the Teclada apt repo and install the `teclada` package.
    ```
    curl -s https://app.teclada.com/apt_setup.sh | sudo bash
    sudo apt install teclada
    ```

 2. Connect to your Teclada account:
    ```
    sudo teclada_setup setup
    ```

## `yum` / `dnf` (Fedora, CentOS, RHEL)
 1. Add the rpm repo and install the `teclada` package. Substitute `yum` for `dnf` if you prefer.
    ```
    curl -s https://app.teclada.com/rpm_setup.sh | sudo bash
    yum install teclada
    ```

 2. Connect to your Teclada account:
    ```
    sudo teclada_setup setup
    ```

## Manual installation
This installation works on any x64 Linux machine, and allows installing to a nonstandard location or as a non-root user.

### Installing as root

When installed as `root`, Teclada allows you to connect as any Linux user. 

```
wget https://app.teclada.com/teclada.tar.gz
install_location="/"  # Using `/` will install to the default location. Change to whatever you'd like.
sudo tar -xf teclada.tar.gz -C "$install_location"
sudo "$install_location/bin/teclada_setup" setup
```

### Installing as a single user

When installed as a non-root user, Teclada allows you to connect as that user only.

```
wget https://app.teclada.com/teclada.tar.gz
install_location="$HOME/.teclada"  # Feel free to change.
mkdir -p "$install_location"
tar -xf teclada.tar.gz -C "$install_location"
"$install_location/bin/teclada_setup" setup  --user
```

Then, run Teclada:
```
nohup "$install_location/bin/teclada" &
```

Unfortunately, we don't yet support running automatically as a non-root user.

# Mac
We currently support M1 Macs (and presumably M2 as well).

### Installing Prerequisites

Teclada needs a modern version of Bash - install it with Homebrew. It won't overwrite the Mac's built-in Bash binary.

```
# Install homebrew, if you haven't already:
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install bash
brew install bash
```

## Installing Teclada

### Installing as root

When installed as `root`, Teclada allows you to connect as any local Mac user. 

```
curl -0 https://app.teclada.com/mac_package.tar.gz --output mac_package.tar.gz
install_location="/"  # Using `/` will install to the default location. Change to whatever you'd like.
sudo tar -xf mac_package.tar.gz -C "$install_location"
sudo "$install_location/usr/local/bin/teclada_setup" setup
```

### Installing as a single user

When installed as a non-root user, Teclada allows you to connect as that user only.

```
curl -0 https://app.teclada.com/mac_package.tar.gz --output mac_package.tar.gz
install_location="$HOME/.teclada"  # Feel free to change.
mkdir -p "$install_location"
tar -xf mac_package.tar.gz -C "$install_location"
"$install_location/usr/local/bin/teclada_setup" setup  --user
```

Then, run Teclada:
```
nohup "$install_location/bin/teclada" &
```

Unfortunately, we don't yet support running automatically as a non-root user.