# VISH Installation

 1. <a href="#requirements">Previous requirements </a>
     1. <a href="#sshkeys">Generate SSH keys for GitHub</a>
 2. <a href="#development_install">Installation for development</a>
     1. <a href="#packages">Required packages</a>
     2. <a href="#database">Database with MySQL</a>
     3. <a href="#populate">Populate the database with random data</a>
     4. <a href="#development_server">Development server</a>

**********************************************************************


## <a name="requirements">Previous requirements</a>

* A computer with:
  * **Ubuntu 14.04** (also works with Ubuntu 12.04)
  * Internet connection  

Install **ruby**  and **git**:

```bash
sudo apt-get install ruby git-core
```

## <a name="sshkeys">Generate SSH keys for GitHub</a>  

To access to GitHub repositories via git you need to generate public and private keys. If you have already generated SSH keys for Github, you can skip this step.   
To generate the ssh keys, you can check the [official github guide](https://help.github.com/articles/generating-ssh-keys/), or follow the next instructions.  

Execute the following command:

```bash
ssh-keygen
```
Accept the default name it proposes and do not introduce password (if you introduce one you will have to introduce it every time you access the repository).

In /home/_{your_user}_/.ssh there will be two files: id_rsa and id_rsa.pub.  
Now you have to add the public key (the one in id_rsa.pub) to your GitHub account.  
To do that, go to _Settings -> SSH keys -> Add SSH Key_ in your account, and save your public key.  

To check that it has been added correctly execute the following command:  
```bash
ssh git@github.com
```  
If everything works fine, this command will print a message like "You've successfully authenticated".  

&nbsp;    
&nbsp;    

## <a name="development_install">Installation for development</a>

First off, you have to download the source code from git.  
Go to your workspace folder and execute the following command to clone the ViSH repository:  

```bash
git clone https://github.com/ging/vish.git
```  

&nbsp;    

##<a name="packages">Required packages</a>

The following packages should be installed. They provide development headers for rubygems

<table cellspacing="5" frame="border"><tr><td><b>
  sudo apt-get install ruby1.9.1-dev libxml2-dev libxslt-dev libmagickcore-dev libmagickwand-dev libmysqlclient-dev libsqlite3-dev imagemagick libpq-dev
</b></td></tr></table>

Now we enter in the folder VISH and exec the following commands:

<table cellspacing="10" frame="border"><tr><td><b>
  cd vish
</b></td></tr><tr><td><b>
  gem install bundler
</b></td></tr></b></td></tr><tr><td><b>
  bundle install
</b></td></tr></table>



##<a name="database">Database with MySQL</a>

First of all we install mysql and the Ruby library for it.

<table cellspacing="5" frame="border"><tr><td><b>
  sudo apt-get install mysql-server libdbd-mysql-ruby
</b></td></tr></table>
 
Enter in mysql:

<table cellspacing="5" frame="border"><tr><td><b>
  mysql -u root -p (pedirá la passwd de root que tenemos en la base de datos)
</b></td></tr></table>

To create the database for development (vish_development)


<table cellspacing="5" frame="border"><tr><td><b>
   create database vish_development;
</b></td></tr></table>

If we do not use the root user we will have to give access rights for the user that will access the database. Replacing "user" by your user:


<table cellspacing="5" frame="border"><tr><td><b>
   <p> grant all privileges on vish_development.* </p>
   <p> to "user"@"localhost" </p>
   <p> identified by "" </p>
   <p> with grant option; </p>
</b></td></tr></table>

Exit mysql

<table cellspacing="5" frame="border"><tr><td><b>
   quit;
</b></td></tr></table>
 
Copy the file /config/database.yml.example to config/database.yml and edit it to fit our configuration,  
database: vish_development and change to the user that we have configured (either root or your user).

&nbsp;  

##<a name="populate">Populate the database with random data</a>

First of all, we load schemas for application database:
<table cellspacing="5" frame="border"><tr><td><b>
cp config/application_config.yml.example config/application_config.yml
</b></td></tr><tr><td><b>
cp config/database.yml.example config/database.yml
</b></td></tr></table>

Install search motor for Vish:

<table cellspacing="5" frame="border"><tr><td><b>
sudo apt-get install sphinxsearch
</b></td></tr><tr><td><b>
rake ts:index
</b></td></tr><tr><td><b>
rake ts:config
</b></td></tr></table>

Populate the database with the following command:
<table cellspacing="5" frame="border"><tr><td><b>

rake db:schema:load  (the first time you install VISH)
</b></td></tr><tr><td><b>
  rake db:migrate 

</b></td></tr><tr><td><b>
   rake db:populate
</b></td></tr><tr><td><b>
bundle exec rake ts:rebuild
</b></td></tr></table>

##<a name="development_server">Server for development</a>

Start the server executing:
<table cellspacing="5" frame="border"><tr><td><b>
   rails server
</b></td></tr><tr><td><b>
rake ts:start
</b></td></tr></table>

Check that it is working with a browser (Firefox or Chrome) open <a href="http://localhost:3000">http://localhost:3000</a>. 