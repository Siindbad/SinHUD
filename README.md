# SinHUD - Enhanced Hud

[**Download SinHUD-v0.7.2.zip**](https://github.com/Siindbad/SinHUD/releases/download/v0.7.2/SinHUD-v0.7.2.zip) · [Release notes](https://github.com/Siindbad/SinHUD/releases/tag/v0.7.2)

**v0.7.2 · SIINDBAD · AI Startup Simulator**

Check available compute, see how long training has left and inspect racks without leaving the floor. SinHUD is an unofficial HUD mod for AI Startup Simulator.

[![Inspect a rack](images/01-rack.png)](images/01-rack.png)

Aim at a rack to check the GPU count, compute and cooling. Here R432 is processing with 84 GPUs. The 95% CU reading at the top left is company-wide. The AI Lab strip shows time remaining in game days and hours.

## Install

SinHUD v0.7.2 works with AI Startup Simulator Beta v2.2.9. If you already have v0.7.2, keep your current DLL. We verified the HUD, resource bars, training strip, rack inspection and building overview in single-player on Windows x64 with MelonLoader v0.7.5. Sleep Anywhere was tested on Beta v2.2.8 and is awaiting a retest on v2.2.9. Multiplayer is unverified.

Download **SinHUD-v0.7.2.zip** from **Releases** on this repository. You will also need [MelonLoader v0.7.5](https://github.com/LavaGang/MelonLoader/releases/tag/v0.7.5).

1. Back up your save. Install MelonLoader v0.7.5 for AI Startup Simulator.
2. Launch the game once. Wait for setup to finish and close the game at the main menu.
3. Extract SinHUD-v0.7.2.zip into a folder in Downloads.
4. In your Steam Library, right-click AI Startup Simulator and choose Manage → Browse local files. Open the Mods folder beside the game executable.
5. Copy only SinHUD.dll directly into Mods. Avoid the separate AppData mods folder.
6. Launch the game, load a save and press F3. The SinHUD settings menu confirms the mod loaded.

## Controls

F1 switches between SinHUD and the original HUD. F2 hides or restores the resource bars and training strip. F3 opens settings.

## Gallery

Screenshots are from development builds. Click any image for a larger view.

### Customize the HUD

[![Customize the HUD](images/02-settings.png)](images/02-settings.png)

Press F3 to open settings. Use Up and Down to select a row, Left and Right to adjust it, then F3 to save and close. Home resets all settings. The arrow keys can also move your character.

### Sleep Anywhere

[![Sleep Anywhere](images/03-sleep.png)](images/03-sleep.png)

After closing, look below the finances panel for the gold sleep reminder. This screenshot shows the default Sleep at home prompt.

Sleep Anywhere is optional and off by default. In single-player, enable it in F3 settings. After closing, stand on foot with empty hands and release Shift, Ctrl and Alt. When “Sleep here” appears, hold X for two seconds to end the day in place. Release early to cancel. This can trigger a save. The shortcut is unavailable if X is already bound in the game.

## Update or remove

Close the game first. To update, replace SinHUD.dll. To uninstall, remove just that DLL. If F3 does nothing, check that MelonLoader finished setup and that the DLL is directly inside the Steam game’s Mods folder.

## Feedback

Report issues with the game version, HUD scale, screen resolution and steps to reproduce. Include a screenshot if something overlaps.

[Changelog](CHANGELOG.txt)
