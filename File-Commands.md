File Commands are specified in the [File Hooks](https://github.com/DeveloperMxrlin/StreamInteraction/wiki/File-Hooks) as _event listeners_ and give the interface between the livestream and minecraft. 

## Player Commands

Additional to the placeholders you can use from the Events (of [TikTok](https://github.com/DeveloperMxrlin/StreamInteraction/wiki/File-Hooks#event-types) or [YouTube](https://github.com/DeveloperMxrlin/StreamInteraction/wiki/File-Hooks#event-types-1)) there are placeholders you can get values from the player. Those are following:

* _%playerX%_ is the location of the player on the X-axis.
* _%playerY%_ is the location of the player on the Y-axis.
* _%playerZ%_ is the location of the player on the Z-axis.
* _%playerXR%_ is the location of the player on the X-axis rounded to integers.
* _%playerYR%_ is the location of the player on the Y-axis rounded to integers.
* _%playerZR%_ is the location of the player on the Z-axis rounded to integers.
* _%playerYaw%_ is the yaw of the player. Learn more about yaw [here](https://bukkit.org/threads/what-is-yaw-and-pitch.101146/).
* _%playerPitch%_ is the pitch of the player. Learn more about pitch [here](https://bukkit.org/threads/what-is-yaw-and-pitch.101146/).
* _%playerWorld%_ is the name of the world the player is currently playing in.
* _%playerName%_ is the players name.
* _%playerDisplayName%_ is the players display name.

### Send Command

**Syntax: send <player\> <type\> <message\>**

This command sends a _<message\>_ via the specified _<type\>_ to the _<player\>_.

* _<player\>_ is an argument that can either consist of a player name, or "@a" to trigger all players on the server, or "@r" to trigger the event to a random player of the server.
* _<type\>_ is where the message will be displayed. Possible Types are: _Chat, [Actionbar](https://minecraft.wiki/w/Action_bar), [Title](https://minecraft.fandom.com/wiki/Commands/title), [Subtitle](https://minecraft.fandom.com/wiki/Commands/title), [Bossbar](https://minecraft.fandom.com/wiki/Bossbar)_
* _<message\>_ is the message that should be displayed on _<type\>_. It can include whitespaces.

### Teleport Command

**Syntax: teleport <player\> <x\> <y\> <z\> [world]**

This command teleports the _<player\>_ to the specified location at _<x\>, <y\>, <z\>_. IF no world is specified, the player will be teleported in the world he is currently in.

* _<player\>_ is an argument that can either consist of a player name, or "@a" to trigger all players on the server, or "@r" to trigger the event to a random player of the server.
* _<x\>_ is the X-axis of the location the player should be teleported to.
* _<y\>_ is the Y-axis of the location the player should be teleported to.
* _<z\>_ is the Z-axis of the location the player should be teleported to.
* _[world]_ is the name of the world the player will get teleported to. If null, he will stay in the world he is in.

### Play Command

**Syntax: play <player\> <sound\>**

This commands plays a _<sound\>_ to a _<player\>_.

* _<player\>_ is an argument that can either consist of a player name, or "@a" to trigger all players on the server, or "@r" to trigger the event to a random player of the server.
* _<sound\>_ is the type of sound that should be played. See a list [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html).

### GameMode Command

**Syntax: gamemode <player\> <gamemode\>**

This command sets the _<player\>_ into the specified _<gamemode\>_.

* _<player\>_ is an argument that can either consist of a player name, or "@a" to trigger all players on the server, or "@r" to trigger the event to a random player of the server.
* _<gamemode\>_ is the gamemode the _<player\>_ will be set to. See a list [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/GameMode.html). (Creative, Survival, Adventure, Spectator)

## Spawn Command

**Syntax: spawn <x\> <y\> <z\> <world\> <type\> [count] [randomData]**

This command spawns an [Entity](https://minecraft.fandom.com/wiki/Entity) of the _<type\>_ at the coordinates of _<x\>, <y\>, <z\>_ and the world _<world\>_.

* _<x\>_ The X coordinate of the Location the entity should spawn.
* _<y\>_ The Y coordinate of the Location the entity should spawn.
* _<z\>_ The Z coordinate of the Location the entity should spawn.
* _<world\>_ The world the entity should spawn in.
* _<type\>_ The type of the entity. See a list [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html).
* _[count]_ is an extra argument. It specifies how many of _<type\>_ will spawn.
* _[randomData]_ is an extra argument. It's either true or false and specifies if the spawned entities will have random data, e.g. wear a golden helmet.

## Block Command

**Syntax: block <place/destroy\> <x\> <y\> <z\> <world\> [type]**

This command places or destroys a block at the given coordinates of _<x\>_, _<y\>_, _<z\>_ in the world _<world\>_. 

* _<place/destroy\>_ Determines if a block should get placed or destroyed.
* _<x\>_ The X coordinate of the Location the block should get placed/broken.
* _<y\>_ The Y coordinate of the Location the block should get placed/broken.
* _<z\>_ The Z coordinate of the Location the block should get placed/broken.
* _<world\>_ The world where the block should get placed/broken.
* _[type]_ is not needed when breaking a block, but mandatory when placing one. See a list of BlockTypes [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).