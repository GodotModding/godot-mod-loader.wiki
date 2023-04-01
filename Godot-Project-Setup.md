If you don't have your project set up yet, see [Decompiling Games](#decompiling-games) and [GodotSteam](#godotsteam) below.

## Install ModLoader

To install ModLoader into your project:

1. Create a folder called `addons` to your project, and add the *mod_loader* folder to it
1. Add **mod_loader.gd** to your project's Autoload settings:
    - Project > Project Settings > Autoload
    - At the top left, click the folder icon next to Path. Browse to **mod_loader.gd** and select it.
    - At the top right, `ModLoader` will be shown in the "Node Name" field. Click Add.
1. Move ModLoader to the **top** of your autoloads list.
    - *Note: ModLoader has to be the first autoload, otherwise it can't affect other autoloads/singletons*
1. Click Close, and save your project.
    - Scene > Save All Scenes

![Autoload Settings](https://user-images.githubusercontent.com/43499897/213765493-a860cacf-1b16-43bc-95b8-0f6aae4924ba.png)

*Shown above: Adding ModLoader to the autoload settings for the game Brotato*

## Decompiling Games

Use [GDRETools](https://github.com/bruvzg/gdsdecomp) to decompile a game. This will give you the full project file.

- Open GDRETools and click *RE Tools* > *Recover Project*. Specify the PCK location, then the export location.
- If your PCK is embedded in the EXE, you can use [GodotPCKExplorer](https://github.com/DmitriySalnikov/GodotPCKExplorer) to extract it first, but GDRE is able to handle that for a full decompilation as well.

To edit the project in Godot, you'll need to use the same Godot version the game was originally built in. GDRETools will tell you the version after decompiling. 

To get started, launch the Godot editor and import the project.

> 🚨 **Important**: Do not share any of the game's assets or source code, unless you have explicit permission from the developer to do so. This includes creating a public repo containing the code/assets. Please be respectful to developers.

## GodotSteam

The standard version of Godot doesn't have native support for the Steam SDK. This means that, if the game you're editing has Steam support, it probably won't run. To solve this, use a modified version of the Godot editor called [GodotSteam](https://github.com/Gramps/GodotSteam).

You'll want to get the [GodotSteam release](https://github.com/Gramps/GodotSteam/releases) version that matches your game's version (eg. Godot 3.5 is [here](https://github.com/Gramps/GodotSteam/releases/tag/g35-s155-gs3174)). Also note that GodotSteam comes as a GDNative plugin version, but you want the full pre-compiled editor.

Make sure you read GodotSteam's [docs on exporting](https://gramps.github.io/GodotSteam/tutorials-exporting-shipping.html), because there are some limitations and caveats -- eg. you need to set up your export templates manually, and can't use the "Export with Debug" option.

<br>

<div align="center">

**Next: [Mod Structure](Mod-Structure)**

</div>