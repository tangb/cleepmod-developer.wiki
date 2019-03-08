A module can inherits from [RaspIotRenderer](Class-RaspIotRenderer). This gives the module the ability to "render" events.

To take an example, a screen is able to render current weather condition received from `xxx.weather.update` event or a speaker is able to render current time from event `system.time.update`...

# Motivation of this concept ?
A developer has some skills to understand a complex computer system but a lot of people doesn't. It's why the main goal of Cleep is to give a way to anyone to build its own connected devices as simply as possible. And Cleep developers are convinced this concept of renderer is a solution.

We are realistic and we know it's not enough to build a complex connected devices system but it's a good basis.

# Rendering process
[TODO]

# Realization
This rendering concept is based on usage of different kind of objects:
* a `Profile` is an interface describing mostly the content of an event.
* an `Event`: contains data that will be rendered
* a `Formater` is the converter from event to profile.

## Profile
The Profile is the base of the concept. It's an interface that describes some content. Typically an email profile contains a subject, a message, attachments and recipients.

The aim of this interface is to describe precisely some data to provide a standard. This standard will be used by renderers to render this data.

A profile must inherits from `Profile` base class and class members are declared in class constructor.

> A Profile object describes an interface that is etched in the stone and should only evolve to be retro compatible with previous version. This strong contract guarantees the system remains compatible over time.

Profile are only provided by Cleep core. If you want to create new profile, please pull request your profile source code. We will analyze it before distributing it.

## Event
Your events must inherits from Event class and must be in separate files. Also your event class name must ends with `Event` word.
The events factory will load your events automatically during application startup and offer you a way to get an instance easily on your code but it isn't smart enough to "find" your event if the filename doesn't respect the format.

A new event must inherits from Event class and implements `_check_params` method to verify parameters.

You can find more info on [this page](Message-bus#events).

## Formater
Formater is a class that convert an event to a profile. When you create a new event you should also create as many formaters as there are profiles (if possible). This will permits other renderers that are compatible with profiles to render your event without additional code.

To implement a formater you must create a separate file that ends with `Formater` word and inherits from Formater class. Then implements `_fill_profile` method to copy event values into specified profile.

# Rendering diagramm
[TODO] diagram

# Developments
During its module development, a coder will need to declare its own events. This events will be pushed to system and caught by its frontend module part to display something. But these events will be also caught by other module loaded in application to perform some other actions.

For this reason, the coder will provides a class inheriting from `Event` base class and an other class inheriting from `Formatter` base class.
While event is just a single class, multiple formatters can be provided by coder to convert it's brand new event to available Cleep profile.

During application startup, all events, formatters and profiles are loaded. System build list of renderers with their supported profiles. When event is triggered, system will find associated profiles, and push to renderers which support them to perform the render action.

## There is no Profile for my event
It could happen you have no Profile that is corresponding to your event. You can propose to Cleep developers to add a new Profile you created into application.