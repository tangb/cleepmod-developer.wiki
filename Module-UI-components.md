This page describes how to create UI components for your module

# Module UI description
All files that compose your module UI need to be described in a file called `desc.json`. Take a look on [this page](desc.json) to see its content.

# Angular service
Good practice is to create an angularjs `service` that contains all your module core functions access helper. This help you and other contributors to easily access your implemented features from frontend.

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
Configuration page is composed of at least 2 files:
* an html page
* and a javascript file containing an [angularjs directive](https://docs.angularjs.org/guide/directive)

The directive can be declared like this:
```
var myModuleConfigDirective = function(myModuleService, raspiotService) {

    var myModuleController = ['$scope', function($scope)
    {
        self.init = function()
        {
            ...
        }
    };

    var myModuleLink = function(scope, element, attrs, controller) {
        controller.init();
    };

    return {
        templateUrl: 'mymodule.config.html',
        scope: true,
        controller: myModuleController,
        controllerAs: 'myModuleCtl',
        link: myModuleLink
    };
};

// this get raspiot main module from base cleep frontend application
var RaspIot = angular.module('RaspIot');
// this line declare your module configuration directive in angular application
// as you can see, you must declare all services you need here (protected by ' due to minification process)
RaspIot.directive('myModuleConfigDirective', ['myModuleService', 'raspiotService', myModuleConfigDirective])
```