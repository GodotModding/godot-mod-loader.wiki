
To log data to Godot's log, use `ModLoaderUtils.{method}`.

Logging is a native Godot feature. Logs will be displayed in the editor's console, and saved to the *godot.log* file.

## Log Files

The *godot.log* file is saved here (where `GAMENAME` is the program's name):

`%appdata%/GAMENAME/logs/godot.log`

ModLoader also saves timestamped logs to this file:

`%appdata%/GAMENAME/logs/mods.log`

For example, Brotato's logs are here:

- `%appdata%/Brotato/logs/godot.log`
- `%appdata%/Brotato/mods.log`

## Verbosity

ModLoader only logs errors by default, so logging for other levels of verbosity needs to be enabled.

Log verbosity levels are enabled with CLI args. Each level of verbosity includes the previous levels (eg. logging DEBUG will also log INFO and WARNING)

### CLI Args

Enabling a higher verbosity logging level will enable all logging for the level(s) below it.

| Arg    | Level   |
| ------ | ------- |
| `-vvv` | Debug   |
| `-vv`  | Info    |
| `-v`   | Warning |
| *na*   | Error *(always enabled)* |

### Editor

When running in the editor, ModLoader always logs everything (ie. up to the "DEBUG" level).

ModLoader also uses `assert` in a few places, eg. when validating that your mods have the correct files in the right places. This will trigger a fatal error if the validation fails, and the error will be shown in the editor console. This may seem inconvenient, but it's a great way to get immediate feedback when you mod is, for example, missing a mandatory file, without needing to identify and debug the issue yourself.

Fatal crashes triggered by `assert` will **only happen in the editor**. If you're testing/playing mods outside of it, the game will continue running as usual.

## Methods

### Arguments

All methods take arguments like this:

`ModLoaderUtils.METHOD(message: String, mod_name: String)`

The only exception is `log_debug_json_print`, which takes arguments like this, where `json_printable` is an object that can be printed as JSON:

`ModLoaderUtils.log_debug_json_print(message: String, json_printable, mod_name: String)`

### List

All methods take the form of `ModLoaderUtils.METHOD`, eg. `ModLoaderUtils.log_info`.

| Method        | Level   | Prefix         | Description |
| ------------- | ------- | -------------- | ----------- |
| `log_fatal`   | Error   | `FATAL-ERROR`  | Logs the error in red and a stack trace.<br>Stops the execution in editor |
| `log_error`   | Error   | `ERROR`        | Logs the message and pushes an error. |
| `log_warning` | Warning | `WARNING`      | Logs the message and pushes a warning. |
| `log_info`    | Info    | `INFO`         | Logs the message. |
| `log_success` | Info    | `SUCCESS`      | Logs the message. |
| `log_debug`   | Debug   | `DEBUG`        | Logs the message. |
| `log_debug_json_print` | Debug | `DEBUG` | Logs the message formatted with [method JSON.print]. |
