Minecraft Commands are specified in the [File Hooks](https://github.com/DeveloperMxrlin/StreamInteraction/wiki/File-Hooks) as _event listeners_ and give the interface between the livestream and minecraft. 

## Send Command

**Syntax: send <player\> <type\> <message\>**

This command sends a _<message\>_ via the specified _<type\>_ to the _<player\>_.

* _<player\>_ is an argument that can either consist of a player name, or "@a" to trigger all players on the server, or "@r" to trigger the event to a random player of the server.
* _<type\>_ is where the message will be displayed. Possible Types are: _Chat, [Actionbar](https://minecraft.wiki/w/Action_bar), [Title](https://minecraft.fandom.com/wiki/Commands/title), [Subtitle](https://minecraft.fandom.com/wiki/Commands/title), [Bossbar](https://minecraft.fandom.com/wiki/Bossbar)_
* _<message\>_ is the message that should be displayed on _<type\>_. It can include whitespaces.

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

## Play Command

**Syntax: play <player\> <sound\>**

This commands plays a _<sound\>_ to a _<player\>_.

* _<player\>_ is an argument that can either consist of a player name, or "@a" to trigger all players on the server, or "@r" to trigger the event to a random player of the server.
* _<sound\>_ is the type of sound that should be played. See a list [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html).