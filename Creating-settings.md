# Creating settings
Whenever you create a setting, it is added to a registry which is then used by the whole plugin. Every setting in this registry is copied for each player and each player has their own individual value for each setting. If you have the database enabled, whenever a player is saved, a new setting entry will be added to the database for if they already don't have an entry for that setting.

## Using the configuration to create a setting
To create a setting, all you have to do is to add a section in the `items.yml` configuration file.  
Here is an example of how to create one:  
```yml
example_setting:
    enabled: true
    name: '&aExample'
    material: HAY_BLOCK:0
    # The default value of the setting when a player joins
    # If the database is enabled, the value which the player set before will be set
    default: true
    amount: 1
    onEnable:
    - me Example enable
    onDisable:
    - me Example disable
    lore:
    - &7An example setting
    page: 1
    slot: 0
```
This will create a new setting and it will be added to the settings menu.  
The `onEnable` section is a list of commands that the player will execute when the setting is enabled
and vice-versa with the `onDisable` section

### Additional options
The settings can be further modified by adding some fields to the configuration section. Here are the respective fields and a description of what they do.
```yml
# This option will tell whether or not to execute the commands provided by the setting when the player joins
executeOnJoin: false
```

## Using the API to create a setting
Before doing anything, make sure you have added the PlayerSettings API to your dependency list.  
If you haven't done that, here is how to add it: [Installing](https://github.com/limbo56/PlayerSettings#installing)

Creating a setting using the API is a fairly easy task. The plugin provides a builder class that can be used to create a setting and some API methods to register the setting and to register a callback action for that setting.  
Here is an example setting:
```java
// Create the setting
SimpleSetting exampleSetting = SimpleSetting.builder()
    .rawName("example_setting")
    .item(new ItemStack(Material.HAY_BLOCK))
    .page(1)
    .slot(0)
    .defaultValue(true)
    .build();

/*
* OPTIONAL: Create the callback
*
* Recommended to create a class
* for each callback for organization
* purposes
*/
SettingCallback exampleCallback = (setting, player, newValue) -> {
   if (newValue) {
       player.sendMessage("I have been enabled");
   } else {
       player.sendMessage("I have been disabled");
   }
};

// Register the setting & the callback
getSettingsApi().registerSetting(exampleSetting);
getSettingsApi().registerCallback(exampleSetting, exampleCallback);
```
# References
* [PlayerSettingsApi class](https://github.com/limbo56/PlayerSettings/blob/master/playersettings-api/src/main/java/me/limbo56/playersettings/api/PlayerSettingsApi.java)
* [Setting class](https://github.com/limbo56/PlayerSettings/blob/master/playersettings-api/src/main/java/me/limbo56/playersettings/api/Setting.java)
* [SettingCallback class ](https://github.com/limbo56/PlayerSettings/blob/master/playersettings-api/src/main/java/me/limbo56/playersettings/api/SettingCallback.java)