Cleep implements components lazy loading in angularjs using external library (OCLazyLoad). To perform this lazy loading, Cleep must knows all different UI parts of your module and need to download a description file.

This description file is called `desc.json` and must exists in your module frontend root directory. It exposes all UI resources in different sections explained below.

# Format
Description file is in **json** format and must follow this structure:
```
{
    "icon": "...",
    "global": {
        "js": [...],
        "html": [...],
        "css": [...]
    },
    "config": {
        "js": [...],
        "html": [...],
        "css": [...]
    },
    "res": [...]
}
```

* `icon` section just contains a string that refer to your application icon. Please consult [Material Design Icons website](https://materialdesignicons.com/) and choose icon that best represents your application.
* `global` section contains data that will be loaded during web application startup. In this section you need to set your angularjs module service, all your shared components files (or directives using angularjs terms) and your widgets files.
* `config` section is concerning only your module configuration files. These specified files are loaded only if user access to module configuration page.
* `res` section allows you to add external resources like images, fonts... to be added to application release archive.

> Note each sub-sections `js`, `css`, `html` are separated because resources are processed differently according to their type.

> All sub-sections are not mandatory. If your module doesn't have CSS files, simply omit this sub-section or set css to []

## No configuration UI
If your module doesn't need to expose UI components, just create a desc.json file in your frontend root directory with empty json structure `{}`. It will just avoid to get http 404 during module loading.