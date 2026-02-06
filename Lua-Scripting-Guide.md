# How to load a script

- **Method 1**: save next to the content to run with. E.g.: `Momotarou Katsugeki (Japan).pce` -> `Momotarou Katsugeki (Japan).lua`. The script will autostart when the content is loaded with any core.
- **Method 2**: global script saved in `$HOME/.config/retroarch/system/autostart.lua`. It will autostart with any content loaded.

> [!TIP]
> You can combine multiple scripts with `dofile()/loadfile()/require()`

> [!TIP]
> To debug scripts, run RetroArch from a console to see the `print()` outputs.

# Functions Reference

The API is mostly compatible with Bizhawk. Use [this page as reference](https://tasvideos.org/Bizhawk/LuaFunctions).

Notable differences:

 - missing modules: `bit`, `event`, `forms`, `genesis`, `LuaCanvas`, `memorysavestate`, `movie`, `nds`, `nes`, `snes`, `SQL`, `tastudio`, `userdata`
 - missing functions: `console.clear(), console.getluafunctionslist()`, `gameinfo....()`, `gui...()`, `emu...()`, `memory...()`, `comm....()`
 - functions with missing optional args: `gui.draw...()`
 - added functions not in Bizhawk: `gameinfo.getrompath()`

> [!TIP]
> Example function to detect current emulator: [code](https://github.com/eadmaster/RetroSubs/blob/main/RetroSubs.lua#L20)

> [!TIP]
> Check the [source code](https://github.com/eadmaster/RetroArch/blob/lua_scripting/lua_manager.c#L1467) as additional reference of missing functions/features.

# Example scripts

 - General example to test most features: [example.lua](https://github.com/eadmaster/RetroArch/releases/download/lua-test-builds/example.lua)
 - [RetroGuides](https://github.com/eadmaster/RetroGuides/blob/main/RetroGuides.lua), render text from txt files
 - [RetroSubs](https://github.com/eadmaster/RetroSubs/blob/main/RetroSubs.lua), render subtitles based on memory context
 - [RetroHiscores](https://github.com/eadmaster/RetroHiscores/blob/master/RetroHiscores.lua), port of the [MAME hiscore plugin](https://github.com/borgar/mame-hiscores).
