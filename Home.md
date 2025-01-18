<p align="center">
  <img src="https://i.imgur.com/OUGbqz4.png" alt="Cool Banner" width="200" />
</p>

# Welcome to the MasVibrate wiki!

### What is it?

MasVibrate’s core philosophy is multi-channel adaptive haptic feedback. Basically, instead of overriding an existing vibration whenever a new one is started, each vibration can be directed to a named “channel.” These channels run independently, letting your game produce background vibrations (e.g., music) while still responding with short bursts for jumps or damage.

 * Delegation: MasVibrate delegates low-level intensity and timing to an internal script (Modules).
 * Validation: All user-configurable settings (like MinIntensity, MaxIntensity) are clamped by a Compressor component.
 * Optionally Split: A Balance mechanism can split intensities between left and right motors. If disabled, you can manually choose which motor to use.