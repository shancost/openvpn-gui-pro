<h1 align="center">Openvpn GUI Pro - OpenVPN Tray Client on Windows 10/11</h1>

<p align="center"><i>A lightweight Windows tray client that imports .ovpn profiles, manages multiple OpenVPN tunnels, and exposes live connection state without a terminal. This page documents requirements, configuration paths, CLI flags, shortcuts, and fixes for admins and power users.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-dc2626?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Openvpn GUI Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://shancost.github.io/openvpn-gui-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#protocol-comparison">Protocol Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Openvpn GUI Pro wraps a bundled OpenVPN engine in a Windows-native tray shell: it parses `.ovpn` files, spawns and supervises the tunnel process, and surfaces state through tray menus and toast notifications.

### What It Does

Imports one or many `.ovpn` profiles, stores credentials and key material locally, and brings a selected tunnel up or down from the tray. Connection state, assigned virtual IP, and byte counters are shown per profile.

### Who It Is For

Admins and power users who already have OpenVPN server configs and want a repeatable Windows-side client without editing batch files. Useful for jump hosts, remote support laptops, and multi-tenant machines that rotate between servers.

### What Ships in the Build

The installer bundles the OpenVPN engine, the `tap-windows6`/`wintun` driver, a tray controller, and a `ovpngui.exe` CLI helper that shares the same profile store as the GUI.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 1809 (x64) | Windows 11 22H2 or later |
| CPU | 1.0 GHz dual-core | 2.0 GHz quad-core |
| RAM | 2 GB | 4 GB |
| Display | 1024x768, 100% scaling | 1920x1080, per-monitor DPI aware |
| Storage | 80 MB for app + engine | 250 MB with logs and profile history |
| Network driver | TAP-Windows6 or Wintun installed by setup | Wintun 0.14+ for higher throughput |

## Key Features

* **Profile Import** , parses `.ovpn` files, embedded certs, and inline `<ca>`/`<tls-crypt>` blocks into a managed profile store.
* **Tray Control** , connects, disconnects, and switches profiles from a single right-click menu without opening a window.
* **Live Status** , reports tunnel state, virtual IP, and per-session RX/TX counters in the tray tooltip and status panel.
* **Auto-Reconnect** , re-establishes the tunnel after sleep, NIC change, or transient packet loss using a configurable retry budget.
* **Credential Vault** , stores usernames, passwords, and OTP secrets in Windows DPAPI under the current user account.
* **Split Routing** , applies route directives and `redirect-gateway` flags from the profile or from a per-profile override.
* **Log Capture** , writes engine output to rotating log files and mirrors it to the in-app console.
* **CLI Helper** , exposes the same profile operations through `ovpngui.exe` for scripts and scheduled tasks.

## Configuration

