This document targets at >= v2.0.0, after `ColorTransformRenderer` refactor.

This page is incomplete; please check out [Deepwiki](https://deepwiki.com/rrtt217/Minecraft-HDR-Mod). Expect minor mistakes.

Note that currently there are no APIs for other mods; this might be done in future release (v3.0.0?). So it might be hard for you if your mods want to utilize HDR Mod features.

# Common Part

## Core

The `xyz.rrtt217.HDRMod.core` package includes some core features of the mod.

### Color Transform

The word "color transform" refers to the process that transforms internal color buffer values to display/system expected format, like scRGB linear (aka. ext linear) or PQ. You can also call it "display encoding". It's used in frame presentation, screenshot and replay. This feature is mainly implemented in [`ColorTransformRenderer.java`](common/src/main/java/xyz/rrtt217/HDRMod/core/ColorTransformRenderer.java).

#### `ColorTransformRenderer`

The idea of `ColorTransformRenderer` is simple: use a vanilla `RenderTarget` as source, create and manage destination texture, and draw to destination texture using a fullscreen quad vertex shader and a custom `color_transform` fragment shader every time `render()` is called.

It always has a `srcTarget` member with a getter and a setter, and something like `dstTexture(Id)` and `dstTextureView/dstTextureFramebufferId`, depending on how vanilla Blaze3D manages textures, which differs between versions 1.21.1/1.20.1 and 1.21.9~26.1.

It maintains the lifecycle of the destination texture and recreates it when needed (e.g., on resize).

There are some uniforms that you can change to reflect your output requirement. Use the following method to change their values:

`public void updateColorTransformUniforms(float UIBrightness, float EotfEmulate, int Primaries, int TransferFunction)`

where:
- `UIBrightness` is the brightness of SDR contents (like UI) ingame;
- `EotfEmulate` is a coefficient used by gamma correction, fixing inconsistencies between sRGB and Gamma 2.2 EOTF.
- `Primaries` is an integer referring to the RGB primaries / color gamut of expected output.
- `TransferFunction` is an integer referring to the OETF/EOTF of expected output (aka. relationship between encoded and linear light values).

The definition of the latter two can be found in [`util/Enums.java`](common/src/main/java/xyz/rrtt217/HDRMod/util/Enums.java) or the wp_color_management_v1 specification.

Currently only sRGB and Rec.2020 primaries, as well as sRGB/ext sRGB/ext linear/PQ transfer functions, are supported.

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

Utility class for UBO creation. Does not exist in 1.21.1/1.20.1. Do not directly use.

### DXGI Interop State Management

#### `DXGIStateManager`

Maintains the state of the GL-DX interop texture on the GL side. Regenerates FBO if the interop texture has been recreated on the DX side (typically, window resize). Use the returned value of `replaceFbo(0)` if you want to write to default FBO 0 so that the content will be drawn to the interop texture. However it is not recommended to directly draw to default FBO; draw to Minecraft main render target instead.

#### `DXGISwapchainCache`

GLFW data cache to keep compatibility with Ixeris.

### Screenshot

#### `PngjHDRScreenshot`

Grabs an HDR screenshot using PNGJ, a pure Java library for PNG encoding, which is included in the mod.

The format of the screenshot is RGB16 with Rec.2100 PQ ICC profile in the PNG's iCCP chunk, and is compatible with social media like Discord, any Chromium-based browsers, and many image viewers. The ICC profile is generated by libjxl and stored in the mod jar.

The main function is `grab()`, with a similar signature to the vanilla screenshot grab function:

`public static void grab(File baseDirectory, @Nullable String string, RenderTarget renderTarget, Consumer<Component> consumer)`

where `string` is optional.

In 2.2.0 we moved the "FrameBuffer Download" part to a separate function called `takeScreenshot()` so that we can offload file-related operations to `Util.ioPool().execute` like vanilla screenshot, and added an optional `float i` as nearest neighbour downscale factor.

The process of screenshot creation is:
- In `takeScreenshot`, use `ScreenshotColorTransformRenderer` to transform colour to BT.2100 PQ, and use `RenderSystem.getDevice().createCommandEncoder().copyTextureToBuffer()` to save the data in a `ShortBuffer`;
- Initialize image parameters (width, height, bit per channel, compression level and iCCP block);
- Write image data to PNG;
- Close the PNG and send a message in log and chat.

## Mixins

### RenderSystem Creation

In `MixinRenderSystem`.
We call `SetupBeforeGLFWInit.setup()` to disable (Neo)Forge early window, set the Wayland Color Management init hint, and (**>=2.2.0**) set Windows No Preedit Management init hint (which fixes IME composition window on Windows).

### Window Creation

In `MixinWindow`, priority 1010. We intercept the `Window` constructor at two points:
- After `glfwDefaultWindowHints()` (`@Inject`): `hdr_mod$16BitWindowHint` sets GLFW window hints for HDR — 16‑bit RGBA framebuffer (or 10‑bit UNORM as an Intel Windows workaround). Depending on the detected platform (Nvidia, Intel, X11, Wayland, Win32), it enables either the floating-point pixel buffer or the GL-DX interop path.
- At constructor `RETURN` (`@Inject`): `hdr_mod$setupWindowData` logs the buffer bit depth, SDR white level, max/min luminance, primaries, and transfer function of the newly created window, for diagnostics.
- (2.2.0+) Additionally, a `@Redirect` on `glfwGetPlatform()` in `setIcon` — `hdr_mod$bypassWaylandCheckOnSetIcon` — returns `GLFW_PLATFORM_X11` when on Wayland to allow Minecraft to use GLFW functions to set window icon, which we already support in out forked GLFW. 

### Main Target

In `MixinMainTarget` → `MainTarget`.
We inject before `allocateColorAttachment` in `allocateAttachments` (`@Inject`): `hdr_mod$setShouldUpgradeOnAllocateColorAttachment` sets the color texture format to `GL_RGBA16F` (16‑bit float) and the read pixel format to `GL_HALF_FLOAT` before the main color attachment is allocated. This is how the main framebuffer becomes HDR‑capable.

### Render Target

In `MixinRenderTarget` → `RenderTarget`.
Two injections:
- `blitToScreen HEAD` (`@Inject`): `hdr_mod$beforeBlitRenderer` is the heart of the display color transform pipeline. Before vanilla blit‑to‑screen, it lazily creates a `ColorTransformRenderer`, updates its uniforms (SDR white level, EOTF, primaries, transfer function from config or GLFW), sets the source target, and runs the color transform render pass.
- `blitToScreen` argument to `presentTexture` (`@ModifyArg`): `hdr_mod$modifyTextureToBePresented` replaces the texture presented to screen with the output of `ColorTransformRenderer` (the destination texture), unless HDR is disabled or the transform pipeline is force‑disabled.
- `createBuffers HEAD` (`@Inject`): `hdr_mod$setShouldUpgradeOnCreateBuffers` similarly upgrades buffer creation to `RGBA16F` + `HALF_FLOAT` for any render target (not just the main target), ensuring consistency.

### GL Device (Texture Allocation)

In `MixinGlDevice` → `GlDevice`.
We inject at the second `_texImage2D` call in `createTexture` (`@ModifyArgs`): `hdr_mod$upgradeColorBufferFormat$0` modifies the internal format and pixel type passed to `glTexImage2D`, upgrading color buffer textures to HDR format (`RGBA16F` / `HALF_FLOAT`). Uses `TextureUpgradeUtils` to determine target formats.

### GL Command Encoder (Readback & Present)

In `MixinGlCommandEncoder` → `GlCommandEncoder`.
Two `@ModifyArg` injections:
- `copyTextureToBuffer`: `hdr_mod$modifyReadPixelFormat` changes the pixel format argument of `_readPixels` to `HALF_FLOAT` when copying texture to buffer (used for screenshots and other readback operations).
- `presentTexture`: `hdr_mod$modifyPresentTexture` replaces the source FBO in `blitFrameBuffers` with a DXGI‑managed FBO via `DXGIStateManager.replaceFbo()` (Windows).

### GL State Manager (FBO Binding)

In `MixinGlStateManager` → `GlStateManager`.
A `@ModifyVariable` at `_glBindFramebuffer HEAD`: `hdr_mod$useDxgiPbo` replaces the framebuffer object being bound with a DXGI PBO (swapchain image) when HDR is active, again via `DXGIStateManager.replaceFbo()`.

### Minecraft (Preload Shaders)

In `MixinMinecraft` → `Minecraft`.
After `preloadUiShader` in the constructor (`@Inject`): `hdr_mod$preloadBeforeBlitShader` precompiles the HDR color transform shader pipeline (`ColorTransformRenderer.COLOR_TRANSFORM`). It loads the shader source from vanilla pack resources with a fallback to the mod's JAR for the `hdr_mod:color_transform` shader. This is necessary because Minecraft `ResourceManager` is not ready when the window just creates.

### Keyboard Handler (Input & IME)

In `MixinKeyboardHandler` → `KeyboardHandler`.
Two injections:
- `keyPress` before vanilla screenshot grab (`@Inject`): `hdr_mod$onVanillaF2Screenshot` sets a flag via `HDRModInjectHooks.setVanillaF2Screenshot()` to mark when F2 triggers a vanilla screenshot — this lets `MixinScreenshot` distinguish user‑triggered screenshots from API‑triggered ones.
- `setup TAIL` (`@Inject`): `hdr_mod$afterSetUp` fixes IME input on LWJGL 3.4.1+ rebased builds by replacing `glfwSetCharCallback` to properly use the newer `CharacterEvent` API.

### Screenshot

In `MixinScreenshot` → `Screenshot`.
A cancellable `@Inject` at `grab(...) HEAD`: `onVanillaScreenshotCalled` intercepts vanilla screenshot grabs. Depending on config, it can: take the vanilla screenshot only, take an HDR screenshot via `PngjHDRScreenshot.grab()` (PNG‑J HDR format with Rec.2100 PQ ICC profile), or take both. Uses `HDRModInjectHooks` to distinguish F2‑triggered screenshots from API‑triggered ones.

### Mixin Plugin

The mixin plugin does two things:
- Extract the GLFW library and let LWJGL load it. This is early enough, and basically no mod will load GLFW classes before a mixin plugin;
- Control whether certain mixins should be applied.

It is implemented in `HDRModMixinPlugin.java`, which implements `IMixinConfigPlugin`. It handles two critical early‑load tasks:

#### GLFW Library Swapping

On plugin `onLoad()`, it extracts a custom GLFW library (version 3.5.6) using `LibraryExtractor` and overrides LWJGL's GLFW library path via `Configuration.GLFW_LIBRARY_NAME.set(...)`. This is the mechanism by which the mod injects its HDR‑enabled GLFW build at the earliest possible point, before any GLFW classes are loaded by other mods.

#### Conditional Mixin Application

The plugin detects two compat mods at load time:
- Ixeris: checked via `Class.forName("me.decce.ixeris.api.IxerisApi")`
- IMBlocker: checked via `Platform.isModLoaded("imblocker")`

In `shouldApplyMixin()`, it gates the application of:
- `ixeris.*` mixins only if Ixeris is present
- `imblocker.*` mixins only if IMBlocker is present
- Debug‑only mixins are skipped in non‑development environments

The plugin exposes public static flags (`hasGlfwLib`, `hasIxeris`, `hasIMblocker`) that other mixin classes (e.g., `MixinWindow`, `MixinRenderSystem`) use to guard HDR code paths.

## Compat Architecture

### Iris

Two mixins integrate HDR metadata into Iris shaders:

#### MixinIrisExclusiveUniforms → `IrisExclusiveUniforms`

`@Inject` at `addIrisExclusiveUniforms RETURN`: registers 4 new shader uniforms updated every frame:
- `HdrGameMinimumBrightness`
- `HdrGamePeakBrightness`
- `HdrGamePaperWhiteBrightness`
- `HdrUIBrightness`

Each reads from GLFW color management (or config overrides) and supports replay video export overrides.

#### MixinStandardMacros → `StandardMacros`

`@Inject` inside `createStandardEnvironmentDefines`: adds GLSL preprocessor defines to all Iris shaders:
- `HDR_MOD_INSTALLED` (always defined)
- `HDR_ENABLED` (when HDR is active)
- (Deprecated and removed in 26.1) `CURRENT_PRIMARIES` and `CURRENT_TRANSFER_FUNCTION` (auto‑detected or config‑driven)
- (Deprecated and removed in 26.1) All `PRIMARIES_*` and `TRANSFER_FUNCTION_*` constants by ID

The removal of the latter two is because display primaries and transfer functions has been transparent to shaderpacks ever since 0.1.0 when we introduces the current pipeline.

Shader packs can use these within `#if HDR_MOD_INSTALLED` blocks to access display metadata.

### IMBlocker

#### `compat/imblocker/MixinKeyboardHandler` → `KeyboardHandler`

`@Inject` at `setup TAIL`: on Linux, if config permits, sets up a GLFW preedit callback via `GLFWIMEUtils.glfwSetPreeditCallback`. The callback feeds preedit text to IMBlocker's `UniversalIMEPreeditOverlay` by converting low‑level codepoint/block‑size arrays into a block list with correct caret positioning. This enables full Wayland IME support.

### Ixeris

A comprehensive set of 4 mixins that provide thread‑safety for Ixeris (a DXGI interop mod for Windows):

#### MixinDXGIStateManager

Cancellable `@Inject` at `replaceFbo HEAD`: when Ixeris is active and off the main thread, intercepts FBO replacement. For non‑zero or non‑Win32 FBOs, returns original. Otherwise, handles DXGI resize via Ixeris API, caches the swapchain texture, and calls `DXGIStateManager.replaceFboGLOnly()`.

#### MixinGLFWColorManagementUtils

Five cancellable `@Inject` mixins (one per GLFW query function) that dispatch each call to the main thread via `ixeris.api.query()`:
- `glfwGetWindowSdrWhiteLevel`
- `glfwGetWindowMinLuminance`
- `glfwGetWindowMaxLuminance`
- `glfwGetWindowPrimaries`
- `glfwGetWindowTransfer`

This is necessary because Ixeris may call these from off‑main‑thread render threads.

#### MixinGLFWIMEUtils

Eight mixins that route IME callbacks through dispatchers for thread safety:
- `glfwGetPreeditCursorRectangle` / `glfwSetPreeditCursorRectangle` — dispatched to main thread
- `glfwSetIMEStatusCallback` / `nglfwSetIMEStatusCallback` — routed through `IMEStatusCallbackDispatcher`
- `glfwSetPreeditCallback` / `nglfwSetPreeditCallback` — routed through `PreeditCallbackDispatcher`
- `glfwSetPreeditCandidateCallback` / `nglfwSetPreeditCandidateCallback` — routed through `PreeditCandidateCallbackDispatcher`

#### MixinTitieScreen

`@Inject` at `init HEAD`: after Ixeris initializes, schedules a validation of all callback dispatchers via `CallbackDispatchers_334.validateAll()` on the title screen init.

## How It All Fits Together

The pipeline flows as follows:

1. Plugin Load → Swap GLFW, detect compat mods
2. GLFW Init (`MixinRenderSystem`) → Set HDR window hints
3. Window Creation (`MixinWindow`) → 16‑bit float / 10‑bit UNORM framebuffer
4. Texture Allocation (`MixinGlDevice`) → RGBA16F for color buffers
5. Rendering Loop:
   - All render targets use HDR formats (`MixinRenderTarget`, `MixinMainTarget`)
   - Readbacks use `HALF_FLOAT` (`MixinGlCommandEncoder`)
   - FBO binding on Windows uses DXGI swapchain (`MixinGlStateManager`)
6. Pre‑Present Color Transform (`MixinRenderTarget.blitToScreen`):
   - `ColorTransformRenderer` converts internal HDR values to display‑encoded format (scRGB, PQ, etc.)
   - The transformed texture replaces the original in `presentTexture`
7. Screenshots (`MixinScreenshot`):
   - Intercepts vanilla F2 → uses `ColorTransformRenderer` → encodes as PNG‑J with Rec.2100 PQ ICC profile
8. Shader Integration (Iris compat):
   - Macros and uniforms provide HDR metadata to shader packs
9. IME (IMBlocker compat, `KeyboardHandler` mixin):
   - GLFW preedit callbacks bridge to IMBlocker overlay for full Wayland IME support
10. Thread Safety (Ixeris compat):
    All GLFW color management and IME queries are dispatched to the main thread when needed.