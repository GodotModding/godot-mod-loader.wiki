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

## Related Pages

- [Decompiling Games](https://github.com/GodotModding/godot-mod-loader/wiki/Decompiling-Games) - Instructions for decompiling a game, for editing in Godot.
- [GodotSteam](https://github.com/GodotModding/godot-mod-loader/wiki/GodotSteam) - Most games **_require_** you to use GodotSteam, instead of vanilla Godot.

<br>

<div align="center">

**Next: [Mod Structure](Mod-Structure)**

</div>