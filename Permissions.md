## Setting permissions
By default, every setting created using the API or by the configuration requires permission to be toggled. One way to grant permission to all players is to set the default value of the setting to 1. This will tell the plugin that the setting doesn't require permission to be toggled on or off. You could also set the default value to a higher number, which will allow players to toggle and augment the setting up to that number.


### Format
Setting permissions are formatted as follows: `playersettings.<setting_name>`  

Here `<setting_name>` is the name of the setting _(the name of the section where the setting is configured or the `name` parameter provided to the builder through the API)_

## Command permissions
Here is a list of command names followed by the permission required to execute them:
* /settings reload (`playersettings.commands.reload`)