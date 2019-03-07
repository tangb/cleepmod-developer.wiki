New CleepOS application consists of:
* a module core developed in Python 2.7 that implements some functionalities specific to your module
* an optional graphic part used to configure your module developed in AngularJS
* some optional dashboard widgets to display quickly some useful informations
* some optional components

# Module core
Your module core is the heart of the new feature you bring to Cleep.
It must be written in Python 2.7 because it is loaded by Cleep core application during startup.

Module core must inherits from one of base Cleep classes to answer to default behavior.
Please follow this [article](Module-backend) to get more informations.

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