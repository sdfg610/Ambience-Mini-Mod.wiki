#  Ambience Mini Wiki
Ambience Mini adds a custom music engine to Minecraft that allows you to play custom music based on the state of the player, world, game, etc. The mod is highly configurable 



Note that, by default, the Ambience Mini music player ignores the master volume setting in Minecraft since the music tends to become way too silent compared to other sounds and it was way easier to just disconnect the music from the master volume than to adjust everything else. This behavior can be changed in the `ambience_mini-client.toml` configuration file.


## Installation

The code block below shows the files used by this mod.

The mod should only be installed client-side. Installing it to a server has no effect. Like any other forge mod, you install it by putting the mod jar-file in the `.minecraft/mods`-folder.

The `.minecraft/ambience_music` folder contains the music-configuration file called `music_config.txt` as well as a `music`-folder containing all the custom music that Ambience Mini should be able to play. You can [download a sample music pack here](https://mega.nz/file/LsIWEBLT#L6xcYYOD5d6MgFwChcY5Y2X9611nnqorZ-snqAZKzmc).

The `ambience_mini-client.toml`-file in the `.minecraft/config`-folder is auto-generated and does not need to be installed.

```
- .minecraft
  - ambience_music
    - music
      - Music1.mp3
      - Music2.mp3
      - ...
      - MusicN.mp3
    - music_config.txt
  - config
    - ambience_mini-client.toml
  - mods
    - AmbienceMini-McVersion-ModVersion.jar
```

