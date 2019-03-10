Distributed Cleep image file preconfigures rasbian version with read-only feature enable to minimize sdcard crash.

Sometime Cleep application needs to write data on filesystem. A dedicated library has been developed to handle writings on read-only filesystem.

This library is called CleepFilesystem and implements most of useful functions to write or read files, create directory...

Please use this library instead of standard python os functions otherwise your code will surely throw exception accessing filesytem.