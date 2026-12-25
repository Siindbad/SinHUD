# SinHUD - Enhanced Hud

[**Download SinHUD-v0.8.1.zip**](https://github.com/Siindbad/SinHUD/releases/download/v0.8.1/SinHUD-v0.8.1.zip) · [Release notes](https://github.com/Siindbad/SinHUD/releases/tag/v0.8.1)

**v0.8.1 · SIINDBAD · AI Startup Simulator**

Check available compute, see how long training has left and inspect racks without leaving the floor. SinHUD is an unofficial HUD mod for AI Startup Simulator.

[![Inspect a rack](images/01-rack.png)](images/01-rack.png)

Aim at a rack to check the GPU count, compute and cooling. Here R432 is processing with 84 GPUs. The 95% CU reading at the top left is company-wide. The AI Lab strip shows time remaining in game days and hours.

## Install

SinHUD v0.8.1 supports 30 languages and regional variants. Tested in single-player on AI Startup Simulator Beta v2.2.9 with Windows x64 and MelonLoader v0.7.5. Multiplayer is unverified.

Already using SinHUD? Close the game and replace your old SinHUD.dll with the one from the new ZIP. Keep only one copy.

Download **SinHUD-v0.8.1.zip** from **Releases** on this repository. You will also need [MelonLoader v0.7.5](https://github.com/LavaGang/MelonLoader/releases/tag/v0.7.5).

1. Back up your save. Install MelonLoader v0.7.5 for AI Startup Simulator.
2. Launch the game once. Wait for setup to finish and close the game at the main menu.
3. Extract SinHUD-v0.8.1.zip into a folder in Downloads.
4. In your Steam Library, right-click AI Startup Simulator and choose Manage → Browse local files. Open the Mods folder beside the game executable.
5. Copy only SinHUD.dll directly into Mods. Avoid the separate AppData mods folder.
6. Launch the game, load a save and press F3. The SinHUD settings menu confirms the mod loaded.

## Controls

F1 switches between SinHUD and the original HUD. F2 hides or restores the resource bars and training strip. F3 opens settings.

## Language settings

Press F3 and select Language at the bottom of the menu. Auto follows the game by default. Use Left or Right to choose a different language for SinHUD, then press F3 to save. Text supplied by the game stays in the game’s language.

Arabic, Brazilian Portuguese, Bulgarian, Czech, Danish, Dutch, English, Finnish, French, German, Greek, Hungarian, Indonesian, Italian, Japanese, Korean, Norwegian, Polish, Portuguese (Portugal), Romanian, Russian, Simplified Chinese, Spanish (Spain), Spanish (Latin America), Swedish, Thai, Traditional Chinese, Turkish, Ukrainian and Vietnamese.

All translations are built into SinHUD.dll. If a character is missing from the game fonts, SinHUD tries installed Windows fonts.

## Gallery

Screenshots are from earlier builds. The Language row was added after the settings screenshot. Click any image for a larger view.

### Inspect a Self-Service station

[![Inspect a Self-Service station](images/04-self-service.png)](images/04-self-service.png)

Aim at an occupied workstation to see the active model, task, allocated compute and session progress. Here OmniVision_V7 is using 555 CU for a Vision task. The monitor shows 20% for processing, while Session shows 27% for the full job, including upload, processing and download.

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