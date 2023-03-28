<details>
  <summary>config.yml</summary>

  ```yml
#======================================================================#
#                                                                      #
#  ██████╗ ██╗      █████╗ ██╗   ██╗███████╗██████╗                    #
#  ██╔══██╗██║     ██╔══██╗╚██╗ ██╔╝██╔════╝██╔══██╗                   #
#  ██████╔╝██║     ███████║ ╚████╔╝ █████╗  ██████╔╝                   #
#  ██╔═══╝ ██║     ██╔══██║  ╚██╔╝  ██╔══╝  ██╔══██╗                   #
#  ██║     ███████╗██║  ██║   ██║   ███████╗██║  ██║                   #
#  ╚═╝     ╚══════╝╚═╝  ╚═╝   ╚═╝   ╚══════╝╚═╝  ╚═╝                   #
#                                                                      #
#    ███████╗███████╗████████╗████████╗██╗███╗   ██╗ ██████╗ ███████╗  #
#    ██╔════╝██╔════╝╚══██╔══╝╚══██╔══╝██║████╗  ██║██╔════╝ ██╔════╝  #
#    ███████╗█████╗     ██║      ██║   ██║██╔██╗ ██║██║  ███╗███████╗  #
#    ╚════██║██╔══╝     ██║      ██║   ██║██║╚██╗██║██║   ██║╚════██║  #
#    ███████║███████╗   ██║      ██║   ██║██║ ╚████║╚██████╔╝███████║  #
#    ╚══════╝╚══════╝   ╚═╝      ╚═╝   ╚═╝╚═╝  ╚═══╝ ╚═════╝ ╚══════╝  #
#                                                                      #
#======================================================================#
#
# WARNING:
# The configuration files may change with new versions of the plugin. You need to copy the
# changes to your local files or generate new configuration files.
#
# You can find the latest version of all the configuration files here:
# https://github.com/limbo56/PlayerSettings/wiki/Configurations
#

# This section has the general configuration properties for the plugin
general:
    debug: false
    # This property toggles the plugin usage metrics
    # * This can be safely disabled without affecting plugin functionality
    # * Most of the collected data is information about the plugin's server like player count, online
    #   mode, Minecraft version, Java version, and more. All data gets sent and stored completely
    #   anonymously.
    metrics: true
    # This property toggles the update message that is sent to server operators when they join
    update-alert: true
    # Controls whether a warning message is displayed when a security/authentication plugin is causing issues
    # * Setting this to false will disable the warning message
    offline-warning: true
    # List of worlds where the plugin will be enabled
    #
    # * You can place the '*' symbol in the list to enable the plugin in all the worlds
    worlds:
      - "world"
    # List of metadata tags to treat as NPCs. This is used to ignore targets of the stacker setting
    #
    # * By default, the "Citizens" plugin adds the "NPC" metadata tag to all of its entities
    npc-metadata:
      - "NPC"
    # A map of aliases to use when displaying the value of a setting
    #
    # * Values can be mapped to an alias or a list of aliases
    # * The first alias in the list will be used to display the setting value
    # * The alias for value 0 will be used to display setting values less than 1
    value-aliases:
      0: [ "off", "x0" ]
      1: [ "on", "x1" ]
      2: "x2"
      3: "x3"
      4: "x4"
      5: "x5"
      6: "x6"
      7: "x7"
      8: "x8"
      9: "x9"
      10: "x10"

# This section has the configuration properties for the settings menu
menu:
    name: "&6&lSettings"
    size: 54
    # This property toggles the toggle button displayed below all settings
    toggle-button: true
    # This section defines sounds that are played when a player interacts with a setting
    #
    # Format: [Sound], [Volume], [Pitch]
    # Examples:
    # - ENTITY_PLAYER_BURP, 2.5f, 0.5
    # - ENTITY_PLAYER_BURP, 0.5, 1f
    # - MUSIC_END, 10f
    sounds:
      setting-toggle-on: "BLOCK_NOTE_BLOCK_HARP, 1, 1"
      setting-toggle-off: "BLOCK_NOTE_BLOCK_HARP, 1, -99"

# This section has the configuration properties of the data storage manager
storage:
    # The storage type to use when storing player settings
    #
    # Available options:
    # - sqlite (default)
    # - SQL
    # - MongoDB
    type: "sqlite"
    # The host address of the settings storage database
    #
    # Formats:
    # * (sqlite, SQL)
    #   | [Host]:[Port]
    # * (MongoDB)
    #   | mongodb://[User]:[Pass]@[Host]:[Port]/[Options]
    #   Recommended Options: maxPoolSize=20&w=majority&compressors=snappy
    #   References:
    #   - URI: https://www.mongodb.com/docs/drivers/java/sync/current/fundamentals/connection/connect/#connection-uri
    #   - Options: https://www.mongodb.com/docs/drivers/java/sync/current/fundamentals/connection/connection-options/
    host: "localhost:3306"
    # The name of the database/collection to store settings data in
    #
    # * The database/collection must already exist before running the plugin!
    database: "playersettings"
    # The credentials used to authenticate with the database and establish connections
    #
    # * IGNORED BY STORAGE TYPE "mongodb". Instead, specify your database credentials inside the "host" connection uri.
    username: "root"
    password: "root"
    # This section defines properties that control how connections are managed by the plugin
    #
    # * IGNORED BY STORAGE TYPE "mongodb". Instead, specify your pool properties inside the "host" connection uri.
    pool:
      # This value controls the maximum number of connections to the database
      # https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing
      maximum-pool-size: 10
      # This property controls the minimum number of idle connections to maintain in the pool
      #
      # * For maximum performance and responsiveness to spike demands, we recommend not setting this
      #   value and instead allowing the pool to act as a fixed size connection pool
      #   (set this value to the same as 'maximum-pool-size')
      minimum-idle: 10
      # This property controls the maximum lifetime in milliseconds of a connection in the pool
      #
      # * We strongly recommend setting this value to at least 30 seconds shorter than any database
      #   or infrastructure imposed connection time limit
      max-lifetime: 1800000 # 30 minutes
      # This property controls how frequently the pool will attempt to keep a connection alive, in
      # order to prevent it from being timed out by the database or network infrastructure
      #
      # * This value must be less than the 'max-lifetime' value
      # * Setting the value to zero will disable the keepalive functionality
      keepalive-time: 0
      # This property controls the maximum number of milliseconds that the plugin will wait for a
      # connection from the pool before timing out
      connection-timeout: 5000 # 5 seconds
    # This section contains extra properties for the connection
    #
    # * IGNORED BY STORAGE TYPE "mongodb". Instead, specify your database properties inside the "host" connection uri.
    properties:
      use-unicode: true
      character-encoding: utf8
      use-ssl: false
      verify-server-certificate: false
  ```
