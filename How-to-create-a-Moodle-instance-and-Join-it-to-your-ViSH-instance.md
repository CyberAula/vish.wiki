The steps are easy to follow, you need a Moodle instance and if you already have one, go to step 2 directly.
Steps:
 1. <a href="#moodle">Install Moodle </a>
     1. <a href="#considerations">Special considerations</a>
     2. <a href="#configuration">Initial Moodle configuration</a>
 2. <a href="#join">Join your Moodle instance to ViSH and enable courses</a>

    
**********************************************************************

## <a name="moodle">Install Moodle</a>

To install Moodle we have used a server with:
  * **Ubuntu 15.04 server 64bits** (also works with Ubuntu 14.04 or previous editions)
  * **2GB RAM** (this will depend on the number of concurrent users you expect
  * **2GHz dual core**

Follow the official installation guide, depending on the version of Moodle you want to install.   
We recommend Moodle 2.9 https://docs.moodle.org/29/en/Installing_Moodle

## <a name="considerations">Special considerations</a>
  This section presents the steps that we had to apply following the official instalation guide.    
  The instalation guide gives a lot of options for the server software (apache, Nginx, IIS, ...). We have chosen Apache2, postgresql, php5.6.    
  These are the commands to install this software in Ubuntu 15.04 server:

```bash
sudo apt-get update
sudo apt-get install apache2 php5 postgresql postgresql-contrib
sudo apt-get install libapache2-mod-php5 php5-pgsql php5-gd php5-curl graphviz aspell php5-pspell php5-intl php5-xmlrpc php5-ldap
```

Edit php.ini (usually located at /etc/php5/apache2/php.ini), and change the following:
```bash
post_max_size = 20M
upload_max_filesize = 20M
```

At this point you should be able to see the apache default page if you go with a browser to the IP or hostname of your server.

Download moodle from https://download.moodle.org/releases/latest/ or https://download.moodle.org/releases/supported/    
Copy the downloaded moodle package to your server, so form your local machine exec something like (command will vary depending on your Moodle version and server IP):

```bash
scp moodle-2.9.5.tgz root@YOURSERVERIP:.
```

In your server uncompress the package. This will create a "moodle" directory:
```bash
tar -xvzf moodle-2.9.5.tgz
```

Now it is time to configure postgres
```bash
su - postgres
psql
\password postgres
ENTER YOUR PASSWORD

CREATE USER moodleuser WITH PASSWORD 'yourpassword';
CREATE DATABASE moodle WITH OWNER moodleuser;
```

Now create the moodledata directory:
```bash
mkdir /path/to/moodledata
chmod 0777 /path/to/moodledata
```

Finally start Moodle instalation:
```bash
cd /path/to/moodle
sudo chown www-data .
cd admin/cli
sudo -u www-data /usr/bin/php install.php
```
In this last command you will be asked a lot of questions, most of them you only have to hit enter, except for the database configuration, postgres uses port 5432, choose localhost for the database server. User and password the one you have chosen (usually moodledata and your password). 

And prepare the files with the adequate permissions:
```bash
cd /path/to/moodle
chown -R root .
chmod -R 0755 .
find . -type f -exec chmod 0644 {} \;
chown -R www-data mod
chmod -R u+w mod
chown -R www-data theme
chmod -R u+w theme
```

If your apache server will only be serving this moodle site you can remove the apache default file /var/www/index.html and move your moodle folder content to /var/www
if you are in an apache server that server multiple pages, you will have to add a new virtual host ([help](https://httpd.apache.org/docs/2.4/vhosts/examples.html))

At this point you should be able to see your moodle default home page if you visit http://YOURSERVERIP

## <a name="configuration">Initial Moodle configuration</a>
  

## <a name="join">Install Moodle</a>