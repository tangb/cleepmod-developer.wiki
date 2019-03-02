This page explains how to start developing a module (or application) in Cleep framework.

# Default module behavior
The first thing to do is to identify your module needs and inherit your class from appropriate Cleep base class:
* To build generic module that just need to use basic Cleep stuff, you can use [RaspIot class](Class-RaspIot)
* To build a module that will create virtual devices, you should use [RaspIotModule class](Class-RaspIotModule).
* To build a driver that has non-concurrent material resources handling use [RaspIotResource class](Class-RaspIotResource)
* To build a module that needs to render some infos (screen, sound, led panel...) use [RaspIotRenderer](Class-RaspIotRenderer)

> [RaspIotModule class](Class-RaspIotModule) is the recommanded base class because it holds all useful stuff for majority of Cleep modules.

Once your base class implemented, you must declare and initialize some mandatory [module variables](Module-variables).

# Files
All your module core files must be stored in `backend` directory. This is a prerequisite for later automatic module build.

You can create external files you like libraries and save them in this folder too.