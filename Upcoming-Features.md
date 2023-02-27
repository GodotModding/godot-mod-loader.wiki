This page cover features that are currently only on the [`develop`](https://github.com/GodotModding/godot-mod-loader/tree/develop) branch.

When features here are merged into [`main`](https://github.com/GodotModding/godot-mod-loader/tree/main) and published in a [release](https://github.com/GodotModding/godot-mod-loader/releases), their content will be moved to the proper location.

## Settings

*via [PR #XX](#)*

You can change various ModLoader settings through Godot's own GUI. In *mod_loader/settings* there's a file called *settings_current.tres*. It has one exported variable, `current_settings`. You can add a custom settings resource to this file (by dragging and dropping the resource file into the box labelled "Current Settings").

![ml-settings-current](https://user-images.githubusercontent.com/43499897/221459773-81400cd9-f4da-4ef2-8898-652e14b6e339.png)

The directory called `settings_examples` has various examples you can use, for different use cases. You can either use one of these examples, or create your own.

![ml-settings-v1](https://user-images.githubusercontent.com/43499897/221459830-b210f338-ac24-44a9-a6e3-94aad4a621ff.png)

Note: ATOW, only 1 setting is supported (`enable_mods`). This will change as the Settings feature is developed further.


## Config JSON

*via: [#142](https://github.com/GodotModding/godot-mod-loader/pull/142)*

### is_mod_config_data_valid

Pass the entire object retrieved via `get_mod_config` to check if it's valid, ie. to check that no errors occurred when reading the data. 

Requires the *full* config object, not just the data dictionary from `get_mod_config().data`.

```gdscript
is_mod_config_data_valid(config_obj)

func is_mod_config_data_valid(
	# The full config object
	config_obj: Dictionary 

# True if valid, false otherwise
) -> bool
```

**Example:**

```gdscript
var config_obj = ModLoader.get_mod_config("AuthorName-ModName")
var is_valid = ModLoader.is_mod_config_data_valid(config_obj)
```

### save_mod_config_dictionary

Saves a full dictionary object to a custom mod config file, overwriting any existing file and file contents. Creates the file if it doesn't already exist.

```gdscript
save_mod_config_dictionary(mod_id, key, value, update_config)

func save_mod_config_dictionary(
	# Mod ID
	mod_id: String,

	# The full config dictionary
	data: Dictionary, 

	# Value to assign to the key
	value, 

	# If true, the config data held in memory will be updated too
	update_config: bool = true 

# True if saving succeeded, false on error
) -> bool
```

**Example:**

```gdscript
var mod_id = "AuthorName-ModName"
var my_dictionary = {
	"foo": "bar",
	"number": 9
}
ModLoader.save_mod_config_dictionary(mod_id, my_dictionary )
```

### save_mod_config_setting

Saves a single setting to a custom mod config file, overwriting any existing file and file contents. Creates the file if it doesn't already exist.

```gdscript
save_mod_config_setting(mod_id, key, value, update_config)

func save_mod_config_setting(
	# Mod ID
	mod_id: String,

	# Key to update
	key:String,

	# Value to assign to the key
	value, 

	# If true, the config data held in memory will be updated too
	update_config: bool = true 

# True if saving succeeded, false on error
) -> bool
```

**Example:**

```gdscript
var mod_id = "AuthorName-ModName"
var my_key = "foo"
var my_val = "bar"
ModLoader.save_mod_config_setting(mod_id, my_key, my_val)
```


## Saving

*via: [#143](https://github.com/GodotModding/godot-mod-loader/pull/143)*

There are 2 methods you can use to save data to a file:

### save_string_to_file

```gdscript
save_string_to_file(save_string, filepath)

func save_string_to_file(
	save_string: String,
	filepath: String	
) -> bool
```

**Example:**

```gdscript
var my_string = "hello world"
ModLoader.save_string_to_file(my_string, "user://custom_1.txt")
```

### save_dictionary_to_file

```gdscript
save_dictionary_to_file(data, filepath)

func save_dictionary_to_file(
	data: Dictionary,
	filepath: String
) -> bool
```

**Example:**

```gdscript
var my_dictionary = {
	"foo": "bar"
}
ModLoader.save_dictionary_to_file(my_dictionary, "user://custom_2.json")
```


## TODO

These features have been merged into main and released, but there's no documentation for them yet.

### overwrites.gd

- See: PR [#74](https://github.com/GodotModding/godot-mod-loader/pull/74) + Issue [#14](https://github.com/GodotModding/godot-mod-loader/issues/14)