# Using Them
```luau
MasVibrate:Plugin(pluginName, command, ...)
```
 * pluginName (string): The Module's file name in the Plugins folder (e.g. "Character" -> Character.luau).
 * command (string): The function inside that plugin (commonly "Trigger" or "Stop").
 * Additional arguments (...) are passed to the plugin’s function.

# How Plugins Work Internally
```luau
local PluginExample = {}

local Modules = require(script.Parent.Parent.Modules)


function PluginExample:Trigger(pluginData)
    -- This is where your plugin logic goes
end

function PluginExample:Stop()
    -- Use this to cleanup or stop any ongoing effects
end

return PluginExample
```
 * Each plugin returns a table with at least two methods: Trigger(data) and Stop().
 * Trigger typically reads fields (like EventName, Value) from data and calls Modules:Apply(...) on a unique channel.
 * Stop calls Modules:Stop("SomeChannel") to end that plugin’s vibration.


# Official Plugins

## Character Plugin
### Typical Usage
```luau
MasVibrate:Plugin("Character", "Trigger", {
    EventName = "Jump",
    Value = 50,
    MasVibrateSettings = MasVibrate.Settings
})
MasVibrate:Plugin("Character", "Stop")
```
Trigger reads EventName (e.g., "Jump", "Damage", "Fall"), calculates an intensity, then calls Modules:Apply(...) with a channel named "Character".

### When to Use
If you want to produce vibrations based on character events jump, landing, fall or damage without touching the main module’s code.

## Sound Plugin

### Typical Usage
```luau
MasVibrate:Plugin("Sound", "Trigger", {
    Loudness = 0.8,
    MasVibrateSettings = MasVibrate.Settings
})
MasVibrate:Plugin("Sound", "Stop")
``
 * Trigger might take a Loudness or Volume value, then multiply by some Sensitivity to get an intensity.
 * It calls Modules:Apply(intensity, shortDuration, ...) on a channel named "Sound".
 * Stop ends the "Sound" channel’s vibration.

### When to Use
If you want ambient audio or any sound to drive subtle (or strong) vibrations, synchronized to beats or effects.