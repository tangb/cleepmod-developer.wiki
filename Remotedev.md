Remotedev is an application that allows automatic synchronisation of your development environment (typically your desktop computer) with the device your developing on and vise versa.

# Installation
On your device the application is installed with the developer plugin as a service.
On your development environment simply type following commands on a admin terminal:

Linux/MacOs
```
pip install remotedev
```
Windows
```
python -m pip install remotedev
```

# Preparation
Before developing you must clone CleepOS repository to a location of your computer
```
git clone https://github.com/tangb/cleep-os.git
```

# Configuration
On your device the application is pre-configured but on your development environment you need to create a specific profile corresponding to your development environment. To create this profile, you can use the removedev startup wizard:
* Open a terminal
* Launch remotedev typing `remotedev` on your Linux/MacOs terminal or `remotedev.py` under windows
* Then type `a` to add a new profile
* Give a name to your profile (like cleepdev)
* Type raspberry pi ip address
* You can specify the ssh port (default 22)
* Enter credentials (default ones are automatically filled with Cleep ones)
* Finally specify absolute path of CleepOs repository path

# Start developing
Now you should have an environment ready for development.

Jump into CleepOS repo `modules` directory and create/clone your module repository inside.

Keep in mind name of directory inside modules dir will be the final name of your module and the main loaded object must have the same name: I would like to create a module called test, the directory content will look like:
```
<CleepOS root>
├── modules
│   ├── test
│   │   ├── backend : backend files (python)
│   │   │   ├── __init__.py : empty file that tell python it's a module
│   │   │   ├── test.py : main module file that contains *Test* class
│   │   │   ├── ... : all your module files can be stored here
│   │   ├── frontend
│   │   │   ├── ... : all frontend files can be stored here
```

# Development

## Backend
CleepOS is developed in Python and all modules are loaded dynamically inside application during application startup. So modules must be developed in Python.

Python 2.7 is current version of Python language. Project is born in 2016 and at this time python 2.7 had better performance than 3.X version. this is no longer the case.

All backend files must be located in your module backend directory.

## Frontend
Frontend is an Angular application. Angular 1.X has been choosen at the beginning of the project and is mature and stable for CleepOS usage that have minimal needs.

All frontend files must be located in your module frontend directory.

## Developer module
### Sync
Before developing your must start manually remotedev. Once started all local modifications will be pushed to your device in appropriate directories.

All remote files changes will also be pushed on your local environment (with some limitations but the idea is not to work on your remote device).

### Log
Remotedev is able to watch for device log file and send all new log messages on your local CleepOS root dir on a file named `remotedev_[deviceip].log`

