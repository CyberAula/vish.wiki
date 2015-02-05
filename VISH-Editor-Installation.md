# VISH Editor

ViSH Editor is the e-Learning authoring tool provided by ViSH to create the interactive presentations.  
   
This tool is an open source web application with client and server sides. The source code of the server side is integrated in the ViSH repository, but the source code of the client side its stored in this repository: [https://github.com/ging/vish_editor](https://github.com/ging/vish_editor). Although the source code of the client side of ViSH Editor is not provided in the ViSH repository, a compiled version is included in the _/lib/plugins/vish_editor/app_ folder.  
  
Thereby, **ViSH can provide ViSH Editor without any additional installation steps**. To enable ViSH Editor just be sure that the model _'Excursion'_ is enabled in the application_config.yml  file.  
  
**This section explains how to install a different version of ViSH Editor in a ViSH application.** This may be useful both for ViSH Editor developers as well as for developers who want to update ViSH Editor in a ViSH application.  

# VISH Editor Installation

This guide assumes that you have properly installed and configured a ViSH application on Ubuntu. If not, follow the [VISH Installation](https://github.com/ging/vish/wiki/ViSH-Installation) guide.  
  
First off, you have to download the source code of the client side of ViSH Editor from git.  
Go to the same folder where you cloned the ViSH repository, and execute the following command to clone the ViSH Editor repository:  

```bash
git clone https://github.com/ging/vish_editor.git
```  

In the current folder, you should have now these two folders:
```bash
vish
vish_editor
```  

To properly compile the ViSH Editor version stored in the vish_editor folder and integrate it in the ViSH application, go to the vish folder and execute the following command:  

```bash
cd vish
bundle exec rake vish_editor:build
```  

This task will compile the javascript and css files, and it will properly build the new ViSH Editor version.  
To start working with the new ViSH Editor version, you just have to start the ViSH server:    
```bash
rails s
``` 


