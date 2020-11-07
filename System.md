# Partitions
TBD
## / (root partition)
My root partition has only a size of 29.4G, that mean I need to clean up some thing from time to time. Following some clean up technics.
### Clean package cache
Pacman, a package manager of Arch Linux, stores all downloaded packages in `/var/cache/pacman/pkg/` and it does not remove the old or uninstalled versions automatically. You might think this is a mistake, but this is done deliberately. This allows downgrading a package without the need to retrieve the previous version through the Arch Linux Archive. Or if you uninstall a program, you can easily reinstall it without a new download. \n
**Check how big the directory is:** `sudo pacman -U /var/cache/pacman/pkg/`
