This page describes how to create UI components for your application

# Frameworks
Cleep frontend is using AngularJS (1.7.X and above) as javascript engine.

It's also using [AngularJS Material](https://material.angularjs.org) library for UI components.

Cleep loads by default great icon library provided by [material-design-icons website](https://materialdesignicons.com/). Take a look on amazing available icons and abuse of it ;-)

# Module service
Good practice is to create an AngularJS `service` that contains all your module core functions access helper. This help you and other contributors to easily access your implemented features from frontend.

An Cleep AngularJS service looks like this:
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

Feel free to read this [documentation](https://docs.angularjs.org/guide/services) from AngularJS official website for more informations.

> If you want more informations about RpcService, please take a look on [this page](Frontend-helpers), it will explain you all exiting frontend helpers.

# Module configuration page
Configuration page is composed of at least 2 files:
* an html page
* and a javascript file containing an [angularjs directive](https://docs.angularjs.org/guide/directive)
* maybe a stylesheet file (css)

The directive can be declared like this:
```
var myModuleConfigDirective = function(myModuleService, raspiotService) {

    // definition of the core of your module configuration component
    var myModuleController = ['$scope', function($scope)
    {
        // called during component initialization
        self.init = function()
        {
            // you may need to call here your module configuration
            ...
        }

        // you will declare here all functions you need to interact with ui
        ...
    };

    // link function is called during angularjs digest process before your module template is loaded.
    // It is useful to implement this function to perform some task before template is loaded.
    var myModuleLink = function(scope, element, attrs, controller) {
        controller.init();
    };

    return {
        templateUrl: 'mymodule.config.html', // refer to your module template with local path. Cleep will handle valid path during loading.
        scope: true,
        controller: myModuleController, // refer to the var myModuleController declared above.
        controllerAs: 'myModuleCtl', // the accessor of your controller within your template
        link: myModuleLink // refer to the var myModuleLink declared above
    };
};

// this get raspiot main module from base cleep frontend application
var RaspIot = angular.module('RaspIot');
// this line declare your module configuration directive in angular application
// as you can see, you must declare all services you need here (protected by ' due to minification process)
RaspIot.directive('myModuleConfigDirective', ['myModuleService', 'raspiotService', myModuleConfigDirective])
```

## Module configuration layout
Configuration module page is injected in default Cleep module page that add a toolbar for your page.
This toolbar contains:
* `back` to exit from your page and return to applications list
* your application `name`
* the `version` of your application
* a list of buttons to open external resources you provide in your module core (URL_XXX)

## Guidelines
Please take care of your module presentation. Try to copy default Cleep layout which is mostly composed of [md-list](https://material.angularjs.org/latest/demo/list) which look like this:
```
<!-- this is the advised default container -->
<div layout="column" layout-padding ng-cloak>
    <!-- the main md-list -->
    <md-list>
        <!-- you can separate sections of your page using md-subheader -->
        <md-subheader class="md-no-sticky">Email provider</md-subheader>
        <md-list-item>
            <!-- it is great to put an icon at the beginning of a line to bring some graphic elements -->
            <md-icon md-svg-icon="chevron-right" class="md-avatar"></md-icon>
            <p>My cool option</p>
            <!-- you can add multiple div to display more things, don't forget to add md-secondary class -->
            <div class="md-secondary">
               <md-button class="md-primary">Click me</md-button>
            </div>
        </md-list-item>
       ...
    </md-list>
</div>
```

You can have inspiration taking a look on all available Cleep modules available on [Github](https://github.com/tangb?tab=repositories&q=cleepmod-)

# Module widgets
Module widgets are visual representation of a [virtual device](Class-RaspIotModule#virtual-device-term). It allows users to interact with your module quickly.

A widget is, like configuration page, an AngularJS directive but it often contains less code than a configuration page. Please refer to configuration page component creation above to have base code.

## Guidelines
AngularJS Material [md-card](https://material.angularjs.org/latest/demo/card) is the choosen style to display a widget. It is usually composed of:
* a header that holds the virtual name and its type
* a content that contains the data to show (a temperature, a button...)
* sometimes it is useful to add a footer to show the last update time or another useful info.

Example of a typical widget
```
<md-card class="widget-bg-color" style="width: 250px;">
    <md-card-header>
        <md-card-avatar>
            <md-icon md-svg-icon="access-point"></md-icon>
        </md-card-avatar>
        <md-card-header-text>
            <span class="md-title">{{widgetCtl.device.name}}</span>
            <span class="md-subhead">{{widgetCtl.device.type | firstUpper}}</span>
        </md-card-header-text>
    </md-card-header>
    <md-card-content layout="row" layout-align="space-around center" md-colors="{{widgetCtl.device.__widget.mdcolors}}">
        <div>
            <md-icon md-svg-icon="access-point" class="icon-md"></md-icon>
        </div>
    </md-card-content>
    <md-card-footer>
        <md-icon md-svg-icon="clock">
            <md-tooltip md-direction="top">Last update</md-tooltip>
        </md-icon>
        <span>{{widgetCtl.device.lastupdate | hrDatetime:true}}</span>
    </md-card-footer>
</md-card>
```

# Module components
Module components are AngularJS components (or directive) you created to help to configure something and which needs to be shared for all applications or widgets.

An example is the Gpios module that implements a gpiosPins component designed to help user to select raspberry pi GPIO pins. This component is used in the gpios module but it can also be used by other applications that need to handle GPIO pins (sensors module, shutter module...).

Like widget or configuration page, a component is an AngularJS directive. Please follow configuration page tutorial above.

# Module description
All files that compose your module user interface must be declared in a file called `desc.json`. It is mandatory to properly load your frontend application at the right time.

Take a look on [this page](desc.json) to see its content.

## File naming convention
The Cleep convention is to name files according to their utility, not their content like it could be usual in AngularJS development. Here is these naming conventions:
* configuration files are named `<mymodule>.config.<extension>`
* widget files are named `<mymodule>.widget.<extension>`
* components files are named `<mymodule>.component.<extension>`