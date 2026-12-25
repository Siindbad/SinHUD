![SinHUD - Enhanced Hud for AI Startup Simulator, by SIINDBAD](images/sinhud.png)

# SinHUD - Enhanced Hud

[**Download the latest release**](https://github.com/Siindbad/SinHUD/releases/latest) · [Installation](#install) · [Controls](#controls) · [Steam guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3863053523) · [Changelog](CHANGELOG.txt)

See which Kyles are working, what needs restocking and how long training has left without walking back to a computer. SinHUD is an unofficial HUD mod for **AI Startup Simulator**.

Tested in single-player on **Beta 2.2.9** with Windows x64 and [MelonLoader 0.7.5](https://github.com/LavaGang/MelonLoader/releases/tag/v0.7.5). Other game versions and multiplayer are unverified. Operations and Sleep Anywhere are single-player features.

## Make the HUD your own

Press **F3** and choose **Edit layout**. Drag a card to move it, scroll to resize it, or use the arrow keys for fine adjustments. Cyan outlines the selected card. Nearby edges snap into alignment.

[![Full layout editor with the location card selected and the editing toolbar at the bottom](images/editor.png)](images/editor.png)

*The editor uses sample data so you can place inactive cards. Click the image for a full-size view.*

Move training away from the left column or put shelf alerts where you like. **Reset** returns the selected group to automatic placement. **Reset all** restores the layout. **Cancel** undoes this editing session. **Save and close** keeps your changes.

## During the workday

[![Daily totals, active Kyle jobs, empty shelves, the parked vehicle and the sleep shortcut](images/field-guide.png)](images/field-guide.png)

- **F4** shows today's revenue, customers, requests and completions. Working Kyles have a separate card with their job, location and battery. It clears when everyone finishes.
- **Stock** lists empty shelf slots by product until you restock. F4 leaves that list alone.
- **Vehicles** show speed and fuel while driving. On foot, look under the minimap for distance and direction. With multiple vehicles, drive one to select it.
- **AI Lab** shows the current epoch, progress and remaining game time. Check free CU, VRAM, power and hall temperature alongside it.
- **Alerts** cover mail, deliveries, research, commissions, cooling and more. Choose what appears in F3.

### Inspect equipment

[![Rack cooling, compute and GPUs beside the Self-Service session readout](images/inspection.png)](images/inspection.png)

Aim at a rack to check its GPUs, compute and cooling. At a Self-Service station, **Session** covers upload, processing and download together. That percentage can differ from the processing step on the monitor.

### Sleep Anywhere

Optional and **off by default**. Enable **F3 → Gameplay → Sleep anywhere** in single-player. After closing, stand on foot with empty hands and release Shift, Ctrl and Alt. When **Sleep here** appears, hold **X** for two seconds to start the next day where you stood. Release early to cancel. This can trigger a save. The shortcut is unavailable if the game already uses X.

## Install

**Updating?** Close the game and replace the existing `SinHUD.dll`. Keep only one copy.

1. Back up your save. Install [MelonLoader 0.7.5](https://github.com/LavaGang/MelonLoader/releases/tag/v0.7.5) for AI Startup Simulator.
2. Launch the game once. Let setup finish, then close the game at the main menu.
3. Open [Releases](https://github.com/Siindbad/SinHUD/releases/latest). Under **Assets**, download the **SinHUD** ZIP. GitHub's automatic source archives contain the showcase and documentation only.
4. Extract the ZIP. In your Steam Library, right-click **AI Startup Simulator** and choose **Manage → Browse local files**.
5. Copy **only `SinHUD.dll`** into the **Mods** folder beside `AI Startup Simulator.exe`. The separate AppData mods folder won't load this DLL.
6. Load a save and press **F3** to check that SinHUD is running.

To uninstall, close the game and remove only `SinHUD.dll` from that folder.

## Controls

| Default | Action |
| --- | --- |
| **F1** | Switch between SinHUD and the original HUD |
| **F2** | Toggle extras, including training, resources and operations |
| **F3** | Open settings or save and close |
| **F4** | Show or hide the daily summary |
| **Hold X** | Sleep in place for the night when prompted |
| **Esc** | Cancel layout edits or discard settings changes |

<details>
<summary><b>Settings, keyboard controls and 30 language options</b></summary>

[![F3 settings with language, scale, opacity and panel fades](images/settings.png)](images/settings.png)

This settings screenshot is from v0.10.0. Under **General**, **Language → Auto** follows the game. Change it to override SinHUD labels. Game-supplied text stays in the game's language. Short localized hints replace longer English help in other languages.

Use **Shortcuts** to reassign F1, F2 and F4. F3 stays reserved. In the editor, Page Up and Page Down select cards, minus and equals resize, and arrows move the selection. The game clock continues while settings are open.

Arabic, Brazilian Portuguese, Bulgarian, Czech, Danish, Dutch, English, Finnish, French, German, Greek, Hungarian, Indonesian, Italian, Japanese, Korean, Norwegian, Polish, Portuguese (Portugal), Romanian, Russian, Simplified Chinese, Spanish (Spain), Spanish (Latin America), Swedish, Thai, Traditional Chinese, Turkish, Ukrainian and Vietnamese.

</details>

## Feedback

[Report a bug or suggest a feature](https://github.com/Siindbad/SinHUD/issues) or [join the Steam discussion](https://steamcommunity.com/app/5178270/discussions/0/613216824214013537/). For layout issues, include a screenshot, resolution, HUD scale, language and both version numbers.
