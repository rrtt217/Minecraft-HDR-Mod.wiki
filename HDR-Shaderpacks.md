# Intro
Below are shaderpacks ready for HDR output out of the box using values from HDRMod config menu.<br>
These are tested, where tonemap extension is respectful to SDR, and all post FX are made to support HDR values.<br>

> [!IMPORTANT]
> Wide Color Gamut (or not) doesn't require any HDRMod or shader mod (Iris/Oculus) config changes.

> [!WARNING]
> Comparison pictures are 1000 nits peak @ 203 nits paper white.<br>
> (If Windows, use a Chromium based browser, and set [30 in Windows "HDR/SDR brightness balance" slider](https://www.youtube.com/watch?v=J9dRP5xF-Ss) for 200 nits paper white.)

> [!TIP]
> Pics are HD, so open in new tab for full size.

***

# Photon
Original Repo: https://github.com/sixthsurge/photon

| Download | Wide Color Gamut | Notices |
| :---: | :---: | :--- |
| [Forked Repo](https://github.com/rrtt217/photon/tree/hdr-clean)<br>(Click green `<> Code`, download zip, & extract.) | ✅ BT2020 | After tonemap, there is optional SDR HSL user color grading that can't be 100% preserved. |

| SDR | HDR |
| :---: | :---: |
| Lottes | Lottes, Reinhard Shoulder Replacement |
| <img alt="2026-06-02_23 33 10_hdr 063311_-2" src="https://github.com/user-attachments/assets/c576aa73-13f8-415c-915b-e5f9edbae1a1" /> | <img alt="2026-06-02_23 32 59_hdr 063301_-2" src="https://github.com/user-attachments/assets/5540069a-e9f9-4bf8-b87e-81f3967d7a16" /> |

***

# Complementary
Original Repo: https://github.com/ComplementaryDevelopment/ComplementaryReimagined

| Download | Wide Color Gamut | Notices |
| :---: | :---: | :--- |
| [Forked Repo](https://github.com/rrtt217/ComplementaryReimagined-hdr/tree/hdr-clean)<br>(Click green `<> Code`, download zip, & extract.) | ❌ BT709 | - After tonemap, there is optional SDR user color grading that can't be 100% preserved.<br>- Removed power from IPBR emission curve for more linearity. |

| SDR | HDR |
| :---: | :---: |
| Lottes, High Passed, Path to White | Lottes, Reinhard Shoulder Replacement, High Passed, Reduced Path to White |
| <img alt="2026-06-05_11 36 16_hdr 183618_-2" src="https://github.com/user-attachments/assets/6827b74e-9ff2-44ff-bc51-15cc4ba3da42" /> | <img alt="2026-06-05_11 35 46_hdr 183547_-2" src="https://github.com/user-attachments/assets/e9eb3be9-9866-4517-8d30-daa239e45574" /> |

### Euphoria Patches
- Since no repo is available, and the shaderpack is generated on launch, it requires manual patching (slight coding knowledge needed).
- https://docs.google.com/document/d/1obuYnRTlaqUpiqBq2P6V-_eXvRaSgTB6qboJaC4Fojk/edit?tab=t.j2mj8mma5swv
- The link provided now is based on r5.9/EP 1.10, so the git reset command will have to be changed:
      `git reset --soft 7c784f3a3bfe5a997f1393ea036e4e2d9789f1be`

***

# Bliss
Original Repo: https://github.com/X0nk/Bliss-Shader

| Download | Wide Color Gamut | Notices |
| :---: | :---: | :--- |
| [Forked Repo (Stable branch)](https://github.com/XgarhontX/Bliss-Shader-hdr/tree/hdr-clean)<br>[Forked Repo (Unstable branch)](https://github.com/rrtt217/Bliss-Shader/tree/hdr)<br>(Click green `<> Code`, download zip, & extract.) | ❌ BT709 | After tonemap, there is optional luma curves and saturation crosstalk that can't be 100% preserved. |

| SDR | HDR |
| :---: | :---: |
| AgX Minimal, Saturation Boost by ASC CDL | AgX Curves Only, NeuTwo Shoulder Replacement, Saturation Boost by ASC CDL |
| <img alt="2026-06-06_00 51 25_hdr 075127_" src="https://github.com/user-attachments/assets/398a188e-307d-40e6-afeb-60ef945bd6ee" /> | <img alt="2026-06-06_00 52 40_hdr 075242_" src="https://github.com/user-attachments/assets/662ae0f4-4b3c-4244-9834-f52b3052fac6" /> |

***

### ARTShade
Original Download: https://modrinth.com/shader/artshade/versions
- Officially included, though requires turning it on in shaderpack settings.

***

### IterationRP
Original Download: https://afdian.com/a/tahnass
- Has HDR support by dev.

***

### Revelation
Original Download: https://github.com/HaringPro/Revelation
- Has HDR support by dev.

***

# Others
https://docs.google.com/spreadsheets/d/1WgOqKED2FxC11-2oyW4aBIyl8tAHo-8WJ7JPxhYAO2Q/edit?usp=sharing
- A spreadsheet containing older modifications to other shaderpacks.
- Done in bulk and generic, they are serviceable, but may stray from SDR look.