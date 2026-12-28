DUPLICATE CONTROLLER FIX - Aragami (2016), PC / Steam

Fixes analog sticks that stutter, cut out or "fight" you while the keyboard
works fine.

THE PROBLEM
Some controllers show up in the game twice: once as "XInput Controller", which
works, and once as "Unknown Device", which doesn't. Aragami listens to only one
controller at a time, whichever changed last, so it keeps jumping between the
two and the sticks cut in and out.

Found and fixed with a SCUF Valor Pro Wireless. Other controllers with the same
double detection should benefit too.

HOW TO CHECK IF YOU HAVE IT
Open this file after playing:
  %USERPROFILE%\AppData\LocalLow\Lince Works\Aragami\output_log.txt
Search for "Active device changed to: Unknown Device". If it appears over and
over, this mod is for you.

WHAT IT CHANGES
One method in Assembly-CSharp.dll. The game no longer attaches controllers it
doesn't recognise.

LIMITATION
A controller that ONLY shows up as "Unknown Device" won't be detected at all
with this mod installed.

INSTALL
1. Close Aragami.
2. Extract this folder anywhere and run install.bat.
It finds the Steam version by itself. If it can't, it asks for the game folder.

UNINSTALL
Close Aragami and run uninstall.bat.

GOOD TO KNOW
  - Works together with the No Mouse mod, in any order.
  - Contains no game files. It edits your own copy and makes a backup first.
  - It checks the exact game version and changes nothing if it doesn't match.
  - A Steam update or "Verify integrity of game files" removes the mod.
    Run install.bat again afterwards.

CREDITS
Aragami is made by Lince Works. This is an unofficial mod.
AI disclosure: the code and this text were generated with Claude (Anthropic).
