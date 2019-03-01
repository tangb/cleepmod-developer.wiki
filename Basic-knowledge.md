This page explains what Cleep application is composed of.

# Core
Core application is composed of few classes:
* `Inventory` in charge of handling modules
* `Bus` is a simple bus implementation without any external dependencies and allows different part of application to communicate each others
* `RpcServer` that handles all external requests
* Some `factories` in charge of referencing different kind of objects (like events, formatters)

# Module
Also know as `application`, a module is a part of CleepOs that extends capabilities of core with specific functions.

Actually Inventory and RpcServer are core modules. But they are installed by default with core to allow application to work correctly by default. Some modules are automatically provided as core modules like:

Cleep core is composed of bundle of applications (or modules) installed by default and which allow Cleep to provide vital part of application. You will find:
* `System` module that implements system functions like basic hardware monitoring (CPU and memory) and system update. It also handles modules installation/uninstallation/update and configuration backup.
* `Audio` module is the module that allows user to configure audio of your raspberry
* `CleepBus` also know as external bus is a core module that allow device to communicate with other devices (and CleepDesktop). It uses 0MQ with [ZRE protocol](http://rfc.zeromq.org/spec:36) implementation.
* `Network` is a module that helps user to configure device network (wireless and wired)
* `Parameters` helps to configure system locale, network device name and sunset/sunrise computations

> NB: `Inventory` and `RpcServer` are actually modules

A module is supposed to be distributed in CleepOs market and therefore must follow some rules:
* It must inherits from one of RaspIot base class (it allows your module to use internal bus and some extra behavior)
* It must contains some specific members that describe your module (version, description, category...)
* It must follow specific directory structure to allow release build
* It must use same language than Core (python2.7 for backend and AngularJS for frontend)

# Message bus
Cleep application is articulated around a home-made internal message bus designed to push 2 kinds of message:
* command to trigger some action
* event to generate stimulii

Base Cleep module class implements way to use this bus as simply as possible. You can find message bus explained in [this page](Message-Bus).

# Cleep diagram
> TODO