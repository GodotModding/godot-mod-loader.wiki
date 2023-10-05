# Mod Loader Options

For easy configuration of the Mod Loader, you can use the options resource. Navigate to *res://addons/mod_loader/options* and double-click *options.tres* to open the resource editor.

![Open resource editor, displaying the default configuration](https://github.com/GodotModding/godot-mod-loader/assets/41547570/6a77066e-bd96-4035-a3d8-3659e001f6ea)

## Available Options

| Option Name                        | Description                                                                                                                                                                                                                         |
|------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| enable_mods                        | Enables or disables loading of mods.                                                                                                                                                                                                 |
| log_level                          | Sets the verbosity level for logs.                                                                                                                                                                                                  |
| locked_mods                        | List of mods that cannot be disabled or enabled in a user profile.                                                                                                                                                                  |
| disabled_mods                      | List of mods that will not be loaded on game restart.                                                                                                                                                                                |
| allow_modloader_autoloads_anywhere | If set to true, the ModLoaderStore and ModLoader Autoloads do not have to be the first Autoloads. *Note: The ModLoaderStore Autoload still needs to be placed before the ModLoader Autoload.*                                               |
| steam_workshop_enabled             | If set to true, ModLoader will load mod ZIPs from the Steam workshop directory instead of the default location (res://mods).                                                                                                       |
| override_path_to_mods              | Overrides the path from which mods are loaded. The default value if unspecified is "res://mods".                                                                                                                                   |
| override_path_to_configs           | Overrides the path from which mod configurations are loaded. The default value if unspecified is "res://configs".                                                                                                                  |
| override_path_to_workshop          | Overrides the path to the Steam workshop directory. Can be used in the editor to load mods from your Steam workshop directory.                                                                                                      |
| ignore_deprecated_errors           | If set to true, using deprecated functions will trigger a warning instead of a fatal error.                                                                                                                                       |
| ignored_mod_names_in_log           | List of mods whose messages should be ignored in the log.                                                                                                                                                                           |

## Profiles

You can find predefined option profiles in *res://addons/mod_loader/options/profiles*. These resource files can be dragged and dropped into the value field of a specific feature flag entry.

![Screenshot of the File Dialog showing the available predefined option profiles](https://github.com/GodotModding/godot-mod-loader/assets/41547570/823312a6-608c-45c7-af49-7660d8b4abc3)
![Animation showing the drag and drop process](https://github.com/GodotModding/godot-mod-loader/assets/41547570/4aff314d-8773-4ecf-aaa5-d1d014ff698b)

You can create your own option profiles by saving a `ModLoaderOptionsProfile` resource. One way to do this is to duplicate one of the existing profiles:
- Right-click -> Duplicate...   
![Screenshot of the duplicate context action](https://github.com/GodotModding/godot-mod-loader/assets/41547570/7a620755-90c4-420a-8169-1fd22a227998)
- Give it a new name   
![Screenshot of the file rename dialog](https://github.com/GodotModding/godot-mod-loader/assets/41547570/cec0d2e9-5b6b-497a-b0e9-982a067cda7b)
- Now you can edit it to your liking by double-clicking it in the file dialog   
![Screenshot of the resource editor](https://github.com/GodotModding/godot-mod-loader/assets/41547570/ade84f16-0810-4d58-9525-64f5d24ed73c)
- Use it as shown above.

## Feature Override Options (Feature Tags)
*Introduced in v6.2.0*  

If you have a specific feature tag that should use different settings, you can set them as a key-value pair here.
The most common use case is to use different settings when in the editor - using the `editor` tag - that's why it is already set as an override by default. 

Another use case is managing multiple release platforms - Steam and others. In that case, you would define a custom feature tag for steam, add it as override and enable steam workshop in the corresponding options. Of course you can also use steam workshop as default and disable it otherwise though.

To add another override, add a new entry to the dictionary. 
- Select *String* as type for the key and enter one of [Godot's feature tags](https://docs.godotengine.org/en/3.5/tutorials/export/feature_tags.html) or one you have defined yourself. 
- Select *Resource* as type for the value and drag one of the available `ModLoaderOptionsProfile` resources into the field.

> ❕ Note: Be careful with "overlapping" feature tags. Since dictionaries are not ordered, we cannot guarantee the order of two overrides being applied. If, for example both `Windows` and `release` define an override, the result is not predictable.



