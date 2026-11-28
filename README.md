<h1 align="center">Soundtoys Sie Q - Analog-Style Parametric EQ for Windows 10/11</h1>

<p align="center"><i>A musical four-band equalizer with a built-in saturation stage for sculpting vocals, drums, and full mixes. This page documents requirements, configuration paths, shortcut maps, CLI helper flags, and the Windows-specific fixes mix and mastering engineers ask about most.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-3fb950?style=flat" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Soundtoys Sie Q on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://serkanstewart.github.io/soundtoys-sie-q/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Sie Q packages a four-band EQ curve and a switchable saturation stage into a single insert, so presence boosts and harsh-frequency cuts move together with the analog color the circuit adds. The sections below cover what the plugin ships with, where it stores preferences on Windows, and how to automate or troubleshoot a session that misbehaves.

### What It Does
Sie Q applies low, low-mid, high-mid, and high shelving or peaking filters across a musical frequency set, then routes the result through a saturation stage that can be bypassed independently. Filter interactions are intentionally broad, so a single high-mid boost also nudges adjacent bands, the way a passive analog network behaves.

### Who It Is For
Tracking and mix engineers who want a fast character EQ on a vocal chain, drum bus, or mix bus without stacking a separate color box. It is equally usable as a mastering trim tool when the saturation stage is defeated and gain staging is kept conservative.

### What Ships in the Build
The Windows installer deploys the VST3 and AAX plugin binaries, a shared Soundtoys support library, factory preset banks, the license activation helper, and a small `sieq-cli.exe` utility for preset scanning and offline render validation. Presets are installed under the shared program data directory, not the user profile.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit (23H2 or later) |
| CPU | Dual-core x64, SSE4.1 | Quad-core x64, AVX2 |
| RAM | 4 GB | 8 GB or more |
| Display | 1280x800, 100% scaling | 1920x1080, 125% or 150% scaling |
| Storage | 500 MB free on the system drive | 1 GB free on an SSD, presets on the same volume |
| Host / plugin format | VST3 or AAX 64-bit host | VST3 host with offline (faster-than-realtime) render support |

## Key Features

* **Four-band musical EQ** , shapes lows through highs with interactive filter curves borrowed from passive analog networks.
* **Independent saturation stage** , adds harmonic density with a single drive control and a separate output trim to compensate level.
* **Oversampled processing path** , runs the saturation stage at a multiple of the session rate to suppress aliasing on hot signals.
* **Host-automatable parameters** , exposes every gain, frequency, Q, and drive value to VST3 and AAX automation lanes.
* **A/B compare snapshots** , stores two full parameter states and switches between them without touching the host.
* **Factory preset browser** , loads tagged presets from the shared program data directory and supports user banks alongside them.
* **Offline render validation** , uses the bundled CLI to scan presets and confirm the plugin resolves correctly before a batch export.
* **DPI-aware editor** , redraws the interface cleanly when the display scale changes or the window moves between monitors.

## Configuration

| Path | Purpose |
|---|---|
| `%PROGRAMDATA%\Soundtoys\Sie Q\Presets` | Factory and shared preset banks read by the plugin at load |
| `%APPDATA%\Soundtoys\Sie Q\settings.json` | Per-user plugin state: UI scale, A/B slot contents, last preset |
| `%LOCALAPPDATA%\Soundtoys\Sie Q\Cache` | Waveform and curve render cache, safe to delete when corrupted |
| `%LOCALAPPDATA%\Soundtoys\Sie Q\Logs` | Rolling diagnostic logs written by the plugin and CLI helper |
| `%PROGRAMDATA%\Soundtoys\License` | Shared activation records used by the license helper |
| `%PROGRAMDATA%\Soundtoys\Sie Q\sieq.cfg` | Machine-wide defaults for saturation oversampling and update channel |

| Setting | Default | Notes |
|---|---|---|
| `ui.scale` | `auto` | Accepts `auto`, `1.0`, `1.25`, `1.5`; use a fixed value if the editor looks blurry on mixed-DPI setups |
| `audio.oversample` | `2x` | Options are `off`, `2x`, `4x`; higher factors raise CPU use on the saturation stage |
| `update.channel` | `stable` | Switch to `beta` to receive pre-release builds during a session prep |
| `logging.level` | `info` | Raise to `debug` only while reproducing a host crash |
| `telemetry.enabled` | `false` | Purely local usage counters; no audio or session metadata is transmitted |
| `preset.autoload` | `last` | `last` restores the previous preset, `default` starts on the init patch |
| `render.offline.safe` | `true` | Keeps oversampling enabled during offline bounce to avoid aliasing artifacts |

## Engine Comparison

