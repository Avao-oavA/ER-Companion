<p align="center">
  <img src="./er-companion.png" alt="ER Companion — Unofficial Elden Ring launcher for co-op, graphics and diagnostics" width="100%">
</p>

<p align="center">
  <strong>ER Companion is an unofficial Elden Ring mod launcher for Windows x64.</strong><br>
  Set up Seamless Co-op with friends, tune offline graphics and check whether NVIDIA DLSS and Frame Generation are working.
</p>

<p align="center">
  <a href="https://github.com/Avao-oavA/ER-Companion/releases/download/v4.0.0-preview/ER-Companion-4.0.0-Preview-x64-Setup.zip"><img src="./download-preview.png" width="360" alt="Download ER Companion 4.0.0 Preview for Windows x64"></a>
</p>

<p align="center">
  <a href="https://github.com/Avao-oavA/ER-Companion/releases/download/v4.0.0-preview/ER-Companion-4.0.0-Preview-x64-Setup.zip">Installer ZIP · 10.5 MiB</a> &nbsp; · &nbsp;
  <a href="https://github.com/Avao-oavA/ER-Companion/releases/tag/v4.0.0-preview">Release notes</a> &nbsp; · &nbsp;
  <a href="https://github.com/Avao-oavA/ER-Companion/releases/download/v4.0.0-preview/SHA256SUMS.txt">SHA-256</a> &nbsp; · &nbsp;
  <a href="https://github.com/Avao-oavA/ER-Companion/releases">All releases</a>
</p>

> [!IMPORTANT]
> **Want to play in the same world?** Each player needs a licensed copy of Elden Ring, an online Steam session and Seamless Co-op. **Direct LAN** lets up to six people organize a party without Steam. It does not synchronize the game world, combat, quests or saves.

## What can I do with it?

| Goal | How ER Companion helps |
| --- | --- |
| **Start a Seamless Co-op session** | Compare game builds and mod versions, agree on difficulty and launch the game through Steam. |
| **Organize a Direct LAN party** | Share a private `LAN4-` invite over a trusted LAN or VPN. Lock the lobby, reconnect after a drop and start a ready countdown. |
| **Tune offline graphics** | Manage mod profiles with ModEngine 3, adjust the FPS limit with UnlockTheFps and configure DLSS, Reflex and Frame Generation on supported hardware. |
| **Diagnose low FPS** | Check graphics plug-in events and compare frame times with Frame Generation off and at 2×. Use the same route and settings for both runs. |

## Getting started

**Requirements** · Windows 10 or 11 x64, .NET Framework 4.7.2 or later, and Microsoft Edge WebView2 Evergreen. Some features download third-party tools on first use.

1. **Prepare the game.** Run Elden Ring once to create its graphics settings, then exit. Back up your saves and close any older copy of ER Companion.
2. **Verify the installer.** Download `ER-Companion-4.0.0-Preview-x64-Setup.zip` and compare its SHA-256 with `SHA256SUMS.txt`. GitHub's automatic source archives do not contain the installer.
3. **Install and launch.** Extract the ZIP, read `README.txt` and run `ER-Companion-Setup-4.0.0-Preview-x64.exe`. Open ER Companion from Start and select `eldenring.exe` if prompted.

**Preview status** · The installer is unsigned. Tests so far cover simulated devices and local processes. In-game performance on physical GPUs and co-op between separate Windows PCs remain unverified. Use the graphics add-on offline only and keep modded sessions away from official matchmaking.

## Third-party credits and licenses

Thank you to the developers and contributors whose work makes these features possible. The links below lead to the original projects and their terms. ER Companion downloads the following tools on demand when you select the corresponding features.

