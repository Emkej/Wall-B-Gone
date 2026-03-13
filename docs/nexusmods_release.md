Category: Gameplay
Categories suggested by others: QOL
Mod name: Wall-B-Gone
Current version: 0.1.0-beta.2
Brief overview:
Adds a hotkey that allows the player to quickly dismantle player-built walls and sleeping bags via the existing dismantle action, returning the original build materials. Implemented as a RE_Kenshi plugin. Includes in-game plugin settings. Designed as a lightweight quality-of-life mod focused on faster base management.

Detailed description:
This mod adds a configurable dismantle hotkey that triggers the existing dismantle action for player-built walls and sleeping bags, allowing faster dismantling during base building without repeatedly clicking the UI button.
The mod does not change vanilla mechanics - it uses the same dismantle logic and returns the original building materials.
Implemented as a RE_Kenshi plugin.
Sleeping bags are protected while occupied (if someone is sleeping in them, dismantle is blocked).
The hotkey and plugin toggles can be configured in the Wall-B-Gone plugin settings tab.
If Emkejs-Mod-Core is installed, supported settings can also appear in Emkejs Mod Hub; otherwise the native plugin settings tab remains available.

Install
- Ensure RE_Kenshi is installed and enabled.
- Download and extract.
- Copy the `Wall-B-Gone` folder into your Kenshi `mods` directory.
- Enable the mod in the Kenshi launcher.

How to Use
- Select a supported target in-game:
  - Player-built wall
  - Sleeping bag variants (standard, medical sleeping bag, advanced medical sleeping bag)
- Press your configured hotkey (default `X`) to dismantle it using the vanilla dismantle action.
- Open the Wall-B-Gone plugin settings tab to:
  - Enable/disable the mod.
  - Enable/disable sleeping bag dismantle.
  - Rebind/reset the dismantle hotkey.
  - Add optional `Ctrl` / `Shift` / `Alt` requirements for combo hotkeys.
- If Emkejs-Mod-Core is installed, you can change the same supported settings through Emkejs Mod Hub.

Uninstall
- Disable the mod in the Kenshi launcher.
- Delete the `Wall-B-Gone` folder from your Kenshi `mods` directory.

Current Features:
- Hotkey to dismantle player-built walls
- Hotkey to dismantle sleeping bags 
- Occupied sleeping bags are never dismantled
- Uses vanilla dismantle behavior
- Materials are refunded as usual
- No balance or content changes
- In-game plugin settings tab
- Enable/disable toggle
- Sleeping bag dismantle toggle
- Hotkey rebind/reset with persistence in `mod-config.json`
- Optional hotkey modifier toggles (`Ctrl`, `Shift`, `Alt`)

Compatibility
- Tested with 100 other mods. May conflict with mods that change input bindings or dismantle behavior.
- No special load order required beyond RE_Kenshi being enabled.

Troubleshooting
- Ensure RE_Kenshi is installed and enabled.
- Confirm you are targeting a supported structure (player-built wall or sleeping bag).
- If a sleeping bag does not dismantle, check if someone is currently sleeping in it.
- If the hotkey does nothing, check for conflicts with other mods that change input bindings and verify the configured modifier requirements.

Limitations
- Only supported structures can be dismantled via hotkey (walls + sleeping bags)
- No confirmation prompt

Planned Features
- Optional confirmation toggle
- Support for additional structure types

Changelog
- 0.1.0-beta.2: Added sleeping bag dismantle support, occupied sleeping bag protection, and sleeping-bag dismantle toggle in plugin settings.
- 0.1.0-beta.1: Added in-game plugin settings tab, enable/disable toggle, configurable hotkey rebind/reset with persistence.
- 0.1.0-alpha.1: Initial alpha release.

Credits
- Lo-Fi Games (Kenshi)
- RE_Kenshi team

Support
- Please report issues and feedback in the Nexus comments for this mod.

Support the developer
If you enjoy my mods and would like to support development:
https://ko-fi.com/emkej

Requirements
- RE_Kenshi

Tested with
- Kenshi 1.0.65
- RE_Kenshi 0.3.0
- Windows 11

My other mods
Auto-Pause on Load - Auto-pauses Kenshi right after a save finishes loading
Job-B-Gone - Adds an in-game above the squad UI so you can quickly remove queued jobs for one member, selected members, a whole squad, or all player squads.
Loot-Scoot-Execute - Adds an Execute action for downed enemies in the right-click context flow
Vital Sense - Highlights downed characters with state text/icons and shows configurable bounty symbol markers for downed and live bounty targets while ALT is held.
