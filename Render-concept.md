A module can inherits from [RaspIotRenderer](Class-RaspIotRenderer). This gives the module the ability to "render" events.

To take an example, a screen is able to render current weather condition received from `xxx.weather.update` event or a speaker is able to render current time from event `system.time.update`...

This rendering concept is based on usage of different kind of objects:
* a `Profile` is the base of the rendering concept. A profile is an interface describing mostly the content of an event.
* an `Event`: contains data that will be rendered
* a `Formater` is the converter from event to profile.

# Render concept
[TODO] diagram

# Developments
During its module development, a coder will need to declare its own events. This events will be pushed to system and caught by its frontend module part to display something. But these events will be also caught by other module loaded in application to perform some other actions.

For this reason, the coder will provides a class inheriting from `Event` base class and an other class inheriting from `Formatter` base class.
While event is just a single class, multiple formatters can be provided by coder to convert it's brand new event to available Cleep profile.

During application startup, all events, formatters and profiles are loaded. System build list of renderers with their supported profiles. When event is triggered, system will find associated profiles, and push to renderers which support them to perform the render action.

## There is no Profile for my event
It could happen you have no Profile that is corresponding to your event. You can propose to Cleep developers to add a new Profile you created into application.