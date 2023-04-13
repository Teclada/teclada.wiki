The Teclada host runtime works like an advanced `sshd`, but is much easier to set up. pick the package manager for your distro:

# Linux

We support Ubuntu 20.04+, Debian 11+, Fedora 36+, and Linux Mint 20+. If you need packages for another distro, please contact us and let us know - so we can prioritize it.

## `apt` (Debian, Ubuntu)

 1. Add the Teclada apt repo and install the `teclada` package.
    ```
    curl -s https://app.teclada.com/apt_setup.sh | sudo bash
    sudo apt install teclada
    ```

 2. Link this computer to your Teclada account:
    ```
    sudo teclada_setup setup
    ```

 3. Go to [app.teclada.com](https://app.teclada.com/) to log in.

## `yum` / `dnf` (Fedora)

 1. Add the rpm repo and install the `teclada` package. Substitute `yum` for `dnf` if you prefer.
    ```
    curl -s https://app.teclada.com/rpm_setup.sh | sudo bash
    sudo yum install teclada
    ```

 2. Link this computer to your Teclada account:
    ```
    sudo teclada_setup setup
    ```

 3. Go to [app.teclada.com](https://app.teclada.com/) to log in.

## CentOS/Redhat

Automated package installation coming soon. Contact support@teclada.com for manual RHEL/CentOS instructions. We're happy to help you get started.

## Manual installation
This installation method is not recommended. We have only prepared one manual installation package, based on the same files as the Ubuntu 22.04 release package. It should work with Ubuntu 22.04+ and Fedora 36+. If you need a manual installation package for another system, please contact us with your use-case.

 1. Download and install the package:

    ```
    curl -L https://github.com/Teclada/teclada/releases/latest/download/teclada_linux.tar.gz --output teclada.tar.gz
    
    # Will install to the default location. You can change it if needed.
    install_location="/"
    
    sudo tar -xf teclada.tar.gz -C "$install_location"
    ```

 2. One time setup to link this computer to your Teclada account:
    ```
    sudo "$install_location/bin/teclada_setup" setup
    ```

 3. Start Teclada:
    ```
    sudo nohup "$install_location/bin/teclada" &
    ```

 4. Go to [app.teclada.com](https://app.teclada.com/) to log in.

# Mac
We support both Intel and Apple Silicon Macs.

## Installing Homebrew (if needed)

Teclada is distributed via [Homebrew](https://brew.sh/). If you don't already have Homebrew installed, install it:
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

## Installing Teclada

 1. Install the package:
    ```
    brew install teclada/teclada/teclada
    ```

 3. Link this computer to your Teclada account:
    ```
    sudo teclada_setup setup
    ```

 4. Go to [app.teclada.com](https://app.teclada.com/) to log in.

# Installing without Root

We recommend installing Teclada as root. But, installing it without root is possible. See [These Instructions](/Teclada/teclada/wiki/Installing-without-root).
