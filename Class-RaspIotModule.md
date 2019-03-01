This class inherits from [RaspIot base class](Class-RaspIot) and add helpers to handle properly your module devices.

# Virtual device term
Virtual device is the term used to described device your module creates for its needs. To take a real example `Sensors` module creates a device per physical sensors (temperature, motion...) connected to the raspberry.

This way of doing things allows:
* to identify (thanks to specific device id) the emitter of an event, ie temperature device XXX emits event with value of 15°C
* to create device dashboard widgets to display useful info from the device

# Helpers
This class implements some functions to help you saving and retrieving your module devices as easily as possible:
* `_add_device`: allows you to create and store (in your module configuration file) a new device. Passed data is the dict that contains all data your device need to handle.
* `_delete_device`: allows you to forget a device (it clear entry from config file)
* `_update_device`: allows you to update device data
* `_get_device`: allows you to get device data using it's unique id
* `_get_devices`: returns all device handled by your module
* `_search_device`: is a function that match a device based on a key of device data and its value. It is useful to find a device by its name for example
* `_get_device_count`: returns the number of devices handled by your modules

> All devices are stored in the same configuration file as your module in a specific section called `devices`

# Usage
We said device is used to virtually represents physical devices, but you can use this feature to display something provided by your module in the dashboard.

A typical example could be: you develop a module that gets weather from website api and you want to have quick access of current condition from your Cleep device interface, you can create a virtual device and store in its data all informations you need (temperature, wind, pressure...) and display it in a custom dashboard widget.