</details>


<details>
  <summary>messages.yml</summary>

  ```yml
# If you want to disable a message, you can leave empty quotes as the message
#
# Examples:
# - prefix: ""
# - setting-changed: ""

# This property is the prefix that will be appended to every message sent by the plugin
prefix: "&f&l(&6Settings&f&l) &f"

settings:
    no-access: "&cYou don't have permissions to toggle this setting"
    # %setting% - The name of the setting the user tried to change
    # %max% - The maximum value this user can change the level of this setting to
    low-access-level: "&cNot enough permissions. You can only set setting &6%setting% &cto &e%max%!"
    no-settings-data: "&cNo settings data found for your account"
    wait-loading: "&cPlease wait until your settings load before doing any changes"

commands:
    no-access: "&cYou don't have permissions to execute this command"
    # %setting% - The name of the setting the user tried to change
    setting-not-found: "&cUnknown setting '&6%setting%&c'!"
    # %values% - The list of accepted values for the setting that the player has permissions for
    setting-invalid-level: "&cInvalid setting level! &cThe accepted levels are: &a%values%"
    # %setting% - The name of the setting that was changed
    # %value% - The value the setting was changed to
    setting-changed: "Setting '&6%setting%&f' has been set to &e%value%"
    setting-show: "&6%setting% &f- &e%value%"
    setting-unchanged: "&cSetting '&6%setting%&c' is already set to &e%value%"

stacker:
    self-disabled: "&cYou have the '&6Stacker&c' setting disabled!"
    target-disabled: "&cThat player has the '&6Stacker&c' setting disabled!"
    target-invalid-entity: "&cYou can't stack that entity!"

chat:
    self-disabled: "&cYou have the '&6Chat&c' setting disabled!"
  ```
</details>

