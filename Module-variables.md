To define your module properly some class constants must be declared:
* `MODULE_AUTHOR` fill it with your name, nickname or email address [string]
* `MODULE_VERSION` set your module version [string]. It must contains 3 digits following this format [major][minor][maintenance]. See more explanations below.
* `MODULE_DEPS` [list[string]] list of module Cleep dependencies.
* `MODULE_COUNTRY` [string|None] set country code where this module is installable. It must respect [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) format.
* `MODULE_PRICE` [float] **useless** for now. Will set the price of your module.
* `MODULE_TAGS` [list[string]] contains some tags helping user to find your module.
* `MODULE_CATEGORY` [string] must be specified to help user to find your module.
* `MODULE_DESCRIPTION` [string] short description of your module intended to be displayed in market place page.
* `MODULE_LONGDESCRIPTION` [string] long description of your module displayed in module details page.
* `MODULE_SCREENSHOTS` [list[string]] list of url of your module application displayed in module details page.
* `MODULE_URLSITE` [string] url to your module homepage.
* `MODULE_URLINFO` [string] url to your module technical page (could be the github project page).
* `MODULE_URLHELP` [string] url to your module help homepage (ie a wiki).
* `MODULE_URLBUGS` [string] url to your bug tracker website.