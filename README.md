# Komorebi-yasb-whkd
An Arch-inspired Windows desktop setup featuring tiling window management, multi-monitor workspaces, YASB bars, keyboard shortcuts, and Raycast integration.
<img width="3840" height="2160" alt="image" src="https://github.com/user-attachments/assets/67228529-fea1-4b51-b64e-203a5ee8adb5" />

> This repository publishes the V6.1.4 stable installer pair. Later V6.1.x builds were experimental and are intentionally excluded from this stable release.

## Overview

This project integrates and configures existing Windows tools to create a keyboard-driven, tiling desktop workflow inspired by Linux desktop environments. It does not replace Windows or bundle the third-party applications themselves; the installer downloads and configures supported components through their official distribution channels.

## Components

| Tool | Role |
|---|---|
| [Komorebi](https://github.com/LGUG2Z/komorebi) | Tiling window manager and workspace engine |
| [YASB](https://github.com/amnweb/yasb) | Desktop status bars, widgets, and system controls |
| [WHKD](https://github.com/LGUG2Z/whkd) | Hotkey daemon for the simple Alt-based bindings |
| [AutoHotkey v2](https://www.autohotkey.com/) | Modifier-independent shortcut bridge and mouse drag/resize retile helper |
| [Raycast for Windows](https://www.raycast.com/windows) | Application launcher and productivity tools |
| [Nerd Fonts](https://github.com/ryanoasis/nerd-fonts) | Patched fonts and icon glyphs |
| [Oh My Posh](https://github.com/JanDeDobbeleer/oh-my-posh) | Shell prompt styling |
| [Fastfetch](https://github.com/fastfetch-cli/fastfetch) | System information display |
| [Terminal-Icons](https://github.com/devblackops/Terminal-Icons) | PowerShell file icons |
| [Windows Terminal](https://github.com/microsoft/terminal) | Terminal application |

## Features

- Tiling window management with keyboard-driven focus and layout operations.
- Eight named workspaces per monitor (`FOCUS`, `WEB`, `CODE`, `TERM`, `COMMS`, `FILES`, `MEDIA`, `TEMP`). With two configured displays, the profile provides eight `P-*` workspaces on the primary display and eight `S-*` workspaces on the secondary display.
- AutoHotkey v2 bridge for combined `Ctrl`, `Alt`, and `Win` shortcuts; modifier press order does not matter.
- Lightweight mouse helper that requests a retile after a real window drag/resize ends.
- YASB bars with workspace indicators, system information, media, notifications, and configurable widgets.
- Raycast integration, themes, transparency options, maintenance, repair, diagnostics, and startup controls.

The exact behavior depends on Windows build, display topology, installed component versions, and selected installer options.

## Installation

1. Download the installer for your preferred language.
2. Review the `.bat` file before running it.
3. Right-click the installer and choose **Run as administrator**.
4. Select **`[1] Install / SMART REPAIR`** (English) or **`[1] Instalar / SMART REPAIR`** (Português) for the recommended setup.
5. Follow the prompts. Restart or sign out only if the installer requests it.

An internet connection and WinGet / App Installer are recommended for dependency installation and updates.

## Requirements and compatibility

- 64-bit Windows (x64/AMD64; ARM64 compatibility depends on the availability of compatible upstream packages).
- Windows 10 21H2 or later using the installer's legacy compatibility profile, or a supported Windows 11 release.
- Administrator privileges for installation and system-level configuration.
- Internet access for downloading dependencies and checking updates.
- WinGet / App Installer recommended.

Windows 10 Home and Pro reached the end of standard support on October 14, 2025. The installer's legacy compatibility profile does not extend Microsoft's security support. LTSC editions follow their own lifecycle.

### Tested baseline

The maintainer confirmed the V6.1.4 setup on Windows 10 Pro, build 19045, 64-bit, with two displays. This is a reference environment, not a guarantee for every hardware or software combination.

## Default workspace model

| Index | Workspace | Suggested purpose |
|---:|---|---|
| 1 | `FOCUS` | General work |
| 2 | `WEB` | Browsers and web apps |
| 3 | `CODE` | Development |
| 4 | `TERM` | Terminals and command-line tools |
| 5 | `COMMS` | Communication |
| 6 | `FILES` | File management |
| 7 | `MEDIA` | Media and entertainment |
| 8 | `TEMP` | Temporary tasks |

The primary display uses the `P-` prefix; the secondary display uses `S-`.

## Main keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Alt + 1..8` | Switch workspace on the currently focused monitor |
| `Ctrl + Alt + 1..8` | Focus the matching workspace on the secondary monitor |
| `Ctrl + Alt + F1..F8` | Send the current window to a workspace on the current monitor, keeping the source focused |
| `Ctrl + Alt + Win + F1..F8` | Send the current window to the matching secondary-monitor workspace |
| `Alt + H/J/K/L` | Move focus between windows |
| `Ctrl + Alt + H/J/K/L` | Move the current window within the layout tree |
| `Alt + Q` | Close the focused window |
| `Alt + T` | Toggle floating / tiled mode |
| `Alt + F` | Monocle mode |
| `Ctrl + Alt + R` | Retile windows |
| `Ctrl + Alt + Enter` | Promote the focused window |
| `Ctrl + Alt + PgUp/PgDn` | Adjust the height of the focused area |
| `Alt + ,` / `Alt + .` | Previous / next workspace on the current monitor |
| `Ctrl + Alt + ,` / `Ctrl + Alt + .` | Send the window to the previous / next workspace, keeping the source focused |
| `Ctrl + Alt + O` | Reload the Komorebi configuration |
| `Ctrl + Win + H/L` | Switch to the previous / next monitor |
| `Ctrl + Win + Alt + H/L` | Move the focused window between monitors |
| `Alt + Space` | Open Raycast (alternative shortcut) |
| `Alt + I` | Toggle the WHKD shortcut overlay (simple Alt-based bindings) |

The combined modifier shortcuts are handled by AutoHotkey v2 and can be pressed in any physical order. No interface shortcut uses `Alt + Shift` or `Ctrl + Alt + Shift`, leaving Windows keyboard-layout switching untouched.

## Credits and trademarks

This is an independent integration/configuration project. The upstream tools, names, trademarks, authorship, and licenses remain with their respective owners. Mapax is not affiliated with or endorsed by the upstream projects or their maintainers. Review each upstream project's license and terms before redistribution or commercial use.

## Troubleshooting

- Run **SMART REPAIR** to check and repair managed configuration.
- Use the installer's maintenance / diagnostics menu to inspect component status and logs.
- When opening an issue, include the installer version, Windows edition/build, the exact error, and relevant diagnostics after removing personal paths or other private information.
- For an issue in an upstream application itself, consult that project's official issue tracker.

Project and maintainer: [github.com/gceuterpe489-ctrl](https://github.com/gceuterpe489-ctrl).

## License

No standalone license has been selected yet for the original Mapax installer and configuration scripts. Until a `LICENSE` file is added, all rights to those original files are reserved by their author; do not assume they are licensed for redistribution, modification, or commercial reuse. Third-party software remains under its own respective licenses.
