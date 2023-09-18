# Fedora 38 system setup

On an old Samsung All-One PC, setup Fedora 38 using Cinnamon Desktop as follows,

I got a SanDisk Ultra USB 3.0 64GB memory stick from Walmart.  I think they are $20 a piece or maybe 2 for $20.  This will be my disk drive for the Fedora system :)

On another SanDisk USB drive setup the Fedora 38 installation drive.

## Fedora 38 Download Site (If Needed)
- https://fedoraproject.org/workstation/download/

# Using Fedora Media Writer
## Install
- sudo dnf install mediawriter
## Create Fedora 38 USB Drive
- launch mediawriter
- Plug in a USB drive
- Select image source (download automatically) and press next
- Select Fedora Release (Official Editions and Fedora Workstation) and press next
- Select Version (38), Hardware Architecture (Intel/AMD 64bit), USB Drive (USB SanDisk 3.2Gen1) and press Download $ Write

## Boot Fedora 38 installation USB drive
- follow Fedora 38 installation steps:
- set language, time and date, and installation destination (use auto)
- press begin software installation

## Boot Fedora 38 and install additional software

### Optimize dnf
- open /etc/dnf/dnf.conf with any editor (vi)
- add or set maxparallel = 10
- add or set fastestmirror = true
- defaultyes = true

### dnf update
- perform **sudo dnf update** that takes a few minutes to complete

### Cinnanmon install
- sudo dnf group cinnamon-desktop
- reboot and bring up cinnamon desktop

### Development Tools
- sudo dnf group install 'C Development Tools and Libraries'

### SDL2 install
- sudo dnf install SDL2-devel
- sudo dnf install SDL2-image
- sudo dnf install SDL2-ttf
- sudo dnf install SDL2-mixer

### Use GNOME Software application to install
- tomboy
- chrome
- CodeBlocks
- GitHub Desktop


