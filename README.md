<h1 align="center">Plugin Alliance Shadow Hills Mastering - Dual-Stage Compressor Plugin for Windows 10/11</h1>

<p align="center"><i>A stereo bus and mastering compressor plugin modeled on the Shadow Hills Industries Dual Vandergraph and Mastering Compressor hardware. This page documents requirements, configuration paths, settings, engine behavior, shortcuts, and CLI options for mixing and mastering engineers running it inside a VST3 or AAX host on Windows.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-8957e5?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Plugin Alliance Shadow Hills Mastering on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://stevenr865.github.io/plugin-alliance-shadow-hills-mastering/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Shadow Hills Mastering is a stereo compressor plugin built around two cascaded gain stages, a discrete VCA stage and an optical stage, wired in series so a single threshold/ratio setting drives both. It is intended for bus and master work where the engineer wants glue and density without flattening transients.

### What It Does

The plugin applies dual-stage compression with a selectable transformer character (Nickel, Iron, Steel) on the output stage, plus a stepped attack/release control and a parallel mix knob. The two compressor stages share a single sidechain so gain reduction stays coherent across the whole signal path.

### Who It Is For

Mixing engineers gluing drum and mix buses, and mastering engineers adding weight before export. It expects a 44.1 kHz or higher session and a host that can report plugin latency for delay compensation.

### What Ships in the Build

The Windows installer registers a 64-bit VST3 and an AAX Native build, an offline license activator, and a small settings utility that reads the per-user configuration directory described below. A demo mode runs without an activation file but mutes output after the trial timer expires.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 or later |
| CPU | Dual-core x86-64, SSE4.2 | Quad-core or higher, AVX2 |
| RAM | 4 GB | 8 GB or more |
| Display | 1024x768, 100% scaling | 1920x1080 or higher |
| Storage | 250 MB for plugin and presets | 1 GB free for preset packs and logs |
| Host / Format | VST3 or AAX Native 64-bit host | VST3 host with full plugin delay compensation |

## Key Features

* **Dual-Stage Compression** , feeds the same signal through a discrete VCA stage and an optical stage in series, with one threshold and ratio control governing both.
* **Transformer Selector** , switches output coloration between Nickel, Iron, and Steel voicings, each with distinct harmonic weighting.
* **Stepped Attack and Release** , selects fixed timing values from a rotary switch rather than continuous pots, so settings recall exactly.
* **Parallel Mix Control** , blends dry and compressed signal on one dial for parallel compression inside the plugin.
* **Sidechain High-Pass Filter** , rolls off low frequencies from the detector to keep the compressor from pumping on kick and bass.
* **Gain Reduction Metering** , shows per-stage and combined reduction so you can see which stage is working.
* **Preset Browser** , saves and recalls full parameter states with a file-based preset system under the user data folder.
* **Offline Activation** , activates with a challenge/response file when the machine has no network access.

## Configuration

### Configuration files and folders

| Path | Purpose |
|------|---------|
| `%LOCALAPPDATA%\Plugin Alliance\Shadow Hills Mastering\` | Per-user settings, window state, and last session state |
| `%LOCALAPPDATA%\Plugin Alliance\Shadow Hills Mastering\Logs\` | Runtime logs for the plugin and the settings utility |
| `%APPDATA%\Plugin Alliance\Shadow Hills Mastering\Presets\` | User presets saved from the plugin's preset browser |
| `%PROGRAMDATA%\Plugin Alliance\Shadow Hills Mastering\Presets\` | Factory presets installed by the setup package |
| `%PROGRAMDATA%\Plugin Alliance\Shadow Hills Mastering\Licenses\` | Machine fingerprint and activation challenge files |
| `%PROGRAMFILES%\Common Files\VST3\Plugin Alliance\` | Default VST3 install location |

### Key settings

| Setting | Default | Notes |
|---------|---------|-------|
| Transformer voicing | Nickel | Nickel is the least colored; Iron adds low-mid weight; Steel is the brightest |
| Oversampling | 2x | Raise to 4x for mastering; adds latency and CPU |
| Sidechain HPF | 20 Hz | Raise to 80 Hz or higher when compressing a full mix |
| Mix (parallel) | 100% wet | Lower for parallel compression instead of a send bus |
| Gain reduction display | Combined | Switch to per-stage to isolate VCA vs optical behavior |
| Auto-gain | Off | Compensates level changes during threshold moves; off keeps A/B honest |
| Log level | Info | Set to Debug only for support cases; Verbose writes large files |

## Engine Comparison

| Engine | Oversampling | Latency (samples @ 48 kHz) | Approx CPU (single core) | Best for |
|--------|--------------|-----------------------------|---------------------------|----------|
| Discrete VCA only | 1x | 0 | 3 to 5% | Fast glue on drum buses during tracking |
| Optical only | 1x | 0 | 3 to 5% | Smooth leveling on vocals and full mixes |
| Dual-stage, 2x | 2x | 96 | 8 to 12% | Default mixing and bus compression |
| Dual-stage, 4x | 4x | 192 | 15 to 22% | Mastering and final print with harmonic accuracy |
| Dual-stage, 8x | 8x | 384 | 25 to 35% | Offline renders only; check host delay compensation |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Bypass plugin | Ctrl+B |
| A/B compare current settings | Ctrl+A |
| Copy current settings | Ctrl+C |
| Paste settings | Ctrl+V |
| Save preset | Ctrl+S |
| Open preset browser | Ctrl+P |
| Toggle oversampling menu | Ctrl+O |
| Reset selected control to default | Ctrl+Click control |
| Fine adjust a rotary control | Shift+Drag control |
| Capture screenshot of the GUI | Ctrl+Shift+S |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--activate` | path to response file | Applies an offline activation response without opening the GUI |
| `--challenge` | path to output file | Writes a machine challenge file for offline licensing |
| `--preset` | preset name | Loads a named preset on the next plugin instantiation |
| `--oversample` | `1x`, `2x`, `4x`, `8x` | Sets the default oversampling factor for new instances |
| `--log-level` | `error`, `info`, `debug` | Overrides the log verbosity for the current session |
| `--reset-config` | none | Restores the per-user settings file to factory defaults |
| `--list-presets` | none | Prints installed factory and user presets to stdout |
| `--version` | none | Prints the plugin build version and exits |

