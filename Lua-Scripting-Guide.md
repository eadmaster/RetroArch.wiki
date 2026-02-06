# How to load a script

- **Method 1**: copy next to the content to run with. E.g.: `Momotarou Katsugeki (Japan).pce` -> `Momotarou Katsugeki (Japan).lua`. The script will autostart when the content is loaded with any core.
- **Method 2**: global script saved in `$HOME/.config/retroarch/system/autostart.lua`. It will autostart with any content loaded.

> [!TIP]
> You can combine multiple scripts with `dofile()/loadfile()/require()`

# Functions Reference

The API is mostly compatible with Bizhawk. Use [this page as reference](https://tasvideos.org/Bizhawk/LuaFunctions).

Notable differences:

 - missing modules: `bit`, `event`, `forms`, `genesis`, `LuaCanvas`, `memorysavestate`, `movie`, `nds`, `nes`, `snes`, `SQL`, `tastudio`, `userdata`
 - missing functions: `console.clear(), console.getluafunctionslist()`, `gameinfo....()`, `gui...()`, `emu...()`, `memory...()`, `comm....()`
 - functions with missing optional args: `...`
 - added functions not in Bizhawk: `gameinfo.getrompath()`

> [!TIP]
> Example function to detect current emulator: [code](https://github.com/eadmaster/RetroSubs/blob/main/RetroSubs.lua#L20)

