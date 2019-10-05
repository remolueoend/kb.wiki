## Display brightness
Assuming the brightness control keys do not work by default, [this article](https://wiki.archlinux.org/index.php/Backlight) provides the basis for the following configuration manual:
1. Set the correct kernel parameters by appending `acpi_backlight=none` to `GRUB_CMDLINE_LINUX_DEFAULT` under `/etc/default/grub`.
2. Allow users of group `wheels` to change display brightness by writing following content to `/etc/udev/rules.d/backlight.rules`:
```
ACTION=="add", SUBSYSTEM=="backlight", KERNEL=="intel_backlight", RUN+="/bin/chgrp wheel /sys/class/backlight/%k/brightness"
ACTION=="add", SUBSYSTEM=="backlight", KERNEL=="intel_backlight", RUN+="/bin/chmod g+w /sys/class/backlight/%k/brightness"
```
3. 