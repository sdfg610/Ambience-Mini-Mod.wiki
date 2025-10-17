# Installation and configuration
This page shows how to install, setup, and configure Ambience Mini itself with a pre-made music pack. This is not to be confused with the configuration of a music pack.


## Installation

The code block below shows the files used by this mod. The mod should only be installed client-side. Installing it to a server has no effect. Like any other forge mod, you install it by putting the mod jar-file in the `.minecraft/mods`-folder.

The `.minecraft/ambience_music` folder contains the music-configuration file called `music_config.txt` as well as a `music`-folder containing all the custom music that Ambience Mini should be able to play. 

You can [download a sample music pack here](https://mega.nz/file/LsIWEBLT#L6xcYYOD5d6MgFwChcY5Y2X9611nnqorZ-snqAZKzmc) containing a pre-built `ambience_music`-folder. For a guide on how to create or modify music packs, as well as detailed information about features and supported audio formats, see [this page](Music-packs).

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


## Configuration

Not to be confused with the configuration for the music pack (i.e., `music_config.txt`), the `ambience_mini-client.toml`-file in the `.minecraft/config`-folder is auto-generated when Minecraft is first launched after installing the mod and contains more low-level settings regarding how Ambience Mini as a whole behaves. Typically, it should not be necessary to change any settings in the `.toml`-file.

This file allows you to configure certain timeouts, the thresholds in relation to determining whether the player is in a village or a ranch, how detailed and far-reaching the measurements of the cave-detector should be, and much more. See the configuration file for a list of all mod-settings and their descriptions.

