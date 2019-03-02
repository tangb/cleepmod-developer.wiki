New CleepOS application consists of:
* a module core developed in Python 2.7 that implements some functionalities specific to your module
* an optional graphic part used to configure your module developed in AngularJS
* some optional dashboard widgets to display quickly some useful informations
* some optional components

# Module core
A module core must be written in Python 2.7 (we will migrate to Python 3.x during 2019) because it is integrated to Cleep core application.

The first thing to do is to identify your module needs and inherit your class from appropriate Cleep base class:
* To build generic module that just need to use basic Cleep stuff, you can use [RaspIot class](Class-RaspIot)
* To build a module that will create virtual devices, you should use [RaspIotModule class](Class-RaspIotModule). **It is the recommended module type to choose by default.**
* To build a driver that has non-concurrent material resources handling use [RaspIotResource class](Class-RaspIotResource)
* To build a module that needs to render some infos (screen, sound, led panel...) use [RaspIotRenderer](Class-RaspIotRenderer)

Once your base class identified, you must declare and initialize mandatory [module variables](Module-variables).

# Module configuration
A module configuration is based on AngularJS web framework.

The configuration part is completely optional but is advised to help user to configure and interact with your module.

By default Cleep provides some default actions like install, uninstall and update displayed on a tile with some infos about your module (name, description, version...).

A configuration is composed of:
* a service to map UI requests to RPC commands and handles properly errors
* an AngularJS component designed to be the configuration page

Read this [article](Module-frontend#module-configuration-page) to get more informations about configuration page creation.

# Module widgets
A widget is informations Cleep can display on main dashboard. A widget is necessary the content of a [virtual device](Class-RaspIotModule#virtual-device-term) and consequently your core module must inherits from [RaspIotModule class](Class-RaspIotModule) and derived.

A widget is a tile and must respect a layout to fit to other ones. But its content is completely free, you can display informations or/and add buttons to trigger some actions.

Read this [article](Module-frontend#module-widgets) to get more informations about widget creation.