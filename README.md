<p align="center">
  <img src="./er-companion.png" alt="ER Companion — Elden Ring co-op, graphics and diagnostics" width="100%">
</p>

<p align="center">
  <strong>ER Companion is an unofficial Elden Ring mod launcher for Windows x64.</strong><br>
  Set up Seamless Co-op with friends, back up saves and troubleshoot NVIDIA DLSS and Frame Generation.
</p>

<p align="center">
  <a href="https://github.com/Avao-oavA/ER-Companion/releases/download/v4.0.0/ER-Companion-4.0.0-x64-Portable.zip"><img src="./download-windows.svg" width="374" alt="Download ER Companion 4.0.0 for Windows x64"></a>
</p>

<p align="center">
  <a href="https://github.com/Avao-oavA/ER-Companion/releases/download/v4.0.0/ER-Companion-4.0.0-x64-Portable.zip"><strong>Portable ZIP · 12.7 MiB</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/Avao-oavA/ER-Companion/releases/tag/v4.0.0">4.0.0 release notes</a> &nbsp; · &nbsp;
  <a href="https://github.com/Avao-oavA/ER-Companion/releases/download/v4.0.0/SHA256SUMS.txt">SHA-256</a> &nbsp; · &nbsp;
  <a href="https://github.com/Avao-oavA/ER-Companion/releases">Release history</a>
</p>

> [!IMPORTANT]
> **Playing in the same Elden Ring world requires Steam online and Seamless Co-op.** Direct LAN supports private parties of up to six people without Steam. The independent session lab synchronizes a separate test grid only. It cannot synchronize Elden Ring characters, bosses, quests or saves.

## What can I do with it?