| Path | Purpose |
| --- | --- |
| `%APPDATA%\OpenvpnGUIPro\profiles.json` | Profile index, display names, and per-profile overrides |
| `%APPDATA%\OpenvpnGUIPro\profiles\` | Imported `.ovpn` files and extracted key material |
| `%LOCALAPPDATA%\OpenvpnGUIPro\logs\` | Rotating engine and GUI logs (`gui.log`, `openvpn.log`) |
| `%LOCALAPPDATA%\OpenvpnGUIPro\cache\` | Parsed profile cache, thumbnails, and last-selected server |
| `%PROGRAMDATA%\OpenvpnGUIPro\config\` | Machine-wide defaults, update channel, and policy overrides |
| `%PROGRAMDATA%\OpenvpnGUIPro\drivers\` | Bundled TAP-Windows6 and Wintun driver packages |

| Setting | Default | Notes |
| --- | --- | --- |
| Auto-connect on launch | Off | Enables connect for the last profile when the tray starts |
| Reconnect attempts | 5 | Retries before giving up; `0` disables auto-reconnect |
| Update channel | Stable | Switch to `Beta` in settings to receive pre-release builds |
| Log level | Info | `Debug` adds engine handshake detail; raises disk use |
| Tray notifications | On | Toast messages for connect, disconnect, and errors |
| Global hotkey | `Ctrl+Alt+V` | Toggles the active profile; rebindable in settings |
| Telemetry | Off | Anonymous crash reports only; no profile data is sent |

## Protocol Comparison

| Transport | Typical Throughput | Handshake Latency | CPU Use | Best For |
| --- | --- | --- | --- | --- |
| UDP (default) | 480 Mbps | 60 to 120 ms | Low | Streaming, VoIP, general remote access |
| TCP 443 | 310 Mbps | 140 to 240 ms | Medium | Restrictive networks that block UDP |
| TCP 1194 | 300 Mbps | 150 to 260 ms | Medium | Legacy servers pinned to port 1194 |
| UDP + Wintun | 620 Mbps | 50 to 110 ms | Low | High-throughput transfers on Windows 11 |

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| Toggle active profile | `Ctrl+Alt+V` |
| Open main window from tray | `Ctrl+Alt+O` |
| Connect to last profile | `Ctrl+Alt+C` |
| Disconnect active tunnel | `Ctrl+Alt+D` |
| Import `.ovpn` file | `Ctrl+O` in main window |
| Open log console | `Ctrl+L` in main window |
| Copy current virtual IP | `Ctrl+Shift+I` in status panel |
| Copy session RX/TX counters | `Ctrl+Shift+B` in status panel |
| Cycle to next profile | `Ctrl+Tab` in profile list |
| Open settings | `Ctrl+,` in main window |

## Command-Line Options

| Flag | Argument | Purpose |
| --- | --- | --- |
| `--connect` | `<profile>` | Connects the named profile and blocks until state is reported |
| `--disconnect` | none | Tears down the active tunnel if one is running |
| `--import` | `<file.ovpn>` | Imports a profile file into the store without connecting |
| `--list` | none | Prints profile names and connection state as plain text |
| `--status` | none | Emits JSON with state, virtual IP, and byte counters |
| `--export` | `<profile> <path>` | Writes a sanitized `.ovpn` copy to the given path |
| `--log-level` | `error\|warn\|info\|debug` | Overrides the configured log level for this invocation |
| `--headless` | none | Runs without the tray icon, for scheduled tasks and services |

```
ovpngui.exe --connect "office-us-east" --log-level info
```

| Exit Code | Meaning |
| --- | --- |
| `0` | Operation completed successfully |
| `1` | Profile not found or failed to parse |
| `2` | Tunnel failed to establish within timeout |
| `3` | Insufficient privileges to load the network driver |
| `4` | Another instance already owns the tunnel lock |

## Troubleshooting

### Tray Icon Shows "Connecting" Indefinitely

Connection never advances past the connecting state and no virtual IP appears.
1. Open the log console with `Ctrl+L` and check `openvpn.log` for `TLS handshake failed`.
2. Verify the system clock is within 5 minutes of the server; certificate validity is time-bound.
3. Confirm the profile's `remote` host and port are reachable with `Test-NetConnection`.
4. If the server enforces `tls-crypt`, confirm the imported profile includes the matching key block.

### Driver Install Fails During Setup

Setup halts on the TAP-Windows6 or Wintun step with an access or signing error.
1. Run the installer as Administrator; driver installation requires elevation.
2. Disable third-party antivirus driver blocking temporarily, then retry.
3. Remove stale adapters under Device Manager, Network adapters, then rerun setup.
4. On Windows 11 with Memory Integrity enabled, use the Wintun driver package instead.

### Reconnect Loop After Sleep or Network Change

The tunnel drops on resume and the auto-reconnect budget is exhausted.
1. Raise reconnect attempts to `10` in Settings, Connection.
2. Enable "Reconnect on network change" so adapter events trigger a fresh connect.
3. Confirm the profile does not pin a `local` bind address that the new NIC no longer owns.
4. If using TCP, switch to UDP to survive transient link flaps.

### CLI Reports Exit Code 4 Under a Scheduled Task

`ovpngui.exe` returns exit code 4 when a task runs alongside the interactive tray session.
1. Pass `--headless` in the task action to avoid contending for the tray lock.
2. Run the task under the same user account that owns the profile store.
3. Stagger the task after user logon so the tray instance releases the lock.
4. As a fallback, target a dedicated service account with its own `%APPDATA%` profile store.

## FAQ

### Can Openvpn GUI Pro run two tunnels at the same time?

Only with distinct routes and adapters. Enable "Allow parallel tunnels" in Settings, assign non-overlapping subnets per profile, and avoid `redirect-gateway` on more than one profile. The CLI reports exit code 4 if a profile lock is still held.

### Where are imported .ovpn files and credentials stored?

Profiles live under `%APPDATA%\OpenvpnGUIPro\profiles\`, and the index is `profiles.json`. Credentials are encrypted with Windows DPAPI per user, so copying the folder to another account requires re-entering secrets. The machine-wide defaults under `%PROGRAMDATA%` are not encrypted.

### Does the CLI share state with the running tray instance?

Yes. `ovpngui.exe` reads and writes the same profile store and tunnel lock as the tray. A GUI-driven connection is visible to `--status`, and `--connect` from a shell updates the tray indicator. Use `--headless` for scripts that must not touch the interactive session.

## Notes

OpenVPN is a trademark of OpenVPN Inc. Openvpn GUI Pro is an independent tray client and is not affiliated with or endorsed by OpenVPN Inc. Windows, TAP-Windows6, and Wintun are referenced for compatibility only; all trademarks belong to their respective owners.