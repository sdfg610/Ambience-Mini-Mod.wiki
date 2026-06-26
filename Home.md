# Ambience Mini Wiki


## About the mod and this wiki
Ambience Mini adds a custom music engine to Minecraft that allows you to play custom music based on the state of the player, world, game, etc. This is done by creating (or downloading a pre-made) music pack containing the music files to play and a configuration file that tells the mod how to select music.

In the sidebar to the right, you can see the two sections of this wiki: "setup" and "gameplay". 

- The "setup" section explains how to install and configure the mod, both with pre-made music packs as well as how to make your own music pack. For ease of development, you can use the [online music-config editor](Ambience-IDE) to create or modify your music pack configurations.
- The "gameplay" section explains the basic key-bindings introduced by the mod such as reloading the music player or printing debug information to the logs, as well as how to use the area configuration system for setting up named areas/regions which can be used for music selection.


## Feature overview
The full capabilities of the mod are, of course, explained throughout the "setup" and "gameplay" sections, but here is a rough overview.

The latest version can detect/read:
- Certain open menus (main menu, joining, disconnected, credits, paused).
- Certain world information (difficulty, dimension id, biome ids and tags).
- The time of day (day, night, dusk, dawn).
- The weather (rain, snow, thunder).
- Certain player states (health, sleeping, fishing, underwater, mounts/vehicles, potion/(de-)buff effects, elytra, and more).
- Combat state (number of fought mobs, active bosses, and whether a warden is nearby).
- Villages and ranches by counting nearby entities.
- Whether the player is in a cave based on the surrounding blocks and lighting.
- All user-defined areas/regions the player is currently located within. *(some features require server support)*
- Whether the player is in auto-generated structures such as villages and strongholds. *(requires server support)*
- Flags (named text/string values) stored on the server and which can be set with commands. *(requires server support)*

*Cave detection:* The cave detection algorithm uses the surrounding lighting and blocks to determine how likely it is that the player is in a cave or not, allowing for much more precise detection of caves compared to other music mods which typically rely solely on ligting and/or elevation.

*[Area system](Areas):* Players can define named areas using a fully client-side-based system using key bindings and menus, even when the mod is not installed on the server. With server support, areas can be shared between players.

*[Flag system](Flags):* With server support, players with operator privileges can define named variables with text/string values which can be used for music selection. You can also use command blocks to update these flags.

*Vanilla music player:* You can re-enable the built-in music player in the music configuration in case you still want the normal Minecraft in certain cases.


## Assistance and error reporting
If you need help with the mod, have feature requests, or encounter any bugs, feel free to write a message on the [Ambience Mini Discord server](https://discord.gg/gUuseDTpz5). Bugs/features can also be reported/requested on GitHub using the [issues page](https://github.com/sdfg610/Ambience-Mini-Mod/issues).
