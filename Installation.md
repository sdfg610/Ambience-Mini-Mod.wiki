# Installation and configuration
This page shows how to install, setup, and configure Ambience Mini itself with a pre-made music pack. This is not to be confused with the configuration of a music pack.


## Installation

The code block below shows the files used by this mod. To get started, you need the mod jar-file and a music pack. Mod-configuration files are auto generated. For more information on how to configure the mod, see the next section.

You install the mod by putting the mod jar-file in the `.minecraft/mods`-folder (on the server and/or client). Before version 2.2.0, the mod can only be installed on the client. From version 2.2.0 and onward, the mod can optionally be installed either or both the client and server. If on both sides, the client will enjoy the most precise tracking of music events. If only client-side, tracking of certain events (currently only combat) will be slightly less precise. If only server-side, the server will not attempt to send mod-specific data packets to the client, thus allowing non-modded clients to still join the server.

The `.minecraft/ambience_music` folder contains the music-configuration file called `music_config.txt` as well as a `music`-folder containing all the custom music that Ambience Mini should be able to play. You can download sample music packs for different versions of Ambience Mini below, each of which contains a pre-built `ambience_music`-folder.

- [Sample music pack for Ambience Mini 2.1.x](https://mega.nz/file/6hJCCZ4I#bhtnEC1H694CAXmpz9nM7rahRNnVppciML81M92Or3w)
- [Sample music pack for Ambience Mini 2.2.x](https://mega.nz/file/m0xHnJpa#M4p68YtgpMqRZIC9Wk2YCgb__MOQQLajJ_rCslJYbkc)
- [Sample music pack for Ambience Mini 2.3.x](https://mega.nz/file/i4ohyTQK#HF1XGDzyUp4t3DYgX_Zfdoyks24x-SBLsIMtcdNJFGg)
- [Sample music pack for Ambience Mini 2.4.x](https://mega.nz/file/WlIxkRQR#2UUiAF2UqtqYWSAh2I0YCkKNzRrCAEBo3JiAYaGw6IY)

**Client-side:**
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

**Server-side _(only relevant from version 2.2.0 and onward)_:**
```
- server
  - mods
    - AmbienceMini-McVersion-ModVersion.jar
```


## Configuration

The mod has two configuration files: "mod configuration" (`ambience_mini-client.toml`) and "music pack configuration" (`music_config.txt`).

### `ambience_mini-client.toml`
The `ambience_mini-client.toml`-file in the `.minecraft/config`-folder is auto-generated when Minecraft is first launched after installing the mod and contains some low-level settings regarding how Ambience Mini as a whole behaves. In this file, you can configure certain timeouts, the thresholds in relation to determining whether the player is in a village or a ranch, how detailed and far-reaching the measurements of the cave-detector should be, and much more. 

See the configuration file for a list of all mod-settings and their descriptions. Typically, it should not be necessary to change any settings in this file.

### `music_config.txt`
This file dictates exactly how the mod should pick music depending on the state of the game. For a guide on how to create or modify music packs and their configurations, as well as detailed information about features and supported audio formats, see [the "music packs" page](Music-packs).

