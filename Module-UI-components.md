This page describes how to create UI components for your module

# Module UI description
All files that compose your module UI need to be described in a file called `desc.json`. Take a look on [this page](desc.json) to see its content.

# Angular service
Good practice is to create an angularjs `service` that contains all your module core functions access helper. This help you and other contributors to easily access your implemented feature from frontend.

An Cleep angularjs service looks like this:
```
var myModuleService = function($q, $rootScope, rpcService) {
    var self = this;

    // this function only wrap js function to rpc compatible command
    self.executeCoolStuff = function(param1, param2) {
        return rpcService.sendCommand('cool_stuff', 'mymodule', {'param1':param1, 'param2':param2});
    };
};

// this get raspiot main module from base cleep frontend application
var RaspIot = angular.module('RaspIot');
// this declare your service called myModuleService and will be accessible with this name in all angular 
// application
RaspIot.service('myModuleService', ['$q', '$rootScope', 'rpcService', myModuleService]);
```

Feel free to read this [documentation](https://docs.angularjs.org/guide/services) from angularjs official website for more informations.

> If you want more informations about RpcService, please take a look on [this page](Frontend-helpers), it will explain you all exiting frontend helpers.

# Configuration page