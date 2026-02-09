# How to load a script

- **Method 1 (Content-Specific)**: Save the script in the same folder as your ROM with a matching filename. E.g.: `Momotarou Katsugeki (Japan).pce` -> `Momotarou Katsugeki (Japan).lua`. The script will autostart when the content is loaded with any compatible core.
- **Method 2 (Global)**: Save your script as `$HOME/.config/retroarch/system/autostart.lua`. This script will run automatically with any content and core.

> [!TIP]
> You can combine multiple scripts with `dofile()/loadfile()/require()`

# General structure

```lua
-- Global vars and functions definitions
local foo = "hello"
local bar = 1

function foo_bar()
   -- ...
end

-- Main loop, executed once per frame
-- without this loop the script will terminate immediately!
while true do
   -- ...
   emu.frameadvance();  -- Required
end
```

# Functions Reference

The emulator API is mostly compatible with Bizhawk. Use [this page as reference](https://tasvideos.org/Bizhawk/LuaFunctions).

Notable differences:

 - Missing modules: `bit`, `event`, `forms`, `genesis`, `LuaCanvas`, `memorysavestate`, `movie`, `nds`, `nes`, `snes`, `SQL`, `tastudio`, `userdata`
 - Missing functions: `console.clear(), console.getluafunctionslist()`, `gui.drawLine()`, `gui.drawImage()`, `gui.drawBox()`, `emu.poweron()`, `emu.loadrom()`, `emu.yield()`; some `memory...()`, `gameinfo....()`, `comm....()`, `savestate...()` functions.
 - New functions not in Bizhawk: `gameinfo.getrompath()`,  `rom.readbyte()`, `emu.getscreenpixel()`
 - `gameinfo.getromhash()` returns the content CRC32, while Bizhawk uses SHA1 for ROM-based systems and MD5 for CD-based systems.
 - `console...()` functions only accepts strings
 - `gui.draw...()` functions do not support the `surfacename` arg. They draw in a separate buffer with an higher resolution than the emulated core.
 - `joypad.get()` can only read controller 1
 - `client.getconfig()` only supports a few settings
 - `comm_http...()` functions send non-blocking requests, but there is no way to get the response body. 
 - `client.screenshot` does not support the path arg

> [!TIP]
> Example to detect the current emulator: [code](https://github.com/eadmaster/RetroSubs/blob/main/RetroSubs.lua#L20)

> [!TIP]
> Check the [module source code](https://github.com/eadmaster/RetroArch/blob/lua_scripting/lua_manager.c) as additional reference of missing functions/features.

## Memory domains

Unlike Bizhawk, all cores share the same memory domain names: `"Battery RAM", "RTC", "RAM", "VRAM", "ROM"`.

However availability varies by core. Use this check to prevent runtime errors:

```lua
-- check if the VRAM memory domain is available
if(memory.getmemorydomainsize("VRAM") > 0) then
    -- VRAM domain available
    -- safe to read VRAM here
    print(memory.readbyte(0x0, "VRAM"))
else
    print("err: VRAM domain NOT available")
end
```

To list all available domains for the current core:

```lua
for i, name in ipairs(memory.getmemorydomainlist()) do
    print(i, name, "  size=" .. memory.getmemorydomainsize(name))
end
```

## Sandbox mode

The full [Lua 5.3 stdlib](https://www.lua.org/manual/5.3/manual.html#6) is also available.

Some stdlib functions can be disabled via the compile-time macro `LUA_SCRIPTS_SANDBOXED`, to prevent the execution of malicious scripts.

Sandboxed scripts are restricted to access files in the same folder of the current content.

# Debugging

To debug a script, run RetroArch from a terminal to view stdout and stderr messages.

Since the API is mostly compatible, you can also load your scripts in BizHawk and use its [Lua Interactive Console](https://user-images.githubusercontent.com/3189725/230704041-a9c61cec-b983-4651-8569-1cf2e267d32c.png) as a playground for testing and practice.


# Examples

 - Generic test script covering most available features: [example.lua](https://github.com/eadmaster/RetroArch/releases/download/lua-test-builds/example.lua)
 - [RetroGuides](https://github.com/eadmaster/RetroGuides/blob/main/RetroGuides.lua), read and render text from local txt files
 - [RetroSubs](https://github.com/eadmaster/RetroSubs/blob/main/RetroSubs.lua), render subtitles based on memory context
 - [RetroHiscores](https://github.com/eadmaster/RetroHiscores/blob/master/RetroHiscores.lua), a port of the [MAME hiscore plugin](https://github.com/borgar/mame-hiscores).
