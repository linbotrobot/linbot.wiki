# Change raspberry password  

    passwd

# configure wlan 

sudo nano /etc/network/interfaces  

# automount usb  

sudo apt-get install usbmount  
sudo nano /etc/usbmount/usbmount.conf  
FS_MOUNTOPTIONS="-fstype=vfat,gid=users,dmask=0007,fmask=0117"  
sudo reboot  

/media/usb  

# Install samba server  

    sudo apt-get install samba samba-common-bin

Configure samba share  

    sudo nano /etc/samba/smb.conf  

Uncomment:  
    security = user  

Add samba password:  

    sudo smbpasswd -a pi  

Configure samba share  

    sudo nano /etc/samba/smb.conf 

Add:  
[SharedData]  
path = /media/usbstick  
writeable = yes  
guest ok  = no  