<details>
  <summary>items.yml</summary>

  ```yml
# Format:
#
# | A unique name to identify this item or the name of the setting that it's displaying
# example-setting:
#   * You can find all of the available properties for this section here:
#   * https://github.com/CryptoMorin/XSeries/wiki/XItemStack
#
#   | The slot of the menu in which the item will be placed
#   slot: 4
#
#   | The page of the menu where the item will appear
#   page: 1
#
#   | The display name of the item
#   | Placeholders:
#     - %current%  : Current value of the setting
#     - %max%      : Maximum value allowed for the setting
#     - %next%     : Next value of the setting
#     - %previous% : Previous value of the setting
#   name: "&aExample"
#
#   | A list of text that will be set as the lore of the item
#   | Placeholders:
#     - %current%  : Current value of the setting
#     - %max%      : Maximum value allowed for the setting
#     - %next%     : Next value of the setting
#     - %previous% : Previous value of the setting
#   lore:
#     - "&aExample lore"
#
#   | The material of the item (https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)
#   |
#   | Static format example:
#   |   material: "DIAMOND_SWORD"
#   |   material: "INK_SACK:10"
#   |
#   | Dynamic format example:
#   |   material:
#   |     0: "WOODEN_SWORD"
#   |     1: "DIAMOND_SWORD"
#   material: "LIME_WOOL"
#
#   | The amount of the item to show in the stack
#   amount: 1
#   
#   | Toggles the glow applied to the item when the setting is enabled
#   glow: true
#
#   | The id of the custom item model to use for this item
#   | * Only works on versions 1.14+
#   |
#   | Dynamic format example:
#   |   custom-model-data:
#   |     0: 8
#   |     1: 9
#   custom-model-data: 1
#
#   | The texture URL to assign to the material if it's a player skull
#   | * Accepts usernames, texture URLs, and base64 encoded texture URLs
#   skull: "ewogICJ0aW1lc3RhbXAiIDogMTY2NjY1ODAwNzgxMiwKICAicHJvZmlsZUlkIiA6ICIwNjlhNzlmNDQ0ZTk0NzI2YTViZWZjYTkwZTM4YWFmNSIsCiAgInByb2ZpbGVOYW1lIiA6ICJOb3RjaCIsCiAgInRleHR1cmVzIiA6IHsKICAgICJTS0lOIiA6IHsKICAgICAgInVybCIgOiAiaHR0cDovL3RleHR1cmVzLm1pbmVjcmFmdC5uZXQvdGV4dHVyZS8yOTIwMDlhNDkyNWI1OGYwMmM3N2RhZGMzZWNlZjA3ZWE0Yzc0NzJmNjRlMGZkYzMyY2U1NTIyNDg5MzYyNjgwIgogICAgfQogIH0KfQ=="
#
# Examples:
#
# premium-setting:
#   page: 1
#   slot: 34
#   name: '&dPremium &f%current%'
#   material: JUKEBOX
#   amount: 1
#   lore:
#     - '&7Toggle your account as authenticated and skip the login step!'
#     - ''
#     - '&6Click &7to toggle'
#
# radio-setting:
#   page: 1
#   slot: 34
#   name: '&dRadio &f%current%'
#   material: JUKEBOX
#   amount: 1
#   lore:
#     - '&7Resume and pause the active radio song!'
#     - ''
#     - '&6Click &7to toggle'

# This section defines the display properties of the toggle on item
enabled:
    name: "&aOn"
    material: "INK_SACK:10"
    amount: 1
    lore:
      - ""
      - "&6Click &7to &cdisable"

# This section defines the display properties of the toggle off item
disabled:
    name: "&cOff"
    material: "INK_SACK:8"
    amount: 1
    lore:
      - ""
      - "&6Click &7to &aenable"

# This section defines the display properties of the dismiss item
dismiss:
    slot: 49
    name: "&cClose"
    material: "BARRIER"
    amount: 1
    lore:
      - ""
      - "&6Click &7to close the menu"
    # A list of commands that will be executed when this item is pressed
    #
    # Custom commands:
    # - "playersettings close" : Closes the settings inventory
    onPress:
      - "playersettings close"

next-page:
    slot: 53
    name: "&aNext page &7(%current%/%max%)"
    material: "ARROW:1"
    amount: 1
    lore:
      - ""
      - "&6Click &7to go to the next page"

previous-page:
    slot: 45
    name: "&cPrevious page &7(%current%/%max%)"
    material: "ARROW:0"
    amount: 1
    lore:
      - ""
      - "&6Click &7to go to the previous page"

vanish-setting:
    page: 1
    slot: 29
    name: '&6&lVanish &f%current%'
    material:
      0: GLASS_BOTTLE
      1: POTION
    lore:
      - '&7Make yourself invisible to other players!'
      - ''
      - '&6Click &7to toggle'
    base-effect: 'INVISIBILITY, false, false'
    flags: [ 'HIDE_ATTRIBUTES', 'HIDE_POTION_EFFECTS' ]

visibility-setting:
    page: 1
    slot: 33
    name: '&6&lVisibility &f%current%'
    material:
      0: ENDER_PEARL
      1: ENDER_EYE
    lore:
      - '&7Shows and hides other players from your sight!'
      - ''
      - '&6Click &7to toggle'
  ```

