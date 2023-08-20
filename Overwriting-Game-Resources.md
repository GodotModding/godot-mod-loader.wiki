## overwrites.gd

The *overwrites.gd* file is used to define resource overwrites in a separate file. In general, any file in a project can be overwritten, but we highly recommend that you only use this feature for images and audio.

We recommend the following directory structure for your overwrites:
```
res://
└───mods-unpacked
    └───Author-ModName
        ├───mod_main.gd
        ├───manifest.json
        ├───overwrites.gd
        └───overwrites
            └───original_dir_name
                └───original_file_name.png
        
```

The following steps are required to create an overwrite:

1. Open the file you want to replace by right-clicking and selecting *Open in File Manager*.
2. Create a replacement file that matches the metadata of the original file 1:1.  
For example, for images, make sure that the resolution is the same.
3. Add the replacement file to the overwrites directory.   
Ideally, structure your overwrites as shown above.
4. Add the required code to *overwrites.gd*.


### Example
```gdscript
extends Node

func _init():
	var overwrite_0 = preload("res://mods-unpacked/Author-ModName/overwrites/assets/images/GodotModded.png")
	overwrite_0.take_over_path("res://assets/images/GodotModded.png")
```
or, using `load`  
*Note: The declaration for the new overwrite needs to be in global scope, otherwise Godot won't be able to find the file. No idea why though.*
```gdscript
extends Node

var icon_overwrite: Texture # this NEEDS to be global
const ICONS := [
	"GodotModded.png",
	"UpgradeIcon.png"
] # you could also use the Directory class instead - not done for simplicity

func _init():
	for image in ICONS:
		icon_overwrite = load("res://mods-unpacked/Author-ModName/overwrites/assets/icons".plus_file(image))
		icon_overwrite.take_over_path("res://assets/icons".plus_file(image))

```

### Mod Tool

You can use [Godot Mod Tool](https://github.com/GodotModding/godot-mod-tool) to make overwriting assets easier.
If you have the plugin activated:

- *right-click* -> *ModTool: Create Asset Overwrite* on the asset you want to replace