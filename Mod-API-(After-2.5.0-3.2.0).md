(STILL WIP, DO NOT TAKE THIS AS A REFERENCE)

After HDR Mod 2.5.0/3.2.0 there's an API for HDR Mod located at `xyz/rrtt217/HDRMod/api`. It's not distributed as a separate package yet (skill issue?).

## General
Generally, there's an `HDRModApi` and you need to call `HDRModApi.getInstance()` to get the actual impl. Note that it is `@Nullable`, because it's not yet initialized before HDR Mod initializes, which may happen if you use related APIs in mixins.

There are:

- `String getModVersion()`: return HDR Mod version. Note that in 2.5.0 / 3.2.0 this may include `-fabric` or `-neoforge` suffix, while it's not in 3.2.1.
- `boolean isHDREnabled()`: return the current HDR state. This is only a config value; you should use it properly in your shader mod to make it actually work.
- `void addHDRStateChangeListener(Consumer<Boolean> consumer)`: register HDR state change listener, so when HDR state changed you can handle it by something like shader reload.
- `void addHDRCompatibleShaderpackStateSupplier(Supplier<Boolean> supplier)`: Let your mod tell HDR Mod whether an HDR-capable shader is on use.
- `ColorManagementInfo getColorManagementInfo()`: return current `ColorManagementInfoProvider`.

## Color
In `xyz/rrtt217/HDRMod/api/color`. You can call `getColorManagementInfo()` in above API to get an instance, and then query the values.
Every following `handle` is Minecraft (Typically GLFW) window handle.

There are:
- `int getBitsPerChannel(long handle)`
- `float getWindowSdrWhiteLevel(long handle)`
- `float getWindowMinLuminance(long handle)`
- `float getWindowMaxLuminance(long handle)`
- `Enums.Primaries getWindowPrimaries(long handle)`
- `Enums.TransferFunction getWindowTransferFunction(long handle)`

## Other useful but internal things
