Developing on CleepOS is quiet simple. What you need is:
* A Raspberry pi (using powerful one is advised)
* A power supply for the raspberry pi
* A SD card (4Gb minimum)
* All hardware you need to develop your application in case of driver
* Some knowledge on [Python 2](https://www.python.org/) and [AngularJS](https://angularjs.org/) programming

# Terms #
Cleep is the name of main application that runs in background in your device.

CleepOs is the distributed Raspbian image file with Cleep application preinstalled (and other stuff like file system readonly, watchdog...)

# Installation #
* Download and install [CleepDesktop](https://github.com/tangb/CleepDesktop/releases), the software dedicated to manage your devices.
* Go to `install device` page and prepare the SD card following all page steps.
* Once SD card installed, insert it into your Raspberry pi, connect it to power supply and wait for the device to appear in devices list (on left side panel of CleepDesktop) then click on it
* Once on device application (right panel), click on `apps` icon on right top menu and click on `+` button on the bottom of the page
* Search `developer` application and install it

# Preparation #
To develop a new application you need to install python and download some source code:
* Go to python official [downloads page](https://www.python.org/downloads/) and install version for your platform
* Get CleepOS project sources `git clone https://github.com/tangb/cleep-os.git` **=> This repo doesn't contain yet source code**
* And clone repository of your application in `<cleepos root dir>/modules` directory you need to create before.

At end you should get environement like this:
```
<CleepOS dir>
├── bin
├── debian
├── html
├── modules
    ├── <your application folder>
    ├── ...
├── raspiot
    ├── events
    ├── libs
    ├── modules
    ├── raspiot.py
    ├── rpcserver.py
    ├── ...
├── scripts
├── ...
```

## Remotedev ##
By default `developer` application installs on the device a software called `remotedev`. This software is a tool that syncs your local development environment to the device.

Remotedev is configured as server on the device and listen for client connections. So you need to install remotedev on your local desktop environment. To perform installation please follow this [page](https://github.com/tangb/cleepmod-developer/wiki/Remotedev).

## Application structure ##
A CleepOS application is composed of specific directory structure to handle properly frontend and backend files. You can initiate your repository with structure like this:
```
<CleepOS dir>
├── bin
├── debian
├── html
├── modules
    ├── MyApp
        ├── backend
        ├── frontend
        ├── scripts
    ├── ...
├── ...
```

* _Backend_ directory contains all your application python backend files. You can add subdirectories if you want to arrange your code.
* _Frontend_ directory contains all your application angularjs frontend files.
* _Scripts_ directory is the place you will store all your application install/uninstall scripts

# Developing application #
Once everything is installed, you can open editor of your choice and launch in terminal remotedev to synchronize your source code:
```
Linux/macos
remotedev

Windows
remotedev.py
```
**Don't forget to launch remotedev each time you start to develop !**

Now you're ready! Follow the page [how to create new application](Create-new-application) to start developing you're own application.