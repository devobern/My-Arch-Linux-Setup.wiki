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
`#!/bin/bash

ACTION=$1
DEVBASE=$2
DEVICE="/dev/${DEVBASE}"

# See if this drive is already mounted
MOUNT_POINT=$(/bin/mount | /bin/grep ${DEVICE} | /usr/bin/awk '{ print $3 }')

do_mount()
{
    if [[ -n ${MOUNT_POINT} ]]; then
        # Already mounted, exit
        exit 1
    fi

    # Get info for this drive: $ID_FS_LABEL, $ID_FS_UUID, and $ID_FS_TYPE
    eval $(/sbin/blkid -o udev ${DEVICE})

    # Figure out a mount point to use
    LABEL=${ID_FS_LABEL}
    if [[ -z "${LABEL}" ]]; then
        LABEL=${DEVBASE}
    elif /bin/grep -q " /media/${LABEL} " /etc/mtab; then
        # Already in use, make a unique one
        LABEL+="-${DEVBASE}"
    fi
    MOUNT_POINT="/media/${LABEL}"

    /bin/mkdir -p ${MOUNT_POINT}

    # Global mount options
    OPTS="rw,relatime"

    # File system type specific mount options
    if [[ ${ID_FS_TYPE} == "vfat" ]]; then
        OPTS+=",users,gid=100,umask=000,shortname=mixed,utf8=1,flush"
    fi

    if ! /bin/mount -o ${OPTS} ${DEVICE} ${MOUNT_POINT}; then
        # Error during mount process: cleanup mountpoint
        /bin/rmdir ${MOUNT_POINT}
        exit 1
    fi

    # Bonus track: send desktop notification to user
    sudo -u nicolin DISPLAY=:0 DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1000/bus notify-send "Device ${DEVICE} mounted at ${MOUNT_POINT}"
}

do_unmount()
{
    if [[ -n ${MOUNT_POINT} ]]; then
        /bin/umount -l ${DEVICE}
    fi

    # Delete all empty dirs in /media that aren't being used as mount points. 
    for f in /media/* ; do
        if [[ -n $(/usr/bin/find "$f" -maxdepth 0 -type d -empty) ]]; then
            if ! /bin/grep -q " $f " /etc/mtab; then
                /bin/rmdir "$f"
            fi
        fi
    done
}
case "${ACTION}" in
    add)
        do_mount
        ;;
    remove)
        do_unmount
        ;;
esac`
