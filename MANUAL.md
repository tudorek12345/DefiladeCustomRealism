# Defilade Custom Realism
## Command 2.0.0 • Windows x64 • Player manual

Community and bug reports — https://discord.gg/ufXqPcVdVj
Project and updates — https://github.com/tudorek12345/DefiladeCustomRealism

This unofficial single-player mod requires a separate, unmodified Steam installation of Defilade for Windows, game build v0.1.261. Check the version on the game screen before downloading. The launcher includes its .NET 10 Desktop runtime. Save at least 8 GB of free space for the extracted mod and its private game folder.

The simulation can show bright flashes, graphic battlefield injuries and loud explosions. Adjust Graphic effects, Nuclear effects and sound before starting. Some effects are part of the base game.

## 1. Install

1. Install Defilade through Steam. Launch it once, reach its main menu and close the game. Keep Steam running.
2. Download release.zip from the project's Releases page. Use Extract All into a new writable folder outside the game directory, such as a folder under Documents. Keep the whole folder together.
3. Double-click Defilade Launcher.exe. The launcher is an unsigned community build. You can compare the ZIP's SHA-256 with the checksum published alongside it.
4. In the file picker, select the original Defilade.exe. In Steam, open the game's Manage menu and choose Browse local files to locate it. Use the folder that also contains Defilade.pck. Cancel opens the launcher in browse mode.
5. Approve the local copy. Setup copies the game data into Native/Game in the mod folder, checks the executable and pack against v0.1.261 and installs Command in that private copy. It leaves the original game folder intact. Keep the launcher open during copying.
6. In Command Center, look for Native 3D selected. Choose Installation and then Verify files. You can make a desktop shortcut to Defilade Launcher.exe in the extracted folder.

If setup rejects a version or a missing component, use a complete, supported Steam installation. If your game has updated beyond v0.1.261, wait for a compatible mod release. Do not mix files from different builds.

## 2. Watch your first battle

Choose Browse maps & saves, then Operation Sunfall, Watch + support and Watch. Keep Native 3D selected and Start paused clear. The choice called Sunfall / Opening is the archived save. For automatic orders, choose the scenario called Operation Sunfall.

Sunfall starts with Blue and Rebels deployed at opposite ends of a desert valley. Five capture points score toward 500. The game restores a large checkpoint before the clock begins. Map loading can take several minutes. The saved-game picker can include deployment time, even at the opening.

For a lighter test, choose Iron Tempest / Flashpoint. Each side fields 48 infantry and 12 vehicles. The original Iron Tempest starts with 1,000 units. Choose Performance in the launcher to reduce rendering work. Performance profiles set targets. Dense fighting can still fall below 20 FPS.

To start a normal match, use Open game, then Sandbox. A generated map works once a recorded offline battle is running. Deploy both sides, enable match recording and let the clock advance. Command does not attach to an empty editor, a replay viewer or online play.

Some older Watch scenarios operate the game's controls. Keep the game in front and leave the pointer still during setup and support calls. Keep the launcher open to restore temporary graphics changes when the game exits. Hold F10 to stop automatic orders and take over. Previously deployed units can continue using their native AI.

## 3. Keyboard and deployment

- Insert opens or closes the in-game Command panel. An automatic order can briefly block the menu.
- Ctrl + F searches commands. Star a row to favorite it. Click an empty quick slot, then a row to assign it. Right-click a filled slot to change it.
- Issue to chooses the receiving side. Source selects the Blue, Red or Rebels catalog. There are two sides per match. The game may substitute equivalent faction equipment.
- Choose quantity and formation. Mirror sends orders to both sides. Deploy uses the starting area. Map starts a position preview. R or the wheel rotates the preview. Left-click confirms. Right-click or Esc cancels.
- Drag the title to move the panel, drag its lower corner to resize, or collapse the window. Settings can pause simulation while you edit.
- The order strip shows pending, placed and refused counts. Crowding, terrain, water and the 1,000-actor safeguard can prevent placement. The queue slows when frame rate falls.
- F5 cycles daylight, white-hot and black-hot. Camera → Night vision gives a green view. Select it again to return to regular color.
- F6 cycles director, helmet, shoulder, orbit, UAV, ground and aerial views. F9 toggles the director. Ctrl + Shift + J shows markers to select a tracked unit. Click the marker again to release it.
- Ctrl + Shift + K changes distant unit visibility. Ctrl + Shift + A switches the speech mix. Ctrl + Shift + V toggles additional soldier calls.
- F7 opens the offshore view. Ctrl + Shift + I inspects the two demonstration silos. Ctrl + Shift + M runs a visual launch with no damage. Use the Command equipment tabs for gameplay launches.
- F10 stands down automatic orders and clears the pending queue. F9 can resume the camera independently.

