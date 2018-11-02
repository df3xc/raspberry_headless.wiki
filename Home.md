Welcome to the raspberry_headless wiki!

<b>Maximize size of filesystem<b> 

raspi-config --expand-rootfs
reboot

ROOT PASSWORD

remove password : sudo passwd -d root

SAMBA:

sed -i 's/read only = yes/read only = no/g' /etc/samba/smb.conf

smbpasswd -a pi

/etc/init.d/samba restart


