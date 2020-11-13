# Why we need multi-php-version 
- Sometimes we need to set up a new project using modern PHP (like EC CUBE 4 - PHP 7+), but our current projects is run on old PHP (like takkyu-navi PHP5.3). 
- In this case, upgrade from PHP5.3 to PHP7 will take time because we have to modify code of many old projects.
There is a trick using php-fpm to setup multi-php-version. Let's check
# How it work
- It's long to show php-fpm in detail. In short, our structure will have:
    + primary php version   - it's old php version (like php5.3)
    + secondary php version - it's new php version (like php7.2)
- In default, primary version will serve all request related to php. 
    Ex.
    + In command line: php -v will show 5.3.x
    + New project will use php 5.3 as default
- To make secondary version work, we use php-fpm as a service provider - it runs all time on server and listen on a port, 
then config all request to our new project send to this port. After that php-fpm will ask php7.2 to serve the request 
# MEMO Commands
- If you have config a project using php-fpm and want to config another one using same php version, please use this part
- If you need to config new php version, please see https://github.com/lifemax/takkyu-ec/wiki/%5BEC-CUBE-4%5D-How-to-setup-multi-php-version#start-from-scratch
- To make it work on your new project there are 2 things you need to do (assume we are using PHP7.2 for below)

### Mapping php-fpm with your project directory
```
$ sudo vi /etc/httpd/conf/httpd.conf
Add this after 	<Directory "/var/www/html"></Directory>
 	<Directory "{directory_to_project}">
	    <FilesMatch \.php$>
 	        SetHandler "proxy:fcgi://127.0.0.1:9072"
 	    </FilesMatch>
 	    AllowOverride All
 	</Directory>
```
### Restart service
```
 $ sudo service php-fpm-7.2 restart
 $ sudo service httpd restart
```

***

# Start from scratch
Below I will show you how to setup php7.2 for EC CUBE 4 of e-takubin project, if you're setting up other project, please change the ip, domain name and directory name
## 1. Install php 7.2 and extension
	$ sudo yum update -y

	$ sudo yum install php72
		php72.x86_64                    7.2.11-1.6.amzn1              @amzn-updates
		php72-cli.x86_64                7.2.11-1.6.amzn1              @amzn-updates
		php72-common.x86_64             7.2.11-1.6.amzn1              @amzn-updates
		php72-json.x86_64               7.2.11-1.6.amzn1              @amzn-updates
		php72-process.x86_64            7.2.11-1.6.amzn1              @amzn-updates
		php72-xml.x86_64                7.2.11-1.6.amzn1              @amzn-updates

	$ sudo yum install php72-devel
		php72-devel.x86_64              7.2.11-1.6.amzn1              @amzn-updates

	$ sudo yum install php72-gd php72-intl php72-mbstring php72-mysqlnd php72-pdo -> y
		php72-gd.x86_64                 7.2.11-1.6.amzn1              @amzn-updates
		php72-intl.x86_64               7.2.11-1.6.amzn1              @amzn-updates
		php72-mbstring.x86_64           7.2.11-1.6.amzn1              @amzn-updates
		php72-mysqlnd.x86_64            7.2.11-1.6.amzn1              @amzn-updates
		php72-pdo.x86_64                7.2.11-1.6.amzn1              @amzn-updates
        ## Install php-fpm 
	$ sudo yum install php72-fpm
		php72-fpm.x86_64                7.2.11-1.6.amzn1              @amzn-updates

## 2. Config php 7.2 fpm and enable
	+ Config php 7.2 fpm to listen on port 9072 (72 means php72, you can choose whatever port you want)
		$ cd /etc/php-fpm-7.2.d/
		$ sudo vi www.conf
			/pm = 
				search result will show: pm = dynamic
				change it to pm = ondemand
			
		$ netstat -tulpn | grep LISTEN
			check if there are :9072 in column 3
				- if yes, port 9072 is being used by another application, increase to 9073 and check again until find out a free port, we call it PHP_FPM_PORT
				- if no, we will use port 9072
		$ sudo vi www.conf
			/listen = 
				search result will show
				listen = /var/run/php-fpm/www.sock
				change it to 
				listen = 127.0.0.1:9072
				or
				listen = 127.0.0.1:{PHP_FPM_PORT}
			
	+ Enable php-fpm
		Let php-fpm-7.2 load right config file
		$ sudo vi /etc/init.d/php-fpm-7.2
			/daemon
				search result will show 
					daemon --pidfile ${pidfile} /usr/sbin/php-fpm-7.2 --daemonize $OPTIONS
				add this after /usr/sbin/php-fpm-7.2
				 	 -y /etc/php-fpm-7.2.conf 
				check again 
					daemon --pidfile ${pidfile} /usr/sbin/php-fpm-7.2 -y /etc/php-fpm-7.2.conf --daemonize $OPTIONS
			
		$ sudo service php-fpm-7.2 start
		$ sudo service php-fpm-7.2 status (to check if it started)
		$ sudo chkconfig php-fpm-7.2 on

