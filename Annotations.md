# Annotations included in Configuration Lib
***
There will most likely be more annotations added as the functionality of the project goes but for the time being there are 2 simple annotations that will be used to make the plugin work.

## ConfigInfo
***
* Used to define the fileName and extension of the configuration file on classTypes. 
* Currently directory support is **not** allowed by will be added soon so syntax such as `subFolder/messages.yml` will load a configuration file in that directory.

## OnLoadVariable 
***
* Defined on a variable of most vanilla Bukkit & primitive types, and can specify the type of the variable whether that be a `Collection `or `ConfigurationSection `or `Variable `which is set by default.
