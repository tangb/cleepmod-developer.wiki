This page describes the base class of all RaspIot modules.

# Main features
This base class implements some features to help you develop quickly and properly new Cleep module.
It includes:
* Configuration helper
* Log handling
* Message bus access
* Debug handling
* Custom crash report

## Configuration helper
This class implements some functions to help you using easily and properly configuration file including:
* Protection against parallel writings
* Proper handling of read-only filesystem (if available) using cleep_filesystem library
* Loading of configuration file at module startup
* Creation of default configuration file at startup to make sure module is starting in proper state
* Addition of new files after module update with updated configuration content (existing fields are not destroyed)

Available functions are:
* `_set_config_field` : allows you to set specific configuration file field
* `_get_config_field`: allows you to get specific configuration file field
* `_has_config_field`: allows you to check if field exists in configuration file
* `_update_config`: allows to update all config at once
* `_get_config`: returns all module config at once
> Note all those functions are prefixed with `_` that means there are not available outside from this module.

## Log handling
Default logger with name of your module class is automatically created at module startup.

Your module logger is accessible with `self.logger` and it uses default python logging system. See [official documentation](https://docs.python.org/2/library/logging.html) to get available functions.

> On CleepOs filesystem is on read-only so log file is volatile and destroyed after each device reboot.

## Message bus access ##
One main purpose of this class is to connect and handle messages from internal bus.

### Commands
Commands are messages that trigger some actions on other module. Please refer to module documentation to know which functions are implemented and their parameters.

A command always returns a result of type:
* `MessageResponse` if there is only one recipient. Message timeout set error flag to True in response.
* `None` if recipient is not specified (forced to None). In this case command is broadcasted to all modules and no return can be returned.

To send command use function:
* `self.send_command`: please refer to dedicated page [TODO] to see how it works

### Events
Events are messages that are propagated stimuli on all system.

In your module you can send events to inform system something has been detected on your module. To take an simple example, the parameters module triggers every minute a time event. Each module is capable of executing something every time it receives an event. To continu on time event exemple, your module will receives every minute the time event from parameters module and you'll be able to execute an action every minute like cron does.

Available functions:
* `self.send_event`: used to send an event. Please refer to dedicated page [TODO] to see how it works.

Any module can received events from other modules. Declare function `event_received(event)` and your module will be able to receive all events. Then filter only those you need to handle checking `event['event]` value.

## Debug handling
It is possible to debug only your module. This feature is configurable using `Troubleshoot` tab from `System` module (in configuration page) but you can tweak debug status by yourself using available functions:
* `set_debug`: Enable or disable your module debug
* `is_debug_enabled`: Returns current module debug status

## Crash report
An instance of CrashReport is available in your class. You can access it using `self.crash_report`.

We choose to use [sentry.io](https://sentry.io) platform to report module errors because they propose a free developer account suitable for Cleep needs and they provide python library.

As crash report is specific to your module and only your module, you must declare a module variable called `MODULE_SENTRY_DSN` and fill it with client key you generated[TODO] for your project. This key will be used to configure your module crash report instance at module startup.

When exception is uncatched in your source code, exception content should be sent to your sentry account dashboard. This will help you investigating on errors and fix them.

### Manual report
In some case it useful to report errors that shouldn't exist but appear (and catched). It's possible to use your crash report instance to push some data willingly to sentry using `self.manual_report` function.