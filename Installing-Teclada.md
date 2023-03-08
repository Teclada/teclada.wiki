The Teclada host runtime works like an advanced `sshd`, but is much easier to set up. pick the package manager for your distro:

# Linux

We support Ubuntu 20.04+, Debian 11+, and Fedora 36+. If you need packages for another distro, please contact us and let us know - so we can prioritize it.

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

## `yum` / `dnf` (Fedora)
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
This installation method is not recommended. We have only prepared one manual installation package, based on the same files as the Ubuntu 22.04 release package. It should work with Ubuntu 22.04+ and Fedora 36+. If you need a manual installation package for another system, please contact us with your use-case.

 1. Download and install the package:

    ```
    wget https://app.teclada.com/teclada.tar.gz
    
    # Will install to the default location. You can change it if needed.
    install_location="/"
    
    sudo tar -xf teclada.tar.gz -C "$install_location"
    ```

 2. Connect to your Teclada account:
    ```
    sudo "$install_location/bin/teclada_setup" setup
    ```

# Mac
We currently support Apple Silicon Macs.

## Installing Prerequisites

Teclada needs a modern version of Bash - install it with Homebrew. It won't overwrite the Mac's built-in Bash binary.

```
# Install homebrew, if you haven't already:
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install bash
brew install bash
```

## Installing Teclada

 1. Download and install the package. It's just unpacking a tarball :)

    ```
    curl -0 https://app.teclada.com/mac_package.tar.gz --output mac_package.tar.gz
    
    # Will install to the default location. You can change it if needed.
    install_location="/"
    
    sudo tar -xf mac_package.tar.gz -C "$install_location"
    
    ```

 2. Connect to your Teclada account:
    ```
    sudo teclada_setup setup
    ```
    
    If you changed the `$install_location`, you may need to use the full path:
    ```
    sudo "$install_location/usr/local/bin/teclada_setup" setup
    ```

# Installing without Root

We recommend installing Teclada as root. But, installing it without root is possible. See [These Instructions](/Teclada/teclada/wiki/Installing-without-root).