## 3. Create directory for EC4
	$ cd /var/www/html
	$ sudo mkdir e-takubin
	$ sudo chmod -R 777 e-takubin
	$ sudo own -R ec2-user:ec2-user e-takubin
	$ cd e-takubin
	$ sudo vi .htaccess
		AuthType Basic
		AuthName "My Protected Area"
		AuthUserFile D:/wamp64/www/test/.htpasswd
		Require valid-user
	$ sudo vi .htpasswd
		bitvn:$apr1$xEveRpej$sjQMXdwnPSnJiRDz8BAMD0
	$ sudo vi index.php
		Insert below then save
		<?php
		echo phpinfo();
	access http://13.112.16.29/e-takubin/index.php you will see php version is 5.6.36

## 4. Mapping php7.2 with directory in 3. and check php version 
	$ sudo vi /etc/httpd/conf/httpd.conf
	Add this after 	<Directory "/var/www/html">	...	</Directory>

		<Directory "/var/www/html/e-takubin">
		    <FilesMatch \.php$>
		        SetHandler "proxy:fcgi://127.0.0.1:9072"
		    </FilesMatch>
		    AllowOverride All
		</Directory>
	

	$ service httpd restart

	Access http://13.112.16.29/e-takubin/index.php to check -> PHP version is 7.2.13 now

## 5. Upload EC4 (version 4.0.1)
	- Download source file from https://www.ec-cube.net/download/index.php
	- Upload it to /home/ec2-user
	- Unzip
		$ unzip /home/ec2-user/eccube-4.0.1.zip -d /var/www/html/e-takubin
	- Move source file to right directory
		$ mv /var/www/html/e-takubin/eccube-4.0.1/* /var/www/html/e-takubin/
		$ mv /var/www/html/e-takubin/eccube-4.0.1/.* /var/www/html/e-takubin/
		※ If warning occurs, plz leave it
	- Remove not used directory
		$ sudo rm -rf /var/www/html/e-takubin/eccube-4.0.1/

## 6. Installing EC4 in test server (version 4.0.1)
	- Download source file from https://www.ec-cube.net/download/index.php
	- Upload it to /home/ec2-user (ex: eccube-4.0.1.zip)
	- Create the folder of project
		$ sudo mkdir /var/www/html/e-takubin-dev
	- Set permission 777 for the folder of project
		$ sudo chmod -R 777 e-takubin-dev
	- Unzip
		$ sudo unzip /home/ec2-user/eccube-4.0.1.zip -d /var/www/html/e-takubin-dev
	- Move source file to right directory
		$ sudo mv /var/www/html/e-takubin-dev/eccube-4.0.1/* /var/www/html/e-takubin-dev/
		$ sudo mv /var/www/html/e-takubin-dev/eccube-4.0.1/.* /var/www/html/e-takubin-dev/
		※ If warning occurs, plz leave it
	- Remove not used directory
		$ sudo rm -rf /var/www/html/e-takubin-dev/eccube-4.0.1/
	- Mapping php-fpm with your project directory
		$ sudo vi /etc/httpd/conf/httpd.conf
		Add this after 	<Directory "/var/www/html"></Directory>
	 	<Directory "/var/www/html/e-takubin-dev">
		    <FilesMatch \.php$>
 	        	SetHandler "proxy:fcgi://127.0.0.1:9072"
	 	    </FilesMatch>
 		    AllowOverride All
	 	</Directory>
	- Restart php service
		$ sudo service php-fpm-7.2 restart
 		$ sudo service httpd restart
	- Now, you can install (ex: run http://13.230.215.128/e-takubin-dev/) 
php