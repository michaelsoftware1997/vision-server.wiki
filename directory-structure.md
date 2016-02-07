# General
Every plugin for Vision has a structure of it's files. Every Plugin normally has it's config-File (config.json), which is in the root-directory of the plugin. Images should be in the images-directory of the root-directory. PHP-classes that are used in the plugin in should be in the controller-directory. You can access them with the PluginManager. The view itself should be in the view-directory. It follows the pattern (<name of view>.php or <name of view>.json). The view should be a valid json-file or should output a valid json-file (php). It should also follows the JsonGui-rules/definitions. If there is a failure in the json-file, Vision outputs the raw, unparsed file, with a warning.

# The structure

controller
* <name of controller/class>.php
images
* icon.png
* icon-colored.png
* <name of image>.png
view
* home.php/home.json
* <name of view>.php/.json
config.json