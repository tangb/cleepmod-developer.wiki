To define your module properly some class constants must be declared:
* `MODULE_AUTHOR` _[string]_ fill it with your name, nickname or email address.
* `MODULE_VERSION` _[string]_ set your module version. See more explanations below.
* `MODULE_DEPS` _[list[string]]_ list of module Cleep dependencies.
* `MODULE_COUNTRY` _[string|None]_ set country code where this module is installable. It must respect [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) format.
* `MODULE_PRICE` _[float|0]_ **useless for now**. Will set the price of your module. 0 means free app.
* `MODULE_TAGS` _[list[string]]_ contains some tags helping user to find your module.
* `MODULE_CATEGORY` _[string]_ must be specified to help user to find your module.
* `MODULE_DESCRIPTION` _[string]_ short description of your module intended to be displayed in market place page.
* `MODULE_LONGDESCRIPTION` _[string]_ long description of your module displayed in module details page.
* `MODULE_SCREENSHOTS` _[list[string]]_ list of url of your module application displayed in module details page.
* `MODULE_URLSITE` _[string|None]_ url to your module homepage.
* `MODULE_URLINFO` _[string|None]_ url to your module technical page (could be the github project page).
* `MODULE_URLHELP` _[string|None]_ url to your module help homepage (ie a wiki).
* `MODULE_URLBUGS` _[string|None]_ url to your bug tracker website.

# Module categories
Here is the list of available module categories. This info is used to filter all application by category.
* `MOBILE` is used for mobile application (boat position tracker, car ODB2 reader...)
* `DRIVER` is used to categorize a application which hold some hardware (raspberry pi HAT, microphone addon...)
* `HOMEAUTOMATION` is used for an application which is designed to control your home (camera, doorbell, temperature sensors...)
* `MEDIA` can describe an application able to play some media (digital photo frame, music player...)
* `SERVICE` is used to describe an application that implements some external service (sms/push gateway, weather conditions...)
* `APPLICATION` describes a generic application that can't be described by one of previous category

# Module versioning
Your module version must follow a certain format to make sure system is able to check new updates.

The version string format must contains 3 digits following this format `[major][minor][maintenance]` with:
* `major` is the major version of your module. Typically you increase this digit each time you make breaking change to your module, it show user this new version can break the old behavior.
* `minor` is the minor version of your module. It indicates new features are coming.
* `maintenance` is the maintenance digit to increase each time you fix some bugs.
