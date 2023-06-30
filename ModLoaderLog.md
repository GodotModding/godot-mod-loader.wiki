<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# ModLoaderLog

**Extends:** [Node](https://docs.godotengine.org/en/3.5/classes/class_node.html)

## Description

This Class provides methods for logging, retrieving logged data, and internal methods for working with log files.

## Methods Overview

### Logging 

| Method | Description |
| ------ | ----------- |
| [`fatal`](#fatal-static)                                         | Logs the error in red and a stack trace. Prefixed FATAL-ERROR. *Note: Stops the execution in editor* |
| [`error`](#error-static)                                         | Logs the message and pushes an error. Prefixed ERROR. |
| [`warning`](#warning-static)                                     | Logs the message and pushes a warning. Prefixed WARNING. |
| [`info`](#info-static)                                           | Logs the message. Prefixed INFO. **Most mods will use this.** |
| [`success`](#success-static)                                     | Logs the message. Prefixed SUCCESS. |
| [`debug`](#debug-static)                                         | Logs the message. Prefixed DEBUG. |
| [`debug_json_print`](#debug_json_print-static)                   | Logs the message formatted with [method JSON.print]. Prefixed DEBUG. |

### Accessing Stored Logs Data

| Method | Description |
| ------ | ----------- |
| [`get_all_as_resource`](#get_all_as_resource-static)             | Returns an array of log entries as a resource. |
| [`get_all_as_string`](#get_all_as_string-static)                 | Returns an array of log entries as a resource. |
| [`get_by_mod_as_resource`](#get_by_mod_as_resource-static)       | Returns an array of log entries as a resource for a specific mod_name. |
| [`get_by_mod_as_string`](#get_by_mod_as_string-static)           | Returns an array of log entries as a string for a specific mod_name. |
| [`get_by_type_as_resource`](#get_by_type_as_resource-static)     | Returns an array of log entries as a resource for a specific type. |
| [`get_by_type_as_string`](#get_by_type_as_string-static)         | Returns an array of log entries as a string for a specific type. |
| [`get_all`](#get_all-static)                                     | Returns an array of all log entries. |
| [`get_by_mod`](#get_by_mod-static)                               | Returns an array of log entries for a specific mod_name. |
| [`get_by_type`](#get_by_type-static)                             | Returns an array of log entries for a specific type. |
| [`get_all_entries_as_string`](#get_all_entries_as_string-static) | Returns an array of log entries represented as strings. |

## Method Descriptions

### fatal <small>(static)</small>

```gdscript
func fatal(message: String, mod_name: String, only_once: bool = false) -> void
```

Logs the error in red and a stack trace. Prefixed FATAL-ERROR.

*Note: Stops the execution in editor*

Parameters:
- message (String): The message to be logged as an error.
- mod_name (String): The name of the mod or ModLoader class associated with this log entry.
- only_once (bool): (Optional) If true, the log entry will only be logged once, even if called multiple times. Default is false.

Returns: void

### error <small>(static)</small>

```gdscript
func error(message: String, mod_name: String, only_once: bool = false) -> void
```

Logs the message and pushes an error. Prefixed ERROR.

*Note: Always logged*

Parameters:
- message (String): The message to be logged as an error.
- mod_name (String): The name of the mod or ModLoader class associated with this log entry.
- only_once (bool): (Optional) If true, the log entry will only be logged once, even if called multiple times. Default is false.

Returns: void

### warning <small>(static)</small>

```gdscript
func warning(message: String, mod_name: String, only_once: bool = false) -> void
```

Logs the message and pushes a warning. Prefixed WARNING.

*Note: Logged with verbosity level at or above warning (-v).*

Parameters:
- message (String): The message to be logged as a warning.
- mod_name (String): The name of the mod or ModLoader class associated with this log entry.
- only_once (bool): (Optional) If true, the log entry will only be logged once, even if called multiple times. Default is false.

Returns: void

### info <small>(static)</small>

```gdscript
func info(message: String, mod_name: String, only_once: bool = false) -> void
```

Logs the message. Prefixed INFO.

*Note: Logged with verbosity level at or above info (-vv).*

Parameters:
- message (String): The message to be logged as an information.
- mod_name (String): The name of the mod or ModLoader class associated with this log entry.
- only_once (bool): (Optional) If true, the log entry will only be logged once, even if called multiple times. Default is false.

Returns: void

### success <small>(static)</small>

```gdscript
func success(message: String, mod_name: String, only_once: bool = false) -> void
```

Logs the message. Prefixed SUCCESS.

*Note: Logged with verbosity level at or above info (-vv).*

Parameters:
- message (String): The message to be logged as a success.
- mod_name (String): The name of the mod or ModLoader class associated with this log entry.
- only_once (bool): (Optional) If true, the log entry will only be logged once, even if called multiple times. Default is false.

Returns: void

### debug <small>(static)</small>

```gdscript
func debug(message: String, mod_name: String, only_once: bool = false) -> void
```

Logs the message. Prefixed DEBUG.

*Note: Logged with verbosity level at or above debug (-vvv).*

Parameters:
- message (String): The message to be logged as a debug.
- mod_name (String): The name of the mod or ModLoader class associated with this log entry.
- only_once (bool): (Optional) If true, the log entry will only be logged once, even if called multiple times. Default is false.

Returns: void

### debug\_json\_print <small>(static)</small>

```gdscript
func debug_json_print(message: String, json_printable, mod_name: String, only_once: bool = false) -> void
```

Logs the message formatted with [method JSON.print]. Prefixed DEBUG.

*Note: Logged with verbosity level at or above debug (-vvv).*

Parameters:
- message (String): The message to be logged as a debug.
- json_printable (Variant): The variable to be formatted and printed using [method JSON.print].
- mod_name (String): The name of the mod or ModLoader class associated with this log entry.
- only_once (bool): (Optional) If true, the log entry will only be logged once, even if called multiple times. Default is false.

Returns: void

### get\_all\_as\_resource <small>(static)</small>

```gdscript
func get_all_as_resource() -> Array
```

Returns an array of log entries as a resource.

Returns:
- Array: An array of log entries represented as resource.

### get\_all\_as\_string <small>(static)</small>

```gdscript
func get_all_as_string() -> Array
```

Returns an array of log entries as a string.

Returns:
- Array: An array of log entries represented as strings.

### get\_by\_mod\_as\_resource <small>(static)</small>

```gdscript
func get_by_mod_as_resource(mod_name: String) -> Array
```

Returns an array of log entries as a resource for a specific mod_name.

Parameters:
- mod_name (String): The name of the mod or ModLoader class associated with the log entries.

Returns:
- Array: An array of log entries represented as resource for the specified mod_name.

### get\_by\_mod\_as\_string <small>(static)</small>

```gdscript
func get_by_mod_as_string(mod_name: String) -> Array
```

Returns an array of log entries as a string for a specific mod_name.

Parameters:
- mod_name (String): The name of the mod or ModLoader class associated with the log entries.

Returns:
- Array: An array of log entries represented as strings for the specified mod_name.

### get\_by\_type\_as\_resource <small>(static)</small>

```gdscript
func get_by_type_as_resource(type: String) -> Array
```

Returns an array of log entries as a resource for a specific type.

Parameters:
- type (String): The log type associated with the log entries.

Returns:
- Array: An array of log entries represented as resource for the specified type.

### get\_by\_type\_as\_string <small>(static)</small>

```gdscript
func get_by_type_as_string(type: String) -> Array
```

Returns an array of log entries as a string for a specific type.

Parameters:
- type (String): The log type associated with the log entries.

Returns:
- Array: An array of log entries represented as strings for the specified type.

### get\_all <small>(static)</small>

```gdscript
func get_all() -> Array
```

Returns an array of all log entries.

Returns:
- Array: An array of all log entries.

### get\_by\_mod <small>(static)</small>

```gdscript
func get_by_mod(mod_name: String) -> Array
```

Returns an array of log entries for a specific mod_name.

Parameters:
- mod_name (String): The name of the mod or ModLoader class associated with the log entries.

Returns:
- Array: An array of log entries for the specified mod_name.

### get\_by\_type <small>(static)</small>

```gdscript
func get_by_type(type: String) -> Array
```

Returns an array of log entries for a specific type.

Parameters:
- type (String): The log type associated with the log entries.

Returns:
- Array: An array of log entries for the specified type.

### get\_all\_entries\_as\_string <small>(static)</small>

```gdscript
func get_all_entries_as_string(log_entries: Array) -> Array
```

Returns an array of log entries represented as strings.

Parameters:
- log_entries (Array): An array of ModLoaderLogEntry Objects.

Returns:
- Array: An array of log entries represented as strings.

## Sub\-classes

### ModLoaderLogEntry

#### Property Descriptions

### mod\_name

```gdscript
var mod_name: String
```

Name of the mod or ModLoader class this entry refers to.

### message

```gdscript
var message: String
```

The message of the log entry.

### type

```gdscript
var type: String
```

The log type, which indicates the verbosity level of this entry.

### time

```gdscript
var time: String
```

The readable format of the time when this log entry was created.
Used for printing in the log file and output.

### time\_stamp

```gdscript
var time_stamp: int
```

The timestamp when this log entry was created.
Used for comparing and sorting log entries by time.

### stack

```gdscript
var stack: Array
```

An array of ModLoaderLogEntry objects.
If the message has been logged before, it is added to the stack.

#### Method Descriptions

### \_init

```gdscript
func _init(_mod_name: String, _message: String, _type: String, _time: String) -> void
```

Initialize a ModLoaderLogEntry object with provided values.

Parameters:
- _mod_name (String): Name of the mod or ModLoader class this entry refers to.
- _message (String): The message of the log entry.
- _type (String): The log type, which indicates the verbosity level of this entry.
- _time (String): The readable format of the time when this log entry was created.

Returns: void

### get\_entry

```gdscript
func get_entry() -> String
```

Get the log entry as a formatted string.

Returns: String

### get\_prefix

```gdscript
func get_prefix() -> String
```

Get the prefix string for the log entry, including the log type and mod name.

Returns: String

### get\_md5

```gdscript
func get_md5() -> String
```

Generate an MD5 hash of the log entry (prefix + message).

Returns: String

### get\_all\_entries

```gdscript
func get_all_entries() -> Array
```

Get all log entries, including the current entry and entries in the stack.

Returns: Array

### ModLoaderLogCompare

#### Method Descriptions

### time <small>(static)</small>

```gdscript
func time(a: ModLoaderLogEntry, b: ModLoaderLogEntry) -> bool
```

Custom sorter that orders logs by time

## Enumerations

### VERBOSITY\_LEVEL

```gdscript
const VERBOSITY_LEVEL: Dictionary = {"DEBUG":3,"ERROR":0,"INFO":2,"WARNING":1}
```

## Constants Descriptions

### LOG\_NAME

```gdscript
const LOG_NAME: String = "ModLoader:Log"
```

### MOD\_LOG\_PATH

```gdscript
const MOD_LOG_PATH: String = "user://logs/modloader.log"
```

Path to the latest log file.