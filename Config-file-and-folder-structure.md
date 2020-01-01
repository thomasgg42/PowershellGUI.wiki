## Config file ##
The executable requires the _config.ini_ file present in the same directory level. This file will be generated if it is not already present. The _config.ini_ file defines the relative path to the directory containing the powershell scripts as well as the directory name. The config file's purpose is thought to define global constants which the powershell scripts rely on. One would then need a powershell function which gets the contents and transform this into global constants.

## Folder structure ##
The executable requires the directory "_Scripts_" in the same directory level by default. The directory name or path can be changed by editing the config file. The _Scripts_ directory shall contain one or more directories with the purpose of separating powershell scripts by category. 

## An example ##
[[images/Folder structure.png]]