</details>

<details>
  <summary>settings.yml</summary>

  ```yml
# Format:
#
# | A unique name to identify this setting
# example-setting:
#   | Property to toggle the setting
#   enabled: true
#
#   | The display name of the setting
#   name: "&aExample"
#
#   | The default value that players will have for this setting
#   default: 0
#
#   | The max value that this setting can be set to
#   | * This property is optional, by default all settings will have a max value of 1
#   max: 1
#
#   | List of events/actions that should trigger the side effects for the current value of the setting
#   |
#   | Available triggers:
#   | - join: Trigger when the player joins
#   | - respawn: Triggers when a player respawns
#   triggers: ["join", "respawn"]
#
#   | Toggleable settings:
#   | A list of commands that will be executed when the setting is enabled and disabled
#   |
#   | * If the 'values' property is defined these callbacks will be ignored
#   onEnable:
#     - "me %player% %value%"
#   onDisable:
#     - "me %player% %value%"
#
#   | Multi level settings:
#   | A map of values that each hold a list of commands that will be executed respective to the
#   | value of the setting
#   |
#   | * You can run a command in the console by appending 'SUDO ' to the command
#   | * The 'default' section allows your setting to fallback to a default list of commands when the
#   |   value the setting was changed to is not defined in this list
#   values:
#     0:
#       - "me %player% %value%"
#     1:
#       - "me %player% %value%"
#     default:
#       - "me %player% %value%"
#
#   | Section to define overrides for this specific setting
#   overrides:
#     | Override properties of the enabled/disabled items
#     |
#     | * Use the same properties that you pass when configuring an item in the 'items.yml' file
#     | * No need to re-define every property for the item, just the ones you want to override
#     enabled-item:
#       name: "&aEnabled"
#       material: LIME_STAINED_GLASS
#     disabled-item:
#       name: "&cDisabled"
#       material: RED_STAINED_GLASS
#
#     | Override the sounds played when a player interacts with a setting
#     |
#     | * Format: [Sound], [Volume], [Pitch]
#     sounds:
#       setting-toggle-on: "BLOCK_NOTE_BLOCK_HARP, 1, 1"
#       setting-toggle-off: "BLOCK_NOTE_BLOCK_HARP, 1, -99"
#
#     | A map of aliases to use when displaying the value of a setting
#     |
#     | * Values can be mapped to an alias or a list of aliases
#     | * The first alias in the list will be used to display the setting value
#     | * The alias for value 0 will be used to display all setting values less than 1
#     value-aliases:
#       0: ["off", "x0"]
#       1: ["on", "x1"]
#       2: "x2"
#       3: "x3"
#       4: "x4"
#       5: "x5"
#       6: "x6"
#       7: "x7"
#       8: "x8"
#       9: "x9"
#       10: "x10"
#
# Examples:
#
# | AuthMeReloaded https://www.spigotmc.org/resources/authmereloaded.6269/
# premium-setting:
#   enabled: true
#   name: "&dPremium"
#   default: 0
#   triggers: []
#   onEnable:
#     - "SUDO premium %player%"
#   onDisable:
#     - "SUDO cracked %player%"
#
# | GMusic https://www.spigotmc.org/resources/gmusic-%E2%9C%A8-modern-jukebox-music-note-block-plugin-1-13-x-1-19-x.84004/
# radio-setting:
#   enabled: true
#   name: "&dRadio"
#   default: 0
#   triggers: []
#   onEnable:
#     - "music resume"
#   onDisable:
#     - "music pause"

fly-setting:
    enabled: true
    name: "&6Fly"
    default: 0
    max: 10
    # Saves the flight state when a player leaves the game server
    save-state: true
    # Forces the player into flight mode when they join the game server
    #
    # * This property will respect if save-state is enabled, i.e., don't force flight mode if the player had flight disabled
    force-on-join: false
    triggers: [ "join", "respawn" ]
  ```
</details>