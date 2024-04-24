Welcome! The web app is hosted at (somewhere..) and you can interact with it there if you'd like.  
You will not be able to insert data using the live version, but you can query the database.  
If you prefer, you can setup the database & server locally and do whatever you want with it.  
# Linux  
_I have tested this on Debian and Ubuntu, although it should not be too different for other distributions_...  
  
You will need PHP & the PHP CLI. If you will use the Apache2 web server, just run:  
```
sudo apt install php-common libapache2-mod-php php-cli
```  
  
We are using the PDO (PHP Data Object) module to access the database. You will need the PDO driver for Postgresql.  
```
sudo apt-get install php-pgsql
```  

You will need some sort of web server. I use the Apache2 server.  
```
sudo apt install apache2
```  
https://ubuntu.com/tutorials/install-and-configure-apache#1-overview

Linux users do NOT need to install docker desktop. You just need the docker engine. I recommend just following the official instructions from Docker found at:  
https://docs.docker.com/engine/install/  