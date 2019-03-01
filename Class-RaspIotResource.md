**WORK IN PROGRESS: this class is not finalized!**

This class inherits from [RaspIotModule class](Class-RaspIotModule) and add helpers to handle properly some material resources.

# Concept
This base class allows you to handle critical resource in multiple module so its typical usage is for driver module development:

The best example is a microphone resource. 2 modules can't use the same microphone at the same time for material reasons (the resource is locked by a process). So it's necessary to schedule its use.

# Process workflow
At module creation, a list of handled resource must be declared by all driver modules (microphone, speaker...).
Once Cleep application started (and all modules initialized), a module can request the system to acquire resource. The driver module answers to the acquire request with the authorization to use it. Once the action processed by the requester, it releases the resource sending a release command and the resource is available for another module. If meanwhile an another module try to acquire too the same resource the driver won't return the authorization to use it.

> TODO: workflow diagram