## 4. Rules and equipment

The Game Modes tab applies rules to your current terrain. Use Sandbox and Army preset None to keep the original starting rosters. Starting presets and some modes add forces to the selected scenario.

AI Commander can change aggression, training, reaction speed, movement, accuracy, firing rate and orders separately for each side. Waves, strength balancing, medic dispatch and resupply use local rules. Defilade handles unit navigation, physical collision, treatment and carrying.

Airfields and carriers can dispatch fighters, bombers and drones. Helipads support drones. Place a silo or launcher for missiles. Inspect an asset to see ownership, health, reload and automatic fire. Toggle auto controls supported conventional weapons. Radar, SAM batteries and point defense act on incoming Command aircraft and missiles. The game's own airstrike and fighter cards use independent rules.

Ships function as stationary weapons platforms on suitable open water. For a bridge crossing, use a friendly bridge tank. Bunkers and towers defend nearby positions. Depots and capture points affect allied reloads. Custom structures can be damaged, repaired and removed. Custom walls, sandbags and trenches affect cover and exposure. Use Defilade construction for physical barriers and native paths.

Conventional only starts enabled. Check the scenario's own support options as well. The original manual support cards are separate. A confirmed nuclear burst can create a shrinking field for 165 battle seconds. With drifting fallout it can last 420 seconds. Exposed infantry on either side take doses at two-second intervals. Shelters reduce exposure. Contaminated objectives stop scoring. Nuclear Winter adds shelter, evacuation and atmospheric rules. Selecting it alone does not fire a missile.

Environment includes variable wind and haze, darkness, time controls, meteor showers, blast scaling and cleanup. Camera bookmarks and highlights recall locations. Studio can review compatible recordings and reconstruct the battlefield separately.

## 5. Save, resume and remove

Use Save inside Command after the order queue clears. A new native save gets its own command.json file for supported custom assets, flights, active fields, mode data, objective state and bookmarks. Keep that file beside its save. A regular game save keeps the game's own state.

To resume, load the matching CMD save. Once the battle is active, choose Insert → Dashboard → Restore with the same mode, time, date and slot suffix. Confirm replacement of the custom state. A conventional lock skips saved nuclear missiles in flight. Temporary camera effects and exact event timing can differ.

Shared profile data remains under %APPDATA%\Godot\app_userdata\Defilade. Protect that folder and your mod Library and Backups before updating. The launcher stages selected setups and saves there. A conflicting save slot is refused. Avoid deleting your own save to resolve a slot conflict.

To update, extract the next release in a new folder. To revert, close the game and launcher and use Steam or your previous mod folder. To remove the mod, save any personal scenarios and reports you want to keep, then remove only its extracted folder. Leave Steam and your player profile intact. Never re-upload the folder after installation because it contains your game files and local paths.

## 6. Troubleshooting

- If Native 3D is unavailable, reopen the launcher and choose the original game file. If you moved or changed the game after setup, use a newly extracted mod folder.
- If the director is off, press F9 once battle time advances. F10 stops orders too. Check for an existing pause or pending automatic order if the menu does not open.
- Low-resolution Watch can soften distant scenery. Cinematic avoids Command's additional reductions. The game's own rendering settings still apply.
- Compatibility checks cover the packaged launcher and module, sample battles and synthetic setup tests. A clean Steam installation on a second PC has not been verified. This is a preview release.
- For help, share the game and mod versions, scenario name and a short description in Discord. Remove personal details from screenshots. Keep your game files, logs and saves private.