# Ambience Mini Wiki

Ambience Mini adds a custom music engine to Minecraft that allows you to play custom music based on the state of the player, world, game, etc. On this wiki, you will find three key pages:

- [A guide to installing and setting up the mod](Installation)
- [A guide to creating/modifying music packs](Music-packs)
- [A guide to debugging music packs and troubleshooting problems with the mod](Troubleshooting)

Note that, by default, the Ambience Mini music player ignores the master volume setting in Minecraft since the music tends to become way too silent compared to other sounds and it was way easier to just disconnect the music from the master volume than to adjust everything else. This behavior can be changed in the `ambience_mini-client.toml` configuration file.


## Feature overview
You can naturally find the exact features and capabilities of Ambience Mini on the [Installation/Configuration](Installation) and [music pack](Music-packs) pages, but here is a rough overview:

The latest version can detect certain menus (e.g., main menu, joining, or paused), the time of day, the weather (snow, rain, and thunder), villages, ranches, caves, certain player states (e.g., sleeping, fishing, mounts, potion/(de-)buff effects, health, flying on elytra), bosses, general combat, the current dimension, the current biome, and current biome tags (e.g., "is_beach" or "is_snowy").

The cave detection algorithm uses the surrounding lighting and blocks to determine whether the player is in a cave or not. Similar mods have all (to my knowledge) used player elevation and other simple values to determine when the player is in a cave, resulting in inaccurate playing of cave music; this has changed.

NOTE: Many of these features are still young, so if you ever encounter weird behavior or errors, feel free to report this including instructions for reproduction if possible.

## Key bindings
| Binding            | Default Key | Supported versions | Description |
|--------------------|-------------|--------------------|-------------|
| Reload             | P           | $\geq$ 2.0.0       | Restart the music engine and reload the music-pack configuration. |
| Pause/resume       | End         | $\geq$ 2.4.3       | Pauses and resumes the music.
| Change music       | Page Up     | $\geq$ 2.0.0       | Stop the currently playing music and pick another soundtrack. |
| Show cave score    | Page Down   | $=$ 2.2.0          | Show the [cave score (see the property)](https://github.com/sdfg610/Ambience-Mini-Mod/wiki/Music-packs#events-and-properties) at the player's current location. Mostly used for debugging.<br/>NOTE: Replaced with "Print all readings" in later versions. |
| Print all readings | Page Down   | $\geq$ 2.3.0       | Print the current values for all supported events and properties (see the [music pack guide](Music-packs)) to the Minecraft logs. Mostly used for debugging. |
