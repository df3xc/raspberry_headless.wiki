Welcome to the raspberry_headless wiki!

# use rc.local 

 systemctl enable rc-local.service

# Maximize size of filesystem

raspi-config --expand-rootfs

reboot

# ROOT PASSWORD 

remove password : sudo passwd -d root

# SAMBA

sed -i 's/read only = yes/read only = no/g' /etc/samba/smb.conf

smbpasswd -a pi

/etc/init.d/samba restart

# BEAGLEBONE BLACK

## boot from SD card 

just insert SD card an boot ....

## Flash eMMC using SD Card

/opt/scripts/tools/eMMC/init-eMMC-flasher-v3.sh

## stop the blue LED

echo none > /sys/class/leds/beaglebone\:green\:usr0/trigger

## enable rc.local

Use sudo systemctl enable rc-local.service to ensure that /etc/rc.local is executed during the startup
 