```
ShadowHillsSettings.exe --oversample 4x --log-level info --preset "Master Glue"
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Success |
| 1 | Invalid argument or unknown flag |
| 2 | Activation file rejected or expired |
| 3 | Configuration file could not be written |
| 4 | Host or plugin instance not found |

## Troubleshooting

### Plugin does not appear in the host after install

The VST3 was installed to a folder the host does not scan.

1. Confirm the file exists under `%PROGRAMFILES%\Common Files\VST3\Plugin Alliance\`.
2. Add that folder to the host's VST3 scan paths.
3. Rescan plugins and restart the host, since some hosts cache the plugin list at launch.
4. Check the log in `%LOCALAPPDATA%\Plugin Alliance\Shadow Hills Mastering\Logs\` for a load error.

### Output is silent after the demo timer expires

Demo mode mutes output until an activation file is applied.

1. Run the settings utility with `--challenge` to generate a machine file.
2. Submit the challenge through your license portal and download the response file.
3. Apply it with `--activate` while the host is closed.
4. Reopen the host and confirm the plugin header shows an activated state.

### Audio crackles or CPU spikes at 4x oversampling

High oversampling multiplies CPU cost per instance.

1. Drop oversampling to 2x for mixing and reserve 4x for the final render.
2. Freeze or bounce other heavy plugins on the same bus.
3. Increase the host buffer size to 512 or 1024 samples during mixing.
4. Check that the host is not double-compensating latency, which can double the load.

### Settings do not persist between sessions

The per-user config file is being reset or is read-only.

1. Verify write access to `%LOCALAPPDATA%\Plugin Alliance\Shadow Hills Mastering\`.
2. Clear the read-only attribute on the settings file if it was copied from another machine.
3. Run `--reset-config` once to regenerate a clean file.
4. Save the preset manually with Ctrl+S as a fallback until the config path is fixed.

## FAQ

### Does Shadow Hills Mastering add latency I need to compensate for?

Yes, depending on oversampling. At 1x the plugin reports zero added latency, while 2x, 4x, and 8x add increasing sample delay. Keep plugin delay compensation enabled in your host so parallel buses stay aligned.

### Can I run two instances in series for heavier compression?

Yes, but the plugin is already a two-stage design, so stacking two instances compounds both stages and doubles the harmonic coloration. For most mastering chains one instance with the transformer set to Iron is enough weight.

### Does the transformer selector change level as well as tone?

It changes both. Nickel is the cleanest and closest to unity, Iron adds low-mid density and a slight level lift, and Steel adds upper harmonic bite. A/B at matched loudness with auto-gain off to hear the tone difference rather than the level difference.

## Notes

Shadow Hills Mastering is a Plugin Alliance product; Shadow Hills Industries and Plugin Alliance are trademarks of their respective owners. Windows is a trademark of Microsoft Corporation. Feature sets, oversampling options, and file paths may change between plugin versions, so verify against the release notes for your installed build.