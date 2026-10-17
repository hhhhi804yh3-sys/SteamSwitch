<div align="center">

<img src="assets/steamswitch-logo.png" alt="SteamSwitch Logo" width="260" />

# SteamSwitch
### Next-Generation Nintendo Switch™ Aesthetic PC Gaming Suite & Valve Steam Engine Manager

[![Release](https://img.shields.io/github/v/release/hhhhi804yh3-sys/SteamSwitch?color=E60012&style=for-the-badge&logo=github)](https://github.com/hhhhi804yh3-sys/SteamSwitch/releases/latest)
[![Engine](https://img.shields.io/badge/Engine-BetterSteamTools%20v1.0.4-E60012?style=for-the-badge&logo=cplusplus)](https://github.com/madoiscool/BetterSteamTools)
[![Signatures](https://img.shields.io/badge/Offline%20Signatures-117%20Verified-brightgreen?style=for-the-badge)](#-engine-architecture--how-it-works)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20x64-black?style=for-the-badge&logo=windows)](https://github.com/hhhhi804yh3-sys/SteamSwitch/releases/latest)
[![UI Theme](https://img.shields.io/badge/Aesthetic-Nintendo%20Switch%20Red%20%23E60012-E60012?style=for-the-badge)](#)

<br/>

<a href="https://github.com/hhhhi804yh3-sys/SteamSwitch/releases/download/v5.1.0/SteamSwitch-Installer.exe">
  <img src="https://img.shields.io/badge/DOWNLOAD-SteamSwitch--Installer.exe%20(v5.1.0)-E60012?style=for-the-badge&logo=windows&logoColor=white" height="54" alt="Download SteamSwitch Installer" />
</a>

<p align="center">
  <b>Official Release v5.1.0</b> • Single-Click Installer • Bundled Offline Engine • Zero Manual Configuration
</p>

---

<img src="assets/steamswitch-promo-banner.png" alt="SteamSwitch Promotional Banner" width="100%" />

</div>

<br/>

## 🎮 What is SteamSwitch?

**SteamSwitch** is a high-performance desktop gaming manager that pairs an authentic, tactile **Nintendo Switch™ console UI** with a native **Valve Steam Engine Injector (powered by BetterSteamTools v1.0.4)**.

Unlike slow third-party repackers or clunky command-line tools, SteamSwitch operates directly through your **official Valve Steam client**. It manages game depots, automatically resolves manifests, and spoofs package ownership so that your favorite PC titles appear natively in your official Steam library and download clean, uncompressed game files directly from Valve's high-speed content delivery networks (CDNs).

---

## 🖼️ Visual Showcase & Aesthetic Gallery

<div align="center">

### 🔴 Official Game Compatibility Showcase
*Popular Steam titles rendered with signature Nintendo Switch Red aesthetic (#E60012) and Joy-Con styling:*

<img src="assets/steamswitch-nintendo-red-games.png" alt="SteamSwitch Nintendo Red Games Showcase" width="100%" />

<br/><br/>

### ⚡ Direct Official Steam Library Integration
*Manage massive AAA titles like Black Myth: Wukong and Elden Ring directly in your Steam client:*

<img src="assets/steamswitch-compatible-banner.png" alt="SteamSwitch Compatible Games" width="100%" />

<br/><br/>

### 🕹️ Nintendo Switch-Style PC Dashboard
*Experience clean rounded cards, fluid animations, and real-time Steam status:*

<img src="assets/steamswitch-games-library.png" alt="SteamSwitch Games Library Dashboard" width="100%" />

<br/><br/>

### 🎧 Hybrid Handheld & Desktop Setup
*Engineered for desktop PCs, gaming laptops, and Windows handheld consoles (ROG Ally, Legion Go, Steam Deck Windows):*

<img src="assets/steamswitch-hero-setup.png" alt="SteamSwitch Hero Setup" width="100%" />

</div>

---

## ⚙️ Engine Architecture & How It Works (Technical Breakdown)

SteamSwitch does **not** crack or tamper with the executable files of your games. Instead, it operates through a non-destructive memory-hooking architecture that communicates directly with Steam's internal IPC and DRM layers.

```
┌────────────────────────────────────────────────────────┐
│                   SteamSwitch Manager                  │
│       (Nintendo Switch UI / Electron / Node.js)        │
└───────────┬────────────────────────────────┬───────────┘
            │ 1. Auto-Detects Registry Path  │ 2. Generates <AppID>.lua
            ▼                                ▼
┌───────────────────────┐        ┌───────────────────────┐
│ Windows Registry      │        │ <Steam>\config\       │
│ HKCU\...\SteamPath    │        │         stplug-in\    │
└───────────────────────┘        └───────────────────────┘
            │                                │
            │ Copies Engine & Signatures     │
            ▼                                │
┌─────────────────────────────────────────┐  │
│ Steam Directory (C:\...\Steam\)         │  │
│  ├─ dwmapi.dll / xinput1_4.dll (Proxy)  │  │
│  ├─ OpenSteamTool.dll (BetterSteamTools)│  │
│  ├─ opensteamtool.toml (Config)         │  │
│  └─ opensteamtool\pattern\ (117 TOMLs)  │  │
└───────────────────┬─────────────────────┘  │
                    │ 3. Steam Launches      │
                    ▼                        │
┌─────────────────────────────────────────┐  │
│ Official Valve steam.exe Process        │◄─┘ Reads Game Depots
│  ├─ Proxy DLL loads OpenSteamTool.dll   │
│  ├─ Hooks steamclient64.dll & steamui   │
│  └─ Intercepts CheckAppOwnership()      │
└───────────────────┬─────────────────────┘
                    │ 4. Official Download
                    ▼
┌─────────────────────────────────────────┐
│ Valve Steam CDN Content Servers         │
│ (Fastest download speeds, pure files)   │
└─────────────────────────────────────────┘
```

### 1. Zero-Configuration Windows Registry Detection
SteamSwitch automatically identifies your Steam installation directory by reading the Windows Registry key:
```
HKCU\Software\Valve\Steam\SteamPath
```
Whether Steam is installed on `C:\Program Files (x86)\Steam`, `D:\Steam`, or `E:\Games\Steam`, SteamSwitch detects the location instantly without requiring manual path entry.

### 2. DLL Hijacking / Memory Proxy Injection
When `steam.exe` launches on Windows, the operating system looks for system libraries (`dwmapi.dll` or `xinput1_4.dll`) in the application directory before searching the Windows System32 directory. 
- SteamSwitch provisions signed proxy wrapper DLLs inside your Steam root directory.
- When Steam starts, `dwmapi.dll` transparently loads the genuine Windows system DLL for standard graphics rendering, while concurrently hosting **`OpenSteamTool.dll` (BetterSteamTools v1.0.4)** inside the `steam.exe` process address space.

### 3. Signature Pattern Matching (No "Unsupported Steam Version")
To hook Steam's internal functions without modifying Steam's signed binaries on disk, BetterSteamTools scans `steamclient64.dll` and `steamui.dll` for specific byte patterns:
- Function offsets (`rva`) and assembly byte sequences (`sig`) are parsed dynamically from `.toml` pattern files.
- **Why previous tools failed:** When Valve updates Steam, the cryptographic SHA-256 hash of `steamclient64.dll` changes. If the tool lacks the matching pattern file, it crashes or disables its hooks.
- **The SteamSwitch Advantage:** SteamSwitch comes pre-bundled with **117 verified offline signature files** (78 pattern files and 39 IPC files from `madoiscool/steam-monitor`), ensuring instant support for all current and legacy Steam builds even in offline environments or restricted networks.

### 4. Manifest Resolution & Lua Script Generation
When you select an AppID in SteamSwitch:
- SteamSwitch fetches verified depot keys and manifest request codes from upstream community repositories.
- An optimized configuration script `<AppID>.lua` is written directly to:
  ```
  <Steam>\config\stplug-in\<AppID>.lua
  ```
- This script instructs OpenSteamTool which depots to unlock (`addappid`), which DLCs to mount, and sets up appropriate cloud-save redirections.

### 5. Genuine Steam CDN Download
BetterSteamTools intercepts the Steam API callbacks:
- `CheckAppOwnership`
- `GetPackageInfo`
- `BuildDepotDependency`
- `CSteamUIAppControllerRunFrame`

Steam treats the game as legitimately registered on the active account, allowing you to download the pure, unmodified game depots directly from Valve's official CDN servers with maximum bandwidth.

---

## 🌟 Feature Comparison

| Feature | SteamSwitch (v5.1.0) | Old Cyasw Tools | Manual GreenLuma | Repack Sites |
| :--- | :---: | :---: | :---: | :---: |
| **Interface Style** | **Nintendo Switch™ Red** | Cyberpunk Neon | No UI (Console) | Web Ads / Torrents |
| **Engine Core** | **BetterSteamTools v1.0.4** | Deprecated Hook | Outdated Injector | Pre-cracked Exes |
| **Offline Signatures** | **117 Bundled TOMLs** | 0 (Network only) | None | N/A |
| **Multi-Drive Detection** | **Automatic (Registry)** | Manual Path | Manual Path | N/A |
| **Download Source** | **Official Valve CDN** | Dropbox Relay | Manual DepotDownloader | Peer-to-Peer |
| **Auto Engine Inject** | **Yes (Background)** | Broken Directory Copy | Manual Batch File | Manual Setup |
| **Installation** | **Single .exe Installer** | Zip Extraction | Manual File Copying | Multiple Parts |

---

## 🚀 Quick Start Guide

### Step 1: Download & Install
1. Download **[SteamSwitch-Installer.exe](https://github.com/hhhhi804yh3-sys/SteamSwitch/releases/download/v5.1.0/SteamSwitch-Installer.exe)**.
2. Run the installer (takes ~5 seconds, no administrative privileges required).
3. Launch **SteamSwitch** from your Desktop or Start Menu.

### Step 2: Automatic Steam Sync
1. Open SteamSwitch. The app will automatically detect your Steam directory from the Windows registry.
2. The bundled BetterSteamTools engine and complete signature database will synchronize to your Steam folder automatically.

### Step 3: Browse & Add Games
1. Navigate to the **Games** tab in SteamSwitch.
2. Search for any Steam title (by name or AppID).
3. Click to add the game. SteamSwitch will write the depot Lua script and restart Steam.
4. Open Steam — your game will appear in your Library, ready to install and play!

---

## 🗂️ Project Structure

```
SteamSwitch/
├── assets/                          # Aesthetic branding & Nintendo Red showcase art
│   ├── steamswitch-logo.png         # Official high-res logo
│   ├── steamswitch-promo-banner.png # Hero hybrid console banner
│   ├── steamswitch-nintendo-red-games.png # Switch cartridge showcase
│   ├── steamswitch-compatible-banner.png  # Hero character compatibility card
│   ├── steamswitch-games-library.png# Dashboard interface render
│   └── steamswitch-hero-setup.png   # Gaming room aesthetic setup
├── README.md                        # Documentation & technical guide
└── (Releases)                       # Standalone installer SteamSwitch-Installer.exe
```

---

## 🛡️ Antivirus Notice & Transparency

Because SteamSwitch utilizes local DLL proxying (`dwmapi.dll` / `xinput1_4.dll`) to load its memory hooks into the Steam client without touching Steam files on disk, some heuristic antivirus scanners may flag the proxy files as suspicious (commonly categorized as *Proxy-DLL* or *HackTool*). 

- **100% Transparent:** SteamSwitch contains no spyware, malware, or coin miners.
- **Clean Execution:** All engine components are built directly from audited open-source repositories ([BetterSteamTools](https://github.com/madoiscool/BetterSteamTools) & [steam-monitor](https://github.com/madoiscool/steam-monitor)).
- If your antivirus blocks `dwmapi.dll`, please add an exception for your Steam folder.

---

## 📄 License & Credits

- **SteamSwitch Manager UI**: Designed with love for the Nintendo Switch™ aesthetic.
- **Engine Core**: Built on [BetterSteamTools](https://github.com/madoiscool/BetterSteamTools) by *madoiscool* (licensed under GNU General Public License v3.0).
- **Signature Tracker**: Powered by [steam-monitor](https://github.com/madoiscool/steam-monitor).
- *Disclaimer: SteamSwitch is an independent project and is not affiliated, associated, authorized, endorsed by, or in any way officially connected with Nintendo Co., Ltd., Valve Corporation, or any of their subsidiaries.*

<div align="center">
  <b>SteamSwitch Team • 2026</b>
</div>