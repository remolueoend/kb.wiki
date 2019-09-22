In general, follow: https://wiki.archlinux.org/index.php/Installation_guide

### Hardware
First of all, set F1-F12 as primary keys by setting `F1-F12 as Primary Function` to `enabled` in BIOS settings under `Config/Keyboard/Mouse`.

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

#### Disk Partitioning
Expecting already existing partitions: Windows related partitions are resized to a minimum using obscure Powershell(TM) commands. EFI system partition already in place.

Only re-format linux root partition and linux swap partition as described in the guide. Except from the root partition (`mount /dev/PARTITION_ID /mnt`), no other partitions have to be mounted before continuing. 

#### Install GRUB
after `arch-chroot /mnt`:
* follow https://wiki.archlinux.org/index.php/GRUB, section `UEFI Systems/Installation`
* additionally install `os-prober`
* mount EFI using: `mkdir /efi && mount /dev/EFI_PARTITION_ID /efi`
* if a previously installed system is replaced, remove its directory from `/efi/EFI/`.
* After installation, only `grub-mkconfig -o /boot/grub/grub.cfg` is required. Make sure to keep `/efi` mounted while executing `grub-mkconfig`.

* see: https://wiki.archlinux.org/index.php/GRUB#Detecting_other_operating_systems

#### Before booting into Setup
Because - compared to the live boot environment - tools like `wifi-menu` etc. are missing on the new setup, they should be installed during the setup. Just make sure to `chroot` into `/mnt` first:
```sh
pacman -S wireless_tools wpa_supplicant dialog
```