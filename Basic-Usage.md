## Installation
Download the mod and put it in mods/ folder just like any other mods, and you're all set.

For users with CPU architecture other than Windows/Linux x64 and macOS x64/arm64, you should build the native lib in https://github.com/rrtt217/glfw/tree/tev and put the native lib in libraries/`<os>`/`<arch>` in the mod jar.

## First Start
For Fabric users, HDR mod should take effect in the first launch. For (Neo)Forge users, the game will crash on the first launch to do some settings, the following launches should be successful.

If the Mojang logo turns to light pink to red instead of full white in vanilla, it means that HDR Mod is probably working correctly. You can then put supported shaderpacks in shaderpacks/ folder and load them to activate actual HDR.

## Shortcuts
By default, press `F9` to open HDR mod config screen in game. You can adjust brightness values to fit your needs, or tweak extension features like screenshot / IME support / Replay mod support. Some options requires restart, and toggling `Enable HDR` will trigger shader reload. All other options take effect immediately when the config is saved.

Press `F10` to take HDR screenshots in game. Screenshots are saved in the same folder as vanilla screenshots, with a _hdr suffix. You should be able to share HDR screenshots at least on some social platforms like Discord.

You can also bind a key for toggling HDR in settings, but it's default unbind.