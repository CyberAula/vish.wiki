This section explains how to set up ViSH to provide the Media Conversion service.  

1. <a href="#intro">Introduction</a>
2. <a href="#installation">Installation</a>
  1. <a href="#redis">Redis</a>
  2. <a href="#ffmpeg">FFmpeg</a>
  3. <a href="#workers">Resque</a>
  4. <a href="#god">God</a>
3. <a href="#enabling">Enabling</a>
4. <a href="#ui">User Interface</a>


## <a name="intro">Introduction</a>

* ViSH has a **Media Conversion service** which allows to:
  * Convert multimedia files (audio and video) to HTML5 compliant formats. This way, any multimedia file will be displayed directly on the web browser and in all devices.  
  * Generate thumbnails for some resources (e.g. videos).  

Since the process to convert multimedia files to HTML5 compliant formats takes too long to keep the user waiting, ViSH perform this processing on the background. To do that, ViSH uses [Resque](https://github.com/resque/resque) for background document processing.  
The conversion is done using [ffmpeg](http://www.ffmpeg.org/).  


## <a name="installation">Installation</a>

## <a name="redis">Install redis in UNIX</a>

Resque uses the [Redis](http://redis.io/) server. It is available as a package for Ubuntu:

```bash
sudo apt-get install redis-server
```

## <a name="ffmpeg">Install the last ffmpeg version</a>

You also need ffmpeg for multimedia conversion. There is also an Ubuntu package available.  
Since ffmpeg has been removed from the repositories of the latest Ubuntu versions, you should add one of the repositories offered by http://ffmpeg.org/download.html.  

For instance, the following:  
```bash
sudo add-apt-repository 'deb http://ppa.launchpad.net/jon-severinsson/ffmpeg/ubuntu '"$(cat /etc/*-release | grep "DISTRIB_CODENAME=" | cut -d "=" -f2)"' main' && sudo apt-get update
sudo add-apt-repository ppa:jon-severinsson/ffmpeg
```

Install ffmpeg:

```bash
sudo apt-get install ffmpeg
```

Check ffmpeg version:
```bash
$ ffmpeg -version
ffmpeg version 1.2.6-7:1.2.6-1~trusty1 
```

## <a name="workers">Resque</a>

**Resque** is a Ruby on Rails gem which is installed by default when doing `bundle update` since it's included in ViSH.  

A worker is a process that perform background jobs such as video or audio conversion. You can find detailed information on the page of the [Resque gem](https://github.com/resque/resque).  

There is a task `rake workers:start`, which creates 3 workers for '*' queue. You can customize it by adding some params `rake workers:start COUNT=X QUEUE=Y` creating X workers for Y queue.  

For instance, to launch one worker execute the following command:  
```bash
$ bundle exec rake workers:start COUNT=1 QUEUE=* 

=== Launching 1 worker(s) on '*' queue(s) with PID 9246
```

&nbsp;  
You can see the workers' processes through the following command:
```bash
$ ps -ef | grep resque

resque-1.23.1: Waiting for *
```

&nbsp;  
To stop all the active workers use this command:
```bash
$ bundle exec rake workers:killall

Killed worker with PID 9246
```


&nbsp;  


## <a name="god">Install God</a>

[God](http://godrb.com/) is a monitoring framework written in Ruby, which is used in ViSH to monitorize, control and keep running the processes of the resque workers. It will restart the workers when any of them goes down, and it will control the amount of memory and resources used by the workers.  

To install god:  
```bash
sudo gem install god
```

To start the monitoring of the ViSH workers using god:
```bash
sudo god -c {vish_folder}/config/resque.god
```

This script must be execute with sudo. The log is stored in '_/tmp/god.log_'.  


Besides, you can see the traces of the command with the -D option:
```bash
sudo god -c {vish_folder}/config/resque.god -D
```

The root folder of the ViSH application and the environment should be provided as environment variables. If not, the "/u/apps/vish/current" and "production" values respectively are taken by default.  
In development you can start god with your current user in the following way:  

```bash
export RAILS_ROOT="_#{your_folder}_"
export RAILS_ENV="development"
sudo -E god -c config/resque.god -D
```

To check if god is already running:  
```bash
$ ps -ef | grep resque.god

sudo -E god -c config/resque.god -D
```


&nbsp;  


## <a name="enabling">Enabling</a>

After properly install all the requirements of the Media Conversion service, you should enable the service in the application_config.yml file.  

| Key           | Description |
|:-------------:|:-------------|
| services      | Be sure that the string 'MediaConversion' is included in this array. |


Restart the server.
```bash
rails s
```


&nbsp;  


## <a name="ui">User Interface</a>

If the Media Conversion service is enabled, you can access the resque user interface at 'http://{ViSH_domain}/resque'. In development this path usually is '[http://localhost:3000/resque](http://localhost:3000/resque)'.  
Take into account that to access this view, **the user must be an administrator**.  

[[/images/resque_ui.png]]  
