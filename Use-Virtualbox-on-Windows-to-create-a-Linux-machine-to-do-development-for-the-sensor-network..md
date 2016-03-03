#Introduction
Use Virtualbox on Windows to create a Linux machine to do development for the sensor network.

This page describes the setup of a Linux virtual machine to be able to development for the sensor network on Linux even if you only have a Windows real machine. The advantage is that a person with a Windows machine can develop using the same environment as the rest of the group.

#Components
+ Oracle Virtualbox (http://download.virtualbox.org/virtualbox/5.0.14/VirtualBox-5.0.14-105127-Win.exe)
+ Ubuntu Server 1404LTS (http://www.ubuntu.com/download/server ubuntu-14.04.3-server-amd64.iso) I used Ubuntu Server (not Desktop) because the esp-open-sdk developers use this OS.
+ ESP Open SDK (https://github.com/pfalcon/esp-open-sdk) Recommended in http://www.esp8266.com/wiki/doku.php?id=toolchain.

#Steps to do the setup

##Install Virtualbox
    Launch the Virtualbox installer.
    Install USB stuff.

##Install Ubuntu Server
Create a new machine

    Launch Virtualbox

    Click New machine
      Name: Ubuntu1404LTS
      Type: 64-bit
      RAM: 768 MB (== the default, which I kept. It seems 348 MB would also have been OK)
      Add new virtual disk (default is 8 GB)
      Type: VDI
      Allcation type: Change to Fixed (longer to create, faster to use)
      Changed size to: 16 GB (from 8GB default)
        Comes in: C:\Users\USER\VirtualBox VMs\Ubuntu1404LTS\Ubuntu1404LTS.vdi.

