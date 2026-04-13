# The online music config editor
The online music configuration editor can be found at [https://ambience-ide.molybdenum.me](https://ambience-ide.molybdenum.me) and lets you quickly write and test music pack configuration files without needing to look through the Minecraft logs for errors. Of course, the online editor cannot catch errors related to missing (or misspelled) music names, but it can catch all other errors.


## The editor's user interface

The image below shows the interface of the online editor which consists of 3 main parts.

1. Part one contains the music configuration and is where you write (or copy/paste) your music configs.
2. Part two lists all events and properties and lets you configure the values thereof for the purpose of testing which playlists are selected under which conditions.
    * Note that you can set combinations of values that will not be possible when using the configuration in Minecraft. For example, we cannot have `@night = true` and `$time = 0` since time zero is actually during the day.
3. By clicking the "Check and run" button, the editor checks whether the music configuration is well-formed (or legal). If well-formed, the configuration is evaluated given the provided event and property values and the result is printed to the output box; and if not well-formed, a list of errors are printed to the output instead.

See the [Troubleshooting](Troubleshooting) page for explanations of error messages.

![The online music config editor](images/AmbienceMiniIDE.png)
