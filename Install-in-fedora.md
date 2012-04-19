# VISH Installation

> Steps to install VISH Ubuntu. 

 1. <a href="#requirements">Previous requirements </a>
 2. <a href="#development_install">Installation for development</a>
     1. <a href="#packages">Required packages</a>
     2. <a href="#database">Database with MySQL</a>
     3. <a href="#populate">Populate the database with random data</a>
     4. <a href="#development_server">Development server</a>

**********************************************************************


## <a name="requirements">Previous requirements</a>

A computer with Fedora installed and internet connection.

Install ruby  and git (root user):

<table cellspacing="10" frame="border"><tr><td><b>
 yum install ruby git-core
</b></td></tr></table>

&nbsp;    

## <a name="development_install">Installation for development</a>

First of all we download the code of VISH.
To access the repository via git we need to generate public and private keys. We execute the following command:

<table cellspacing="10" frame="border"><tr><td><b>
  ssh-keygen
</b></td></tr></table>

And accept the default name that it proposes and do not introduce password (if you introduce one you will have to introduce it every time you access the repository)

In /home/USER/.ssh we will have two files: id_rsa and id_rsa.pub.
Now we have to add the public key (the one in id_rsa.pub) to our Github account.
In our account: Condiguration->SSH public keys -> add another public key
For more information we can check the github guide a href="http://help.github.com/linux-key-setup/ "> Generating SSH keys (Linux) </a>. 

To check that it has been added correctly:
 
<table cellspacing="10" frame="border"><tr><td><b>
  ssh git@github.com
</b></td></tr></table>

If it is correctly added, this command will print a message "You've successfully authenticated".  

&nbsp;    

To download the source code from git we go to the directory where we want to have VISH and we execute the command:

<table cellspacing="10" frame="border"><tr><td><b>
  git clone https://github.com/ging/vish.git
</b></td></tr></table>

Now we enter in the folder VISH and exec the following commands:

<table cellspacing="10" frame="border"><tr><td><b>
  cd vish
</b></td></tr><tr><td><b>
  gem install bundler
</b></td></tr></b></td></tr><tr><td><b>
  bundle install
</b></td></tr></table>

&nbsp;    

##<a name="packages">Required packages</a>

