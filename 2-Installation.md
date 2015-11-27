* run the python web server  
`sudo nano /etc/rc.local`  
Add:  
"cd /home/pi/linbot/web  
python ./httpServer.py &"  

`sudo aptitude install mpd mpc alsa-utils`  
...

* Install web server  
sudo apt-get install lighttpd

* Change permissions on www folder for pi user  
`sudo chown www-data:www-data /var/www`  
`sudo chmod 775 /var/www`  
`sudo usermod -a -G www-data pi`  

Add cgi-bin folder and change owner and group to www-data  

* `sudo nano /etc/lighttpd/lighttpd.conf`  
Add "mod_cgi"  
Add .py to extentions  
Add at the end of the file:  
`$HTTP["url"] =~ "^/cgi-bin/" {  
    cgi.assign = (".py" => "/usr/bin/python")  
}`