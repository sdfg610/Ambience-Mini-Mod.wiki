# Music packs

This page explains how to setup the `ambience_mini` music pack folder, how to write a music configuration file, and the exact capabilities of the Ambience Mini music engine. 

You can now use the web-based [Ambience Mini IDE](https://ambience-ide.molybdenum.me) to create, modify, and test your music configurations. For information about debugging music packs and troubleshooting other problems, see the [Troubleshooting page](https://github.com/sdfg610/Ambience-Mini-Mod/wiki/Troubleshooting).


## The structure of a music pack
A music pack consists of an `ambience_music`-folder that has 1) a `music`-folder containing all the music files that Ambience Mini should be able to play and 2) a `music_config.txt`-file containing descriptions of "playlists" and the rules for when to play music from which playlists.

```
- ambience_music   // <-- the root folder of a music pack.
  - music
    - sub-folder   // <-- It is possible to group music files into sub-folders.
      - ...
    - Music1.mp3
    - ...
    - MusicN.mp3
  - music_config.txt
```


## The music files
Just put all your music files into the `music` folder or sub-folders thereof, e.g., `music/main`. 

`music_config.txt` refers to music files by their file-path relative to the `ambience_music/music`-folder. Thus, if you have a file `ambience_music/music/Main Menu 1.mp3`, then you must use the string `"Main Menu 1.mp3"` in `music_config.txt` to refer to this file. However, if you have a file `ambience_music/music/main/Main Menu 1.mp3`, then you use `"main/Main Menu 1.mp3"` in the configuration file instead.

The table below outlines which versions of Ambience Mini support which audio formats. 

