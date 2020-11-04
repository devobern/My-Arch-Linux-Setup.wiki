# About this Wiki
This repository has been or will be created for the following two reasons. 
1. I want to document my setup, so that if I mess up something and have to do it all over again, I have a documentation and don't have to search everything together again. 
2. while setting up and using Arch Linux and Sway, I had some nervous breakdowns (which is what you want with such a setup ;)). I want to help others to solve certain problems with this setup faster and with less pain. 
Note: this repository is under constant development
# Setup Description
* Notebook: Lenovo T490 20N2
* Monitor: Dell UltraSharp 34 and Samsung SyncMaster 2243
* Docking Station: Lenovo ThinkPad Thunderbolt 3 Dock (40AC)
* Keyboard and Mouse
# Lenovo ThinkPad Thunderbolt 3 Dock (40AC)
This chapter documents how I made the ThinkPad Thunderbolt 3 dock work with my setup.

**Note:** _Unfortunately Lenovo has not yet managed to offer a possibility to update the docking station's firmware via Linux (which in my case would have been of no help, as the dock was not even recognized by Linux). Therefore we need a Windows 10 machine in the following._ 

1. Update the Dock, for this install the Firmware Update Tool for Windows 10 (64-bit) on a Windows 10 Machine. **Important: Use the tool which is for this docking station and not the tool which is for the Dock Gen2. The new one will not recognize the old dock. Also, read the readme file, which is also available on the download page, it contains important information, such as that you should not have a USB-C monitor connected during the update.** [Link to Tool.](https://support.lenovo.com/us/en/downloads/ds506115-firmware-update-tool-for-windows-10-64-bit-thinkpad-thunderbolt-3-dock-40ac)
2. Adjust your UEFI settings for Thunderbolt 3: Disable "Kernel DMA Protection" under Security, This is because when this option is enabled, the following Thunderbolt 3 settings are disabled. Disable "Thunderbolt BIOS Assist Mode", Enable "Wake by Thunderbolt 3" (Optional), Set "Security Level": "Secure Connect", Set "Thunderbolt device": Pre-Boot ACL. Then Reboot. 
3. Allow the dock to access the PCIe bus automatically whenever it is plugged in: Install [bolt](https://www.archlinux.org/packages/?name=bolt), Connect the dock to the Thunderbolt USB-C Port on your Notebook (Make sure you use the right usb-c port, it should have a little thunderbolt icon next to it), run `boltctl list` copy the uuid, then run `boltctl enroll --policy=auto <uuid>` maybe you need to reboot your system.
4. In my case I do not need the ethernet port on the dock, but if you do so, enable the kernel module r8152. (See also the [Kernel module](https://wiki.archlinux.org/index.php/Kernel_module) article on how to enable a module.)
## Troubleshooting
The whole process of getting the dock up and running seems simple, believe me, it wasn't. The following helped me with the troubleshooting: 
* [dmesg](https://man7.org/linux/man-pages/man1/dmesg.1.html)
* [lspci](https://linux.die.net/man/8/lspci)
* [Google](https://www.google.com/)
* See also [General Troubleshooting](https://wiki.archlinux.org/index.php/General_troubleshooting) article.
Note: _My main problem was that the firmware of the dock was far too old. Therefore bolt did not even recognize it. After I updated the firmware, everything worked fine. _