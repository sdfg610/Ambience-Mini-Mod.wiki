# Music packs

This page explains the structure of, and how to set up, a music pack for Ambience Mini. This includes how to setup the folder with music files and how to create a configuraiton file. You can now use the [online music configuration editor](Ambience-IDE) to create, modify, and test your music configurations. For advice on troubleshooting music packs, see the [Troubleshooting](Troubleshooting) page.


## 1 The structure of a music pack
A music pack, located the `.minecraft` folder, consists of an `ambience_music`-folder that has:

1. A music folder called `music` containing all the music files that Ambience Mini should be able to play.
2. A configuration file called `music_config.txt` containing descriptions of and how Ambience Mini should select playlists.

```
- .minecraft
  - ambience_music     // <-- The root folder of a music pack.
    - music
      - sub-folder     // <-- It is possible to group music files into sub-folders.
        - ...
      - Music1.mp3
      - ...
      - MusicN.mp3
    - music_config.txt 
```


## 2 The music files
Just put all your music files into the `music` folder or sub-folders thereof, e.g., `music/main_menu/...`. 

The configuration file file refers to music files by their file-path relative to the `ambience_music/music`-folder. Thus, if you have a file `ambience_music/music/Main Menu 1.mp3`, then you must use the string `"Main Menu 1.mp3"` in `music_config.txt` to refer to this file. However, if you have a file `ambience_music/music/main/Main Menu 1.mp3`, then you use `"main/Main Menu 1.mp3"` in the configuration file instead.

All music files mentioned in your `music_config.txt` must exist in (a subfolder of) the music folder, else the custom music will not start and the mod prints errors containing the missing music files instead. Conversely, unused music files in the music folder which are not mentioned in the music config has no effect on the mod (other than taking up needless space) and the custom music will play just fine. The mod will print warnings about unused music files to the Minecraft logs.

### 2.1 Supported formats
The table below shows which versions of Ambience Mini support which audio formats. 

