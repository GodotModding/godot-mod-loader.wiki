<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# ModLoaderDeprecated

**Extends:** [Node](https://docs.godotengine.org/en/3.5/classes/class_node.html)

## Description

API methods for deprecating funcs. Can be used by mods with public APIs.

## Methods Overview

| Method | Description |
| ------ | ----------- |
| [`deprecated_changed`](#deprecated_changed-static) | Marks a method that has changed its name or class. |
| [`deprecated_removed`](#deprecated_removed-static) | Marks a method that has been entirely removed, with no replacement. Note: This should rarely be needed but is included for completeness. |
| [`deprecated_message`](#deprecated_message-static) | Marks a method with a freeform deprecation message. |


## Method Descriptions

### deprecated\_changed <small>(static)</small>

```gdscript
func deprecated_changed(old_method: String, new_method: String, since_version: String, show_removal_note: bool = true) -> void
```

Marks a method that has changed its name or class.

Parameters:
- old_method (String): The name of the deprecated method.
- new_method (String): The name of the new method to use.
- since_version (String): The version number from which the method has been deprecated.
- show_removal_note (bool): (optional) If true, includes a note about future removal of the old method. Default is true.

Returns: void

### deprecated\_removed <small>(static)</small>

```gdscript
func deprecated_removed(old_method: String, since_version: String, show_removal_note: bool = true) -> void
```

Marks a method that has been entirely removed, with no replacement.
Note: This should rarely be needed but is included for completeness.

Parameters:
- old_method (String): The name of the removed method.
- since_version (String): The version number from which the method has been deprecated.
- show_removal_note (bool): (optional) If true, includes a note about future removal of the old method. Default is true.

Returns: void

### deprecated\_message <small>(static)</small>

```gdscript
func deprecated_message(msg: String, since_version: String = "") -> void
```

Marks a method with a freeform deprecation message.

Parameters:
- msg (String): The deprecation message.
- since_version (String): (optional) The version number from which the deprecation applies.

Returns: void

## Constants Descriptions

### LOG\_NAME

```gdscript
const LOG_NAME: String = "ModLoader:Deprecated"
```