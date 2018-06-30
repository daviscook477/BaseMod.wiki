## Playing With Mods

This is a troubleshooting guide to help solve some of the most common issues when playing with mods. If you are trying to develop your first mod and are having problems, see the [Developing Mods Troubleshooting Guide](#developing-mods).

### Are you on the beta branch of Slay the Spire?
    
Switch out of beta mode

> Both [ModTheSpire](https://github.com/kiooeht/ModTheSpire) and [BaseMod](https://github.com/daviscook477/BaseMod) do not officially support beta. Since almost all mods rely on one or both of these mods, there is no guarantee that the mod(s) you are playing with will work on beta.

### Do you have the latest version of ModTheSpire and BaseMod?

The latest releases for ModTheSpire and BaseMod can be found [here](https://github.com/kiooeht/ModTheSpire/releases/latest) and [here](https://github.com/daviscook477/BaseMod/releases/latest).

### Do you have the latest version of Slay the Spire?

Update through Steam.

### Is it Thursday or Friday (Or sometimes Saturday)?

Check if all of the mods you are playing with (especially BaseMod) have been updated for the latest patch of Slay the Spire

> The developers of Slay the Spire release a weekly patch every Thursday. The patch often breaks something in BaseMod, ModTheSpire, or the mod(s) you are trying to play with. Its takes time to update mods, so have patience while the mod developers update their mods to be compatible with the latest patch.

> *Are you a developer?* Consider creating a pull request to make the mod compatible with the latest patch.

### Are your folders set up correctly for mods?

Your folder setup should look something like this:

```
SlayTheSpire/
    mods/
        Mod1.jar
        Mod2.jar
    desktop-1.0.jar
    ModTheSpire.jar
    MTS.cmd (if on a pc)
    MTS.sh (if on a mac)
    ...
```

### Are you starting the game with the script?

Start Slay the Spire with `MTS.cmd` if you are playing on a pc and `MTS.sh` if you are playing on a mac

## Developing Mods

This is a troubleshooting guide to help solve some of the most common issues when developing your first mod. If you are not developing a mod and are simply trying to play Slay the Spire with mods, checkout the [Playing With Mods Troubleshooting Guide](#playing-with-mods).

All of the steps from the [Playing With Mods Troubleshooting Guide](#playing-with-mods) apply as well.

If you are looking for a tutorial on writing your first mod, check out [this tutorial](https://github.com/Kobting/STSModSetup) to get started and [this page](https://github.com/daviscook477/BaseMod/wiki/Getting-Started-(For-Modders)) for a more details about how mods work.

### Did you package your mod into a `.jar` file?

You should be packaging your mod into a `.jar` file and placing that `.jar` file into the mods folder where you play Slay the Spire.

You can package your mod through the command line with `mvn package` or through built in tools in IntelliJ or Eclipse

### Are you trying to recompile the decompiled source code?

Don't. Follow the instructions on how to package your mod with Maven in [the tutorial](https://github.com/Kobting/STSModSetup).

### Did you follow the troubleshooting steps for playing with mods?

Those start at the top of the page. All of those steps apply as well.