| Format | Supported AM versions | Code library used                             |
| ------ | --------------------- | --------------------------------------------- |
| `MP3`  | $\geq$`2.0.0`         | [jLayer](https://github.com/umjammer/jlayer)  |
| `FLAC` | $\geq$`2.1.0`         | [jFlac](https://github.com/nguillaumin/jflac) |
| `OGG`  | $\geq$`2.5.1`         | [jOrbis](https://github.com/ymnk/jorbis)      |

### 2.2 Audio looping
As of version `2.7.0`, the mod can read `loopstart` and `loopend` (or `looplength` where `loopend = loopstart+looplength`) metadata tags from all supported music formats to loop parts of music files. Given the example tags `loopstart=200000` and `loopend=420000` on a music file (where `200000` and `420000` are measured in "**samples**" which is the smallest piece of audio data) the mod will play that music file from the start, but upon hitting sample `420000` it will jump to sample `200000`, causing the looping part of the music to play forever unless another music is selected by the mod. For some music, and given good start and end values, you cannot hear when the music loops.

To enable looping for a music file, add a `loopstart` and a `loopend` or `looplength` tag to the music file and enable the `loop` flag for the music file in your music configuration (see [Playlist definitions](#31-playlist-definitions)). You can use Audacity or similar software to find loop points and add the loop tags (see also https://www.youtube.com/watch?v=QawbXoa0SUE). Apparently, there are also online loop finders, but I haven't tried these.


## 3 The configuration file and the configuration language

> **_IMPORTANT:_** This section only documents the latest version of the mod. Some features may not be available in earlier versions.

The configuration file, `music_config.txt`, consists of zero or more *playlists* followed by a *schedule* describing how the mod should select music to play. Below is a very simple configuration file which plays music from the playlist `main` when in the main menu and from the playlist `game` when a world is loaded.

```
playlist main = [ "Main 1.mp3", "Main 2.mp3" ];
playlist game = [ "Game 1.mp3", "Game 2.mp3" ];

begin
  when ( @main_menu ) play main;
  when ( @in_game ) play game;
end
```

The configuration file can be even simpler as seen below where the same playlist is always selected. This is indeed a valid configuration file and you can try it out in the [online configuration editor](https://ambience-ide.molybdenum.me). Just paste the line below into the text editor and press the "Check and run" button right next to the "Output" header.

```
play [ "Music1.mp3", "Music2.mp3" ];
```

So as you can see, the mod uses a custom made configuration language to configure the mod, and the rest of this section goes through the various features of the configuration language. For a full example of a music configuration, see the example configuration file at the bottom of this page or the sample music pack which can be downloaded from the [installation](Installation) page. You can find some technical details about the configuration language on the [Configuration language](Configuration-language) page.


### 3.1 Playlist definitions
Playlists are lists of music files where each element is a string containing the name (such as `"Music 1.mp3"`) of the music file to load. Remember that music files can be located in sub-folders in the music pack and are referred to as `"sub-folder/Music 1.mp3"`.

Playlists can be combined using the `++`-operator. In the example below, both the `day` and `night` playlists will contain the music defined in the `day_and_night` in addition to the extra music specified for `day` and `night`. Finally, playlists can also be empty, `[ ]`.


```
playlist NAME = PLAYLIST;
-------------------------

playlist day_and_night = [ "DayAndNight1.mp3", ... ];
playlist day = [ ... ] ++ day_and_night;
playlist night = [ ... ] ++ day_and_night;

playlist empty = [ ];

playlist main_menu = [
  "Music 1.mp3" <gain=+5.0, loop>,
  "Music 2.mp3" <-2.5>,
  "Music 3.mp3" <loop=false>
];
```

Music files can be followed by flags as such: `"file.mp3"<flag1=value1, ..., flagN=valueN>` (see also the example above). The currently supported flags are shown in the table below. The `gain` flag can be shortened to just the value as seen in `"Music 2.mp3"`. Boolean flags (such as `loop`) can be shortened to just its name to set it to `true` as seen in `"Music 1.mp3"`.

| Flag   | Type      | Default | Description |
|--------|-----------|---------|-------------|
| `gain` | `float`   | `0.0`   | This flag increases (e.g. `<gain=+5.0>`) or decreases (e.g. `<gain=-2.5>`) the volume of a music file if it is too loud or silent compared to other files. |
| `loop` | `bool` | `false` | This flag enables [audio looping](#22-audio-looping) if set to `true` (`<loop=true>` or `<loop>`) and disables audio looping if set to `false`. |




### 3.2 Commands

#### 3.2.1 The `play` command
The `play` command is used to select a playlist to play music from, and it has one required and two optional parts:
```
play PLAYLIST [instant] [priority NUMBER]
```

The most basic variant is `play PLAYLIST`. If the currently played music is *not* in the playlist, this variant causes the currently playing music to fade out and a new music (from the new playlist) to fade in. 

> **_Note:_** Selecting the empty playlist causes no music to play at all. See the `use_vanilla_player` command below for how to enable vanilla music.

You can also write `play instant PLAYLIST` which cuts directly to the new music with no fade effects.

Finally, `play PLAYLIST priority NUMBER` will pause any currently playing music with a lower priority and start playing the higher priority music. If the paused playlist is selected again (immediately) after the high priority music stops playing, the paused music will resume, giving a much cleaner transition between long-lasting music (e.g. overworld music) and short-lasting music (e.g. fishing music). The default priority is `0`. *(Explicit priorities are only available from version 2.6.0 and up)*

Of course, `instant` and `priority` can be used at the same time. Examples of the use of `play` can be seen below.

```
play [ ];                             // Play no music (with a fade-out effect)
play some_playlist;                   // Play music from a named playlist (with fade-out and fade-in effects)
play [ "Music1.mp3", "Music2.mp3" ];  // Play music from an unnamed playlist (with fade-out and fade-in effects)

play instant combat_playlist;         // Play combat music instantly with no fade-out or fade-in effects.

when ( CONDITION )
    play fishing priority 1; // If "overworld" was playing before getting here, 
                             // pause "overworld" and start playing "fishing" while "condition" holds.
play overworld; // The music from "overworld" is resumed whenever "condition" no longer holds.

```

#### 3.2.2 The `use_vanilla_player` command (version `2.7.0` and above)
The `use_vanilla_player` pauses all music currently being played by Ambience Mini and re-enables the vanialla/built-in music player. This makes the normal Minecraft music play according to the normal music playing rules (for whaterver MC version you are on).

```
when ( CONDITION )
    use_vanilla_player;
```

#### 3.2.3 The `when` command
The `when` command evaluates the command within it whenever the condition is `true`. If the condition evaluates to `false` or `undefined`, the command within is *not* evaluated. For more information about values, see the next section about expressions.

```
when ( CONDITION )
    COMMAND
------------------

when ( @dead ) 
    play instant dead_music;

when ( $boss ~~ "ender_dragon" ) 
    play instant ender_dragon;
    
when ( $areas[0].name == "Home" ) 
    play instant home_music;
```

#### 3.2.4 Blocks: `begin ... end`
Blocks contain a list of commands and keep evaluating commands from top to bottom until the first `play` or `use_vanilla_player` command is hit.

```
begin
    COMMAND_1
    ...
    COMMAND_N
end
-------------

begin
    when ( @dead ) 
        play instant dead_music;
    when ( $boss ~~ "ender_dragon" ) 
        play instant ender_dragon;
    when ( $areas[0].name == "Home" ) 
        play instant home_music;

    play fallback_playlist;
end
```

#### 3.2.5 The `interrupt` command
The `interrupt` command increases the priority of all `play` commands inside it by `1`, but only if no explicit priority was given in the play command. Each nested `interrupt` increases the priority further by `1`. The default priority of playlists outside of interrupts is `0`. *(Nested interrupts are only allowed from version 2.6.0 and up. Before that, interrupts cannot be nested.)*

Below is a recreation of the last example from the section about the `play` command, but where `interrupt` is used instead of an explicit priority.

```
interrupt COMMAND
-----------------

begin
    interrupt when ( @fishing ) 
        play fishing;

    play overworld;
end
```


#### 3.2.6 The `let` command (version `2.5.0` and above)
The `let` command allows storing a value in a variable for reuse later. Some game state takes more time to read than others, and if some game state is used in multiple `when` commands, it can improve performance to save the value in a variable.

```
let NAME = EXPRESSION in
    COMMAND
---------------------------------

when ( @boss_fight )
let bosses = $bosses in
begin
    when ( any boss in bosses has boss ~~ "ender_dragon" end ) play ender_dragon;
    when ( any boss in bosses has boss ~~ "wither" end ) play wither;
    when ( any boss in bosses has boss ~~ "raid" end ) play raid;

    play unknown_boss;
end
```


### 3.3 Expressions

#### 3.3.1 Values and types
The configuration language supports many different types of value as shown in the table below. All types have a special `undefined` value which is used in case some game state cannot be read. Note that only `bool`, `int`, `float`, and `string` (and `undefined`) values can be written down in configuration files. Values of all other types can only be obtained from a property such as `$areas`, `$combatants`, or `$flags`.

| Type | Description | Example values | Supported AM versions |
| ---- | --- | --- | --- |
| `bool` | Truth values | `true`, `false`, `undefined` | $\geq$`2.0.0` |
| `int` | Whole numbers | `42`, `0`, `-1`, `undefined` | $\geq$`2.0.0` |
| `float` | Decimal numbers | `0.42`, `80.5`, `undefined` | $\geq$`2.0.0` |
| `string` | Text | `"minecraft:overworld"`, `"Area name"`,  `undefined` | $\geq$`2.0.0` |
| `area` | [Areas](Areas) | `{ name="area", dimension="overworld", owner="player_id", isShared=true, isLocal=false }`, `undefined` | $\geq$`2.5.0` |
| `combatant` | Mob-info | `{ type_id="minecraft:skeleton", health=10.0, max_health=20.0, health_percent=50.0, targeting_player=true, fighting_player=false }`, `undefined` | $\geq$`2.7.0` |
| `list<T>` | Lists of T-values | `[ "Area name 1", "Area name 2" ]`, `undefined` | $\geq$`2.3.0` |
| `map<T1,T2>` | Maps from T1-values to T2-values | `{ "flag1": "value 1", "flag2": "value 2" }`, `undefined` | $\geq$`2.6.0` |

> **_Note:_** The fields `combatant.targeting_player` and `combatant.fighting_player` are only available from version `2.7.1` and up. See below for more information about fields.

#### 3.3.2 Events and properties
The mod reads game state through *events* starting with `@` (e.g. `@main_menu`) and *properties* starting with `$` (e.g. `$bosses`). You can find the full list on the [events and properties](Events-and-Properties) page, but long story short, the values of events are always of type `bool`, whereas properties are of types other than `bool`. (This separation is for historical reasons.)


#### 3.3.3 Fields
Some values have "fields" which can be accessed by writing `value.field`, for example, `combatant.health`, `area.name` or even `$areas[0].name` when getting an area directly from the `$areas` property.

Some types have additional fields not visible from their values, and these are shown int the table below.

| Field | Type | Description |
|------------|------------|-------------|
| `int.floatVal` | `float`    | Gets the integer value as a float (e.g., `42 -> 42.0`). |
| `float.intVal`   | `int`      | Gets the integer value of a float value (e.g., `42.79 -> 42`). |
| `list.length`   | `int`      | Gets the number of elements in the list. |


#### 3.3.4 Unary and binary operators
The table below lists all unary and binary operators in the configuration language.

| Precedence | Operators | Description |
| -----------|-----------|-------------|
| Evaluated first | `!`, `-` (unary) | Logical and arithmetic negation. |
|                 | `*`, `/` | Multiplication and division. |
|                 | `+`, `-` | Addition and subtraction. |
|                 | `<=`, `<`, `>`, `>=` | Comparison operators. | 
|                 | `==`, `!=`, `~~`, `*~` | Equality operators. | 
| Evaluated last  | `&&`, `\|\|` | Logical operators. |

> **_Note:_** The operators `!`, `<=`, `>`, `>=`, `!=`, and `*~` are only available from version `2.5.0`. The operators `+`, `-`, `*`, `/`, and `-` (unary) are only available from version `2.7.0` and up.

***

The operators `!`, `&&`, and `||` are logical "negation", "and", and "or", respectively. Some examples are:

- `!true = false`. `!false = true`. `!undefined = undefined`.
- `true && false = false`, `true && undefined = undefined`, `false && undefined = false`.
- `true || false = true`, `true || undefined = true`, `false || undefined = undefined`.

***

The operators `<=`, `<`, `>`, `>=` are the standard comparison operators which compares two numbers and produce a value of type `bool`. Some examples are:

- `1 < 2 = true`, `0.1 > 0.5 = false`, `1 <= undefined = undefined`.

***

The operators `==`, `!=` are "equals" and "not equals" and can be use between any two values of the same type. Unlike other operators, these can only produce `true` or `false; never `undefined`.

- `1 == 2 = true`, `"hello" != "world" = true`
- `"Area name" == undefined = false`, `undefined == undefined = true`.

***

The operators `~~`, `*~` are string comparison operators. `A ~~ B` means "`A` contains `B`" whereas `A *~ B` means "the string `A` matches the regular expression `B`". Regular expressions . Some examples are:

- `"hello world" ~~ "ello" = true`, `"hello world" ~~ "hey" = false`, `"hello world" ~~ undefined = undefined`.
- `"hello world" *~ ".*world" = true`, `"aabbab" *~ "(a|b)*" = true`, `undefined *~ ".*" = undefined`.

***

Finally, the operators `+`, `-`, `*`, `/`, and `-` (unary) are the usual arithmetic operators. When a float value is involved, all arithmetic operators turn integer values into float values , for example: `int + int = int`, `float + float = float`, `int + float = float`. This means whereas `1 / 2 = 0`, then `1.0 / 2 = 0.5` because float division is used instead. If any value in an arithmetic operator is undefined, the result is also undefined.


#### 3.3.5 List and map indexers (version 2.5.0 and above)
You can access the n'th element of a list using `list[n]` where the first element has index `0`. If there is no n'th element in some list, then `list[n] = undefined`. Also, if `list = undefined`, then `list[n] = undefined` for all n. We also have `list[undefined] = undefined` for all lists.

```
// When in an area called "Home" owned by the currently logged in player.
when ( $areas[0].name == "Home" && $areas[0].owner == $uuid ) 
    play home_music;
```

Maps are essentially lists of (key, value) pairs where `map[key] == value` gives the value of some key in the map. The the only type currently used for keys and values is `string` and is used for the [flag system](Flags). Similar to lists, `map["non-existent key"] == undefined`. Below are some example uses of map indexers.
```
when ($flags["flag1"] == "value 1")
    play special_music_1;
```

#### 3.3.6 List quantifiers (version 2.3.0 and above)
The `any NAME in LIST has CONDITION end` operator checks whether the `CONDITION` holds for `any` element which we call `NAME` in some `LIST` and has the value `true` if that is the case and `false` otherwise. Similarly, `all NAME in LIST has CONDITION end`) checks whether all elements satisfy the condition. If `LIST = undefined`, then the value of the quantifier is also `undefined`.

*(Before version 2.5.0, the `has` was a `where`, i.e. `any NAME in LIST where CONDITION end`)*

Some examples were shown earlier, but here it is again.

```
when ( any boss in $bosses has boss ~~ "ender_dragon" end ) 
    play ender_dragon;
```


## 4 A big example configuration file
```
playlist main_menu = [
  "Main Menu 1.mp3" <+5.0>,
  "Main Menu 2.mp3" <-2.5>,
  "Main Menu 3.mp3"
];

playlist joining = [ 
  "Joining 1.mp3"
];

playlist paused = [ 
  "Paused 1.mp3"
];

// ----------------------------------------
// Non-overworld dimensions
playlist the_nether = [
  "Nether 1.mp3",
  "Nether 2.mp3"
];

playlist the_end = [
  "End 1.mp3",
  "End 2.mp3"
];

// ----------------------------------------
// Time and place
playlist day_and_night = [
  "Day and Night.mp3"
];

playlist default_day = day_and_night ++ [
  "Day 1.mp3",
  "Day 2.mp3"
];

playlist default_night = day_and_night ++ [
  "Night 1.mp3",
  "Night 2.mp3"
];

playlist ocean_or_beach_biome = [
    "Ocean 1.mp3",
    "Ocean 2.mp3"
];

playlist village = [
  "Village 1.mp3",
  "Village 2.mp3"
];

// ----------------------------------------
// Weather
playlist downfall = [
  "Rain 1.mp3",
  "Rain 2.mp3"
];

// ----------------------------------------
// Player-state
playlist fishing = [
  "Fishing 1.mp3",
  "Fishing 2.mp3"
];

playlist under_water = [
  "Under water 1.mp3",
  "Under water 2.mp3"
];

playlist under_deepslate = [
  "Under deepslate 1.mp3",
  "Under deepslate 2.mp3"
];

playlist underground = [
  "Underground 1.mp3",
  "Underground 2.mp3"
];

playlist in_boat = [ "Boat.mp3" ];

// ----------------------------------------
// Combat
playlist ender_dragon = [ Dragon.mp3" ];

playlist wither = [ "Wither.mp3" ];

playlist unknown_boss = ender_dragon ++ wither;

playlist in_combat = [
  "Combat 1.mp3",
  "Combat 2.mp3"
];

// ----------------------------------------
// Schedule
begin
    when ( @main_menu ) play main_menu;
    when ( @joining )   play joining;
    when ( @credits )   play [ ]; // Empty playlist. Do not play any music.

    when ( @in_game )   // When player is in-game. Mentioned in descriptive text.
    begin
        when ( @dead ) play instant [ "Dead.mp3" ];
        interrupt when ( @paused ) play paused;

        when ( @boss_fight ) 
        begin
            when ( $boss ~~ "ender_dragon" ) play ender_dragon;
            when ( $boss ~~ "wither" ) play wither;

            play unknown_boss;
        end
        when ( @in_combat ) play in_combat; 

        when ( $dimension == "minecraft:the_nether" ) play the_nether;
        when ( $dimension ~~ "the_end" ) play the_end;

        interrupt when ( @fishing ) play fishing;
        interrupt when ( @under_water ) play under_water;
        interrupt when ( @boat ) play in_boat;

        when ( $cave_score > 0.45 )   // From -1.0 to +1.0 . A higher score means more cave-like. 0.45 is a good threshold in my experience
        begin
            when ( $elevation < 0 ) play under_deepslate;
            play underground;
        end

        when ( @downfall ) play downfall;

        when ( @village ) play village;

        when ( any tag in $biome_tags has (tag ~~ "is_beach" || tag ~~ "is_ocean") end )
            play ocean_or_beach_biome;

        when ( @day ) play default_day;
        when ( @night ) play default_night;
    end
end
```