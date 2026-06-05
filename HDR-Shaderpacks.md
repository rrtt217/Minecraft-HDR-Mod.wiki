# Intro
Below are shaderpacks ready for HDR output out of the box using values from HDRMod config menu.<br>
These are tested, where tonemap extension is respectful to SDR, and all post FX are made to support HDR values.<br>

> [!IMPORTANT]
> Wide Color Gamut (or not) doesn't require any HDRMod config changes.

> [!WARNING]
> Comparison pictures are 1000 nits peak @ 203 nits paper white.<br>
> (If Windows, use a Chromium based browser, and set [30 in Windows "HDR/SDR brightness balance" slider](https://www.youtube.com/watch?v=J9dRP5xF-Ss) for 200 nits paper white.)

> [!TIP]
> If pics are not loading, click on them to open the image hosting site.

***

# Photon
Original Repo: https://github.com/sixthsurge/photon

| Download | Wide Color Gamut | Notices |
| :---: | :---: | :--- |
| [Forked Repo](https://github.com/rrtt217/photon/tree/hdr-clean)<br>(Click `<> Code`, download zip, & extract.) | ✅ BT2020 | After tonemap, there is optional SDR HSL user color grading that can't be 100% preserved for HDR. |

| SDR (Lottes) | HDR (Lottes, Reinhard Shoulder Replacement) |
| :---: | :---: |
| [![2026-06-02-23-33-10-hdr-063311.png](https://i.postimg.cc/d0YHs4T6/2026-06-02-23-33-10-hdr-063311.png)](https://postimg.cc/qN1XQcw6) | [![2026-06-02-23-32-59-hdr-063301.png](https://i.postimg.cc/5tV74nF3/2026-06-02-23-32-59-hdr-063301.png)](https://postimg.cc/Wd56Sm8F) |

# Complementary
Original Repo: https://github.com/ComplementaryDevelopment/ComplementaryReimagined

| Download | Wide Color Gamut | Notices |
| :---: | :---: | :--- |
| [Forked Repo](https://github.com/XgarhontX/ComplementaryReimagined-hdr/tree/hdr-clean)<br>(Click `<> Code`, download zip, & extract.) | ❌ BT709 | - After tonemap, there is optional SDR user color grading that can't be 100% preserved for HDR.<br>- Removed power from IPBR emission curve for more linearity. |

| SDR (Lottes, High Passed, Path to White) | HDR (Lottes, Reinhard Shoulder Replacement, High Passed, Reduced Path to White) |
| :---: | :---: |
| [![2026-06-05-11-36-16-hdr-183618.png](https://i.postimg.cc/8CkxCzxG/2026-06-05-11-36-16-hdr-183618.png)](https://postimg.cc/rDbfnM8Z) | [![2026-06-05-11-35-46-hdr-183547.png](https://i.postimg.cc/CxsWYqr5/2026-06-05-11-35-46-hdr-183547.png)](https://postimg.cc/184WrfQ1) |

### Euphoria Patches
- Since no repo is available, and the shaderpack is generated on launch, it requires manual patching (slight coding knowledge needed).
- https://docs.google.com/document/d/1obuYnRTlaqUpiqBq2P6V-_eXvRaSgTB6qboJaC4Fojk/edit?tab=t.j2mj8mma5swv

# Others
https://docs.google.com/spreadsheets/d/1WgOqKED2FxC11-2oyW4aBIyl8tAHo-8WJ7JPxhYAO2Q/edit?usp=sharing
- A spreadsheet containing older modifications to other shaderpacks.
- Done in bulk and generic, they are serviceable, but may stray from SDR look.