## Development Rig

### Pre-boot Configuration

**Hardware**
* Raspberry Pi 3
* Raspberry Pi Camera Rev 1.3
* 8GB Class 10 SD Card
* Mains Power Supply over USB
* HDMI Monitor (Full HD)
* Ethernet Connection
* Keyboard & Mouse

**Software**
* Raspian Jesse April 2017 (2017-04-10, 4.4 Kernel) burned using Etcher
* /boot/wpa_supplicant.conf provided with WiFi, not actually needed as Ethernet is used.
* /boot/ssh file provided

### First boot
* sudo raspi-config
    * Change User Password
    * Changed host name to pipykitedev
    * Interfacing Options - Enabled Camera

Rebooted

### Second boot
* ip addr to get IP address of both the Wireless and Ethernet adaptors
* connected via SSH from Ubuntu on Windows - ssh pi@192.168.x.x
    * ethernet address test successful
    * WiFi address test successful

rebooted


## Test Rig

### Pre-Boot Configuration

**Hardware**
* Raspberry Pi Zero W
* Raspberry Pi Camera Rev 2.1
* 8GB Class 10 SD Card
* USB Power Bank over USB


**Software**
* Raspian Jesse Lite April 2017 (2017-04-10, 4.4 Kernel) burned using Etcher
* /boot/wpa_supplicant.conf provided with router WiFi details
* /boot/ssh file provided

### First boot
* sudo raspi-config
    * Changed User Password
    * Enabled Camera

Rebooted

### Second boot
* ip addr to get IP address of both the Wireless and Ethernet adaptors
* connected via SSH from Ubuntu on Windows - ssh pi@192.168.x.x
    * ethernet address test successful
    * WiFi address test successful

rebooted




