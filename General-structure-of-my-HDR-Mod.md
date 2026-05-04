This document targets at v2.0.0, after `ColorTransformRenderer` refactor.
https://github.com/rrtt217/Minecraft-HDR-Mod/wiki/General-structure-of-my-HDR-Mod/_edit
This page is incomplete; please check out [Deepwiki](https://deepwiki.com/rrtt217/Minecraft-HDR-Mod). Expect minor mistakes.

Note that currently there are no APIs for other mods; this might be done in future release (v3.0.0?). So it might be hard for you if your mods want to utilize HDR Mod features. 

# Common Part
## Core
The `xyz.rrtt217.HDRMod.core` package includes some core features of the mod.
### Color Transform
The word "color transform" refers to the process that transform internal color buffer values to display/system expected format, like scRGB linear(aka. ext linear) or PQ. You can also call it "display encoding". It's used in frame presentation, screenshot and replay. This feature is mainly implemented in [`ColorTransformRenderer.java`](common/src/main/java/xyz/rrtt217/HDRMod/core/ColorTransformRenderer.java).
#### `ColorTransformRenderer`
The idea of `ColorTransformRenderer` is simple: use a vanilla `RenderTarget` as source, create and manage destination texture, and draw to destination texture using a fullscreen quad vertex shader and a custom `color_transform` fragment shader every time `render()` is called.

It always has a `srcTarget` member with a getter and a setter, and something like `dstTexture(Id)` and `dstTextureView/dstTextureFramebufferId`, depending on how vanilla Blaze3D manage textures, which is different between 1.21.1/1.20.1 and 1.21.9~26.1.

It maintains the lifecycle of the destination texture and recreates it when needed (like when resizing). 

There are some uniforms that you can change to reflect your output requirement. You can use the following method to change their values:

`public void updateColorTransformUniforms(float UIBrightness, float EotfEmulate, int Primaries, int TransferFunction)`

where:
- `UIBrightness` is the brightness of SDR contents (like UI) ingame;
- `EotfEmulate` is a coefficient used by gamma correction, fixing inconsistencies between sRGB and Gamma 2.2 EOTF.
- `Primaries` is a integer referring to the RGB primaries / color gamut of expected output.
- `TransferFunction` is a integer referring to the OETF/EOTF of expected output (aka. relationship between encoded and linear light values).

The definition of the latter two can be found in [`util/Enums.java`](common/src/main/java/xyz/rrtt217/HDRMod/util/Enums.java) or wp_color_management_v1 specification. 

Current only sRGB and Rec.2020 primaries, sRGB/ext sRGB/ext linear/PQ transfer functions are supported.

The typical way to use this class is:
- Construct the class with a `RenderTarget` as parameter, and keep only one object for a specific usage;
   ```java
   if (PresentationColorTransformRenderer == null) {
    try {
        PresentationColorTransformRenderer = new ColorTransformRenderer(Minecraft.getInstance().getMainRenderTarget(), "Presentation");
    } catch (IOException e) {
        throw new RuntimeException(e);
    }
   ```
- Update the `srcTarget` if your target `RenderTarget` has changed;
   ```java
   if (colorTextureId != PresentationColorTransformRenderer.getSrcTarget().getColorTextureId()) {
       PresentationColorTransformRenderer.setSrcTarget((RenderTarget) (Object) this);
   }
   ```
- Update color transform uniforms;
   ```java
   PresentationColorTransformRenderer.updateColorTransformUniforms(
           config.uiBrightness < 0 ? GLFWColorManagementUtils.glfwGetWindowSdrWhiteLevel(Minecraft.getInstance().getWindow().getWindow()) : config.uiBrightness, // For UI Brightness
           config.customEotfEmulate < 0 ? GLFWColorManagementUtils.glfwGetWindowSdrWhiteLevel(Minecraft.getInstance().getWindow().getWindow()) : config.customEotfEmulate,
           config.autoSetPrimaries ? GLFWColorManagementUtils.glfwGetWindowPrimaries(Minecraft.getInstance().getWindow().getWindow()) : config.customPrimaries.getId(),
           config.autoSetTransferFunction ? GLFWColorManagementUtils.glfwGetWindowTransfer(Minecraft.getInstance().getWindow().getWindow()) : config.customTransferFunction.getId()
   );
   ```
- Call `render()` before use;
   ```java
   PresentationColorTransformRenderer.render();
   ```
- Use the destination texture to do presentation/screenshot/replay/any other things.
#### `ColorTransformUBO`
   Utility class for UBO creation. Do not exist in 1.21.1/1.20.1. Do not directly use.
### DXGI Interop State Management
#### `DXGIStateManager`
Maintains the state of the GL-DX interop texture in GL side. Regenerate FBO if the interop texture has been recreated on DX side (typically, window resize).
Use returned value of `replaceFbo(0)` if you want to write to default FBO 0 so that the content will be drawn to the interop texture. However it is not recommended to directly draw to default FBO; draw to Minecraft main render target instead.
#### `DXGISwapchainCache`
GLFW data cache to keep compatibility with Ixeris.
### Screenshot
#### `PngjHDRScreenshot`
Grab HDR screenshot using PNGJ, a pure java library for PNG encoding, which is included in the mod.

The format of the screenshot is RGB16 with Rec.2100 PQ ICC profile in the PNG's iCCP chunk, and is compatible with social media like Discord, any Chromium-based browsers, and many image viewers. The ICC profile is generated by libjxl and stored in the mod jar.

The main function is `grab()`, with a similar signature to Vanilla screenshot grab function:

`public static void grab(File baseDirectory, @Nullable String string, RenderTarget renderTarget, Consumer<Component> consumer)`

where `string` is optional.

In 2.2.0 we moved the "FrameBuffer Download" part to a separate function called `takeScreenshot()` so that we can offload file-related operations to `Util.ioPool().execute` like vanilla screenshot, and add an optional `float i` as nearest neighbour downscale factor.
The process of screenshot creation is:
- In `takeScreenshot`, use `ScreenshotColorTransformRenderer` to transform colour to BT.2100 PQ, and use ` RenderSystem.getDevice().createCommandEncoder().copyTextureToBuffer()` to save the data in a ShortBuffer;
- Initialize image parameters (width, height, bit per channel, compression level and iCCP block);
- Write image data to PNG;
- close the PNG and send a message in log and chat.

## Mixins
### Mixin Plugin
The mixin plugin does two things:
- Extract the GLFW library and let LWJGL load it. This is early enough, and basically no mod will load GLFW classes before a mixin plugin;
- Control whether certain mixins should be applied.
### RenderSystem Creation
In `MixinRenderSystem`. 
We call `SetupBeforeGLFWInit.setup()` to disable (Neo)Forge early window, and set Wayland Color Management init hint.
### Window Creation