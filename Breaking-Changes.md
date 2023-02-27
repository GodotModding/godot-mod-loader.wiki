This page lists any breaking changes that occur with ModLoader releases.

## [v5.0.1](https://github.com/GodotModding/godot-mod-loader/releases/tag/v5.0.1)

New validation may make existing mods invalid:

- [#71](https://github.com/GodotModding/godot-mod-loader/pull/71) - Disallow leading zeros and overly long versions
- [#91](https://github.com/GodotModding/godot-mod-loader/pull/91) - Mod IDs listed in a mod manifest's `dependencies` and `incompatibilities` are now validated

## [v4.0.0](https://github.com/GodotModding/godot-mod-loader/releases/tag/v4.0.0)

- ModLoader has been moved to the `res://addons/` directory. 
  - The new location is autoloaded in the same way the old one was, with the same file (*mod_loader.gd*). 
  - Nothing else needs to change in your autoloads. There are other new classes, but they'll be loaded automatically.
- Logging in mods is now handled via the [ModLoaderUtils](https://github.com/GodotModding/godot-mod-loader/blob/main/addons/mod_loader/mod_loader_utils.gd) class, which provides a host of new logging options. See *Renamed Methods* below.
  - `ModLoader.mod_log` ->  `ModLoaderUtils.log_info`
  - `ModLoader.dev_log` -> `ModLoaderUtils.log_debug` 

### Renamed Methods

| Old | New |
| --- | --- |
| `ModLoader.mod_log` | `ModLoaderUtils.log_info` |
| `ModLoader.dev_log` | `ModLoaderUtils.log_debug` |

## [v3.1.0](https://github.com/GodotModding/godot-mod-loader/releases/tag/v3.1.0)

- All funcs have been converted to snake_case (see table below, and PR [#32](https://github.com/GodotModding/godot-mod-loader/pull/32) for more info)
- meta.json is renamed to manifest.json, and its required keys have changed
  - See the example [manifest.json](https://github.com/GodotModding/godot-mod-loader/wiki/Mod-Files#manifestjson) for the current structure.
  - *See also: `REQUIRED_MANIFEST_KEYS_ROOT` and `REQUIRED_MANIFEST_KEYS_EXTRA` in [mod_manifest.gd](https://github.com/GodotModding/godot-mod-loader/blob/main/addons/mod_loader/mod_manifest.gd)*

### Renamed Methods

| Old | New |
| --- | --- |
| `installScriptExtension` | `install_script_extension` |
| `addTranslationFromResource` | `add_translation_from_resource` |
| `appendNodeInScene` | `append_node_in_scene` |
| `saveScene` | `save_scene` |

## [v3.0.0](https://github.com/GodotModding/godot-mod-loader/releases/tag/v3.0.0)

- Two files have been renamed:
  - `ModMain.gd` -> `mod_main.gd`
  - `_meta.json` -> `manifest.json`
- The structure of the manifest JSON has changed. 
  - See [README.md](https://github.com/GodotModding/godot-mod-loader/blob/main/README.md#example-manifestjson) for an example.
  - This file was previously named `_meta.json`
