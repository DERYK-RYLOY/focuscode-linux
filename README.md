<div align="center">

<img src="assets/banner.svg" alt="FocusCode for Linux banner" width="100%" />

<br />
<br />

<a href="https://github.com/DERYK-RYLOY/focuscode-linux/releases/latest">
  <img alt="Release" src="https://img.shields.io/github/v/release/DERYK-RYLOY/focuscode-linux?display_name=tag&style=for-the-badge&label=Release&color=00C896&labelColor=0B1220" />
</a>
<a href="https://github.com/DERYK-RYLOY/focuscode-linux/releases/latest">
  <img alt="Platform" src="https://img.shields.io/badge/Platform-Linux_x86__64-00A3FF?style=for-the-badge&labelColor=0B1220" />
</a>
<img alt="OpenCode CLI" src="https://img.shields.io/badge/OpenCode_CLI-v2.2.5-7CFFE0?style=for-the-badge&labelColor=0B1220" />
<img alt="Packaging" src="https://img.shields.io/badge/Packaging-Portable_%2B_Installer-A78BFA?style=for-the-badge&labelColor=0B1220" />

<br />
<br />

<strong>FocusCode for Linux</strong> is a ready-to-run OpenCode desktop/CLI package for Linux x86_64.<br />
It ships with a bundled runtime, a clean launcher, automatic recovery, and a smart WARP/Tor rotation fallback &mdash; so you spend less time fixing limits and more time building.

<br />

<a href="https://github.com/DERYK-RYLOY/focuscode-linux/releases/latest"><strong>Download Latest</strong></a>
&nbsp;&nbsp;•&nbsp;&nbsp;
<a href="#-quick-install"><strong>Quick Install</strong></a>
&nbsp;&nbsp;•&nbsp;&nbsp;
<a href="#-auto-heal--usage-reset">Auto-Heal</a>
&nbsp;&nbsp;•&nbsp;&nbsp;
<a href="#-how-rotation-works">Rotation</a>
&nbsp;&nbsp;•&nbsp;&nbsp;
<a href="#-checksums">Checksums</a>

</div>

<br />

> [!TIP]
> **New in 1.1.0:** automatic recovery watches for `provider.free-limit` errors and rotates for you in the background. You can also trigger a manual reset from inside the TUI with `/usage-reset`.

<br />

## ✦ Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ Ready out of the box</h3>
      <p>Bundled OpenCode CLI runtime (<code>v2.2.5</code>) &mdash; no npm, no network install required to get the core runtime running.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🧭 Simple launcher</h3>
      <p>Run FocusCode with <code>focuscode</code> (or <code>fc</code>). Reset, inspect status, and manage recovery with built-in commands.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🩺 Auto-heal watcher</h3>
      <p>A background <code>systemd --user</code> service watches the local OpenCode database and auto-runs a limited reset when free-limit errors appear.</p>
    </td>
    <td width="50%" valign="top">
      <h3>⌨️ /usage-reset in TUI</h3>
      <p>Type <code>/usage-reset</code> inside the FocusCode TUI to queue the same recovery flow manually. The TUI reconnects when rotation finishes.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🛡️ WARP + Tor fallback</h3>
      <p>Rotation escalates through direct egress, current WARP exit, fresh WARP registration, then Tor exits over WARP (when available).</p>
    </td>
    <td width="50%" valign="top">
      <h3>📦 Portable + installer</h3>
      <p>Download a <code>.tar.xz</code> or <code>.zip</code> archive, extract, and run the included installer. System-wide or user-only install supported.</p>
    </td>
  </tr>
</table>

<br />

## 📦 What's inside

| Component | What it does |
|---|---|
| **Bundled OpenCode CLI runtime** | Core runtime (`v2.2.5`) packaged with the release |
| **`focuscode` / `fc`** | Main launcher command |
| **`focuscode-reset`** | Rotation/reset helper |
| **`focuscode-autoheal`** | Auto-heal watcher + status/trigger CLI |
| **`focuscode-autoheal.service`** | systemd user service for background recovery |
| **`/usage-reset` plugin** | TUI slash command for manual recovery |
| **Default CodeOne config** | `opencode.json` + `agents/codeone.md` |
| **Bundled Cloudflare WARP `.deb`** | Used for Debian/Ubuntu automatic WARP setup |
| **Optional Tor fallback** | Installed through the distro package manager when available |

<br />

## ⬇️ Download

