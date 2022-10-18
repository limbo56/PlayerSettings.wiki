This page gives a quick overview of how the plugin handles settings internally and how to create custom settings!

## Overview
* All settings used by the plugin are kept track of through a registry _(SettingWatchlist)_
* Settings in the registry are copied and assigned a value for each player online 
* Settings are only saved to the database when a player leaves the server.

## Custom setting using the configuration
To create a custom setting using the configuration, you define two sections in two configuration files. Both should be named using a unique name that identifies the setting. You can learn more about the format and options available for these sections [here](https://github.com/limbo56/PlayerSettings/wiki/Configurations).

The first section will define the setting and should be inside the `settings.yml` configuration file:
```yml
# AuthMeReloaded https://www.spigotmc.org/resources/authmereloaded.6269/
premium-setting:
  enabled: true
  default: 0
  executeOnJoin: false
  onEnable:
    - "SUDO premium %player%"
  onDisable:
    - "SUDO cracked %player%"
```

The second section will define the item that will display the setting inside the menu and should be inside the `items.yml` configuration file:
```yml
premium-setting:
  page: 1
  slot: 34
  name: '&dPremium'
  material: JUKEBOX
  amount: 1
  lore:
    - '&7Toggle your account as authenticated and skip the login step!'
    - ''
    - '&f&lClick &7to toggle'
```

After both sections are defined, the custom setting should now work and appear in the settings menu after reloading the plugin using `/settings reload` 

## Custom setting using the API
Creating a setting using the API is a relatively easy task using the builder class provided by the plugin. If you haven't added the PlayerSettings API to your project's list of dependencies, [here](https://github.com/limbo56/PlayerSettings/wiki/Installing) is a page explaining how to do it.

Here is an example of how to use the builder class to create a custom setting:
```java
Setting exampleSetting = ImmutableSetting.builder()
    .item(ImmutableMenuItem.of(itemStack, page, slot))
    .name("example-setting")
    .defaultValue(0)
    .maxValue(1)
    .addCallback(
        (setting, player, value) -> player.sendMessage(setting.getName() + " - " + value))
    .build();
```

Now that we have an instance of our custom setting, all we need to do is register it like so:
```java
SettingsContainer container = Bukkit.getServicesManager().load(SettingsContainer.class);
container.registerSetting(exampleSetting);
```

Great! The plugin has registered your custom setting and should now appear inside the settings menu 🎉