| Goal | How ER Companion helps |
| --- | --- |
| **Play with friends** | Check Steam, compare game and mod versions, agree on difficulty and join a private Seamless Co-op session. |
| **Know when the host leaves** | Guests can use optional local text recognition to watch for a named departure. Start with alerts only. See the experimental [guest helper](#when-the-host-leaves). |
| **Protect save files** | Keep local backups before launch and after a detected exit. Review accounts, save types and dates before restoring. |
| **Organize a Direct LAN party** | Share a private LAN4 invitation over a trusted LAN or VPN. Lock the room, compare profiles, reconnect and start a ready countdown. |
| **Tune offline graphics** | Manage ModEngine 3 profiles, set an FPS limit with UnlockTheFps and configure DLSS, Reflex and Frame Generation on supported hardware. |
| **Diagnose frame drops** | Check graphics add-on events, compare frame times with Frame Generation off and at 2×, and review previous capture results. |

## Getting started

**Requirements** · Windows 10 or 11 x64, .NET Framework 4.7.2 or later and Microsoft Edge WebView2 Evergreen. Some features download third-party tools on first use. The portable build is unsigned.

1. **Back up your saves.** Run your licensed game once, exit it and close any older copy of the launcher.
2. **Download the portable ZIP** from the button above. Compare the file's SHA-256 with the linked checksum. GitHub's automatic source archives do not contain the launcher.
3. **Extract the entire ZIP** into a new writable folder outside the game and any previous version. Read `README.txt` and open `ER-Companion.exe`. No installer is required.
4. **Choose how to play.** For a shared world, sign in to Steam, stay online and use Seamless Co-op. If prompted, choose **Open Steam** and then **Retry**. Use graphics add-ons offline and keep mods away from official matchmaking.

**Upgrading from a preview?** Version 4.0.0 supersedes both previews. Preview 2 users can also check for updates in **Tools**. Keep the previous installation separate until you have verified your new copy. Restore a save only when you intend to replace progress.

## When the host leaves

**Experimental, off by default.** Guests using a direct Steam invitation can open **Co-op & reconnect** after joining a private 2.0.3 session through this launcher. No Direct LAN room is required. Enter the host's unique display name. The local sample test uses generated text and cannot send keys.

- **Alerts only** watches for the named departure in the foreground game window. If still connected, use Separation Mist yourself.
- **Allow one R press** requires a successful live window check and your explicit consent. The selected quick item must visibly read **Separation Mist** and R must be your Use Item key. The helper rechecks the new departure message, item and foreground game before one attempt. You handle any confirmation yourself.
- **Limitations** include missed or mistaken names, silent disconnects and focus changes. A key attempt cannot establish that you returned to your world. Verify the result in the game. Full instructions and privacy details are in `README.txt`.

The helper uses the mod's original English text. Window recognition needs Windows 10 1903 or later and English OCR. Chinese names also need Simplified Chinese OCR. The launcher supports English, Simplified Chinese, Traditional Chinese, French, Japanese and Spanish.

## Try the independent session lab

Under **Direct LAN**, choose **Run both sides on this PC**. Move the green marker and use Pulse near the shared target, then try a short interruption or end the test as host. The test restores a guest's personal grid on closure or sustained connection loss. Across multiple PCs, each person must join the test separately. This demonstration is independent of game progress.

**Testing scope** · One Windows PC with six processes, loopback TLS, generated windows, simulated key requests and disposable saves. Two-PC sessions, live in-game return, real saves and GPU output remain unverified.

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

**Seamless Co-op localization.** Version 4.0.0 uses the original English text from the separately downloaded mod. The portable archive excludes the adapted co-op item catalog from the first preview.

**NVIDIA components.** [Streamline](https://github.com/NVIDIA-RTX/Streamline) provides the interfaces used by the graphics add-on. Its [source license](https://github.com/NVIDIA-RTX/Streamline/blob/main/license.txt) does not cover all SDK components. NVIDIA's separate terms for DLSS, Frame Generation and Reflex accompany the upstream packages.

### Included components

The ZIP contains `README.txt`. The following paths are relative to the ER Companion portable folder.

| Component and contributors | What ships with 4.0.0 | License and notice files |
| --- | --- | --- |
| [CPython 3.14.11](https://www.python.org/) · Python Software Foundation and contributors | Embedded Python runtime | [PSF License Agreement and third-party terms](https://docs.python.org/3.14/license.html) · `App/Runtime/LICENSE.txt` |
| [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) · Microsoft | SDK libraries and loader for the launcher's interface. The Evergreen Runtime is a separate prerequisite. | `App/Licenses/WebView2-LICENSE.txt` and `WebView2-NOTICE.txt` in the same folder |
| [ReShade API](https://github.com/crosire/reshade) · Patrick Mours | Add-on API material in ER Companion View | BSD-3-Clause · `App/Licenses/ReShade-LICENSE.md` |
| [Dear ImGui](https://github.com/ocornut/imgui) · Omar Cornut and contributors | Interface material in ER Companion View | [MIT](https://github.com/ocornut/imgui/blob/master/LICENSE.txt) · `App/Licenses/ImGui-LICENSE.txt` |

The embedded runtime also uses [OpenSSL](https://github.com/openssl/openssl/blob/openssl-3.5/LICENSE.txt), [SQLite](https://sqlite.org/copyright.html), [libffi](https://github.com/libffi/libffi/blob/master/LICENSE), [LibTomMath](https://github.com/libtom/libtommath/blob/develop/LICENSE) and Microsoft runtime libraries. The portable release does not include an installer.

### Windows and build tools

Windows Graphics Capture, Windows Media OCR, Direct3D, XInput and Win32 are Microsoft operating system components. [Mono.Cecil](https://github.com/jbevain/cecil) by Jb Evain and contributors (MIT) was used to package the desktop panel. [Microsoft Windows SDK Contracts](https://www.nuget.org/packages/Microsoft.Windows.SDK.Contracts/10.0.19041.1) supplied build-time API metadata. Neither build tool is bundled.

### Optional integrations

- **[ermod-engine public interfaces](https://github.com/Benehiko/elden-ring-mods)** by Alano Terblanche (Benehiko) and contributors. The included Lua observer uses the public interface documentation. The upstream project's [Apache-2.0 license](https://github.com/Benehiko/elden-ring-mods/blob/main/LICENSE) and [notice](https://github.com/Benehiko/elden-ring-mods/blob/main/NOTICE) cover the public project materials only. The engine is separate. See `Optional/README.txt`, `App/Licenses/ermod-public-LICENSE.txt` and `App/Licenses/ermod-public-NOTICE.txt`.
- **[GPC-Upscaler for Elden Ring](https://www.nexusmods.com/eldenring/mods/11858)** by GPC-Surgeon. ER Companion can detect an existing installation. Obtain it separately under the author's proprietary terms.

### Disclaimer

ER Companion is an unofficial, noncommercial community project. It is independent of FromSoftware, Bandai Namco, Valve, NVIDIA and the projects credited above. These credits do not imply sponsorship or endorsement. Each owner retains the rights to their work and trademarks. The licenses listed here apply to the corresponding components. They grant no rights to Elden Ring game assets or to unrelated third-party content.
