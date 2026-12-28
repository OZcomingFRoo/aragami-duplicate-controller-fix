# Duplicate Controller Fix

A mod for **Aragami** (2016), Windows / Steam. [Nexus Mods page](https://www.nexusmods.com/aragami/mods/16)

Fixes analog sticks that stutter, cut out or "fight" you while the keyboard works fine.

## The problem

Some controllers show up in the game twice:

| Device | Works? |
|---|---|
| `XInput Controller` | Yes |
| `Unknown Device` | No |

Aragami listens to only one controller at a time, whichever changed last. It keeps jumping between the two, so the sticks cut in and out. In one test session it switched 1,003 times. With the mod, it picked the controller once and stayed on it.

## Do you have this problem?

After playing, open this file:

```
%USERPROFILE%\AppData\LocalLow\Lince Works\Aragami\output_log.txt
```

Search for `Active device changed to: Unknown Device`. If it appears over and over, this mod is for you.

## Installation

1. Close Aragami.
2. Download the zip from this repo's **Releases** page and extract it anywhere. Keep all the files together.
3. Run `install.bat`.

It finds the Steam version by itself. If it can't, it asks for the game folder.

**To uninstall:** close Aragami and run `uninstall.bat`.

## Good to know

- Contains no game files. It edits your own copy of `Assembly-CSharp.dll` and makes a backup first.
- Checks the exact game version and changes nothing if it doesn't match.
- `patcher.ps1` is readable PowerShell and doesn't connect to the internet.
- A Steam update or "Verify integrity of game files" removes the mod. Run `install.bat` again afterwards.
- Works together with the [No Mouse](https://www.nexusmods.com/aragami/mods/17) mod, in any order.

## What it changes

One method in `Assembly-CSharp.dll`. The game no longer attaches controllers it doesn't recognise.

## Limitations

- A controller that **only** shows up as `Unknown Device` won't be detected at all with this mod installed.
- Tested on one PC with a SCUF Valor Pro Wireless. Not tested on GOG or in online co-op.

## Credits

Aragami is made by Lince Works. This is an unofficial mod.

**AI disclosure:** the code and this text were generated with Claude (Anthropic). The mod was tested in the game by the uploader.