Grab the latest package from the **[Releases](https://github.com/DERYK-RYLOY/focuscode-linux/releases/latest)** page:

<div align="center">

| File | Format | Best for | Size |
|---|---|---:|---:|
| [`FocusCode-1.1.0-linux-x64.tar.xz`](https://github.com/DERYK-RYLOY/focuscode-linux/releases/download/v1.1.0/FocusCode-1.1.0-linux-x64.tar.xz) | `.tar.xz` | Recommended (smaller download) | ~162 MB |
| [`FocusCode-1.1.0-linux-x64.zip`](https://github.com/DERYK-RYLOY/focuscode-linux/releases/download/v1.1.0/FocusCode-1.1.0-linux-x64.zip) | `.zip` | Convenient alternative | ~186 MB |
| [`SHA256SUMS`](https://github.com/DERYK-RYLOY/focuscode-linux/releases/download/v1.1.0/SHA256SUMS) | text | Integrity verification | 1 KB |

</div>

<br />

## 🚀 Quick install

### Requirements

- Linux **x86_64**
- Internet connection during installation (for WARP/Tor package dependencies)
- **Debian 12+ / Ubuntu 22.04+** (or a compatible `apt` distro) for automatic WARP setup
- `python3` and systemd user services for the background auto-heal watcher
- `sudo`/root for system install (`--user` installs without root; WARP setup still needs root)

### 1) Extract

**Preferred (`.tar.xz`):**
```bash
tar -xJf FocusCode-1.1.0-linux-x64.tar.xz
cd FocusCode-1.1.0
```

**Or (`.zip`):**
```bash
unzip FocusCode-1.1.0-linux-x64.zip
cd FocusCode-1.1.0
```

### 2) Install

**System-wide (recommended):**
```bash
sudo bash install.sh
```

**Current user only:**
```bash
bash install.sh --user
```

<details>
<summary><strong>Installer options</strong></summary>

<br />

| Option | Description |
|---|---|
| `--check` | Show environment checks without changing anything |
| `--prefix DIR` | Install app files under `DIR` (default: `/opt/focuscode`) |
| `--bin-dir DIR` | Command symlink directory (default: `/usr/local/bin`) |
| `--config-dir DIR` | Config directory (default: `<target-home>/.config/opencode`) |
| `--target-user USER` | User owning config/state/session data |
| `--no-warp` | Skip Cloudflare WARP setup |
| `--no-tor` | Skip Tor installation |
| `--no-config` | Do not touch OpenCode config |
| `--no-autoheal` | Do not install the auto-heal service or `/usage-reset` plugin |

</details>

<br />

## ▶️ Run

```bash
# Launch FocusCode
focuscode

# Run a prompt directly
focuscode run "build something"

# Rotation / reset controls
focuscode reset
focuscode reset --status

# Auto-heal watcher status
focuscode autoheal --status
```

Inside the FocusCode TUI:

```text
/usage-reset
```

> [!NOTE]
> If `/usage-reset` is not listed in an already-open TUI, exit and reopen `focuscode` once so the plugin loads.

<br />

## 🩺 Auto-heal & /usage-reset

FocusCode 1.1.0 includes an automatic recovery watcher that keeps you moving when free-usage limits are hit.

**What the installer sets up:**
- `~/.config/systemd/user/focuscode-autoheal.service`
- `~/.config/opencode/plugins/focuscode-usage-reset/`
- Enables the user service with lingering (so it survives logout/reboot)

**How it behaves:**
- Watches `~/.local/share/opencode/opencode.db` for new `provider.free-limit` rows
- Calls `focuscode-reset --automatic --limited` when a limit is detected
- Skips while a `focuscode run` wrapper is already rotating
- Applies cooldown after a reset and drains rows created during reset (to avoid loops)

**Manual trigger:**
- `/usage-reset` runs `focuscode-autoheal --trigger` &rarr; queues request &rarr; daemon runs reset
- Logs: `~/.local/state/opencode/focuscode-autoheal.log`
- State: `~/.local/state/opencode/focuscode-autoheal.state.json`

<br />

## 🔄 How rotation works

When `focuscode run` detects free-usage limits, it runs `focuscode-reset --automatic --limited` and retries up to **12 rotations**.

<div align="center">

| Step | Route | Attempts |
|:---:|---|---:|
| 1 | Direct egress | 1 |
| 2 | Current WARP exit | 1 |
| 3 | Fresh WARP registration | up to 8 |
| 4 | Tor exits over WARP *(if Tor is installed)* | up to 6 |

</div>

State is stored at: `~/.local/state/opencode/focuscode-proxy` (default: `direct`).

<br />

## ✅ Checksums

Verify your download before installing:

```bash
sha256sum -c SHA256SUMS
```

Expected checksums (`v1.1.0`):

```text
478a27e2ce488bafb2c1a8f740003f59d852e8886ea2fa0bcc8b2e6b58273d7b  FocusCode-1.1.0-linux-x64.tar.xz
a7c8220abb9891962d610a02a5b0be2896fffa720114047014e6db76e9620e37  FocusCode-1.1.0-linux-x64.zip
```

<br />

## 🧹 Uninstall

```bash
sudo bash uninstall.sh
```

Remove user config/session data too:

```bash
sudo bash uninstall.sh --purge
```

Uninstall stops/removes the auto-heal service and the `/usage-reset` plugin, plus the launcher/reset commands. `--purge` also removes user config/session data and the state/log directory.

<br />

## 📝 Notes

- If you copied this folder from Windows/exFAT and files lack execute bits, always use `bash install.sh`, not `./install.sh`.
- On **Fedora / Arch / openSUSE** the CLI installs normally; automatic WARP package setup is only bundled for `apt` distros. Install Cloudflare WARP separately if you need WARP rotation fallback there.
- On systems without a running systemd user manager, the installer places the unit file but cannot start it. After logging in, run:

  ```bash
  systemctl --user daemon-reload && systemctl --user enable --now focuscode-autoheal.service
  ```

  Or rely on `focuscode run` / `focuscode reset` rotation.

<br />

## 🗺️ Repo layout

```text
.
├── assets/
│   ├── banner.svg          # Animated hero banner
│   └── logo.svg            # FocusCode mark
└── README.md
```

Release binaries are published as **GitHub Release assets** (not committed to git) to keep the repository lightweight.

<br />

---

<div align="center">

<img src="assets/logo.svg" alt="FocusCode logo" width="96" />

<br />

<strong>FocusCode for Linux</strong><br />
<sub>Focus. Code. Recover. Repeat.</sub>

<br />
<br />

<sub>Built for Linux x86_64 &bull; v1.1.0 &bull; Bundled OpenCode CLI v2.2.5</sub>

</div>
