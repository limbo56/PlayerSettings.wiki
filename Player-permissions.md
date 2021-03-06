# Setting permissions
Every command and setting requires permission to be executed. Whenever you create a new setting either by
using the API or by the configuration, a new permission is required to toggle that setting. 

The default format for the permission is as follow: `settings.<setting_name>`  
Here, `<setting_name>` is the name of the setting that you set in the configuration section of the setting or the `rawName` parameter provided to the setting created using the API.

# Command permissions
Some of the commands provided by the plugin also require permission to run it.  
Here is a list of the command name followed by the permission required to execute it.
* /settings reload (`settings.commands.reload`)