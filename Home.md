Welcome to the raspberry_headless wiki!

sed -i 's/read only = yes/read only = no/g' /etc/samba/smb.conf

smbpasswd -a pi

/etc/init.d/samba restart


