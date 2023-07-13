<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# ModLoaderUserProfile

**Extends:** [Object](https://docs.godotengine.org/en/3.5/classes/class_object.html)

## Description

This Class provides methods for working with user profiles.

## Methods Overview

| Method                                      | Description                                                                                       |
|---------------------------------------------|---------------------------------------------------------------------------------------------------|
| [`enable_mod()`](#enable_mod-static)         | Enables a mod - it will be loaded on the next game start                                           |
| [`disable_mod()`](#disable_mod-static)       | Disables a mod - it will not be loaded on the next game start                                      |
| [`set_mod_current_config()`](#set_mod_current_config-static) | Sets the current config for a mod in a user profile's mod_list                           |
| [`create_profile()`](#create_profile-static) | Creates a new user profile with the given name, using the currently loaded mods as the mod list |
| [`set_profile()`](#set_profile-static)       | Sets the current user profile to the given user profile                                           |
| [`delete_profile()`](#delete_profile-static) | Deletes the given user profile                                                                     |
| [`get_current()`](#get_current-static)       | Returns the current user profile                                                                   |
| [`get_profile()`](#get_profile-static)       | Returns the user profile with the given name                                                      |
| [`get_all_as_array()`](#get_all_as_array-static) | Returns an array containing all user profiles stored in ModLoaderStore                          |

## Method Descriptions

### enable\_mod <small>(static)</small>

```gdscript
func enable_mod(mod_id: String, user_profile: ModUserProfile) -> bool
```

Enables a mod - it will be loaded on the next game start

Parameters:
- mod_id (String): The ID of the mod to enable.
- user_profile (ModUserProfile): (Optional) The user profile to enable the mod for. Default is the current user profile.

Returns: bool

### disable\_mod <small>(static)</small>

```gdscript
func disable_mod(mod_id: String, user_profile: ModUserProfile) -> bool
```

Disables a mod - it will not be loaded on the next game start

Parameters:
- mod_id (String): The ID of the mod to disable.
- user_profile (ModUserProfile): (Optional) The user profile to disable the mod for. Default is the current user profile.

Returns: bool

### set\_mod\_current\_config <small>(static)</small>

```gdscript
func set_mod_current_config(mod_id: String, mod_config: ModConfig, user_profile: ModUserProfile) -> bool
```

Sets the current config for a mod in a user profile's mod_list.

Parameters:
- mod_id (String): The ID of the mod.
- mod_config (ModConfig): The mod config to set as the current config.
- user_profile (ModUserProfile): (Optional) The user profile to update. Default is the current user profile.

Returns: bool

### create\_profile <small>(static)</small>

```gdscript
func create_profile(profile_name: String) -> bool
```

Creates a new user profile with the given name, using the currently loaded mods as the mod list.

Parameters:
- profile_name (String): The name of the new user profile (must be unique).

Returns: bool

### set\_profile <small>(static)</small>

```gdscript
func set_profile(user_profile: ModUserProfile) -> bool
```

Sets the current user profile to the given user profile.

Parameters:
- user_profile (ModUserProfile): The user profile to set as the current profile.

Returns: bool

### delete\_profile <small>(static)</small>

```gdscript
func delete_profile(user_profile: ModUserProfile) -> bool
```

Deletes the given user profile.

Parameters:
- user_profile (ModUserProfile): The user profile to delete.

Returns: bool

### get\_current <small>(static)</small>

```gdscript
func get_current() -> ModUserProfile
```

Returns the current user profile.

Returns: ModUserProfile

### get\_profile <small>(static)</small>

```gdscript
func get_profile(profile_name: String) -> ModUserProfile
```

Returns the user profile with the given name.

Parameters:
- profile_name (String): The name of the user profile to retrieve.

Returns: ModUserProfile or null if not found

### get\_all\_as\_array <small>(static)</small>

```gdscript
func get_all_as_array() -> Array
```

Returns an array containing all user profiles stored in ModLoaderStore.

Returns: Array of ModUserProfile Objects