| Processing Path | Oversampling | Typical CPU (stereo, 48 kHz) | Added Latency | When to Pick |
|---|---|---|---|---|
| Clean EQ only | Off | 1.5 to 2.5% of one core | Reported as 0 samples | Mastering trims, bus surgery, low-latency tracking |
| EQ + Saturation, 2x | 2x | 4 to 6% of one core | 0 samples (reported) | Default mixing chain on vocals and drum bus |
| EQ + Saturation, 4x | 4x | 8 to 12% of one core | 0 samples (reported) | Hot signals, dense saturation, final print |
| Offline render, safe mode | Matches session | Higher, but not realtime | Not applicable | Batch exports where aliasing must stay low |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Toggle A/B compare slot | `A` |
| Copy current state to the other slot | `Shift` + `A` |
| Bypass the saturation stage | `S` |
| Bypass the whole plugin | `Ctrl` + `B` |
| Reset the focused band to flat | `Alt` + click the band gain |
| Fine-adjust a gain or frequency control | `Shift` + drag |
| Step through presets forward | `Ctrl` + `Right Arrow` |
| Step through presets backward | `Ctrl` + `Left Arrow` |
| Open the preset browser | `Ctrl` + `P` |
| Reset UI zoom to automatic | `Ctrl` + `0` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--scan` | none | Walks the shared preset directory and reports malformed or unreadable banks |
| `--preset` | `<name>` | Loads a named preset before running the requested operation |
| `--validate` | `<file.wav>` | Runs an offline pass over a file to confirm the plugin resolves in the host chain |
| `--oversample` | `off\|2x\|4x` | Overrides the configured oversampling factor for the run |
| `--log-level` | `error\|info\|debug` | Sets verbosity for the session without editing `sieq.cfg` |
| `--export-state` | `<path>` | Writes the current parameter state to a JSON file for backup or diffing |
| `--reset-cache` | none | Clears the local render cache before continuing |
| `--version` | none | Prints the plugin and CLI build numbers |

```bash
sieq-cli.exe --scan --log-level debug --oversample 2x
```

| Exit Code | Meaning |
|---|---|
| `0` | Operation completed without errors |
| `2` | Preset directory missing or unreadable |
| `3` | License record not found on this machine |
| `4` | Offline validation failed because the host chain did not resolve |
| `5` | Invalid argument or unsupported oversampling value |

## Troubleshooting

### Plugin missing from the host after install
The VST3 scan finished but the host still does not list Sie Q in its plugin manager.
1. Confirm `Sie Q.vst3` exists in the shared VST3 folder and that the host scans that exact path.
2. Clear the host's plugin cache and run a full rescan rather than a quick refresh.
3. Check `%LOCALAPPDATA%\Soundtoys\Sie Q\Logs` for a load error and note the missing dependency it lists.
4. If the log names the shared support library, reinstall the plugin so the library is redeployed alongside it.

### Editor renders blurry on a scaled monitor
The interface looks soft or oversized after moving the window between displays with different scaling.
1. Open `%APPDATA%\Soundtoys\Sie Q\settings.json` and set `ui.scale` to a fixed value such as `1.25`.
2. Restart the host so the change is picked up at load time.
3. Avoid per-monitor scaling overrides in Windows while mixing, or keep the editor on a single display.
4. Press `Ctrl` + `0` once the fixed value is wrong and the automatic mode should be restored.

### Crackling only when saturation is engaged
Audio drops out or clicks on loud passages while the EQ alone runs cleanly.
1. Lower the drive control and raise the output trim to keep the same perceived level with less internal clipping.
2. Reduce `audio.oversample` from `4x` to `2x` or `off` and check whether the host buffer is the actual limit.
3. Raise the host buffer size for the session and re-render the section offline to compare.
4. Confirm the CLI `--oversample` override is not stuck from a previous automated run by checking `sieq.cfg`.

### License helper reports no activation on a cloned machine
The plugin loads in demo mode after a system image was restored to new hardware.
1. Open `%PROGRAMDATA%\Soundtoys\License` and verify the record file is present and readable.
2. Run the license helper once to re-register the machine fingerprint.
3. Fully close the host before reactivating; an open session holds stale state in memory.
4. Restart the host and load a factory preset to confirm full, not demo, mode.

## FAQ

### Does the saturation stage affect the reported plugin latency?
No. Saturation runs on an oversampled path inside the same processing block, so Sie Q reports zero added latency to the host even at 4x oversampling, which is why it stays usable in low-latency tracking chains.

### Can I move factory presets to another drive?
Yes, but the plugin reads them from the shared program data path, so a junction or reparse point at `%PROGRAMDATA%\Soundtoys\Sie Q\Presets` is the supported method. A plain copy to a different folder will not be picked up by the preset browser.

### Why does an A/B toggle sound different after an offline render?
The A/B slots are stored in the per-user settings file, and some hosts snapshot plugin state before an offline pass. If the render used a cached state, toggle the slot once after the bounce so the settings file and the live instance agree.

## Notes

Soundtoys and Sie Q are trademarks of Soundtoys, Inc. This page documents Windows behavior for reference; plugin features, file paths, and defaults may change between releases, so verify against the installed build notes.