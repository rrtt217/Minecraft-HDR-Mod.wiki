# 1. Definition and Development of HDR Output
When we are talking about HDR in Minecraft, what are we actually refer to? The HDR Rendering is already possible ever since [Optifine#682](https://github.com/sp614x/optifine/issues/682); what we are lack of is _HDR Output_.

Of course, HDR Output is still not well-defined; but in this article I'll break it into several parts:
- Hardware: A Screen/Display with high dynamic range
    - High physical contrast (~1:10000)
    - Relatively high peak brightness (usually > 400 nit)
    - High native bit depth (>=10 bits)
- Software: System color management and high bit presentation
    - Color management API, in which you can (at least) get physical display properties and get/set the color properties (primaries/transfer function) of your window/surface
    - High bit depth (backbuffer) pixel format(like RGBA16F/R10G10B10A2) support

From 2017 to 2024 we gradually got HDR output support in both software and hardware: Windows/MacOS/Linux began to provide color management APIs; decent HDR displays begin to spread and gradually became generally accessible since OLED appeared or a bit earlier; newer Graphics APIs like DirectX and Vulkan even began to provide full-chain HDR within themselves.
# 2. The Limitation of Minecraft
Meanwhile, Minecraft (Java Edition) was still a game with so many old technology and stuck in OpenGL; HDR Rendering is never a thing in vanilla Minecraft Java, so HDR output was also never implemented. Even though Optifine and later Iris shaderpacks often used HDR Rendering, there was never a proper way to do HDR output pure in OpenGL at least on Windows, so the motivation to implement HDR output is almost zero.

# 3. The actual beginning
So when [Ptilopsis](https://github.com/Ptilopsis01) sent [a seemly random feature request](https://github.com/IrisShaders/Iris/issues/2282) about the possibility of HDR output in Minecraft, we might think that it would soon be stale and forgotten just like [Optifine#3166](https://github.com/sp614x/optifine/issues/3166) or other similiar issues. People were told again and again that OpenGL which Minecraft uses is not capable of output in HDR and HDR output would only be possible if Mojang decided to move to Vulkan or DirectX, which have easy built-in HDR output related API. And the issue was actually soon closed as not planned, but 2024 was not 2019. The HDR Modding community was already formed and grew day by day; Linux color management protocol was already on the way, while Windows and MacOS had already providing HDR APIs for years. Maybe we were only a step from HDR output in Minecraft.

Soon [IMS212](https://github.com/IMS212), one of the main developer of Iris, took up the idea again and tried for a while, with [Iris HDR 1](https://github.com/IrisShaders/Iris/commits/HDR), [Iris HDR 2](https://github.com/IrisShaders/Iris/commits/hdr2), and [GLFW 1](https://github.com/IMS212/glfw/commits/hdr), [GLFW 2](https://github.com/IMS212/glfw/commits/hdrWindows), but do not get much progress on Windows HDR output.

That's when [audaki](https://github.com/audaki) and [AnotherCommander](https://github.com/AnotherCommander) went in the discussion. They provided an idea to use RGBA16F buffer so that Windows automatically applies scRGB linear and we would get HDR support in just OpenGL (Whether we were actually still relying on internal DXGI seemed unclear but at least it seems simple). And [rhjdvsgsgks](https://github.com/rhjdvsgsgks) also tried that HDR branch on some existing shaders. Their idea were great; however IMS212 soon gave up the HDR plan, and the issue remained stale for a moment.

I came across that issue at about February 2025 when I switched from debian 12 bookworm to trixie (now 13) and got HDR support on KDE. I knew literally nothing about HDR and Minecraft shader coding then, and just followed rhjdvsgsgks's way to get HDR output in Minecraft. I did not use Iris HDR fork, because it has already outdated. Soon I found out that the UI was cooked because their sRGB color values were misinterpeted as PQ, and tried and failed to vibe code a mod to correct UI. Later I switched to vanilla core shader, and that worked, though vanilla terrain was still broken.
# 4. One Path: Modified GLFW and Tev
[tev](https://github.com/Tom94/tev) is a powerful HDR image viewer which also use GLFW as its backend (indirectly, by nanogui). Previously it already supported Mac EDR by running on a Metal layer, but when Linux was getting a verbose color management protocol this support seemed too limited, hence there's [Tev#312](https://github.com/Tom94/tev/issues/312). Soon someone tried IMS212's GLFW fork and it seemed to work, then Tom94 made the support more complete by switching to Wayland official color-management-v1 protocol instead of previous frog-color-manangement, combined Windows RGBA16F HDR output and Linux Wayland color-manangement, and provided a more user-friendly and clean GLFW color management APIs.

rhjdvsgsgks and Lassebq later came back to the Iris issue, and Lassebq once wrongly used tev's GLFW fork. It wouldn't work, since color management support wouldn't be supported if not enabled explicitly in that fork.

# 5. The Other Way: SpecialK and RenoDX
Let's leave GLFW things and take a look at RenoDX and HDR Den community. [XgarhontX](https://github.com/XgarhontX) is an active mod developer in RenoDX and HDR Den community, who have made several HDR mods for Windows games using RenoDX, including Minecraft Bedrock. In late September 2025, he released [HDR Mod w/ SpecialK For Minecraft Java](https://discord.com/channels/1408098019194310818/1420915310004797491/1421570521748865054), which utilized various tools like SpecialK and RenoDX to achieve creation of an HDR window, buffer upgrade, UI color correction, and more. He also made patches to shaderpacks to let them not clamp to [0,1] and do HDR instead of SDR tonemaps. The mod was getting more complete during October to December, but it had many drawbacks despite being feature-complete:
 - You probably cannot inject uniforms to shaders by these tools, so manual non-realtime brightness adjustment was a hard requirement. 
 - These tools heavily depends on Windows, so running this mod on Linux or macOS was almost impossible.
 - It was pretty hard to install and tended to cause bugs.

Later in January 2026 he [mirrored the thread to shaderLabs](https://discord.com/channels/237199950235041794/1462012990181212220/1462012993863811219), where he could get more shaderpack support and feedback. That was when I learned about the project. I was interested in the project because he provided nice tonemaps, but it was only for Windows and hard to fit into my setup. Nevertheless I shared something about my Linux HDR setup (only 8bit) and Tev GLFW things. XgarhontX (DabVeed on Discord) surprisingly replied and somehow get me motivated to achieve high bit depth window and Windows support by Tev GLFW. That was when all things went together.

# 6. When All Things Went Together
Eariler I created a Minecraft mod project simply called `hdr_mod` with class name `xyz.rrtt217.HDRMod` by [Architectury Template](https://generate.architectury.dev/), taking it as random attempts to achieve HDR output in Minecraft, just like the previous vibe-coded one (also in same folder called `what-is-the-mod`). Just on 7th February 2026 I put Tev GLFW and buffer upgrade together, and switched to Windows for a while to confirm the backbuffer and main target color buffer were all properly upgraded by my mixins and GLFW hints, when I also found a bug that stopped Windows Intel from activating HDR properly ([Tev#410](https://github.com/Tom94/tev/issues/410)) and found a workaround by using Mesa D3D12.

Later I switched back to Linux to confirm buffer upgrade, and it worked! Soon I made [a library extractor](https://github.com/rrtt217/Minecraft-HDR-Mod/blob/master/common/src/main/java/xyz/rrtt217/HDRMod/util/LibraryExtractor.java) to eliminate the need to manually set JVM parameters and released v0.0.1 on 11th February. But the UI color was still uncorrected and cooked, which was also one of the reason why IMS212 gave up the previous HDR attempt. I still insisted on utilizing GUI core shaders to do UI color correction, which might be easy but would break many resourcepacks.

Just one day after that DabVeed and I are talking about how to do UI color correction. That's when DabVeed suggested sRGB encoding shader output in shaderpack and sRGB decoding everything to target primaries/tf, so we didn't need to do color correction seperately to UI anymore. This approach was widely taken in HDR Modding community, and was often done by Reshade Fx shaders. I called the decoding-everything pass `before_blit` or `main_target_blit` because it was literally done just before or during MainTarget called its blitToScreen(). What I needed was just recreating those Reshade Fx shaders ingame by Mojang's Blaze3D.

It took me another day to achieve `before_blit` pass. The original pass was not optimal and broke vanilla screenshot, so it was superseded by the current apporach. DabVeed helped me to fix WCG by sRGBEncodesSafe/sRGBDecodeSafe and scale brightness values right. After I finished some UBO stuffs, I released v0.1.0, which was considered the first feature-complete version. 

Another day passed and I came to fix some bugs about lib loading and macro defines on Windows, and released v0.1.1. The same day someone was unable to start his game and I did many fixes, only to find out that I use Debug instead of Release profile. The Debug libs linked against debug vcruntime, which wasn't present for regular users. I quickly fixed the bug and relesed v0.1.2.

0.2.0 was a rename update, and I was preparing for HDR screenshot after that. On 15th February I finished HDR screenshot with a pure-java lib called pngj, which was supposed to be fast and capable to write cICP and released v0.3.0. The HDR screenshot system was seperate from vanilla, because vanilla NativeImage could not handle 16bpc PNGs. I also put my mod on Modrinth, though the review passed after v1.0.0 release.

Between v0.3.0 and v1.0.0 I fixed various bugs and added some new features, and then started backporting the mod to 1.21.10, 1.21.1, and 1.20.1. In v1.1.0 I added macOS support. And that's all of my HDR Mod and the HDR output in Minecraft.
# 7. Present and Future
Mojang [announced the switch to Vulkan](https://www.minecraft.net/zh-hans/article/another-step-towards-vibrant-visuals-for-java-edition) on 18th February. Surely HDR output in Vulkan will be easier, and IMS plans to make HDR output a requirement in Aperture, the successor of Iris. So my HDR Mod may only live for months and be dead when Mojang switched to Vulkan.

Nevertheless I'm planning to add even more features and port the mod to even more versions. Currently one huge feature missing is Replay Mod HDR videos import, and no Optifine compat is implemented yet. 

Hopefully we can enjoy HDR output from now on.