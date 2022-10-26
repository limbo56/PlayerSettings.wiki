## Settings
By default, every setting created using the API or configuration requires permission to be toggled. One way to grant permission to all players is to set the default value of the setting to 1. This will tell the plugin that the setting doesn't require permission to be toggled on or off. You could also set the default value to a higher number, which will allow players to toggle and augment the setting.


### Format

`playersettings.<setting_name>.<level>`

All setting permissions use the format above, where the placeholder `<setting_name>` is the name of the setting you want to grant permission for and the placeholder `<level>` is the permission level. The name of the setting is dictated by the name of the configuration section where the setting is defined or the name provided to the builder through the API.

#### Examples
- playersettings.speed-setting
- playersettings.jump-setting.5
- playersettings.fly-setting.10

---
## Commands
Here is a list of command names followed by the permission required to execute them:
* /settings reload (`playersettings.commands.reload`)
