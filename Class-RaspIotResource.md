**WORK IN PROGRESS: this class is not finalized!**

This class inherits from [RaspIotModule class](Class-RaspIotModule) and add helpers to handle properly some material resources.

# Concept
This base class allows you to handle critical resource in multiple module so its typical usage is for driver module development:

The best example is a microphone resource. 2 modules can't use the same microphone at the same time for material reasons (the resource is locked by a process). So it's necessary to schedule its use.

# Process
At module creation, a list of handled resource must be declared (microphone, speaker...).
Once Cleep application started (and all modules initialized), one of module need to acquire material resource, so it requests the driver module (sending command). The driver module 