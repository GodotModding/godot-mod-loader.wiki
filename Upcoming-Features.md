This page cover features that are currently only on the [`develop`](https://github.com/GodotModding/godot-mod-loader/tree/develop) branch.

When features here are merged into [`main`](https://github.com/GodotModding/godot-mod-loader/tree/main) and published in a [release](https://github.com/GodotModding/godot-mod-loader/releases), their content will be moved to the proper location.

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

Example:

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

Example:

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