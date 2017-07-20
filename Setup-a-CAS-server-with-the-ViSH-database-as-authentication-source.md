## <a name="intro">What we are going to do:</a>

This page explains how to install a CAS server to authenticate with CAS protocol against ViSH. So the CAS server will use the ViSH database to authenticate users.
The registration will continue as always in the ViSH platform.
Moodle users will be able to authenticate with this CAS server as well as ViSH users, so we will get single sign on and single sign off.
You can read more in the official CAS server documentation (the one that we have used): http://casino.rbcas.com/docs/

## <a name="requirements">Previous requirements</a>

*We have a Ubuntu 14.04 machine with ViSH installed and we have access to that machine throgh ssh.
*Software: we will use this CAS server app: https://github.com/rbCAS/CASinoApp. This is because it is done in Ruby and we can install it together with ViSH easily but surely other CAS server will also work. We have created a fork of that app to customize the interface, our repo is: https://github.com/ging/CASinoApp


## <a name="requirements">Previous requirements</a>


