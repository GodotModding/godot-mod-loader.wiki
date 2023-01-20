To log data to Godot's log, use `ModLoaderUtils.{method}`.

Logging is a native Godot feature. Logs will be displayed in the editor's console, and saved to the *godot.log* file.

## Locations

The *godot.log* file is saved here (where `GAMENAME` is the program's name):

`%appdata%/GAMENAME/logs/godot.log`

ModLoader also saves timestamped logs to this file:

`%appdata%/GAMENAME/logs/mods.log`

For example, Brotato's logs are here:

- `%appdata%/Brotato/logs/godot.log`
- `%appdata%/Brotato/mods.log`

## Verbosity

@todo