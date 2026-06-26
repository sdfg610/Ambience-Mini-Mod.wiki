# Troubleshooting
On Windows, things should work out of the box, but Linux can be a bit more finicky. Below are some problems that I've encountered on Linux. I have not tested the mod on MacOS or other OSs.


## Troubleshooting music packs
The mod will print errors from your configuration file or music-file setup to the Minecraft logs. The custom music engine only starts if there are no configuration errors, so if the normal Minecraft music starts playing, that means there was an error somewhere. You can now also test the music-config in the web-based music-config editor called [Ambience Mini IDE](https://ambience-ide.molybdenum.me) (though it cannot detect whether the music files referenced in the music configuration exists or not).

The first step to a successful mod-setup is to ensure that Ambience Mini outputs the message "`Successfully loaded Ambience Mini`" to the Minecraft logs or that the Ambience Mini IDE outputs "Configuration is valid and ran to completion!" after pressing "Check and run". If there were errors, it will either be a "syntax error" or a "semantic error":

- Syntax error: you wrote an invalid character or forgot a character somewhere in the file at or very close to the line specified in the error message. Did you perhaps forget a comma (`,`) or a semi-colon (`;`)? Did you misspell a keyword? E.g., `paylist` instead of `playlist`? Did you accidentally use a keyword for a variable or playlist name? E.g., calling the "The End" playlist `end`, which is a reserved keyword?
- Semantic error: These are much more descriptive. You might have written an incorrect file-name, given a file of an unsupported file type, or tried to use an operator (e.g. `<` or `==`) between values of incompatible types.

In case you are still having trouble getting the mod working, try taking a look at the list of issues below and see if these can be of help or write a message on the [Ambience Mini Discord server](https://discord.gg/gUuseDTpz5).


## (Fixed since version 2.5.1) The logs say that Ambience Mini loaded successfully and there are no errors, but no music is playing (neither vanilla nor custom).
Java might have selected the wrong audio card/device when playing the custom music. It might be sending the sound to your (unused) HDMI sound card instead of the sound card for your speakers or headphones. I've encountered this problem on a Linux computer, whereas Windows has worked out of the box.

If on Linux, you might try to use `pavucontrol` to set your speaker/headphone device as the default (or fallback) device. This helps Java select the correct audio device.


## (Fixed since version 2.5.1) Ambience Mini loads successfully, but keeps outputting errors saying "`Cannot obtain source audio line`" and won't play music (but might still play other sounds).
If on Linux, this is likely a problem with your sound configuration. I encountered this problem on Linux have have no idea how I fixed it, but I think I installed `pavucontrol`, set my speaker card as the default, and then restarted my computer. I did a lot of other things, but also undid them (I think). In any case, good luck.

More details: Sound cards have one or more "subdevices" which applications can reserve in order to play sounds. However, when one application reserves a subdevice, other applications cannot. To fix this, there is something called a "(software) mixer" which takes audio input from multiple applications, combines/mixes these, and then plays the combined audio, thus circumventing the reservation problem. For some reason, Java might be reserving the physical sound card or subdevice rather than the "mixer" that is layered on top of this, thus clashing with the built-in sound system in Minecraft.


## Ambience Mini shows up as a loaded mod, but the normal Minecraft music plays and there are no messages from Ambience Mini in the logs.
If you tried to share your `ambience_music` folder between multiple Minecraft installations by making a link to the folder instead of copying it multiple times, that might be the problem. For some reason, and for me at least, Java just freezes when trying to read the contents of a link to a folder. I have encountered this problem on Linux and haven't tested it on other OSs yet.