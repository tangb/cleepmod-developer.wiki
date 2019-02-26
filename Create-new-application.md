New CleepOS application consists of a main module that implements some functionalities specific to your module. This module must be developed in Python 2.7 because it is loaded in the main application as plug-in to extend core capabilities.

So the first thing to do is to identify which type of module you wish to implement.

# Module type #
First of all you have to choose between one of available type of module:
* Generic module
* Renderable module
* Resource module

## Generic module (_RaspIotModule_) ##
A standard module is a application that needs no specific feature.
It implements all necessary stuff to work like:
* Log handling
* Module configuration handling
* Application debug
* Devices handling
* Service start/stop
* Message bus handling
* Module crash report

> All other following types inherit from this module and implement all these generic features

If you want to inherit from RaspIotModule, follow [RaspIotModule page](Module-RaspIotModule) that explains everything you need.

## Renderable module (_RaspIotRenderer_) ##
A renderable module is a module which have capabilities to render some events.
A typical renderable module is a module that displays some infos on a screen, but it can be also a module that send email.

> This class inherits from _RaspiotModule_ class so all its features are available

### Skeleton ###
If you want to inherit from RaspIotRenderer, follow this [tutorial](Module-RaspIotRenderer) that explains all necessary steps to realize.

## Resource module (_RaspIotResource_) ##
Resource module is a more specific module, it implements some lock on a specific physical resources.

A real exemple of a resource module is a module that needs audio hardware. It needs to get the right to get the resource before using it.

> This class inherits from _RaspiotModule_ class so all its features are available

### Skeleton ###
If you want to inherit from RaspIotResource, follow this [tutorial](Module-RaspIotResource) that explains all necessary steps to realize.
