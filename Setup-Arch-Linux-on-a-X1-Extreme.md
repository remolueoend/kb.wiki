In general, follow: https://wiki.archlinux.org/index.php/Installation_guide
### Initial network setup on Archis
```sh
ip link set wlp0s20f3 up
wifi-menu # will fail, but keep the profile (eg: 'wifi-profile')
ip link set wlp0s20f3 down
netctl restart wifi-profile
```