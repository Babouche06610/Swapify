<div align="center">

<img src="swapify-banner.png" alt="Swapify — Your car. Your style. Rocket League cosmetic customization toolkit" width="100%" />

# Swapify — Free Rocket League Item Swapper

**Make Rocket League look and sound the way you want.**  
A standalone Windows cosmetic customization toolkit and BakkesMod alternative for local customization.

[![Download Swapify](https://img.shields.io/badge/DOWNLOAD-SWAPIFY.EXE-9467F5?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Babouche06610/Swapify/releases/latest/download/Swapify.exe)
[![Discord](https://img.shields.io/badge/JOIN-THE_DISCORD-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/krqDb83zG6)

[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4?style=flat-square&logo=windows)](https://github.com/Babouche06610/Swapify/releases/latest)
![Free](https://img.shields.io/badge/Price-100%25%20FREE-22C55E?style=flat-square)
![Rust](https://img.shields.io/badge/Built_with-Rust-EF8354?style=flat-square&logo=rust&logoColor=white)
[![License](https://img.shields.io/badge/License-MIT-8B5CF6?style=flat-square)](LICENSE)
[![Downloads](https://img.shields.io/github/downloads/Babouche06610/Swapify/total?style=flat-square&color=9569ef&label=Downloads)](https://github.com/Babouche06610/Swapify/releases)
[![Stars](https://img.shields.io/github/stars/Babouche06610/Swapify?style=flat-square&color=e5b95c)](https://github.com/Babouche06610/Swapify/stargazers)

[✨ Features](#-features) · [📦 Installation](#-installation-guide) · [🎮 First swap](#-your-first-cosmetic-swap) · [🛡️ EAC](#️-easy-anti-cheat--game-compatibility) · [❓ FAQ](#-troubleshooting--faq) · [💬 Community](#-community)

</div>

---

## 🕊️ A new way to customize

Swapify is a free, independent Rocket League customization application built in Rust. It edits supported local game files rather than injecting a DLL into the running game, and does not require the BakkesMod plugin framework.

**No subscriptions. No premium tiers. No locked features.** All available features in this release are free.

<div align="center">
  <img src="swapify-intro.gif" alt="Animated preview of the original BOX² Studio cinematic included in Swapify" width="760" />
  <br/>
  <em>Original BOX² Studio startup cinematic · Animated preview</em>
</div>

> 🎯 **Local customization:** Swapify changes local visual and audio assets. It does not grant inventory ownership, credits, or competitive advantages. See the [game compatibility notes](#️-easy-anti-cheat--game-compatibility) before using it.

---

## ✨ Features

| | |
| :--- | :--- |
| **🏎️ Cosmetic swapping**<br/>Car bodies, decals, wheels, boosts, goal explosions, trails, toppers, antennas and paint finishes. | **🎨 Creative studio**<br/>Custom decals with rotatable 3D previews, colors, custom banners, avatar borders, flags and balls. |
| **🌌 Maps & skies**<br/>Custom arena skies and community Workshop maps for permitted offline training. | **🎧 Audio customization**<br/>Customize local engine sounds, boost audio and goal explosion sounds with built-in audio tools. |
| **🖥️ HUD & configuration**<br/>Personalize boost meters, loading screens, game text, graphics and controls. | **📚 Loadouts & library**<br/>Save presets, manage custom assets, export loadouts and access your collection. |
| **💾 Backups & restore**<br/>Manage original game-file backups and undo local edits. | **⚡ Automatic startup**<br/>Installation detection, Hub creation, background update and file checks. |

---

## 📦 Installation guide

<div align="center">
  <img src="swapify-setup.png" alt="Four steps: download Swapify.exe, close Rocket League, locate the game with AUTO-FIND, then choose items and click Swap" width="100%"/>
</div>

### Before you start

- Windows 10 or Windows 11 (64-bit).
- Rocket League installed through Steam or Epic Games.
- Internet access for downloads and update checks, and free disk space for backups.
- Rocket League must be **closed before editing its files**.

### 1️⃣ Download Swapify

Open the [latest GitHub release](https://github.com/Babouche06610/Swapify/releases/latest). Under **Assets**, download **Swapify.exe**.

<div align="center">
  <a href="https://github.com/Babouche06610/Swapify/releases/latest/download/Swapify.exe">
    <img alt="Download Swapify.exe — Windows x64" src="https://img.shields.io/badge/GET_SWAPIFY.EXE-WINDOWS_x64-8B5CF6?style=for-the-badge&logoColor=white" />
  </a>
</div>

Save the executable anywhere convenient, such as a dedicated folder in **Downloads**. There is no separate BakkesMod plugin or installer required. Review the [download integrity information](#-download-integrity--security) before running the file.

### 2️⃣ Launch the application

1. Close Rocket League completely.
2. Double-click `Swapify.exe`.
3. Let the BOX² cinematic and bird animation finish.
4. On first launch, Swapify checks for updates, detects your game installation and initializes its local Hub and backup system.

### 3️⃣ Find your Rocket League folder

If Swapify has already located your game, the status should show **READY**. Otherwise, click **AUTO-FIND**.

If you still see **COOKED FOLDER NOT FOUND**, click **CHOOSE DIR** and select your actual Rocket League folder, or its `TAGame\CookedPCConsole` folder.

Common install locations (your drive or library folder may differ):

**Steam**

```text
C:\Program Files (x86)\Steam\steamapps\common\rocketleague\TAGame\CookedPCConsole
```

In Steam: Library → Rocket League → Properties → Installed Files → Browse.

**Epic Games**

```text
C:\Program Files\Epic Games\rocketleague\TAGame\CookedPCConsole
```

In the Epic Games Launcher, locate Rocket League in your Library and open its management options to find its installation location.

### 4️⃣ Check your local Hub

Swapify creates a Hub in your Windows Downloads folder. Select **HUB** inside the app to open it.

```text
Downloads\Swapify\
├── Presets\
├── Custom Items\
├── Workshop Maps\
├── Workshop Textures\
└── Backups\Pristine Vault\
```

Keep your Hub and backups if you want to preserve your customizations and restore the original files.

---

## 🎮 Your first cosmetic swap

With Rocket League closed:

| Step | What to do |
| :---: | :--- |
| **01** | Open **COSMETICS** in the sidebar and select a category: body, wheels, boost, etc. |
| **02** | Under **Item You Want**, select the cosmetic appearance you want. |
| **03** | Under **Item You Own**, select the corresponding item already in your inventory. Prefer matching hitboxes when choosing bodies. |
| **04** | Click **Swap** and wait for the operation to finish. |
| **05** | Preview your local changes only in a game mode where mods are officially permitted. |
| **06** | To revert your changes, close the game and use **UNDO** or **RESET**. |

> 💡 The item you own remains your real inventory item. The swap changes local assets only; it does not unlock paid items or transfer ownership.

---

## 🛡️ Easy Anti-Cheat & game compatibility

Swapify is a standalone file-based editor, not a runtime injection plugin. It does not need BakkesMod. The developer reports that local cosmetic edits have worked with EAC enabled, but this executable has not been independently verified for EAC compatibility.

Psyonix states community mods are not supported with EAC enabled. Swapify is **not an anti-cheat bypass or an officially approved mod**, and compatibility or account safety cannot be guaranteed. Only use mods in officially permitted modes. Restore original game files before protected online play. Do not circumvent anti-cheat protections.

- [Official Rocket League EAC announcement](https://www.rocketleague.com/news/easy-anti-cheat-comes-to-rocket-league-on-pc-today/)
- [Official third-party mod policy](https://www.epicgames.com/help/c-37599050/a22460826?lang=en-US)

---

## 🚀 What's new

- 🎬 New BOX² Studio cinematic followed by the animated Swapify bird.
- 🖤 Cleaner, borderless startup presentation and smoother transitions.
- 🔉 Reduced cinematic audio volume.
- 🔍 Improved automatic Rocket League detection and Hub initialization.
- ⚡ Background game-file, backup and update checks without unnecessarily extending the introduction.
- 🖼️ Improved startup and thumbnail loading.

[View the latest release →](https://github.com/Babouche06610/Swapify/releases/latest)

## ❓ Troubleshooting & FAQ

<details>
<summary><b>Swapify cannot find Rocket League.</b></summary>

Use **AUTO-FIND**, or choose your game installation manually with **CHOOSE DIR**. Check that the selected installation contains `TAGame\CookedPCConsole`. If Rocket League is installed on another drive, browse to that library.
</details>

<details>
<summary><b>My item icons are missing.</b></summary>

Confirm that the game directory is correct. Let the icon cache finish loading and try **Refresh Icons** in the Cosmetics tab.
</details>

<details>
<summary><b>The game received an update or will not start.</b></summary>

Close the game, restore original files and use the Steam/Epic Games verify-files option if necessary. Wait for compatibility confirmation before applying changes again.
</details>

<details>
<summary><b>Do I need BakkesMod? Is Swapify paid?</b></summary>

No. Swapify is standalone, and all features in the current release are free. It is an alternative for local cosmetic customization, not a full replacement for every BakkesMod training feature or plugin.
</details>

<details>
<summary><b>Can other players see my swaps?</b></summary>

Local cosmetic swaps do not change your inventory or grant item ownership. They are intended for local customization, not for modifying what other players see.
</details>

## 🔐 Download integrity & security

| Release file | Details |
| :--- | :--- |
| Filename | `Swapify.exe` |
| Platform | Windows x64 |
| Size | 43.2 MiB (45,308,928 bytes) |

SHA-256 of the uploaded executable:

```text
8e0834866f9da11e383b4e7e8622abff678af27845dd748633d3ec9f845cd7c2
```

From PowerShell in the folder containing the EXE:

```powershell
Get-FileHash .\Swapify.exe -Algorithm SHA256
```

Compare the hash against [SHA256SUMS.txt](SHA256SUMS.txt). A matching hash identifies the uploaded file; it does not establish that it is safe. If your antivirus flags the file, do not disable protection or blindly whitelist it. Verify the source and build or request a security review before proceeding.

---

## 💬 Community

<div align="center">

<img src="logo.png" width="80" alt="Swapify bird logo"/>

**Built by Box² Studio — for the Rocket League customization community.**

[![Join the Discord](https://img.shields.io/badge/DISCORD-GET_SUPPORT-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/krqDb83zG6)
[![Star Swapify](https://img.shields.io/badge/GITHUB-STAR_SWAPIFY-E5B95C?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Babouche06610/Swapify)

If you enjoy Swapify, a ⭐ on GitHub helps other players discover it.

</div>

### Credits & legal

Swapify is an independent fork of the open-source RL-Swapper project. Original MIT license and attribution are preserved in [LICENSE](LICENSE). See [LEGAL.md](LEGAL.md) for third-party notices, usage restrictions and privacy information.

Not affiliated with or endorsed by Psyonix, Epic Games, Easy Anti-Cheat or BakkesMod.

**Discover Swapify:** Rocket League mods · Rocket League item swapper · BakkesMod alternative · Rocket League car customization · custom decals · free Rocket League mod · workshop maps · Windows gaming tools
