# PlaceholderAPI

>`playersettings_<setting>_name` 
>
>Gets the display name of a setting

>`playersettings_<setting>_name_plain` 
>
>Gets the plain name of a setting

>`playersettings_in_allowed_world`
>
>Gets whether the player that requested the placeholder is in a world where the plugin is enabled

>`playersettings_<setting>_toggle`
>
>Gets whether a setting is enabled for the player that requested the placeholder

>`playersettings_<setting>_value`
>
>Gets the value of a setting for the player that requested the placeholder

>`playersettings_<setting>_value_formatted`
>
>Gets the formatted value of a setting for the player that requested the placeholder

# ItemJoin

A commonly requested feature is to add an interactive item that can change a setting. Thanks to the [ItemJoin plugin](https://www.spigotmc.org/resources/itemjoin.12661/), you can now do that and much more!

> items.yml

Here's a simple configuration of how to create an interactive item for the visibility setting

```yaml
items:
  visibility-on:
    id: "ENDER_EYE"
    slot: 8
    name: '&7Visibility &f- &a&lON'
    lore:
    - ''
    - '&f&lRIGHT CLICK &7to toggle &c&loff'
    commands-sequence: SEQUENTIAL
    interact-right:
    - 'settings set visibility-setting 0' # Disable visibility setting
    - 'swap-item: visibility-off' # Swap to the off item
    triggers: join
    trigger-conditions:
    - '%playersettings_visibility-setting_value%:over:0' # The item will only be given if the value of the visibility setting is 0
    itemflags: cancel-events

  visibility-off:
    id: "ENDER_PEARL"
    slot: 8
    name: '&7Visibility &f- &c&lOFF'
    lore:
    - ''
    - '&f&lRIGHT CLICK &7to toggle &a&lon'
    commands-sequence: SEQUENTIAL
    interact-right:
    - 'settings set visibility-setting 1' # Enable visibility setting
    - 'swap-item: visibility-on' # Swap to the on item
    triggers: join
    trigger-conditions:
    - '%playersettings_visibility-setting_value%:under:1' # The item will only be given if the value of the visibility setting is 0
    itemflags: cancel-events
```

If you need more help configuring your item, please refer to the [ItemJoin wiki](https://github.com/RockinChaos/ItemJoin/wiki/Creating-Items)