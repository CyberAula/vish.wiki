# Assumptions
This guide assumes you have a Github account, a Rails development environment configured, and a MySQL database installed, with an superuser called **root**. The databases will be accessed by a **vish** account which will be created during this process.

# Background
The Vish application will be loaded with the development and test environments built. The Vish application connects to an external system, called **recsys**. The **recsys** system will be faked using a sql script, but two additional MySQL databases are required. Note that there are tests that run against the production instances, which will fail if they are not created.

## Database Names
Suggested database owner account: **vish**

### Development
* vish_development
* vish_recsys_development

### Test
* vish_test
* vish_recsys_test

## Database Socket
Check the socket your MySQL database uses, on some OS X 10.8 installations it is: /var/run/mysqld/mysqld.sock and if so this will need to be updated in the database.yml file.

# Installation

The installation assumes you run your rails applications from a directory called **~/rails**. The vish application will live in **~/rails/vish**.

## Clone the Github Repository and install Gems

    $ cd ~/rails
    $ git clone git clone https://github.com/ging/vish.git 
    $ cd vish
    $ bundle

## Create Databases

### Create First Database and vish User
    
    $ mysql -u root -p
    (enter password)
    mysql> create database vish_development;
    mysql> grant all privileges on vish_development.* to user vish@localhost identified by "" with grant option;
    
### Create Remaining 3 Databases
    
    mysql> create database vish_test;
    mysql> create database vish_recsys_development;
    mysql> create database vish_recsys_test;
    mysql> grant all privileges on vish_test.* to user vish with grant option;
    mysql> grant all privileges on vish_recsys_development.* to user vish with grant option;
    mysql> grant all privileges on vish_recsys_test.* to user vish with grant option;
    mysql> quit;

## Configure Database Connectivity

    $ cd ~/rails/vish
    $ cp config/database.yml.example database.yml
    $ vi config/database/yml

### Update database.yml

Edit the file so it looks like this:

    development:
      adapter: mysql2
      database: vish_development
      encoding: utf8
      username: vish
      password:
      socket: /var/mysql/mysql.sock

    recsys_development:
      adapter: mysql2
      database: vish_recsys_development
      encoding: utf8
      username: vish
      password:
      socket: /var/mysql/mysql.sock

    test:
      adapter: mysql2
      database: vish_test
      username: vish
      password:
      socket: /var/mysql/mysql.sock

    recsys_test:
      adapter: mysql2
      database: vish_recsys_test
      username: vish
      password:
      socket: /var/mysql/mysql.sock


## Build and Populate the Databases

### vish_development

    $ cd ~/rails/vish
    $ rake db:schema:load
    $ rake db:migrate
    $ rake db:populate

### Build the dummy Structures in the recsys Databases

    $ cd ~/rails/vish
    $ mysql vish_recsys_development -u vish < db/recsys_db.sql
    $ mysql vish_recsys_test -u vish < db/recsys_db.sql

## Run Tests and Start Server

### Start Server
    $ cd ~/rails/vish
    $ rails s
    (point your browser to 0.0.0.0:3000)

### Run Tests
    $ cd ~/rails/vish
    $ rake
    
    




