# 1. Definition and Development of HDR Output
When we talk about HDR in Minecraft, what are we actually referring to? HDR rendering has already been possible since [Optifine#682](https://github.com/sp614x/optifine/issues/682); what we have lacked is _HDR output_.

Of course, HDR output is still not well-defined, but in this article I'll break it down into several parts:
- Hardware: A screen/display with high dynamic range
    - High physical contrast (~1:10000)
    - Relatively high peak brightness (usually > 400 nits)
    - High native bit depth (≥10 bits)
- Software: System color management and high-bit presentation
    - Color management APIs, which allow you to (at least) obtain physical display properties and get/set the color properties (primaries/transfer function) of your window/surface
    - Support for high-bit-depth (backbuffer) pixel formats (e.g., RGBA16F, R10G10B10A2)

From 2017 to 2024, we gradually gained HDR output support in both software and hardware: Windows, macOS, and Linux began to provide color management APIs; decent HDR displays started to spread and became generally accessible with the advent of OLED and even earlier; newer graphics APIs like DirectX and Vulkan began to offer full-chain HDR support within themselves.

# 2. The Limitation of Minecraft
Meanwhile, Minecraft (Java Edition) remained a game built on older technology, still tied to OpenGL. HDR rendering was never a part of vanilla Minecraft Java, so HDR output was never implemented. Even though Optifine and later Iris shaderpacks often used HDR rendering, there was no proper way to achieve HDR output purely in OpenGL, at least on Windows, so the motivation to implement HDR output was nearly zero.

# 3. The Actual Beginning
When [Ptilopsis](https://github.com/Ptilopsis01) submitted [a seemingly random feature request](https://github.com/IrisShaders/Iris/issues/2282) about the possibility of HDR output in Minecraft, one might have thought it would soon become stale and forgotten, just like [Optifine#3166](https://github.com/sp614x/optifine/issues/3166) or other similar issues. People were told repeatedly that OpenGL—which Minecraft uses—was not capable of HDR output, and that HDR output would only be possible if Mojang decided to move to Vulkan or DirectX, which have built-in HDR output APIs. The issue was indeed closed as "not planned," but 2024 was not 2019. The HDR modding community had already formed and was growing day by day; the Linux color management protocol was already underway, while Windows and macOS had been providing HDR APIs for years. Perhaps we were only one step away from HDR output in Minecraft.

Soon [IMS212](https://github.com/IMS212), one of the main developers of Iris, revisited the idea and experimented for a while with [Iris HDR 1](https://github.com/IrisShaders/Iris/commits/HDR), [Iris HDR 2](https://github.com/IrisShaders/Iris/commits/hdr2), and [GLFW 1](https://github.com/IMS212/glfw/commits/hdr), [GLFW 2](https://github.com/IMS212/glfw/commits/hdrWindows), but did not make much progress on Windows HDR output.

That was when [audaki](https://github.com/audaki) and [AnotherCommander](https://github.com/AnotherCommander) entered the discussion. They proposed using an RGBA16F buffer so that Windows would automatically apply scRGB linear, and we could achieve HDR support in just OpenGL (whether we were actually still relying on internal DXGI seemed unclear, but at least it appeared simple). [rhjdvsgsgks](https://github.com/rhjdvsgsgks) also tried that HDR branch on some existing shaders. Their idea was great; however, IMS212 soon gave up on the HDR plan, and the issue remained dormant for a while.

I came across that issue around February 2025, when I switched from Debian 12 Bookworm to Trixie (now 13) and got HDR support on KDE. I knew virtually nothing about HDR or Minecraft shader coding at the time, and simply followed rhjdvsgsgks's method to get HDR output in Minecraft. I did not use the Iris HDR fork because it had already become outdated. Soon I discovered that the UI was "cooked"—its sRGB color values were misinterpreted as PQ—and I tried, unsuccessfully, to "vibe code" a mod to correct the UI. Later I switched to vanilla core shaders, and that worked, though vanilla terrain was still broken.

# 4. One Path: Modified GLFW and Tev
[tev](https://github.com/Tom94/tev) is a powerful HDR image viewer that also uses GLFW as its backend (indirectly, via nanogui). It had previously supported Mac EDR by running on a Metal layer, but as Linux gained a more verbose color management protocol, this support seemed too limited, leading to [Tev#312](https://github.com/Tom94/tev/issues/312). Soon someone tried IMS212's GLFW fork, and it appeared to work; then Tom94 made the support more complete by switching to the official Wayland `color-management-v1` protocol instead of the previous `frog-color-management`, combined Windows RGBA16F HDR output and Linux Wayland color management, and provided a more user-friendly and clean set of GLFW color management APIs.

rhjdvsgsgks and Lassebq later returned to the Iris issue, and Lassebq once mistakenly used tev's GLFW fork. It wouldn't work, since color management support would not be enabled unless explicitly requested in that fork.

# 5. The Other Way: SpecialK and RenoDX
Let's leave GLFW matters aside and take a look at RenoDX and the HDR Den community. [XgarhontX](https://github.com/XgarhontX) is an active mod developer in the RenoDX and HDR Den community, having created several HDR mods for Windows games using RenoDX, including Minecraft Bedrock. In late September 2025, he released [HDR Mod w/ SpecialK For Minecraft Java](https://discord.com/channels/1408098019194310818/1420915310004797491/1421570521748865054), which utilized various tools like SpecialK and RenoDX to create an HDR window, upgrade buffers, correct UI colors, and more. He also made patches to shaderpacks to prevent them from clamping to [0,1] and to use HDR instead of SDR tonemaps. The mod grew more complete during October to December, but despite being feature‑complete, it had several drawbacks:
 - Injecting uniforms into shaders with these tools was likely not possible, so manual (non‑realtime) brightness adjustment was a hard requirement.
 - These tools heavily depended on Windows, making it nearly impossible to run the mod on Linux or macOS.
 - Installation was fairly difficult and prone to bugs.

Later, in January 2026, he [mirrored the thread to shaderLabs](https://discord.com/channels/237199950235041794/1462012990181212220/1462012993863811219), where he could get more shaderpack support and feedback. That was when I learned about the project. I was interested because he provided nice tonemaps, but it was Windows‑only and hard to fit into my setup. Nevertheless, I shared some details about my Linux HDR setup (only 8‑bit) and the Tev GLFW approach. XgarhontX (DabVeed on Discord) surprisingly replied and somehow motivated me to achieve a high‑bit‑depth window and Windows support using Tev GLFW. That was when everything came together.

# 6. When All Things Came Together
Earlier, I had created a Minecraft mod project simply called `hdr_mod` with class name `xyz.rrtt217.HDRMod` using the [Architectury Template](https://generate.architectury.dev/), treating it as random attempts to achieve HDR output in Minecraft—much like the previous "vibe‑coded" one (also in the same folder, called `what-is-the-mod`). On 7th February 2026, I combined Tev GLFW and buffer upgrades, and switched to Windows for a while to confirm that the backbuffer and main target color buffer were properly upgraded by my mixins and GLFW hints. I also discovered a bug that prevented Windows Intel from activating HDR properly ([Tev#410](https://github.com/Tom94/tev/issues/410)) and found a workaround using Mesa D3D12.

Later, I switched back to Linux to confirm the buffer upgrade, and it worked! Soon I made [a library extractor](https://github.com/rrtt217/Minecraft-HDR-Mod/blob/master/common/src/main/java/xyz/rrtt217/HDRMod/util/LibraryExtractor.java) to eliminate the need to manually set JVM parameters, and released v0.0.1 on 11th February. However, the UI color was still uncorrected and "cooked"—one of the reasons IMS212 had abandoned the previous HDR attempt. I still insisted on using GUI core shaders for UI color correction, which might have been easy but would break many resource packs.

Just one day later, DabVeed and I discussed how to handle UI color correction. DabVeed suggested encoding shader output as sRGB in the shaderpack and then decoding everything to the target primaries/transfer function, so we wouldn't need separate UI color correction. This approach was widely used in the HDR modding community, often implemented via Reshade FX shaders. I called this decoding pass `before_blit` or `main_target_blit` because it was performed just before or during the `blitToScreen()` call on the main target. What I needed was to recreate those Reshade FX shaders in‑game using Mojang's Blaze3D.

It took me another day to implement the `before_blit` pass. The initial version was not optimal and broke vanilla screenshots, so it was superseded by the current approach. DabVeed helped me fix wide color gamut (WCG) by using `sRGBEncodeSafe`/`sRGBDecodeSafe` and scaling brightness values correctly. After finishing some UBO work, I released v0.1.0, which was considered the first feature‑complete version.

Another day passed, and I fixed some bugs related to library loading and macro definitions on Windows, releasing v0.1.1. That same day, someone was unable to start their game, and after many fixes, I discovered that I had been using the Debug profile instead of Release. The Debug libraries linked against a debug VCRuntime, which regular users lacked. I quickly fixed the bug and released v0.1.2.

Version 0.2.0 was a rename update, and I began preparing for HDR screenshots after that. On 15th February, I implemented HDR screenshots using a pure‑Java library called `pngj`, which was fast and capable of writing iCCP chunks, and released v0.3.0. The HDR screenshot system was separate from the vanilla one because `NativeImage` could not handle 16‑bit‑per‑channel PNGs. I also uploaded my mod to Modrinth, though the review only passed after the v1.0.0 release.

Between v0.3.0 and v1.0.0, I fixed various bugs and added new features, then started backporting the mod to 1.21.10, 1.21.1, and 1.20.1. In v1.1.0, I added macOS support. And that, in essence, is the story of my HDR mod and HDR output in Minecraft.

# 7. Present and Future
On 18th February, Mojang [announced the switch to Vulkan](https://www.minecraft.net/zh-hans/article/another-step-towards-vibrant-visuals-for-java-edition). Undoubtedly, HDR output in Vulkan will be easier, and IMS plans to make HDR output a requirement in Aperture, the successor to Iris. Thus, my HDR mod may only live for a few months and become obsolete once Mojang completes the Vulkan transition.

Nevertheless, I plan to add even more features and port the mod to even more versions. Currently, a major missing feature is support for Replay Mod HDR video export, and Optifine compatibility has not yet been implemented.

For now, though, we can finally enjoy HDR output in Minecraft—a milestone that once seemed out of reach. Whether my mod becomes a temporary bridge or a lasting solution, it has been an exciting journey to see the community's persistence and creativity finally bring true HDR to the Java Edition.