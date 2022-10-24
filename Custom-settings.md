## Overview
* All settings are kept track of using a registry named _SettingWatchlist_
* Settings in the registry are copied and assigned a value for each player when they join
* Settings are only saved to the database when a player leaves the server

## Configuration
To create a custom setting using the configuration, you will need to define two sections in two separate files. Both sections should be named after a unique name that identifies your custom setting. You can learn more about the format and options available for these sections [here](https://github.com/limbo56/PlayerSettings/wiki/Configurations).

In the first section, we will define the setting and place it in the `settings.yml` configuration file:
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

In the second section, we configure the item that will display the setting on the menu and place it in the `items.yml` configuration file:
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

After both sections are defined, your custom setting should appear inside the settings menu after reloading the plugin using `/settings reload`

## API
Creating a setting using the API is a relatively easy task. The plugin provides a builder class that makes it easy to create custom settings. 

If you haven't added the PlayerSettings API to your project's dependencies yet, please do so before continuing with the guide. You can find a guide [here](https://github.com/limbo56/PlayerSettings/wiki/Installing) on how to add the API to your dependencies.

The following snippet shows how to define a setting using the builder class provided by the plugin:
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

Now that we have our custom setting defined, all we need to do is register it like so:
```java
SettingsContainer container = Bukkit.getServicesManager().load(SettingsContainer.class);
container.registerSetting(exampleSetting);
```

Great! The plugin has registered your custom setting and should now appear inside the settings menu 🎉