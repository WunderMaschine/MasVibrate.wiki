# Triggering
```luau
MasVibrate:Vibrate(intensity, duration, motorChoice, channelName)
```
 * intensity (number): Requested vibration strength. Clamped by MinIntensity / MaxIntensity (0.1 & 10 in default).
 * duration (number): How long (in seconds) the vibration should last.
 * motorChoice (string, optional): "small", "large", or "both". If omitted, it defaults to "both".
 * channelName (string, optional): A unique identifier (like "Sound", "Character", etc.). If omitted, it uses the default channel.

## Behavior
 * Each call spawns or resets a vibration on the specified channel. If you call Vibrate on the same channel repeatedly, the most recent call overrides the previous one’s duration and intensity.
 * Different channels don’t override each other.

# Stopping
```luau
MasVibrate:Stop(channelName)
```
 * channelName (string, optional): The channel to stop. If omitted, the default channel is stopped.
 * Stopping a channel immediately ends its vibration. If multiple channels are active, the other channels remain unaffected.
 * To stop all channels, call Stop for each individually (yeah, I'll probably add StopAll).

# FadeIn / FadeOut

## FadeIn
```luau
MasVibrate:FadeIn(intensity, duration, motorChoice, channelName)
```
 * Requires FadeInEnabled = true in settings.
 * Conceptually ramps up from zero to intensity over duration seconds (though the default module logic might just do a standard “apply” if no advanced fade logic is implemented in Modules).

## FadeOut
```luau
MasVibrate:FadeOut(duration, channelName)
```
 * Requires FadeOutEnabled = true.
 * After duration seconds, the specified channel is stopped.
 * Works like a delayed stop call, though additional interpolation logic can be added in Modules if you want a true “gradient fade”.

# CustomVibration & PatternVibration

## CustomVibration
```luau
MasVibrate:CustomVibration(pattern, customData, motorChoice, channelName)
```
 * pattern (string): A label or key, potentially used by your extended logic.
 * customData (table): Arbitrary data.
 * If not extended, it simply uses your DefaultIntensity and DefaultDuration, calling Modules:Apply(...).
 * Usually, you’d build specialized timing or wave patterns into the Modules or a plugin that reads these values.

## PatternVibration
```luau
MasVibrate:PatternVibration(pattern, speed, motorChoice, channelName)
```
 * Similar to CustomVibration, but includes a speed parameter.
 * By default, also uses DefaultIntensity/DefaultDuration.
 * The concept is that you might pass “BurstPattern,” “WavePattern,” or “PulsePattern,” then interpret that in your extended code.