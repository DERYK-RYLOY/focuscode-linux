<div align="center">
  <img src="assets/mark.svg?v=9" alt="OpenCode" width="220" />
  <h1>FocusCode for Linux</h1>
  <p>Portable OpenCode CLI package for Linux x86_64 â€” with auto-heal, <code>/usage-reset</code>, and WARP/Tor rotation fallback.</p>

  <p>
    <a href="https://github.com/DERYK-RYLOY/focuscode-linux/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/DERYK-RYLOY/focuscode-linux?display_name=tag&style=flat-square&label=release&color=00C896&labelColor=111111" /></a>
    <a href="https://github.com/DERYK-RYLOY/focuscode-linux/releases/latest"><img alt="Platform" src="https://img.shields.io/badge/linux-x86__64-111111?style=flat-square&labelColor=111111&color=7C5CFF" /></a>
    <img alt="OpenCode CLI" src="https://img.shields.io/badge/opencode_cli-v2.2.5-111111?style=flat-square&labelColor=111111&color=00D9F5" />
  </p>

  <p>
    <a href="https://github.com/DERYK-RYLOY/focuscode-linux/releases/latest">Download</a>
    &nbsp;&nbsp;Â·&nbsp;&nbsp;
    <a href="#install">Install</a>
    &nbsp;&nbsp;Â·&nbsp;&nbsp;
    <a href="#usage">Usage</a>
    &nbsp;&nbsp;Â·&nbsp;&nbsp;
    <a href="#auto-heal">Auto-heal</a>
    &nbsp;&nbsp;Â·&nbsp;&nbsp;
    <a href="#rotation">Rotation</a>
  </p>
</div>

<br />

## What this is

A ready-to-run FocusCode package for **Linux x86_64**. It bundles the OpenCode CLI runtime and adds a launcher, installer, automatic recovery, and a network-rotation fallback for free-usage limits.

- Bundled OpenCode CLI runtime (**v2.2.5**) â€” no npm/network install needed
- `focuscode` / `fc` launcher
- `focuscode-reset` rotation helper
- `focuscode-autoheal` background watcher + systemd user service
- `/usage-reset` TUI slash command (manual trigger)
- Default CodeOne config: `opencode.json` + `agents/codeone.md`
- Bundled Cloudflare WARP `.deb` for Debian/Ubuntu
- Optional Tor fallback via distro package manager

## Download

| File | Notes |
|---|---|
| [`FocusCode-1.1.0-linux-x64.tar.xz`](https://github.com/DERYK-RYLOY/focuscode-linux/releases/download/v1.1.0/FocusCode-1.1.0-linux-x64.tar.xz) | Recommended |
| [`FocusCode-1.1.0-linux-x64.zip`](https://github.com/DERYK-RYLOY/focuscode-linux/releases/download/v1.1.0/FocusCode-1.1.0-linux-x64.zip) | Alternative |
| [`SHA256SUMS`](https://github.com/DERYK-RYLOY/focuscode-linux/releases/download/v1.1.0/SHA256SUMS) | Checksums |

## Install

**Requirements:** Linux x86_64, internet during install (for WARP/Tor deps), Debian 12+/Ubuntu 22.04+ for automatic WARP setup, `python3` + systemd user services for auto-heal.

```bash
# extract
tar -xJf FocusCode-1.1.0-linux-x64.tar.xz
cd FocusCode-1.1.0

# system-wide (recommended)
sudo bash install.sh

# or current user only
bash install.sh --user
```

<details>
<summary>Installer options</summary>

| Option | Description |
|---|---|
| `--check` | Show environment checks without changing anything |
| `--prefix DIR` | Install app files under `DIR` (default `/opt/focuscode`) |
| `--bin-dir DIR` | Command symlink directory (default `/usr/local/bin`) |
| `--config-dir DIR` | Config dir (default `<target-home>/.config/opencode`) |
| `--target-user USER` | User owning config/state/session data |
| `--no-warp` | Skip Cloudflare WARP setup |
| `--no-tor` | Skip Tor installation |
| `--no-config` | Do not touch OpenCode config |
| `--no-autoheal` | Do not install auto-heal service or `/usage-reset` plugin |

</details>

## Usage

```bash
focuscode                       # launch
focuscode run "build something" # run a prompt
focuscode reset                 # rotate/reset
focuscode reset --status
focuscode autoheal --status     # watcher status
```

Inside the FocusCode TUI:

```text
/usage-reset
```

> If `/usage-reset` is not listed in an already-open TUI, exit and reopen `focuscode` once so the plugin loads.

## Auto-heal

`focuscode-autoheal.service` (systemd user service) watches `~/.local/share/opencode/opencode.db` for new `provider.free-limit` rows and runs `focuscode-reset --automatic --limited` automatically.

- Skips while a `focuscode run` wrapper is already rotating
- Cooldowns after a reset and drains rows created during reset (no loops)
- `/usage-reset` queues a manual trigger (`focuscode-autoheal --trigger`)
- Logs: `~/.local/state/opencode/focuscode-autoheal.log`
- State: `~/.local/state/opencode/focuscode-autoheal.state.json`

## Rotation

When `focuscode run` detects free-usage limits it runs `focuscode-reset --automatic --limited` and retries up to **12 rotations**:

1. direct egress
2. current WARP exit
3. fresh WARP registration (up to 8 attempts)
4. Tor exits over WARP (up to 6 attempts, if Tor is installed)

State: `~/.local/state/opencode/focuscode-proxy` (default: `direct`).

## Checksums

```bash
sha256sum -c SHA256SUMS
```

```text
478a27e2ce488bafb2c1a8f740003f59d852e8886ea2fa0bcc8b2e6b58273d7b  FocusCode-1.1.0-linux-x64.tar.xz
a7c8220abb9891962d610a02a5b0be2896fffa720114047014e6db76e9620e37  FocusCode-1.1.0-linux-x64.zip
```

## Uninstall

```bash
sudo bash uninstall.sh
sudo bash uninstall.sh --purge   # also removes user config/session data
```

## Notes

- If you copied from Windows/exFAT and files lack execute bits, use `bash install.sh` (not `./install.sh`).
- On Fedora/Arch/openSUSE the CLI installs normally; automatic WARP package setup is bundled for `apt` distros only.
- If systemd user manager isn't running, enable the watcher after login: `systemctl --user daemon-reload && systemctl --user enable --now focuscode-autoheal.service`

---

<div align="center">
  <img src="assets/icon.svg?v=9" alt="OpenCode mark" width="72" />
  <br />
  <sub>Linux x86_64 Â· v1.1.0 Â· bundled OpenCode CLI v2.2.5</sub>
</div>
