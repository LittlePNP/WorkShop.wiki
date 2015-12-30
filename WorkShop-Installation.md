## 0. Make sure your system is up to date:

> `apt-get update`

> `apt-get upgrade`

## 1. Apache & PHP Installation

### 1.1 Setting up group permissions for Apache

> `addgroup www-data`

> `usermod -a -G www-data www-data`

### 1.2 Apache & PHP Installation

> `apt-get install apache2 php5 libapache2-mod-php5`

> `/etc/init.d/apache2 restart`

## 2. MySQL & PHPMyAdmin Installation

> `ifup lo`

> `apt-get install mysql-server mysql-client php5-mysql phpmyadmin`

> `/etc/init.d/apache2 restart`

## 3. FTP server Installation

> `apt-get install vsftpd`

### 3.1 Enable write files from FTP

Edit vsftpd.conf
> `nano /etc/vsftpd.conf`

Uncomment this line to enable any form of FTP write command.

> `write_enable=YES`

## 4. MJPG Video Streamer Installation

### 4.1. Check that the /dev/video0 entry is present in the system:

> `ls dev/video0`

### 4.2 Install the libv41-0 package:

> `apt-get install libv41-0`

### 4.2 Install the mjpg-streamer package:

> `wget http://iqjar.com/download/jar/soft/mjpg-streamer.tar.gz`

> `tar -zxvf mjpg-streamer-rpi.tar.gz`

> `cd mjpg-streamer`

#### *¡Test!* How to start the server (optional)
> `./mjpg-streamer.sh start`

> Options: `[start|stop|restart|status] [port number] [resolution] [framerate]`

And open on a web browser _http://littlepnpIP:8083/?action=stream_