| Format | Supported AM versions | Code library used                             |
| ------ | --------------------- | --------------------------------------------- |
| `MP3`  | $\geq$`2.0.0`         | [jLayer](https://github.com/umjammer/jlayer)  |
| `FLAC` | $\geq$`2.1.0`         | [jFlac](https://github.com/nguillaumin/jflac) |


## Example `music_config.txt`

The code-block below shows an example `music_config.txt`-file (a full description of the configuration file syntax can be found at the bottom of this page). The configuration file from the sample music packs available from the [installation and configuration page](https://github.com/sdfg610/Ambience-Mini-Mod/wiki/Installation) is slightly bigger, but also has slightly more diverse cases/checks.

In the first half of the file, you define playlists where elements are simply strings containing the names of files located in the `.minecraft/ambience_music/music`\-folder or a sub-folder thereof as described in the previous section.

An example music name could be `"Main Menu 1.mp3"` as shown in the example file, but if you need to adjust the volume of some music, you may write `"Music.mp3" <+5.0>`, `"Music.mp3" <-2.5>`, or similar where the number is a gain measured in decibels (dB).

In the second half of the file, you define the logic (or schedule) for determining what playlist to play from (playlists need not be named such as with `@credits` or `@dead`). The whole schedule is encapsulated in a "`begin ... end`"-block, where such a block simply means "pick the first sub-option where the when-condition holds". (More descriptions follow below the code block.)

```
// ----------------------------------------
// Global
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

      default play unknown_boss;
    end
    when ( @in_combat ) play in_combat; 

    when ( $dimension == "minecraft:the_nether" ) play the_nether;
    when ( $dimension == "minecraft:the_end" ) play the_end;

    default // Overworld and other dimensions
    begin
      interrupt when ( @fishing ) play fishing;
      interrupt when ( @under_water ) play under_water;
      interrupt when ( @boat ) play in_boat;

      when ( 0.45 < $cave_score )   // From -1.0 to +1.0 . A higher score means more cave-like. 0.45 is a good threshold in my experience
      begin
        when ( $elevation < 0 ) play under_deepslate;
        default play underground;
      end

      when ( @downfall ) play downfall;

      when ( @village ) play village;

      when ( any tag in $biome_tags where (tag ~~ "is_beach" || tag ~~ "is_ocean") end )
        play ocean_or_beach_biome;

      when ( @day ) play default_day;
      when ( @night ) play default_night;
    end
  end
end
```

The schedule is read from top to bottom and the first `play` statement to be hit determines which playlist to pick music from. For example, when the player is in a game/world (see "`when ( @in_game )`" at the beginning of the schedule), since the `when ( @dead ) play instant [ "Dead.mp3" ];` is at the top, this takes priority over everything else. If we placed the "dead-line" below `when ( @boss_fight ) ...`, then the boss music would keep playing after the player has died.

All names starting with `@` are _events_ and are either true or false, and the list of all supported events are shown further below. All names starting with `$` are _properties_ and have numerical or string values, and the list of all supported properties are shown further below.

`play` signals that the current music should "fade out" and the new music shoud "fade in", whereas `play instant` signals that the current music should be cut instantly and the new music should be played instantly without any fading effect.

The `interrupt`\-keyword signals that whenever the condition that follows holds, the currently playing non-interrupt music should pause and the interrupt-music should start instead, and when the interrupt-condition does not hold any longer, the previous music should continue from where it left off. So instead of re-starting the music whenever the player goes under/over water or in/out of a boat, the music just continues seamlessly.

The `++` operator is "combine playlists". The `==` operator is just standard equality. The `~~` operator is "approximate string equality" and while this is currently implemented as `s1 ~~ s2 => s1.contains(s2)`, I may make it smarter in the future. The operators `&&` and `||` (not shown in example) are just logical and/or.

The `any NAME in LIST where CONDITION end` operator checks whether the `CONDITION` holds for `any` element which we call `NAME` in some `LIST`. Near the bottom in the example config file above, we check if any `tag` in the list of `$biome_tags` is the `is_beach` or `is_ocean` tag. You can also make an all-variant (`all NAME in LIST where CONDITION end`) wherein all elements in the list must satisfy the condition.


## Events
Note that all events are boolean (true/false) values.

### Global events
| Event              | Supported AM versions | Description |
| ------------------ | ------------------ | ----------- |
| `@main_menu`       | $\geq$`2.0.0`      | Active while on the Minecraft title screen. |
| `@joining`         | $\geq$`2.0.0`      | Active while the game is joining a world. | 
| `@disconnected`    | $\geq$`2.0.0`      | Active while on the Minecraft "lost connection" screen. | 
| `@paused`          | $\geq$`2.1.0`      | Active while the pause-screen is opened in a non-LAN single-player world. I.e., when the game fully stops while the pause-screen is open. | 
| `@in_game`         | $\geq$`2.0.0`      | Active when the player is currently in a loaded world. | 
| `@credits`         | $\geq$`2.0.0`      | Active while on the credits screen shown after defeating the Ender Dragon and leaving The End through the portal. | 

### Time events
| Event              | Supported AM versions | Description |
| ------------------ | ------------------ | ----------- |
| `@day`             | $\geq$`2.0.0`      | Active when the player cannot sleep in a bed (based on time only). <br/>Note: this event can be active at the same time as `@dusk` or `@dawn`. | 
| `@dawn`            | $\geq$`2.0.0`      | Active for the first few minutes after night-time. | 
| `@dusk`            | $\geq$`2.0.0`      | Active for the last few minutes before night-time. | 
| `@night`           | $\geq$`2.0.0`      | Active when the player is allowed to sleep in bed (based on time only). |

### Weather events
| Event              | Supported AM versions | Description |
| ------------------ | ------------------ | ----------- |
| `@downfall`        | $\geq$`2.0.0`      | Active when it is raining or snowing. | 
| `@rain`            | $\geq$`2.0.0`      | Active when it is raining (can only happen in non-cold biomes). | 
| `@snow`            | $\geq$`2.0.0`      | Active when it is snowing (can only happen in cold biomes). | 
| `@thunder`         | $\geq$`2.0.0`      | Active when there is a thunderstorm. | 

### Special location events
| Event              | Supported AM versions | Description |
| ------------------ | ------------------ | ----------- |
| `@village`         | $\geq$`2.0.0`      | Active when the player is near three or more villagers (configurable in mod-config since 2.1.0). | 
| `@ranch`           | $\geq$`2.0.0`      | Active when the player is near 15 or more animals (configurable in mod-config since 2.1.0). | 

### Elevation events (2.0.0 only)
| Event              | Supported AM versions | Description |
| ------------------ | ------------------ | ----------- |
| `@under_deepslate` | $=$`2.0.0`       | Active while the player's Y-coordinate is less than 0. <br/>NOTE: From 2.1.0, use the `$elevation`-property instead. | 
| `@underground`     | $=$`2.0.0`         | Active while the the current biome is "underground type" or when the player's Y-coordinate is less than 60 and the sky is not visible above the player and no sky-light reaches the player. <br/>NOTE: From 2.1.0, use the `$cave_score`-property instead. | 
| `@high_up`         | $=$`2.0.0`         | Active while the player's Y-coordinate is above 150. <br/>NOTE: From 2.1.0, use the `$elevation`-property instead. | 

### Player state events
| Event              | Supported AM versions | Description |
| ------------------ | ------------------ | ----------- |
| `@under_water`     | $\geq$`2.0.0`      | Active while the player is fully submerged under water. | 
| `@in_lava`         | $\geq$`2.1.0`      | Active while the player is touching lava. | 
| `@dead`            | $\geq$`2.0.0`      | Active while the death-screen is visible. | 
| `@sleeping`        | $\geq$`2.0.0`      | Active while the player is sleeping in a bed or similar. | 
| `@fishing`         | $\geq$`2.0.0`      | Active while the player has thrown a fishing hook into water. Will stay active for four seconds (configurable since 2.1.0) after reeling in the hook or until the player starts moving. | 
| `@drowning`        | $\geq$`2.4.0`      | Active while the player has no air-bubbles left. Cannot be active in creative and spectator mode. | 

### Mount-like events
| Event              | Supported AM versions | Description |
| ------------------ | ------------------ | ----------- |
| `@minecart`        | $\geq$`2.0.0`      | Active while the player is in a minecart. | 
| `@boat`            | $\geq$`2.0.0`      | Active while the player is in a boat. | 
| `@horse`           | $\geq$`2.0.0`      | Active while the player is riding a horse. | 
| `@donkey`          | $\geq$`2.0.0`      | Active while the player is riding a donkey. | 
| `@pig`             | $\geq$`2.0.0`      | Active while the player is riding a pig. | 
| `@elytra`          | $\geq$`2.1.0`      | Active while the player is flying using an elytra. | 

### Combat events
| Event              | Supported AM versions | Description |
| ------------------ | ------------------ | ----------- |
| `@in_combat`       | $\geq$`2.2.0`      | Active while fighting any mob that is hostile to the player (more precise if mod is installed on server). | 
| `@boss_fight`      | $\geq$`2.0.0`      | Active while fighting any boss (ender dragon, the wither, a raid, etc.), which is when a big health-bar is visible at the top of the screen. | 


## Properties

### World properties
| Property              | Supported AM versions | Type | Description |
| --------------------- | ------------------ | -------------- | ----------- |
| `$difficulty`         | $\geq$`2.4.0`      | Text           | The current difficulty of the game/world. <br/>Examples: `"peaceful"`, `"easy"`, `"medium"`, `"hard"`, `"hardcore"`. | 
| `$dimension`          | $\geq$`2.0.0`      | Text           | The name/id of the player's current dimension. Can also be found in the F3-menu as shown in the image below. <br/>Examples: `minecraft:overworld`, `minecraft:the_end`, `minecraft:the_nether`. | 
| `$biome`              | $\geq$`2.0.0`      | Text           | The name/id of the player's current biome. Can also be found in the F3-menu as shown in the image below. <br/>Examples: `minecraft:forest`, `minecraft:plains` . | 
| `$biome_tags`         | $\geq$`2.3.0`      | List of Text   | The list of all tags of the current biome. <br/>Example: `[ "minecraft:is_cold", "minecraft:is_snowy" ]`. | 
| `$time`               | $\geq$`2.0.0`      | Whole number   | The current time of day in the range `[0 ; 23999]`. <br/>Examples: `0` (when day starts), `13000` (when night starts). | 
| `$cave_score`         | $\geq$`2.1.0`      | Decimal number | A decimal score between `-1.0` (outside or above ground) and `+1.0` (underground or in a cave) based on the surrounding types of blocks and lighting (natural and artificial). | 
| `$skylight_potential` | $\geq$`2.4.0`      | Decimal number | The average, maximal possible skylight (assimung middle of the day) in the player's vicinity. Will be a decimal value between `0.0` and `15.0`. | 

### Player properties
| Property           | Supported AM versions | Type | Description |
| ------------------ | ------------------ | -------------- | ----------- |
| `$game_mode`       | $\geq$`2.4.0`      | Text           | The current game mode of the player. <br/>Examples: `"survival"`, `"adventure"`, `"creative"`, `"spectator"`. | 
| `$vehicle`         | $\geq$`2.0.0`      | Text           | The name/id of whatever the player is currently riding. <br/>Examples: `""`, `"minecraft:boat"`, `"minecraft:minecart"`, `"minecraft:horse"`. | 
| `$elevation`       | $\geq$`2.0.0`      | Decimal number | The current Y-coordinate (elevation) of the player. <br/>Examples: `-50`, `0`, `42`. | 
| `$health`          | $\geq$`2.1.0`      | Decimal number | The current health points of the player. <br/>Examples: `7`, `9`, `13`. | 
| `$max_health`      | $\geq$`2.1.0`      | Decimal number | The current maximum health points of the player. <br/>Examples: `20`, `30`. | 
| `$effects`         | $\geq$`2.3.0`      | List of Text   | The list of all potion/buff/debuff effects currently active on the player. <br/> Example: `[ "minecraft:regeneration", "minecraft:absorption" ]` | 

### Combat properties
| Property           | Supported AM versions | Type | Description |
| ------------------ | ------------------ | ----------- | ----------- |
| `$combatant_count` | $\geq$`2.2.0`      | Whole number | The number of monsters currently fighting the player (more precise if mod is installed on server). | 
| `$boss`            | $\geq$`2.0.0`      | Text         | The name of the (first) currently active boss (if any). <br/>Examples: `""`, `"ender_dragon"`, `"wither"`, `"raid"`.<br/>NOTE: Use the approximate string comparison operator (`~~`) when testing on the boss name since I extract it from the translation key used to show the name in the boss health bar and there is other content in the key apart from the boss name. | 
| `$bosses`          | $\geq$`2.3.0`      | List of Text | The list of all currently active bosses. | 

**Image showing where to find dimension and biome ID:**

<img width="250" height="209" alt="Image showing where to find dimension and biome ID" src="https://github.com/user-attachments/assets/2f0762a3-de57-42d2-a4c7-8e43aef3ac9b" />


## Configuration-file syntax (for the latest version of Ambience Mini)

The code block below describes how a valid configuration file must look. A configuration (`Conf`) consists of a list of semicolon-separated playlist-entries followed by a schedule (`Shed`). This means a configuration must consist of zero or more playlists followed by a schedule. The square brackets \[...\] mean "optional" where curly-brackets {...} means zero-to-many. Normal parentheses (...) is a group that must show up exactly once. The pipe | means "or".

```
Conf = { "playlist" IDENT '=' Play ';' } Shed 
.

Play     = PlayTerm { "++" PlayTerm } .
PlayTerm = '[' [ PlayTerm { ',' PlayTer } ] ']'  
         | STRING [ '<' (FLOAT|INT) '>' ]  
         | IDENT  
         | "NIL"
.

Shed = "play" [ "instant" ] Play ';'
     | "begin" { Shed } "end"
     | "when" '(' Expr ')' Shed
     | "default" Shed
     | "interrupt" Shed
.

Expr = ExprEq { ( "&&" | "||" ) ExprEq } .

ExprEq = ExprRel { ( "==" | "~~" ) ExprRel } .

ExprRel = ExprTerm ( "<" ExprTerm ) .

ExprTerm = IDENT | INT | FLOAT | STRING | "true" | "false"
         | '@' IDENT | '$' IDENT | '(' Expr ')' 
         | ("any" | "all") IDENT "in" Expr "where" Expr "end"
.

IDENT  = [_a-zA-Z][_a-zA-Z0-9]*
INT    = (-|+)?[0-9]+
FLOAT  = (-|+)?[0-9]+\.[0-9]+
STRING = "[^"]"
```



# Miscellaneous
For those knowledgeable about programming language design, a lexer and parser for the configuration-language is generated using [CoCo/R](https://ssw.jku.at/Research/Projects/Coco/) and the music engine is powered by a small interpreter that uses the configuration program to read game-state and to pick which playlist to play music from.
