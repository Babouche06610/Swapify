<div align="center">
  <img src="logo.png" width="110" alt="Swapify logo" />

  # Swapify — Free Rocket League Item Swapper

  **A standalone BakkesMod alternative for local cosmetic customization on Windows.**

  ![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4?style=flat-square) ![Price](https://img.shields.io/badge/Price-100%25%20Free-22C55E?style=flat-square) ![Language](https://img.shields.io/badge/Built%20with-Rust-orange?style=flat-square) [![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

  **[Download Swapify.exe](https://github.com/Babouche06610/Swapify/releases/latest/download/Swapify.exe)** · [Installation](#installation) · [Features](#features) · [Discord](https://discord.gg/krqDb83zG6)

  **Developed by Box² Studio**
</div>

---

## What is Swapify?

Swapify is a free, independent Rocket League customization application for Windows. It focuses on changing the appearance and audio of your own local game installation, without requiring the BakkesMod plugin framework or injecting a DLL into the running game. It is designed for permitted local customization, training and creative projects.

There are no subscriptions, paywalls, paid cosmetic packs or locked features in this release. Cosmetic changes are local and do not grant ownership of items, credits, inventory or a competitive advantage.

## Features

| Feature | What you can customize |
| --- | --- |
| Cosmetic item swapping | Cars, decals, wheels, boosts, goal explosions, trails, toppers, antennas, paint finishes and more |
| Custom colors | Paints, dual-tone colors and glow options where supported |
| Creative studio | Custom decals with 3D car previews, banners, profile borders, flags, balls and loading screens |
| Maps & sky | Local skybox customization and community Workshop maps for permitted training |
| Audio | Engine, boost and goal explosion sound customization; local audio editing |
| Configuration | Graphics presets, controls configuration and replay management |
| Library & backups | Save and share loadouts, manage local backups and restore original files |
| Automatic setup | Steam/Epic installation discovery, local Hub creation and background update checks |

## Installation

1. Download **[Swapify.exe](https://github.com/Babouche06610/Swapify/releases/latest/download/Swapify.exe)** from this repository.
2. Save it in a folder of your choice. No separate mod loader or subscription is required.
3. Close Rocket League, then launch Swapify on Windows 10 or 11 (64-bit).
4. Allow the initial setup to find your Rocket League installation. If it cannot find it, select **AUTO-FIND** or **CHOOSE DIR** and choose your Steam or Epic Games Rocket League folder.
5. In **Cosmetics**, select the item you want and the item you already own, then apply the swap. Use the other tabs for creative customization.
6. Launch Rocket League in an officially permitted offline/training environment to preview your changes. Restore original files before online play.

Swapify automatically creates its local Hub under `Downloads\Swapify\`, containing settings, presets, custom assets and backups. Keep this folder if you want to preserve your saved work.

## Easy Anti-Cheat (EAC) and BakkesMod

Swapify is a file-based editor, rather than a runtime injection plugin. It does not require BakkesMod. The developer reports that local cosmetic edits have worked with EAC enabled; this is not independently verified for this executable or guaranteed for future game patches. It is not an EAC bypass, officially approved mod, or guarantee against sanctions. Psyonix's official guidance says community mods are not supported with EAC enabled. Use mods only in officially permitted modes, and restore vanilla files before protected online play. Do not disable or circumvent security protections to play online.

- [Official Rocket League EAC announcement](https://www.rocketleague.com/news/easy-anti-cheat-comes-to-rocket-league-on-pc-today/)
- [Official third-party mod policy](https://www.epicgames.com/help/c-37599050/a22460826?lang=en-US)

## Latest changes

- New BOX² Studio cinematic and smooth bird animation.
- Clean borderless startup presentation and reduced intro audio volume.
- Automatic game folder detection and Hub initialization.
- Background game-file, backup and update verification without unnecessarily extending the introduction.
- Improved startup and thumbnail loading.

## Download integrity & troubleshooting

**File:** `Swapify.exe` — Windows x64, 45,308,928 bytes.

SHA-256:

```text
8e0834866f9da11e383b4e7e8622abff678af27845dd748633d3ec9f845cd7c2
```

You can verify the file with PowerShell: `Get-FileHash .\Swapify.exe -Algorithm SHA256`. The checksum identifies this upload; it is not a security certification. If your antivirus flags the file, do not disable protection or whitelist it blindly. Ask for review and verify the source and build before running it.

After a Rocket League update, restore original files and wait for confirmation of compatibility before using mods again. If the game fails to start after changes, use Swapify's restore functions and the launcher's Verify game files option.

## Community

Join the [Box² Studio Discord](https://discord.gg/krqDb83zG6) for updates, feedback and support. If Swapify is useful to you, consider starring this repository so others can find it.

Swapify is an independent fork of RL-Swapper. The original software license and attribution are preserved in [LICENSE](LICENSE). See [LEGAL.md](LEGAL.md) for third-party notices, usage restrictions and privacy information. Not affiliated with or endorsed by Psyonix, Epic Games, Easy Anti-Cheat or BakkesMod.

**Search keywords:** Rocket League mods, Rocket League item swapper, BakkesMod alternative, Rocket League cosmetic customization, Rocket League car customization, free Rocket League mod, Rocket League workshop maps, Rocket League decals, Rocket League EAC update, Windows gaming tools.
