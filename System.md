# Partitions
TBD
## / (root partition)
My root partition has only a size of 29.4G, that mean I need to clean up some thing from time to time. Following some clean up technics.
### Clean package cache
Pacman, a package manager of Arch Linux, stores all downloaded packages in `/var/cache/pacman/pkg/` and it does not remove the old or uninstalled versions automatically. You might think this is a mistake, but this is done deliberately. This allows downgrading a package without the need to retrieve the previous version through the Arch Linux Archive. Or if you uninstall a program, you can easily reinstall it without a new download. \
**Check how big the directory is:** `sudo pacman -U /var/cache/pacman/pkg/`\
**Remove cached packages that are not currently installed:** `sudo pacman -Sc`
**Remove all cached packages:** `sudo pacman -Scc`
### Remove unused packages (orphans)
When you install and remove packages in Arch Linux, some unused orphans packages may remain on your system. To find them you need to run this command: `sudo pacman -Qtdq`\
To remove them, you need to modify the command with the remove action: `sudo pacman -Rns $(pacman -Qtdq)`
## /home
### Clean the cache in your /home directory
In this step, I will show you how to clean Arch Linux by removing the cache files in your /home/user folder.

As we use our system, the cache will fill up and take up a lot of space. So, the first thing you probably would want to do is to clean cache in your user directory. If you want to check the size of your cache folder, you can do it with this command: `sudo du -sh ~/.cache/`\
To clean it, you need to remove all files inside it: `rm -rf ~/.cache/*`
## Sources
https://averagelinuxuser.com/clean-arch-linux/

# Backup
## Auto-mount SSD
First I got a script from [andreafortuna.org](https://andreafortuna.org/2019/06/26/automount-usb-devices-on-linux-using-udev-and-systemd/) which anables me to automatic mount my SSD, when I plug it in. This script I saved to /usr/local/bin/usb-mount.sh and set +x permissions.
Next I created an unit file (/etc/systemd/system/usb-mount@.service)(we use the "@" filename syntax so we can pass the device name as an argument), so that systemd can call the script: \
`
[Unit]
Description=Mount USB Drive on %i

[Service]
Type=oneshot
RemainAfterExit=true
ExecStart=/usr/local/bin/usb-mount.sh add %i
ExecStop=/usr/local/bin/usb-mount.sh remove %i
`

After that I added some udev rules to /etc/udev/rules.d/99-local.rules: \
`
KERNEL=="sd[a-z][0-9]", SUBSYSTEMS=="usb", ACTION=="add", RUN+="/bin/systemctl start usb-mount@%k.service"
KERNEL=="sd[a-z][0-9]", SUBSYSTEMS=="usb", ACTION=="remove", RUN+="/bin/systemctl stop usb-mount@%k.service"
`

After that i run these commands to enable the configuration: \
`
udevadm control --reload-rules
systemctl daemon-reload
`
**See also all files in the repo.**
## Sources
[andreafortuna.org](https://andreafortuna.org/2019/06/26/automount-usb-devices-on-linux-using-udev-and-systemd/)