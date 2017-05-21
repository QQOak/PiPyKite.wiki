# Development Rig

## Pre-boot Configuration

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

## Runtime configuration Process

### First boot
* sudo raspi-config
    * Change User Password
    * Changed host name to pipykitedev
    * Interfacing Options - Enabled Camera

Rebooted

### Second boot
ip addr to get IP address of both the Wireless and Ethernet adaptors

    ip addr



**Test to make sure we can connect via SSH via SSH from Ubuntu on Windows**

    ssh pi@192.168.x.x

* ethernet address test successful
* WiFi address test successful
* disconnected from ssh and went back to console


**Make sure all software is up-to-date**

    sudo apt-get update
    sudo apt-get install





## Check if software dependencies are installed

### Python 3

    python3 --version

returned

    python 3.4.2

Confirmed Python 3 installed

### Virtual Env
ran virtualenv and command not found returned

Check for existence of Pip3

    ~$ pip3

responded with the following:

    Usage:
      pip <command> [options]
    
    Commands:
      ...

confirmed that pip3 is already installed


rebooted

