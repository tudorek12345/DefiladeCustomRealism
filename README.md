# Defilade Custom Realism

**Command 2.0** is an unofficial Windows mod for [Defilade by RBGames](https://store.steampowered.com/app/5246700/Defilade/). Watch two armies fight for river crossings, switch to a soldier's view, or open a command panel inside the battle to change the forces and rules.

[**Download release.zip**](https://github.com/tudorek12345/DefiladeCustomRealism/releases/download/v2.0.0/release.zip)  ·  [Installation and controls](MANUAL.md)  ·  [Full gallery](GALLERY.md)  ·  [**Join the Discord community**](https://discord.gg/ufXqPcVdVj)

![Operation Sunfall under fire, with smoke rising above armored vehicles and five objectives across the lower HUD](images/sunfall.png)
*Operation Sunfall, live in the custom build. The director follows the fighting as Blue and Rebels compete for five checkpoints.*

> **Windows x64 • Single-player Sandbox • Defilade v0.1.261**
>
> This preview needs a separate, unmodified Steam installation of the matching game build. The ZIP contains the mod, launcher, scenarios and manual. The original game is sold separately. Battles can contain flashing lights, loud explosions and graphic effects.

## First battle

1. Download **release.zip** from [Releases](https://github.com/tudorek12345/DefiladeCustomRealism/releases/tag/v2.0.0). Extract it into a new writable folder outside the game. Allow at least 8 GB of free space.
2. Run **Defilade Launcher.exe** and select your original **Defilade.exe**. Approve setup to build a separate local game folder. The .NET desktop runtime is included.
3. Keep **Native 3D** selected. Choose **Browse maps & saves → Operation Sunfall → Watch + support → Watch**. Leave **Start paused** off.
4. Press **Insert** to open Command, **F9** to toggle the director or **F10** to stop automatic orders. For a smaller match, try **Iron Tempest / Flashpoint**.

## Blast effects and fallout

| Detonation | Rising cloud |
| --- | --- |
| ![Bright fireball and expanding debris over Dusk Offensive](images/dusk-eruption.jpg) | ![Mushroom cloud above the second impact site](images/dusk-cloud.jpg) |

*Two frames from the Dusk Offensive scenario. These earlier game captures show the explosion sequence. The Riverline test below isolates the mod's additional blast and fallout effects.*

![Custom explosion test at River Bend with an expanding dust ring, the contamination perimeter and a 165-second field timer](images/riverline.png)

An extra pressure wave can damage nearby structures and disturb the terrain. Tracers, fragments, impact smoke, ground scars and an expanding dust ring make hits easier to follow. A confirmed nuclear burst also changes the battle.

- **Exposure** updates every two battle seconds for infantry inside the shrinking field. Shelters reduce exposure. A contaminated checkpoint stops scoring.
- **Standard fallout** lasts up to 165 battle seconds. **Drifting fallout** can last 420 seconds. Up to four fields can overlap.
- **Nuclear Winter** adds shelters, evacuation orders, alarms and a colder atmosphere. Conventional support is the default. The separate demonstration launch is visual only.

## Command from inside the game

| Desktop Command Center | Live Command panel |
| --- | --- |
| [![Desktop launcher with scenario and graphics defaults](images/launcher.png)](images/launcher.png) | [![In-game Command panel with two active sides and formation controls](images/menu.png)](images/menu.png) |

**Deploy and edit.** Search 87 catalog entries, including faction variants and reserves. Assign favorites and six quick slots. Choose the receiving side, Blue, Red or Rebel equipment, quantity and formation. Mirror an order or rotate a placement preview on the map. A match has two active armies.

**Control each side.** Adjust training, aggression, reaction, sight, accuracy and movement. Issue attack, hold, rally or regroup orders. Turn on replacement waves, reserve balancing, medic dispatch and periodic resupply. The game handles pathfinding, treatment and carrying.

**Change the battlefield.** Place bunkers, towers, blast walls, barriers, trenches, sandbags, roadblocks, supply depots, capture zones and shelters. Inspect, repair or remove owned structures. Custom defenses affect blast protection and exposure. Physical barriers and bridge crossings use the game's construction tools and bridge vehicles.

**Save the action.** The library includes a save manager, setup editor, map generation workflow, illustrated briefings and seven archived checkpoints. Command saves create a fresh game slot and a companion file for structures, active flights, fields and objectives. See [Save and resume](MANUAL.md#5-save-resume-and-remove) before moving a save.

## Aircraft, missiles and ships

| Strike aircraft | Air defense | Carrier |
| --- | --- | --- |
| ![Custom F-35 model](images/fighter.png) | ![SAM battery and radar on the test range](images/battery.png) | ![Carrier and deck aircraft on the test range](images/carrier.png) |

*Godot model previews. The [gallery](GALLERY.md) also shows the silo, armor, bunker and camera tests.*

Airfields and carriers launch F-35 sorties, bombers and drones. Helipads can launch drones. Silos and launch platforms add missile orders. Radar supports SAM and point-defense batteries that intercept incoming **Command** threats. The base game's airstrike and fighter cards keep their own rules.

On maps with enough open water, destroyers and carriers work as stationary support platforms. Launch sites have ownership, health, reload times and conventional auto-fire settings.

## Watch a battle

| UAV | Night vision |
| --- | --- |
| ![UAV tracking a Blue artillery unit above the desert](images/uav.png) | ![The same desert deployment through the green night-vision filter](images/night.png) |

The director moves among firefights, vehicles, aircraft and major impacts. Pick a unit with **Ctrl + Shift + J**. Cycle helmet, shoulder, orbit, UAV, ground and aerial views with **F6**. **F5** cycles thermal views. Green night vision is a separate Camera option.

Bookmarks, highlights, a clean HUD and impact slow motion help you follow the next event. Spectator Studio can reconstruct compatible recordings for review. The enhanced audio mix brings forward speech, briefly lowers effects during extra lines and adds twelve original soldier calls.

## Scenario library

| Scenario | Opening forces | What to watch |
| --- | ---: | --- |
| Operation Sunfall | 337 deployed | Two rivers, six bridges and a five-point desert battle. The 328 ordered units include formations that bring nine extra riders. |
| Iron Tempest / Flashpoint | 120 | Matched armies, paired air support and a gunship on each side. |
| Frontline / Riverline | 224 | Two equal sides compete for West Gate, River Bend and East Orchard. |
| Iron Tempest / Performance | 304 | A smaller formation on Olske with a stronger Blue side. |
| Operation Narrow Margin | 522 | A campaign over supply routes, a rail yard and river crossings. |
| Dusk Offensive | 826 | A push through four trench lines under air and missile fire. |
| Operation Iron Tempest | 1,000 | A US-led Blue offensive against three fortified lines across the river. |
| Bucha · March 2022 | 57 | A historically themed scenario with abstract deployments and separate combat and withdrawal openings. It does not reconstruct individual events or victims. |

### Modes and presets

The 13 modes apply new rules to the current terrain. **Sandbox** keeps ordinary controls.

| Style | Modes |
| --- | --- |
| Reinforcements and pressure | World War, Iron Tempest II, Last Stand, Desert Storm |
| Objectives and attrition | King of the Hill, Realistic Warfare, Battle Royale |
| Special conditions | Air Superiority, Naval Warfare, Nuclear Winter |
| Experiment or spectate | God Mode, Chaos Generator, Movie Mode |

Nine army presets cover infantry, mechanized forces, helicopter assaults, Rebel convoys, air defense, armor, balanced opponents, random combined forces and continuous waves. Environment controls include darkness, wind and haze, time scaling, blast strength, wreck removal, debris cleanup and meteor showers.

## Compatibility and performance

Five profiles adjust rendering and effects. The deployment queue slows under load. A 60-second Sunfall sample on a Radeon RX 9060 XT averaged **12.4 FPS** with the director running and 337 units at the opening. Frame rate varies with the simulation and camera. Try Flashpoint first on slower systems.

Helmet views estimate facing from tracked positions. Fallback tank meshes have fixed turrets and tracks. Custom cover does not change native navigation. The mod targets offline play. The packaged launcher passed 154 checks after extraction and the setup logic passed 16 synthetic tests. A clean Steam installation on a second PC remains unverified.

## How it was made

| Tool | Role |
| --- | --- |
| Godot 4, GDScript and C++ GDExtension | Native menu, cameras, simulation rules, generated 3D meshes, shaders and effects |
| [Sentry Godot SDK 2.4.0](https://github.com/getsentry/sentry-godot/tree/2.4.0) and godot-cpp | Local Windows extension build with additional scene registration. Standard SDK initialization remains enabled. |
| C#, [.NET 10](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) and WPF | Launcher, setup, save management, scenario editing and Spectator Studio |
| PowerShell, Python, SCons and GitHub CLI | Build automation, packaging, verification and publishing |
| OpenAI Codex, Image Gen and Sound | Development assistance, launcher illustration and additional fictional soldier voice lines |
| TinyFish Research and [Tabler Icons](https://tabler.io/icons) | Source and attribution checks, plus MIT-licensed interface icons |

Defilade belongs to RBGames. This community project is independent. The repository hosts the showcase and manual. The compiled mod is available under **Releases**, with dependency notices inside the ZIP.

**[Join the Discord community](https://discord.gg/ufXqPcVdVj)** to share a scenario, post a battle capture or report a bug. Include the game version, mod version and scenario when reporting a problem.