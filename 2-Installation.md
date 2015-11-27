* run the python web server  
`sudo nano /etc/rc.local`  
Add:  
"cd /home/pi/linbot/web  
python ./httpServer.py &"  

`sudo aptitude install mpd mpc alsa-utils`  
...

Install web server  
sudo apt-get install lighttpd

Change permissions on www folder for pi user  
`sudo chown www-data:www-data /var/www`  
`sudo chmod 775 /var/www`  
`sudo usermod -a -G www-data pi`  