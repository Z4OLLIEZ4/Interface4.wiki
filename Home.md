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

### JSON Example
```java
JTextComponent text = new JTextComponent("This is raw text with a hover", "this is the hover text");
JWebComponent webText = new JWebComponent("This will open a website when clicked", "this is the hover text", "https://www.google.com");
JCommandComponent commandText = new JCommandComponent("This will run a command when clicked", "this is the hover text", "this is the command");
JSON.send(player, text, webText, commandText); // Unlimited components can be supplied and will be automagically appended
```

# JSONComponent
## JClipboardComponent
Accepts three `String` parameters.
* `display`
  * The text to display.
  * Cannot be null.
* `hover`
  * The text to display on hover.
  * Can be null.
* `clipboard`
  * The text to copy to the clipboard on-click.
  * Can be null.
## JPromptComponent
Accepts three `String` parameters.
* `display`
  * The text to display.
  * Cannot be null.
* `hover`
  * The text to display on hover.
  * Can be null.
* `prompt`
  * The prompt to add to the textbox on-click.
  * Can be null.
## JCommandComponent
Accepts three `String` parameters.
* `display`
  * The text to display.
  * Cannot be null.
* `hover`
  * The text to display on hover.
  * Can be null.
* `command`
  * The command to run on-click.
  * Can be null.
## JWebComponent
Accepts three `String` parameters.
* `display`
  * The text to display.
  * Cannot be null.
* `hover`
  * The text to display on hover.
  * Can be null.
* `website`
  * The website URL to open on-click.
  * Can be null.
## JChatComponent
Accepts three `String` parameters.
* `display`
  * The text to display.
  * Cannot be null.
* `hover`
  * The text to display on hover.
  * Can be null.
* `text`
  * The text to chat on click
  * Can be null.
## JTextComponent
Accepts two `String` parameters.
* `display`
  * The text to display.
  * Cannot be null.
* `hover`
  * The text to display on hover.
  * Can be null.

# XMaterial
[XMaterial](https://www.spigotmc.org/threads/xseries-xmaterial-xparticle-xsound-xpotion-titles-actionbar-etc.378136/) is not my work, though is included for multi-version material support in my plugins.

# PastebinUtils
PastebinUtils makes creating pastes on [pastebin](https://pastebin.com/) easy. The documentation on the required arguments is [here](https://pastebin.com/doc_api).

The method will return a `String`, which is the link to the generated paste.
* pasteName, pasteFormat and expiry can be null.
* If expiry is null, the post will never expire
* devKey and content must not be null

```java
PastebinUtils.createPaste(String devKey, String pasteName, String pasteFormat, String expiry, String content);
```