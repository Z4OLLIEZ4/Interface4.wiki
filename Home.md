The Interface4 API is used as a general utility for all of my plugins. If you'd like to implement it in your own plugin, please see the table of contents below.

# Table of Contents
* [ActionBar](#ActionBar)
* [JSON](#JSON)
  * [JSON Example](#JSON-Example)
  * [JSONComponent](#JSONComponent)
    * [JClipboardComponent](#JClipboardComponent)
    * [JPromptComponent](#JPromptComponent)
    * [JCommandComponent](#JCommandComponent)
    * [JWebComponent](#JWebComponent)
    * [JChatComponent](#JChatComponent)
    * [JTextComponent](#JTextComponent)
* [XMaterial](#XMaterial)
* [PastebinUtils](#PastebinUtils)
* [ZipUtils](#ZipUtils)
* [InventoryUtils](#InventoryUtils)
* [FakeBlock](#FakeBlock)
* [CustomBlock](#CustomBlock)
* [ParticleUtils](#ParticleUtils)
* [PluginUtils](#PluginUtils)
* [VersionUtils](#VersionUtils)
* [GuardianBeam](#GuardianBeam)
* [ProtectionManager](#ProtectionManager)
* [PlayerDoubleSneakEvent](#PlayerDoubleSneakEvent)
* [DirectablePlayerScrollEvent](#DirectablePlayerScrollEvent)
  * [ScrollDirection](#ScrollDirection)
* [DebugMarker](#DebugMarker)
* [GUI](#GUI)
  * [BorderStyle](#BorderStyle)

# ActionBar
Sending ActionBar based messages simply takes a `Player` and `String` argument
```java
ActionBar.send(Player player, String message);
```

# JSON
The JSON utility is responsible for sending the player automatically formatted and joined, version-proof JSON messages in chat.
```java
JSON.send(Player player, JSONComponent... components);
JSON.send(Player player, ArrayList<JSONComponent> components);
```
It is also possible to provide a `CommandSender` argument, where it will return only the display text of the joined components provided the `CommandSender` is not an instance of the `Player` class.
```java
JSON.send(CommandSender sender, JSONComponent... components);
JSON.send(CommandSender sender, ArrayList<JSONComponent> components);
```

## JSON Component

## JSONComponent