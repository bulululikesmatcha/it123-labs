# Week 2 - Windows & Ubuntu Server Installation

## Windows VM
- Created a new Windows VM in VirtualBox.
- Allocated the required RAM and CPU.
- Created the virtual hard disk.
- Attached the Windows ISO.
- Installed Windows.
- Configured the network.
- Successfully logged in.

## Ubuntu Server VM
- Created a new VM named Ubuntu_Server.
- Set the OS type to Linux and Ubuntu (64-bit).
- Allocated 2048 MB RAM and 2 CPU cores.
- Created a 30 GB dynamically allocated VDI.
- Attached the ubuntu-22.04-live-server-amd64.iso.
- Installed Ubuntu Server.
- Configured the user account.
- Installed OpenSSH Server.
- Configured the network.
- Successfully logged in.
- Removed the ISO after installation.
- Created a snapshot named "Clean Install - Ubuntu Server".

## Problems Encountered
- The `Ubuntu_Server` hostname caused an error because the underscore (`_`) is not accepted in a Linux hostname. I used `ubuntu-server` as the hostname instead.
- The username `admin` was rejected by Ubuntu because it was reserved for system use. I used `admin1`as username.
- After installation, Ubuntu asked me to remove the installation medium. I ejected the ISO from the virtual optical drive and then restarted the VM successfully.