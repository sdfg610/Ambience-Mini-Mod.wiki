# Flag system
From version 2.6.0 and onward, when Ambience Mini is installed on the server, players with operator privileges can create, update, and delete named "flags" (which are stored on the server) using simple commands and clients can use the values of these flags to select music. Since flags are modified using commands, command blocks can be used to update flags as well.

## Modifying flags
There are three commands used to modify flags:
```
/ambience_mini flag create [id] [value]
/ambience_mini flag update [id] [value]
/ambience_mini flag delete [id]
```

`[id]` must be a single word (with no whitespaces) and be at most 50 characters long. `[id]` can be given as a single word (e.g. `test`) or as a quoted string (e.g. `"this is a long string value with many words"`) and may at most be 100 characters long.

## Usage
To select music based on flag values, simply write something along the lines of this in your music config. For more information on writing music configurations, see the [music packs](Music-packs) page.
```
when ($flags["flag1"] == "value 1")
    play special_music_1;
```


## Flag save locations
For reference, flags are stored in: `server_directory/world/am_storage/flags.json`
