# Change raspberry password  

    passwd

# configure wlan 

sudo nano /etc/network/interfaces  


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
