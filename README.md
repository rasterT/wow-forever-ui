# WoW Forever UI Pack

My WoW Forever UI, shared as import strings. Install the addons, import the strings in order, done.

> Last updated: YYYY-MM-DD | Game version: Forever

## Quick start
1. Install the **CurseForge app**, choose **World of Warcraft > Forever**.
2. Install the addons: open **Good Addons**, paste the code from [presets/good-addons.txt](presets/good-addons.txt) into its search box. It shows what you have and what's missing, with CurseForge links. Or use the manual list in [addons.md](addons.md). Then `/reload`.
3. In game, type `/pm` (ProfileManager) and import in this order:

| Order | File | What it is |
|---|---|---|
| 1 | [presets/ui-preset.txt](presets/ui-preset.txt) | Addon profiles + Edit Mode layout |
| 2 | [presets/addons-list.txt](presets/addons-list.txt) | Which addons are enabled |
| 3 | [presets/keybinds.txt](presets/keybinds.txt) | Keybinds (`PMKB2:`) |
| 4 | [presets/game-settings.txt](presets/game-settings.txt) | Game settings (`PMGS1:`) |

4. Type `/reload`.

## Macros
Class macros live in [macros/](macros/). Copy the text into a new in-game macro.

## Videos
- [How to Install Addons in WoW Forever (CurseForge)](https://www.youtube.com/watch?v=Cf0M0H5rXUM)
- [How to Install Addons in WoW: CurseForge Guide](https://www.youtube.com/watch?v=0ctNoRZ8vvg)

## Troubleshooting
- Addon missing: enable it on the AddOns screen, then `/reload`.
- Preset skipped something: that addon wasn't installed. Install it and re-import.
- Hardware settings (monitor, audio device) are not included.

## Updating
See [CHANGELOG.md](CHANGELOG.md). Re-import the preset after each update.
