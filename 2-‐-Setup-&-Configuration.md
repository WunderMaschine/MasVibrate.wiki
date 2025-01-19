# Setup

## Placing
* Location: Place MasVibrate in ReplicatedStorage (or a similar easily accessible spot).
* Folder Structure:

## About the Module

 * MasVibrate.luau: The main interface.
 * Modules: Internal logic handling multi-channel intensities.
 * Compressor: Checks your configuration.
 * Balance: Distributes intensities left/right.
 * Plugins (folder): Optional modules (e.g., Character.lua, Sound.lua).

# Configuration

MasVibrate exposes a Settings table with fields like Enabled, DefaultIntensity, MinIntensity, MaxIntensity, FadeInEnabled, etc. To override them, call:
```luau
MasVibrate:Configure({
    Enabled = true,
    DefaultIntensity = 1.5,
    DefaultDuration = 0.5,
    MinIntensity = 0.1,
    MaxIntensity = 10,
    Balance = {
        Enabled = true,
        Intensity = 1.2,
        Sway = 0.4
    },
    FadeInEnabled = true,
    FadeOutEnabled = true
})
```
 * Enabled: Master switch. If false, no vibrations occur.
 * DefaultIntensity / DefaultDuration: Fallback values if not specified in calls.
 * MinIntensity / MaxIntensity: Bounds for clamping intensities.
 * Balance.Enabled: If true, uses a Sway parameter to split intensities left/right.
 * FadeInEnabled / FadeOutEnabled: If true, FadeIn and FadeOut calls have effect.