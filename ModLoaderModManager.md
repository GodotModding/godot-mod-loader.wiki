# ModLoaderModManager

**Extends:** [Reference](https://docs.godotengine.org/en/3.5/classes/class_reference.html)

## Description

This Class provides methods to manage mod state.

## Methods Overview

| Method | Description |
| ------ | ----------- |
| [`uninstall_script_extension`](#uninstall_script_extension-static) | Uninstall a script extension. |
| [`reload_mods`](#reload_mods-static)   | Reload all mods. |
| [`disable_mods`](#disable_mods-static) | Disable all mods. |
| [`disable_mod`](#disable_mod-static)   | Disable a mod. |

## Method Descriptions

### uninstall\_script\_extension (static)

```gdscript
func uninstall_script_extension(extension_script_path: String) -> void:
```

Uninstall a script extension.

Parameters:
- extension_script_path (String): The path to the extension script to be uninstalled.

### reload\_mods (static)

```gdscript
func reload_mods() -> void
```

Reload all mods.

*Note: This function should be called only when actually necessary
as it can break the game and require a restart for mods
that do not fully use the systems put in place by the mod loader,
so anything that just uses add_node, move_node ecc...
To not have your mod break on reload please use provided functions
like ModLoader::save_scene, ModLoader::append_node_in_scene and
all the functions that will be added in the next versions
Used to reload already present mods and load new ones*

Returns: void

### disable\_mods (static)

```gdscript
func disable_mods() -> void
```

Disable all mods.

*Note: This function should be called only when actually necessary
as it can break the game and require a restart for mods
that do not fully use the systems put in place by the mod loader,
so anything that just uses add_node, move_node ecc...
To not have your mod break on disable please use provided functions
and implement a _disable function in your mod_main.gd that will
handle removing all the changes that were not done through the Mod Loader*

Returns: void

### disable\_mod (static)

```gdscript
func disable_mod(mod_data: ModData) -> void
```

Disable a mod.

*Note: This function should be called only when actually necessary
as it can break the game and require a restart for mods
that do not fully use the systems put in place by the mod loader,
so anything that just uses add_node, move_node ecc...
To not have your mod break on disable please use provided functions
and implement a _disable function in your mod_main.gd that will
handle removing all the changes that were not done through the Mod Loader*

Parameters:
- mod_data (ModData): The ModData object representing the mod to be disabled.

Returns: void