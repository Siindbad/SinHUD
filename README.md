[![SinHUD • Enhanced HUD for AI Startup Simulator by SIINDBAD](images/banner.png)](images/banner.png)

[**Choose your download**](#downloads) · [Install](#install) · [Controls](#controls) · [Steam guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3863053523) · [Support](#support)

**SinHUD** is an unofficial HUD for **AI Startup Simulator**. Check how much VRAM you have left, see when a commission ends and catch empty shelves while you work.

## Downloads

Choose the row that matches your game in Steam. Open the release and download the named ZIP under **Assets**. The source archives contain the showcase and documentation only.

| Steam branch | SinHUD release | ZIP |
| --- | --- | --- |
| Stable 2.2.9 | [v0.15.29](https://github.com/Siindbad/SinHUD/releases/tag/v0.15.29) | `SinHUD-v0.15.29-Stable-v2.2.9.zip` |
| Beta 2.2.10 | [v0.15.36 Hotfix](https://github.com/Siindbad/SinHUD/releases/tag/v0.15.36) | `SinHUD-v0.15.36-Beta-v2.2.10.zip` |

Windows x64 · MelonLoader 0.7.5 · Single-player

**Already using v0.15.34 or v0.15.35 on Beta?** Open **F3 → Updates → Check now** to find v0.15.36. Close the game and replace your existing `SinHUD.dll`. Keep just one copy.

## F4 · Your business at a glance

Press **F4** to cycle through **Overview → Income → Expenses → Resources → AI Services**. On AI Services, keep pressing **F4** to see each enabled plan. Press it again after the last plan to close the report.

[![F4 cycles through five business pages and returns to the compact HUD](images/SinHUD-F4.gif)](images/SinHUD-F4.gif)

*These previews use sample readings. The lists beside the cards are visual guides. Select any image to enlarge it.*

**Resources** shows how much CU and VRAM each workload uses. Match the colored segments to the rows below the bars. Dark gray shows free capacity, red marks offline capacity and amber shows capacity lost to limited cooling.

**AI Services** shows subscribers, daily subscription revenue and scaling for each plan. Free also shows whether ads are on. Shared CU and VRAM cover all plans. Orange highlights the affected reading. Check **Plan limit** for users above the cap, **Scaling blocked** for a scaling issue, or **Shared shortfall** for missing resources across plans.

The local power row appears with F4 closed and on **Resources**. Power and cooling alerts follow your Alerts setting on every page.

## Around the facility

| Facility overview | Rack inspector |
| --- | --- |
| [![Building, hall temperature, CU, VRAM and power](images/SinHUD-Facility.png)](images/SinHUD-Facility.png) | [![Empty, partially filled, full and processing racks](images/SinHUD-Racks.gif)](images/SinHUD-Racks.gif) |
| Check the hall temperature and available capacity as you move between buildings. | Aim at a rack to see its hardware, cooling and free bays. |

| AI Lab | Commissions |
| --- | --- |
| [![Training pauses, resumes and finishes](images/SinHUD-Training.gif)](images/SinHUD-Training.gif) | [![Commissions with separate CV, IMG and LLM progress columns](images/SinHUD-Commissions.gif)](images/SinHUD-Commissions.gif) |
| Follow the epoch and ETA. Paused training shows **Waiting for CU/VRAM**. Review the finished model in AI Lab. | Each job shows its grade and type beside its name. Compare the service target with the share served, or check a calculation’s ETA. Both active jobs stay visible together. |

**Project commissions** show all roles at once. In the preview, \`Roles 1 | 3\` means one of three roles has finished. CV is complete at 100%, IMG is at 32% and LLM is at 18%. The bottom bar tracks the whole project.

Cyan labels show assigned roles, mint means complete and amber means a model is missing. A white dash means progress is unavailable.

*Training is sped up. The commission preview shows different combinations of active jobs.*

## During the workday

| Kyle operations | Self-Service |
| --- | --- |
| [![Active workers, tasks, locations and battery levels](images/SinHUD-Kyle.png)](images/SinHUD-Kyle.png) | [![Model, allocated resources and session progress](images/SinHUD-Self-Service.png)](images/SinHUD-Self-Service.png) |
| See where each Kyle is working. The card clears when everyone finishes. | Session progress includes upload, processing and download. |

| Notifications | Vehicle |
| --- | --- |
| [![Mail, active employee restockers and the optional sleep shortcut](images/SinHUD-Notifications.gif)](images/SinHUD-Notifications.gif) | [![Square minimap with a north marker, parked vehicle locator and driving strip](images/SinHUD-Vehicle.png)](images/SinHUD-Vehicle.png) |
| See empty shelves and what each employee restocker is doing. Idle staff disappear. Kyle stays in Operations. | The parked locator joins the square minimap at its default size and position. Move or resize it to separate the two. |

*The notification and settings animations show Stable v0.15.29 controls. See the [Beta changes](#beta-changes) for Model Vault folders, Morning safeguard, the sleep picker and the update checker.*

## F3 · Make it yours

Choose which cards appear, change their size and adjust background opacity. **Edit layout** lets you drag individual cards and scroll to resize them. The game clock keeps running while settings are open.

[![All ten settings categories, including the game version and Steam branch on Updates](images/SinHUD-F3.gif)](images/SinHUD-F3.gif)

- **General** offers 30 languages. Auto follows your game language.
- **Vehicle** lets you turn off **Square minimap** to restore the circular map. The setting carries over your previous minimap tint preference.
- **Gameplay** includes Sleep Anywhere. It starts off disabled. Enable it in single-player, then follow the controls for your branch below.
- **Updates** shows your game version and Steam branch alongside the installed SinHUD version. Look here when reporting a compatibility issue. If Steam is unavailable, reopen the page once it reconnects.
- With automatic checks enabled, SinHUD checks GitHub every six hours. Stable v0.15.29 checks the latest regular release. Downloads and installation are manual.

### Beta changes

#### Model Vault Manager · v0.15.41

Open **AI Lab → Model Vault**. Click **Move** on a model, then choose a folder. Open the folder to see its models. The back arrow and **Model Vault** both return you to the unassigned models. To move a model back, choose **Move → Move to main vault**.

[![Move Fusion B into AI Services, see the count increase and open the folder](images/SinHUD-Model-Vault.gif)](images/SinHUD-Model-Vault.gif)

*Illustrated walkthrough with sample models. Folder counts follow the active field filter.*

Use **New folder** to choose a name and color. Open a folder and click **Edit folder** to rename, recolor or delete it. Deleting a folder keeps your models. Folders only organize the vault and have no effect on deployment or automatic model selection.

**F3 → Gameplay → Model Vault folders** is on by default. Turning it off restores the original list and keeps your folders. Assignments are stored locally for this save slot and company name on this PC.

#### Morning safeguard · v0.15.41

Prefer to open the store yourself and skip the daily report? When both automatic opening and the daily report are off, the clock can run while the store stays closed. Turn on **F3 → Gameplay → Morning safeguard** to pause at **08:00**. Press **X** at the green **Open Store** prompt to open up and resume time.

This single-player option is off by default. If either game setting is on, the game handles your morning as usual. You can leave Sleep Anywhere off. When you use the X sleep picker, its own **Pause at 08:00** switch still applies.

#### Updates and Sleep Anywhere

**F3 → Updates** checks the [compatibility list](compatibility.json) for your branch, game version and Steam build. **View release** opens the matching GitHub page. **Compatibility pending** means there’s no verified match yet. Check again after the new build has been tested.

[![Example of the Beta Updates panel in v0.15.35](images/SinHUD-Beta-Updates.png)](images/SinHUD-Beta-Updates.png)

**Sleep Anywhere** is optional and off by default. Enable it under **F3 → Gameplay**. Stand on foot with empty hands and press **X** once. Choose **1**, **3** or **6 hours**, or **Until morning**. Press **Esc** to cancel. Ending the day can trigger a save.

**Pause at 08:00** is experimental and only applies to **Until morning**. Press **X** at **Open Store** to open the store and resume time. If the game refuses, press **X** again at **Resume time**.

**Restoring a sleep picker pause** · Save while **Open Store** is visible and reload that same save on this PC to restore the 08:00 pause. Keep both options enabled. SinHUD keeps a separate local record, so saves made before v0.15.36 won’t restore the pause.

[![Beta sleep picker showing Pause at 08:00, Until morning and the green Open Store prompt](images/SinHUD-Sleep-Picker.gif)](images/SinHUD-Sleep-Picker.gif)

*Beta 2.2.10 preview with sample times. The animation shows a successful store opening.*

## Edit your layout

Open **F3 → Edit layout**. Drag a card until the cyan guides line up, then scroll over it to resize in 5% steps. Green outlines the card under your pointer. Cyan marks the selection.

[![Move and resize the training strip and Mail with alignment guides](images/SinHUD-Layout.gif)](images/SinHUD-Layout.gif)

*Editor close-up with sample cards. The training strip moves to the right and grows to 120%. Mail moves below Overview and shrinks to 80%.*

Choose **Save and close** to keep your layout, or **Cancel** to undo this editing session.

## Install

1. Back up your save and install [MelonLoader 0.7.5](https://github.com/LavaGang/MelonLoader/releases/tag/v0.7.5). Launch the game once, let setup finish and close the game.
2. Extract the ZIP for your [Steam branch](#downloads).
3. In Steam, right-click **AI Startup Simulator** and choose **Manage → Browse local files**.
4. Copy only `SinHUD.dll` into the `Mods` folder beside `AI Startup Simulator.exe`. Keep one copy.
5. Load your save and press **F3** to open settings.

To uninstall, close the game and remove `SinHUD.dll`. Multiplayer and other game versions are unverified.

## Controls

| Default key | Action |
| --- | --- |
| **F1** | Switch between SinHUD and the original HUD |
| **F2** | Show or hide extra panels |
| **F3** | Open settings or save and close |
| **F4** | Cycle through reports and enabled AI Services plans, then close |
| **PgUp / PgDn** | Change settings categories or select a layout card |
| **Esc** | Close an open dropdown or cancel edits |
| **Hold X** on Stable | Hold for two seconds when prompted to sleep in place |
| **Press X** on Beta | Open the sleep picker or act on the morning prompt |

Reassign F1, F2 and F4 under **Shortcuts**. F3 stays reserved for settings.

## Support

Open **F3 → Support** to visit [GitHub Issues](https://github.com/Siindbad/SinHUD/issues) or the [Steam discussion](https://steamcommunity.com/app/5178270/discussions/0/613216824214013537/) in your browser. Both are public. SinHUD no longer submits reports in-game.

[![F3 Support with diagnostic logging off and links to GitHub Issues and Steam](images/SinHUD-Support.png)](images/SinHUD-Support.png)

Tell us what happened, what you expected and how to reproduce it. Include your game and SinHUD versions. For layout problems, a screenshot, resolution, HUD scale and language help too.

**Diagnostic logging** is off by default. For extra troubleshooting detail, turn it on under **F3 → Support**, save, reproduce the problem and turn it off again. The log stays in \`MelonLoader/Latest.log\` inside the game folder. Check any excerpts for personal information before sharing them.