| Project | Developer | Role in ER Companion | License or permissions |
| --- | --- | --- | --- |
| [Seamless Co-op](https://www.nexusmods.com/eldenring/mods/510) | Yui | Shared-world multiplayer | [Author's permissions](https://www.nexusmods.com/eldenring/mods/510) · [2.0.3 download mirror](https://github.com/yuiamoroll/EldenRingSeamlessCoopRelease/releases/tag/v2.0.3) |
| [ModEngine 3 (me3) 0.14.0](https://github.com/garyttierney/me3/tree/v0.14.0) | Gary Tierney and contributors | Loads selected mod profiles | [MIT / Apache-2.0](https://github.com/garyttierney/me3/tree/v0.14.0#license) for code. The logo is excluded. |
| [UnlockTheFps 0.4.4](https://github.com/YmdElfDev/EldenRing-UnlockTheFps/tree/v0.4.4) | YmdElf (Luna) · YmdElfDev | Adjusts the frame rate limit | [GPL-3.0-only](https://github.com/YmdElfDev/EldenRing-UnlockTheFps/blob/v0.4.4/LICENSE.md) · [Third-party notices](https://github.com/YmdElfDev/EldenRing-UnlockTheFps/blob/v0.4.4/THIRD_PARTY_NOTICES.md) |
| [EldenRingDLSS 0.4.7](https://github.com/masonpetrosky/EldenRingDLSS/tree/v0.4.7) | Mason Petrosky | Adds DLSS, Frame Generation and Reflex for offline play | [MIT](https://github.com/masonpetrosky/EldenRingDLSS/blob/v0.4.7/LICENSE) for the add-on's own code · [SDK and library terms](https://github.com/masonpetrosky/EldenRingDLSS/tree/v0.4.7#credits-and-licenses) |
| [ReShade 6.9.1](https://reshade.me/) | Patrick Mours (crosire) and contributors | Hosts graphics add-ons | [BSD-3-Clause](https://github.com/crosire/reshade/blob/main/LICENSE.md) |
| [PresentMon 2.6.1](https://github.com/GameTechDev/PresentMon/tree/v2.6.1) | Intel and the PresentMon contributors | Captures frame timing for optional performance comparisons | [MIT](https://github.com/GameTechDev/PresentMon/blob/v2.6.1/LICENSE.txt) · [Third-party notices](https://github.com/GameTechDev/PresentMon/blob/v2.6.1/THIRD_PARTY.txt) |

**Seamless Co-op localization.** ER Companion includes adaptations of Yui's co-op item names and descriptions. The mod's DLL and launcher are downloaded separately. Permission to redistribute the adapted text has not been verified. Please consult the author's permissions before reusing it.

**NVIDIA components.** [Streamline](https://github.com/NVIDIA-RTX/Streamline) provides the interfaces used by the graphics add-on. Its [source license](https://github.com/NVIDIA-RTX/Streamline/blob/main/license.txt) does not cover all SDK components. NVIDIA's separate terms for DLSS, Frame Generation and Reflex accompany the upstream packages.

### Included components and installer

The ZIP contains `README.txt`. The following paths are relative to the ER Companion installation folder.

| Component and contributors | What ships with the preview | License and notice files |
| --- | --- | --- |
| [CPython 3.14.11](https://www.python.org/) · Python Software Foundation and contributors | Embedded Python runtime | [PSF License Agreement and third-party terms](https://docs.python.org/3.14/license.html) · `App/Runtime/LICENSE.txt` |
| [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) · Microsoft | SDK libraries and loader for the launcher's interface. The Evergreen Runtime is a separate prerequisite. | `App/Licenses/WebView2-LICENSE.txt` and `WebView2-NOTICE.txt` in the same folder |
| [ReShade API](https://github.com/crosire/reshade) · Patrick Mours | Add-on API material in ER Companion View | BSD-3-Clause · `App/Licenses/ReShade-LICENSE.md` |
| [Dear ImGui](https://github.com/ocornut/imgui) · Omar Cornut and contributors | Interface material in ER Companion View | [MIT](https://github.com/ocornut/imgui/blob/master/LICENSE.txt) · `App/Licenses/ImGui-LICENSE.txt` |

The embedded runtime also uses [OpenSSL](https://github.com/openssl/openssl/blob/openssl-3.5/LICENSE.txt), [SQLite](https://sqlite.org/copyright.html), [libffi](https://github.com/libffi/libffi/blob/master/LICENSE), [LibTomMath](https://github.com/libtom/libtommath/blob/develop/LICENSE) and Microsoft runtime libraries. The Windows installer was built with [NSIS 3.08](https://nsis.sourceforge.io/License). The NSIS project documents separate terms for its compression modules.

### Optional integrations

- **[ermod-engine public interfaces](https://github.com/Benehiko/elden-ring-mods)** by Alano Terblanche (Benehiko) and contributors. The included Lua observer uses the public interface documentation. The upstream project's [Apache-2.0 license](https://github.com/Benehiko/elden-ring-mods/blob/main/LICENSE) and [notice](https://github.com/Benehiko/elden-ring-mods/blob/main/NOTICE) cover the public project materials only. The engine is separate. See `Optional/README.txt`, `App/Licenses/ermod-public-LICENSE.txt` and `App/Licenses/ermod-public-NOTICE.txt`.
- **[GPC-Upscaler for Elden Ring](https://www.nexusmods.com/eldenring/mods/11858)** by GPC-Surgeon. ER Companion can detect an existing installation. Obtain it separately under the author's proprietary terms.

### Disclaimer

ER Companion is an unofficial, noncommercial community project. It is independent of FromSoftware, Bandai Namco, Valve, NVIDIA and the projects credited above. These credits do not imply sponsorship or endorsement. Each owner retains the rights to their work and trademarks. The licenses listed here apply to the corresponding components. They grant no rights to Elden Ring game assets or to unrelated third-party content.
