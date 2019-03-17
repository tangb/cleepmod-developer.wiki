After you finished your developments it's time to think about module package publication.

# Package generation
Developer application helps you to build your application package:
* summing up application values
* checking your backend and fontend
* providing a way to fill application release changelog

If everything is valid, click on `build package` button and developer module will generate archive that contains all necessary stuff in appropriate format.

## Scripts
Sometimes you need to install python or system libraries to make you application work.
You can perform this action using installation scripts.
* preinst.sh will be executed before module installation
* postinst.sh will be executed after module installation
* preuninst.sh will be executed before module uninstallation
* postuninst.sh will be executed after module uninstallation

All scripts must be stored in `scripts` directory in application archive root directory.

> If you install third part during application installation, please make sure you uninstall them during uninstallation.

# Package publishing
Final step is to publish your application to Cleep team. For now this action is manual. Please send your application archive to [TODO].

We will provide later a way to directly publish your archive from developer module.

