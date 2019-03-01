All application modules are connected to each other by an internal message bus. On this bus 2 types of messages are passing through:
* _Command messages_ are typically a method a module offers to other module and system. A command is designed to execute something (force local weather update, turn on GPIO1...)
* _Event messages_ are messages a module pushes to application to give feedback of something that occurred (time has changed, motion sensor is triggered...)

The internal bus is home-made bus that doesn't need external software. It's simply a list of queues instantiated at application startup for each installed modules. Queues are implement like FIFO and they does not support retries. To avoid saturation, messages are destroyed after specified timeout.

All modules inherits from BusClient class that connects module to internal bus and makes it available to each other. 

# Commands #
Command name is directly the name of module class method.

Private class methods (methods starting by `_`) and class members are not exposed to other modules through the bus.

To call a command on a module, use the function `self.send_command(command, to, params=None, timeout=3.0)` where:
* _command_ is the name of the command to call
* _to_ is the name of module to send command to
* _params_ is the command parameters (a dict or None)
* _timeout_ is the delay is seconds before giving up. Default is 3 seconds.

The result of send_command is strictly the result of specified command.

## Example ##
A module implements method:

    def my_cool_method(self, param1, param2='default'):
        return {
            'param1': param1,
            'param2 : param2
        }

If you want to call this command in your module you can use the following code

    self.send_command('my_cool_method', 'mymodule', {'param1': 'hello world'})

_my_cool_method_ will be executed on module _mymodule_ with _param1=test_. And the result of the send_command method will be:

    {
        'param1': 'hello world',
        'param2': 'default'
    }

## Not exposed command ##
A method which starts with `_` is a private method in python.

It is the same with command, a command that starts with `_` is not available to other modules but stays callable internally within the module.

## Special parameter command_sender ##
Sometimes a command needs to know which module calls it. To get this information, add in your method parameters list the parameter `command_sender` and this parameter will be automatically filled by the system.

### Example ###

    # method in module called "module1"
    def my_cool_method(self, param1, command_sender, param2='default'):
        return {
            'param1': param1,
            'param2 : param2,
            'sender': command_sender
        }

    # code on module called "module2"
    print(self.send_command('my_cool_method', 'module1', {'param1': 'hello world'}))

Will output:

    {
        'param1': 'hello world',
        'param2': 'default',
        'sender': 'module2'
    }

# Events #

Events are the other type of message. An event is used to send an information about something is just happening.
This is used to trigger some dedicated action on specific events.

Events have specific process and cannot be called directly. During application startup an events factory loads all available events in the application (all modules and system).

Once loaded the factory gives developer a way to get instances of loaded events.

> An event does not return values. It is just a message to push some information on application.

## Why events factory? ##
The interest of this factory is the application core needs to know which events are handled by the application for several reasons:
* The need to reference them for internal programming editor like [Scratch](https://scratch.mit.edu/).
* Make sure event are homogenized on the application
* Add a way to check events are called with appropriate parameters
* Add a way to disable them
* Make sure the requested event is really available before using it

## Event instance ##
An event is simple object that implements 2 functions:
* _send_ to send the associated event name
* _render_ to say the event can be rendered

### send function ###
Send function allow you to push the event. Function signature is `send(params=None, device_id=None, to=None)` where:
* _params_ is a dict of event parameters. Parameters are specific to each event.
* _device_id_ can be specified to identify which device pushes the event.
* _to_ can be specified to push message to specific module.

### render function ###
Render function is a specific event feature that is handled only by [renderer modules](Module-RaspIotRenderer).

Function signature is `render(types, params=None)` where:
* _types_ is a list of type that should render the event
* _params_ is a dict of event parameters. Parameters are specific to each event.

# Troubleshoot #
Sometimes some timeout occurs without reason. Maybe you introduced loop in your code and the second message will failed after timeout. So take care and keep in mind there is no watchdog implemented to detect this behavior!

    module1 --cmd1--> module2 --cmd2--> module1

