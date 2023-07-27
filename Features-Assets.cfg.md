Allows you to load the external resources.

## Configuration

All features are **turned on by default**. To change them you need to edit the [[configuration file|Features/Configuration]].

```
[Assets]

## Overwrite the supported resources from the ModsDirectory.
# Setting type: Boolean
# Default value: true
ModsEnabled = true

## Enables tracking of changes in the ModsDirectory, allowing to load some kind of updated files without restarting the game.
# Setting type: Boolean
# Default value: true
WatchingEnabled = true

## Directory from which the supported resources will be loaded.
# Setting type: String
# Default value: %StreamingAssets%/Mods
# Acceptable values: absolute or relative path to the EXISTING directory. Placeholders: %StreamingAssets%, %DataPath%, %PersistentDataPath%, %TemporaryCachePath%
ModsDirectory = %StreamingAssets%/Mods
```