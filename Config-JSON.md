# 🚨 The Config System has undergone significant changes in [version 6.0.0](https://github.com/GodotModding/godot-mod-loader/releases/tag/v6.0.0), and as a result, the current documentation is outdated. 🚨

Please refer to the [Class Reference](https://github.com/GodotModding/godot-mod-loader/wiki/modloaderconfig) while we work on updating the documentation.

- Example of the new `config_schema` in `manifest.json`: [Manifest Example](https://github.com/GodotModding/GodotModding-UserProfileUI/blob/e59505e1e7ef9b54873ab4d455d4bfe9f4f4b09a/root/mods-unpacked/GodotModding-UserProfile/manifest.json#L21-L74)
- Example Mod Config Editor UI: [Example Mod Repo](https://github.com/GodotModding/GodotModding-ModConfigEditor)

---

*[v5.0.1](https://github.com/GodotModding/godot-mod-loader/releases/tag/v5.0.1) Docs* ⤵

ModLoader supports config files in the JSON format. 

Custom configs can be added by users, to a folder named *configs* (`res://configs`, ie. a folder named `configs` in the game's root directory, where the EXE is).

They are named by the mod ID (eg. `AuthorName-ModName.json`).

See [get_mod_config](API-Methods#get_mod_config) in [API Methods](API-Methods) for usage in the code.

## Defaults

Mod developers can include default settings in a mod's *manifest.json* file, via `extra.godot.config_defaults`.

If a mod uses `get_mod_config` when no custom JSON file exists, that mod's default settings will be used instead (returned as `data`). This works whether you're using `key` or not.

```json
{
	"extra": {
		"godot": {
			"config_defaults": {
				"foo": "bar"
			}
		}
	}
}
```

## Special Options

A user's custom config file can use these special settings, in addition to a mod's own settings.

### load_from

If specified, their config is loaded from the specified file, instead of the file named after the mod ID.

The `load_from` JSON file should be in the same directory, and include the file extension, eg:

```json
{
	"load_from": "my-special-config.json"
}
```

This allows users to multiple config files for a single mod and switch between them quickly. This settings is ignord if the filename matches the mod ID, or is empty.