<div align="center">

# my_eggs

[![Architecture](https://img.shields.io/badge/Architecture-ARM64-orange?style=flat-square&logo=arm)](https://github.com/bkmcoding/my_eggs)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg?style=flat-square)](https://www.gnu.org/licenses/agpl-3.0)

A curated collection of Pterodactyl eggs adapting x86/x64 game servers for ARM64 architecture via Box64 and FEX emulation.

</div>

---

## Egg Status Tracker

| Game / Service | Architecture | Emulation | Status |
| :--- | :---: | :---: | :--- |
| **[Valheim](./valheim/)** | `ARM64` | `Box86` / `Box64` | Working / Up-to-date |
| **[Astroneer](./astroneer/)** | `ARM64` | `Box86` / `FEX` + `Proton` | Untested (Needs verification) |

---

## Valheim (ARM64)
**Directory:** `/valheim/`

Valheim lacks a native ARM64 server binary. This egg translates x86/x64 instructions using [ptitSeb's Box86 and Box64](https://github.com/ptitSeb):
*   **Installation:** A temporary Debian container compiles Box86 to run the 32-bit `steamcmd` updater.
*   **Runtime:** The `tsxcloud/valheim-arm` image uses Box64 to execute the 64-bit game binary.

### Emulation Context & Sources
*   **[Box86](https://github.com/ptitSeb/box86):** Emulates 32-bit x86 Linux binaries on 32-bit/64-bit ARM. Used exclusively here for SteamCMD.
*   **[Box64](https://github.com/ptitSeb/box64):** Emulates 64-bit x86_64 Linux binaries on ARM64. Used to run the Valheim server runtime.
*   These are userspace emulators. They intercept API calls and pass them to native ARM libraries, offering significantly higher performance than full-system emulators like QEMU.

### Server Configuration Gotchas
*   **Disable Crossplay:** Microsoft's PlayFab library (`libParty.so`) crashes under Box64. Set `Enable Crossplay` to `0`. Steam users can connect; Xbox users will time out.
*   **Port Allocations:** Valheim requires the primary port and the query port open. Allocate both `2456` and `2457`.
*   **Password Characters:** Password is limited by characters that will only work with quotes `"` (Which means characters like `$` break the password)

### SteamCMD Troubleshooting on ARM
If you modify the install script, keep these ARM/SteamCMD quirks in mind:
*   **Exit Code 42:** SteamCMD self-updates on launch and exits with code `42`. Standard scripts treat this as a failure. You must wrap the `app_update` command in a `while [ $EXIT_CODE -eq 42 ]` loop to allow it to restart.
*   **Missing Architecture:** SteamCMD is strictly 32-bit. Your install container must run `dpkg --add-architecture armhf` and install `libc6:armhf` before compiling Box86.
*   **Library Paths:** SteamCMD often fails to find its own dependencies under emulation. Always export `LD_LIBRARY_PATH=/mnt/server/steamcmd/linux32:$LD_LIBRARY_PATH` before executing it.

### Updating the Server
Because the runtime bypasses the standard container entrypoint, updates are handled during Pterodactyl's install phase.

1. Enable the **Update on Startup** toggle in server settings.
2. Click **Reinstall Server**.

> **Note:** Reinstalling only runs SteamCMD to fetch binaries. World data is stored safely in `.config/unity3d/IronGate/Valheim/worlds_local/` and is not overwritten.

---

## Astroneer (ARM64)
**Directory:** `/astroneer/`

Astroneer lacks a native ARM64 or Linux dedicated server binary (`AstroServer-Win64-Shipping.exe`, Steam App ID `728470`). This egg adapts the Windows Proton server for ARM64 using Box86 for installation and [FEX-Emu](https://github.com/FEX-Emu/FEX) + [GE-Proton](https://github.com/GloriousEggroll/proton-ge-custom) for runtime via [QuintenQVD0's ARM64 Pterodactyl images](https://github.com/QuintenQVD0/yolks):
*   **Installation:** Uses `quintenqvd/pterodactyl_images:installer_steamcmd` and runs 32-bit `steamcmd` explicitly through `box86` with the `EXIT_CODE=42` self-update loop and `LD_LIBRARY_PATH` fix (no host `binfmt_misc` required during install).
*   **Runtime:** Uses `quintenqvd/pterodactyl_images:fex_proton_latest` (FEX-Emu + GE-Proton10-34) to execute `AstroServer-Win64-Shipping.exe` via `FEX /usr/local/bin/proton run`.

### Emulation Context & Sources
*   **[Box86](https://github.com/ptitSeb/box86):** Emulates 32-bit x86 Linux binaries during the installation phase for `steamcmd`.
*   **[FEX-Emu](https://github.com/FEX-Emu/FEX):** Emulates x86/x86_64 Linux binaries and userland libraries on ARM64, allowing Proton and SteamCMD auto-updates to run inside the container.
*   **[GE-Proton](https://github.com/GloriousEggroll/proton-ge-custom):** Provides the Wine/Proton compatibility layer for executing the Windows `AstroServer-Win64-Shipping.exe` binary.

### Server Configuration Gotchas
*   **Required Variables:** You must set `Public IP`, `Server Owner Name`, and `Server Owner Guid` (Steam64 ID) so Pterodactyl can populate `AstroServerSettings.ini`.
*   **FEX RootFS Disk Space (~9 GB):** On first startup, `fex_proton_latest` downloads and extracts an Ubuntu 24.04 x86_64 RootFS into `/home/container/rootfs/` (~9 GB). To share a single RootFS across servers on the same node, mount a host directory (e.g., `/fex`) and set `FEX_ROOTFS_PATH` to `/fex/` (trailing slash required).
*   **Encryption Disabled by Default:** Matching the original Proton egg, `Engine.ini` sets `net.AllowEncryption=false`. Joining players must add `[SystemSettings]` / `net.AllowEncryption=False` to `%localappdata%\Astro\Saved\Config\WindowsNoEditor\Engine.ini` on their Windows client (or change `net.AllowEncryption` back to `true` if testing encrypted connections).
*   **Port Allocation:** Astroneer uses UDP on the assigned primary server port (default `7777/udp`).
*   **First Boot Timing:** First boot extracts the FEX RootFS and initializes the Proton prefix (`compatdata/728470`), which can take several minutes before `AstroServer-Win64-Shipping.exe` finishes starting.

### Updating the Server
*   **Automatic Updates:** With `Automatic Updates` (`AUTO_UPDATE`) set to `1`, the `fex_proton_latest` container entrypoint runs `FEX ./steamcmd/steamcmd.sh` on startup (and validates files if `Validate Files` / `VALIDATE` is set to `1`).
*   **Manual Updates:** If you disable `AUTO_UPDATE` (`0`), you can update at any time using Pterodactyl's **Reinstall Server** button, which re-runs the Box86 SteamCMD install script without overwriting your saves under `Astro/Saved/`.
