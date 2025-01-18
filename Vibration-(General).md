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
 * To stop all channels, call Stop for each individually (yeah I'll add StopAll).