## Where to put the plugin?

If your server is currently running, Stop it. <br>
Download the [latest plugin release](https://github.com/NicoNekoDev/VoidGen/releases/latest) and drop it in the plugin directory. Afterward start your server back up. The plugin will automatically detect which ChunkGeneration version to use, generate the tiny configuration file and post some infos in your server's console. <br>
To check if the plugin loaded successfully either run the command `/plugins` in game or from the console and see if the plugin's name is listed green.

## Setup of the bukkit.yml file

Setting up the `bukkit.yml` file is highly recommended, even tho it is only strictly needed for the default worlds. <br>
Open up the `bukkit.yml` file from your server directory and go to the end of the file. At the end of the file the following snippet needs to be added for all the worlds we want the plugin to handle generation. Here we add the worlds we want the plugin to generate. Just replace the placeholders *worldname_1* and *worldname_2* with the actual world names. The list can be extended for however many world you want to use:

    worlds:
      worldname_1:
        generator: VoidGen
      worldname_2:
        generator: VoidGen

It is also possible to modify the basic generator with additional [parameters](https://github.com/NicoNekoDev/VoidGen/wiki/Parameters). You can use any amount of parameters you want to set in any order. Note that specifying the default value of a parameter is the same as not specifying it at all. Chaining multiple parameters together can be done with *commas* as can be seen in the examples:

    worlds:
      worldname_3:
        generator: VoidGen:{"biome":"crimson_forest"}
      worldname_4:
        generator: VoidGen:{"decoration":true, "structures":true, "mobs":true, "biome":"end_barrens"}

## Validating parameters

You need to make sure that your parameters are valid. The plugin will try it's best to understand your json syntax and validate it, but there might be some edge cases that will cause the plugin to not work correctly, and the default parameters will be used instead. <br> Use this [website](https://jsonformatter.curiousconcept.com/) to validate your json syntax.

## Restart

Restart your server for all the changes to take effect. If you configured everything correctly, the generator will work in all newly created chunks. <br>
If you find any bug, have crashed because of the plugin or are still experiencing issues, please report it at my [official Discord server](https://discord.gg/Q7yj32FMFh).