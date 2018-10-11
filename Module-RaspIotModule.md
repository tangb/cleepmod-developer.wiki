### Skeleton ###
```
from raspiot.raspiot import RaspIotModule

class Mymodule(RaspIotModule):
    def __init__(self, bootstrap, debug_enabled):
        """
        Constructor
        Implements here all your module members
        """
        RaspIotModule.__init__(self, bootstrap, debug_enabled)

    def _configure(self):
        """
        Module configuration
        Implements here all your specific stuff (database connection...)
        """
        

        """
        """
```