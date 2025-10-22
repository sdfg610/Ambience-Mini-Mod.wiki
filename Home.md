# Ambience Mini Wiki

Ambience Mini adds a custom music engine to Minecraft that allows you to play custom music based on the state of the player, world, game, etc. On this wiki, you will find three key pages:

- [A guide to installing and setting up the mod](Installation)
- [A guide to creating/modifying music packs](Music-packs)
- [A guide to debugging music packs and troubleshooting problems with the mod](Troubleshooting)

Note that, by default, the Ambience Mini music player ignores the master volume setting in Minecraft since the music tends to become way too silent compared to other sounds and it was way easier to just disconnect the music from the master volume than to adjust everything else. This behavior can be changed in the `ambience_mini-client.toml` configuration file.


## Key bindings
There are currently three key-bindings in Ambience Mini:

- Reload _[default: P]_ : Restart the music engine and reload the music-pack configuration.
- Change music _[default: Page Up]_ : Stop the currently playing music and pick another soundtrack.
- Show cave score _[default: Page Down]_ : Show the [cave score (see the property)](https://github.com/sdfg610/Ambience-Mini-Mod/wiki/Music-packs#events-and-properties) at the player's current location. Mostly used for debugging.
