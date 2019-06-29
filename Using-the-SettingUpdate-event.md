# What it is
The SettingUpdateEvent is called whenever a setting is changed for a player. The event can be used to track the setting's new value, its previous value, and the player that it was changed for.

# How to use it
The event contains multiple methods that could potentially help you depending on what you are doing. Down below is an example code that uses the event to send the player a message which says which setting they changed and its new value.
```java
@EventHandler
public void onSettingUpdate(SettingUpdateEvent event) {
    Player player = event.getPlayer();
    String settingName = event.getSetting().getRawName();
    boolean value = event.getValue();
    player.sendMessage(settingName + " - " + value);
}
```
Please refer to the actual class to find more ways to use it: SettingUpdateEvent
