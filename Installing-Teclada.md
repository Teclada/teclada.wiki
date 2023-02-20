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
This installation works on any x64 Linux machine with glibc. However, it can be complicated to install the dependencies, so we recommend using one of the package-manager methods above if possible.

 1. Install dependencies.
    Teclada has very few dependencies, but it does have some. There's a good chance you have all of these installed already. However, if Teclada doesn't boot properly, you might want to make sure you have these installed: `libc++`, `libunwind`, `libc++abi`. You also need these packages, which are usually part of your linux distro: `linux-vdso`, `libm`, `libc`, `ld-linux-x86-64`, and `libgcc_s`.

 2. Download and install the package:

    ```
    wget https://app.teclada.com/teclada.tar.gz
    
    # Will install to the default location. You can change it if needed.
    install_location="/"
    
    sudo tar -xf teclada.tar.gz -C "$install_location"
    ```

 3. Connect to your Teclada account:
    ```
    sudo "$install_location/bin/teclada_setup" setup
    ```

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

 1. Download and install the package:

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
