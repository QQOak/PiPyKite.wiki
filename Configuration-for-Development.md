# Pre-boot Configuration

**Hardware**
* Raspberry Pi 3
* Raspberry Pi Camera Rev 1.3
* 8GB Class 10 SD Card
* Mains Power Supply over USB
* HDMI Monitor (Full HD)
* Ethernet Connection
* Keyboard & Mouse

**Operating System**
* Raspian Jesse April 2017 (2017-04-10, 4.4 Kernel) burned using Etcher
* /boot/wpa_supplicant.conf provided with WiFi, not actually needed as Ethernet is used.
* /boot/ssh file provided

# Runtime configuration Process

## Make sure all software is up-to-date

    ~ $ sudo apt-get update
    ~ $ sudo apt-get install


## Networking and Hardware Configuration

    ~ $ sudo raspi-config

* Change User Password
* Changed host name to pipykitedev
* Interfacing Options - Enabled Camera

_Rebooted_

### Check Connectivity

Get the IP address of both the Wireless and Ethernet adaptors and Test to make sure we can connect via SSH via SSH from Ubuntu on Windows

Get the IP addresses assigned to the Pi with ip addr:

    ~ $ ip addr

use both of these addresses _from Windows PC_

    ssh pi@192.168.x.x

* Ethernet address test successful
* WiFi address test successful

_disconnected from ssh and returned direct input on Raspberry Pi_







## Check if software dependencies are installed

### Python 3

    ~ $ python3 --version

    python 3.4.2

**Confirmed Python 3 installed**





### Pip (for python 3)

    ~ $ pip3

    Usage:
      pip <command> [options]
    
    Commands:
      ...

**confirmed that pip3 is installed**





### Virtual Env

    ~ $ virtualenv --version

    bash: virtualenv: command not found

Indicating that virtualenv is not installed.

**Use pip to install virtualenv**

    ~$ sudo pip install virtualenv

    Downloading/unpacking virtualenv
      Downloading virtualenv-15.1.0-py2.p3-none-any.wh1 (1.8MB): 1.8MB downloaded
    Installing collected packages: virtualenv
    Successfully installed virtualenv
    Cleaning up...

verify we're happy with the installation

    ~ $ virtualenv --version
    15.1.0