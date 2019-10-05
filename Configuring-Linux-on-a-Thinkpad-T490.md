## Display brightness
Assuming the brightness control keys do not work by default, [this article](https://wiki.archlinux.org/index.php/Backlight) provides the basis for the following configuration manual:
1. [Set the correct kernel parameters](https://wiki.archlinux.org/index.php/Kernel_parameters) by appending `acpi_backlight=none` to `GRUB_CMDLINE_LINUX_DEFAULT` under `/etc/default/grub` **and** re-generate the GRUB config with: `# grub-mkconfig -o /boot/grub/grub.cfg`.
2. Allow users of group `wheels` to change display brightness by writing following lines to `/etc/udev/rules.d/backlight.rules`:
```
ACTION=="add", SUBSYSTEM=="backlight", KERNEL=="intel_backlight", RUN+="/bin/chgrp wheel /sys/class/backlight/%k/brightness"
ACTION=="add", SUBSYSTEM=="backlight", KERNEL=="intel_backlight", RUN+="/bin/chmod g+w /sys/class/backlight/%k/brightness"
```
3. Create [ACPI](https://wiki.archlinux.org/index.php/Acpid) handler for backlight control keys at `/etc/acpi/handlers/bl`:
```sh
#!/bin/sh
bl_dev=/sys/class/backlight/intel_backlight
step=1000

case $1 in
  -) echo $(($(< $bl_dev/brightness) - $step)) >$bl_dev/brightness;;
  +) echo $(($(< $bl_dev/brightness) + $step)) >$bl_dev/brightness;;
esac
```

4. Create following files for registering the newly created ACPI event handler:
```
# /etc/acpi/events/bl_d
event=video/brightnessdown
action=/etc/acpi/handlers/bl -
```
```
# /etc/acpi/events/bl_u
event=video/brightnessup
action=/etc/acpi/handlers/bl +
```