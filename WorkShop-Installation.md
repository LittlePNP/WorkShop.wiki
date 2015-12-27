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

Set your MySQL password (keep safe).

### 2.1 Edit php.ini config file:

> `nano /etc/php5/apache2/php.ini`

Add before the line "Dynamics Extensions":
> `extension=mysql.so`

After that run the following commands:
> `ln -s /etc/phpmyadmin/apache.conf /etc/apache2/conf.d/phpmyadmin.conf`

> `/etc/init.d/apache2 reload`

### 2.2 Edit apache2.conf config file:

> `nano /etc/apache2/apache2.conf`

Add the end:
> `include /etc/phpmyadmin/apache.conf`

Run:
> `/etc/init.d/apache2 restart`

## 3. MJPG Video Streamer Installation

### 3.1. Check that the /dev/video0 entry is present in the system:

> `ls dev/video0`

### 3.2 Install the libv41-0 package:

> `apt-get install libv41-0`

### 3.2 Install the mjpg-streamer package:

> `wget http://iqjar.com/download/jar/soft/mjpg-streamer.tar.gz`

> `tar -zxvf mjpg-streamer-rpi.tar.gz`

> `cd mjpg-streamer`

#### *¡Test!* How to start the server:
> `./mjpg-streamer.sh start`

> Options: `[start|stop|restart|status] [port number] [resolution] [framerate]`

And open on a web browser _http://littlepnpIP:8083/?action=stream_
