* Channel Names: Use meaningful channels like "Character", "Sound", "UI" etc. so you can easily stop or modify them separately.

 * Balance: If you set Balance.Enabled = false, you can manually specify "small" or "large" with motorChoice. Otherwise, Sway might override that distribution.

 * Fade: The basic fade calls only handle scheduling (e.g. “stop after X seconds”) unless you customize the Modules script for a smoother ramp.

 * Plugins: Keep complex logic out of the main module. This architecture helps you easily isolate features & events.

 * Join my [**Discord Server**](https://discord.gg/9eT6MpxgX6) for more tips, support, and plugins.