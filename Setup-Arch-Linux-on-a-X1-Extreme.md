In general, follow: https://wiki.archlinux.org/index.php/Installation_guide
### ArchISO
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