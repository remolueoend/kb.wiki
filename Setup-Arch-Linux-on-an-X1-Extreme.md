In general, follow: https://wiki.archlinux.org/index.php/Installation_guide
### ArchISO
Make sure you have secure boot disabled in UEFI/BIOS settings, else you won't be able to start ArchISO from a flash USB.

#### Network
```sh
ip link set wlp0s20f3 up
# for some unknown reasons, `wifi-menu` will be able to scan for networks (only if interface is UP),
# but won't be able to connect (`interface for profile is already UP`)
# Stopping the interface and reloading the profile using `netctl` does the trick:
wifi-menu # will fail, but keep the profile (eg: 'wifi-profile')
ip link set wlp0s20f3 down
netctl restart wifi-profile
```

#### DateTime
```sh
timedatectl set-ntp true
timedatectl set-timezone Europe/***
```

#### Install GRUB
after `arch-chroot /mnt`:
* follow https://wiki.archlinux.org/index.php/GRUB, section `UEFI Systems/Installation`
* additionally install `os-prober`
* make sure to keep `/efi` mounted while executing `grub-mkconfig`
* see: https://wiki.archlinux.org/index.php/GRUB#Detecting_other_operating_systems 