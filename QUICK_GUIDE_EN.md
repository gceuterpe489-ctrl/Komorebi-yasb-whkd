# MAPAX — Komorebi + YASB + Raycast Interface Installer V6.1.4

**Installer:** Mapax  
**GitHub:** https://github.com/gceuterpe489-ctrl

This installer integrates third-party tools. Each project retains its original authorship, repository, license, and terms.

## Main menu

| Key | Action |
|---|---|
| 1 | Install / Smart Repair — recommended setup |
| 2 | Start interface |
| 3 | Stop interface / restore the default Windows desktop |
| 4 | Themes — 20 options and Raycast / Start icon |
| 5 | Quick guide / shortcuts |
| 6 | Maintenance / diagnostics |
| 7 | Settings / folders |
| 8 | Uninstall |
| 9 | Credits / projects |
| A | Start with Windows |
| B | Transparency / glass settings |
| C | Bar layout / widget arrangement |
| 0 | Exit |

## Workspace layout

Each monitor has eight independent workspaces: `P-FOCUS` through `P-TEMP` on the primary display, and `S-FOCUS` through `S-TEMP` on the secondary display.

| Shortcut | Action |
|---|---|
| `Alt + 1..8` | Switch workspace on the currently focused monitor |
| `Ctrl + Alt + 1..8` | Focus the matching workspace on the secondary monitor |
| `Ctrl + Alt + F1..F8` | Send the current window to a workspace on the current monitor, keeping the source focused |
| `Ctrl + Alt + Win + F1..F8` | Send the current window to the matching secondary-monitor workspace |

Ctrl/Alt/Win combinations accept modifiers in any physical order. No interface shortcut uses `Alt + Shift` or `Ctrl + Alt + Shift`, so Windows keyboard-language switching is left untouched.

## Window management

| Shortcut | Action |
|---|---|
| `Alt + H/J/K/L` | Move focus between windows |
| `Ctrl + Alt + H/J/K/L` | Move a window within the layout tree |
| `Alt + Q` | Close the current window |
| `Alt + T` | Toggle floating / tiled mode |
| `Alt + F` | Monocle mode |
| `Ctrl + Alt + R` | Retile |
| `Ctrl + Alt + Enter` | Promote window |
| `Ctrl + Alt + PgUp/PgDn` | Vertical resize |
| `Ctrl + Win + H/L` | Switch monitor |
| `Ctrl + Win + Alt + H/L` | Move window between monitors |
| `Alt + Space` | Open Raycast (alternative shortcut) |

The lightweight mouse helper requests a retile when a real drag/resize ends. Retile rearranges window geometry; directional shortcuts still control a window's position in the layout tree.

## Compatibility and requirements

- Windows 10 21H2+ (legacy compatibility profile) or a supported Windows 11 build.
- 64-bit Windows: AMD64/x64 or ARM64.
- Administrator privileges for installation and system-level configuration.
- Internet access for official dependency downloads and update checks.
- WinGet / App Installer is used when available.
- Existing PowerShell installations are preserved; PowerShell is bootstrapped only if no usable host exists.

## Third-party projects

- Komorebi + WHKD — LGUG2Z
- YASB — amnweb
- Nerd Fonts — ryanoasis
- Oh My Posh — JanDeDobbeleer
- Fastfetch — fastfetch-cli
- Terminal-Icons — devblackops
- Windows Terminal — Microsoft
- Raycast — Raycast
- AutoHotkey — AutoHotkey team

See each upstream project for its license and usage terms.
