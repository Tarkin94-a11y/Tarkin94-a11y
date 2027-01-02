# Hi, I’m Vojtech

I build Windows utilities for the hardware on my desk. Most of them started with a small annoyance while playing games, working with an OLED monitor or tuning my PC.

**[SSD Gentle Refresh](https://github.com/Tarkin94-a11y/ssd-gentle-refresh)** · [OLED Care](https://github.com/Tarkin94-a11y/oled-care) · [Strix 300 Control](https://github.com/Tarkin94-a11y/strix-300-control) · [SignalRGB plugin](https://github.com/Tarkin94-a11y/signalrgb-endorfy-thock-v2-cz)

## Which file is behind that dip in read speed?

I built **SSD Gentle Refresh** to find slow game archives and large ISO files without rewriting an entire drive. Pick a drive in the Wizard for a read-only scan, or open Pro to trace benchmark dips directly to files on a matching NTFS scan map.

[![SSD Gentle Refresh showing a benchmark dip and the matching textures.pak file](https://raw.githubusercontent.com/Tarkin94-a11y/ssd-gentle-refresh/main/assets/screenshots/v16.2.3/en/benchmark.png)](https://github.com/Tarkin94-a11y/ssd-gentle-refresh)

*SSD Gentle Refresh v16.2.3 (Silica UI) with simulated measurements. All screenshots below use simulated data.*

### Key features

- **Drive-first Wizard** — click your data drive, keep the defaults, run a read-only Scan, and review estimated writes before confirming any refresh.
- **SSD Lab in Pro** — 13 tools right next to Settings: History & SMART, Age & files, Coverage, Budget, V1–V4 results, Games, Connection, Latency & LBA, and Benchmark.
- **Offline SVG disk catalog** — 30 SSD series mapped to 6 original vector silhouettes (`m2-heatsink`, `m2-label`, `m2-bare`, `sata`, `usb`, `hdd`) with automatic generic fallbacks.
- **Large ISO local dip detection** — catches confirmed slow stretches (≥ 128 MiB across 8 adjacent 16 MiB blocks on ≥ 1 GiB `.iso` images) even when overall average and P5 look fast.
- **V1–V4 refresh methods & safety** — Safe Replace (`v1`), System Hybrid (`v2`), Pure NTFS Move (`v3`), and System Safe (`v4`) with SHA-256 verification, TBW write caps, thermal/SMART guards, selective block refresh, and clearer direct/queued Refresh confirmations.
- **Before/after heatmaps & retention tracking** — compare slow bytes in percentage points and schedule follow-up checks up to 180 days later.
- **Streamlined & private** — portable Windows 10/11 x64 EXE, GPL-3.0-only, offline by default, English & Czech (Quick Scan removed in v16.2; executable is currently unsigned).

### Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://raw.githubusercontent.com/Tarkin94-a11y/ssd-gentle-refresh/main/assets/screenshots/v16.2.3/en/overview.png"><img src="https://raw.githubusercontent.com/Tarkin94-a11y/ssd-gentle-refresh/main/assets/screenshots/v16.2.3/en/overview.png" alt="Pro drive overview with SVG disk catalog and shortcuts" /></a><br />
      <sub><strong>Overview &amp; SVG disk catalog</strong></sub>
    </td>
    <td width="50%" align="center">
      <a href="https://raw.githubusercontent.com/Tarkin94-a11y/ssd-gentle-refresh/main/assets/screenshots/v16.2.3/en/results.png"><img src="https://raw.githubusercontent.com/Tarkin94-a11y/ssd-gentle-refresh/main/assets/screenshots/v16.2.3/en/results.png" alt="Wizard findings for a simulated 16 GiB scan" /></a><br />
      <sub><strong>Wizard findings (16 GiB scan)</strong></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://raw.githubusercontent.com/Tarkin94-a11y/ssd-gentle-refresh/main/assets/screenshots/v16.2.3/en/lab.png"><img src="https://raw.githubusercontent.com/Tarkin94-a11y/ssd-gentle-refresh/main/assets/screenshots/v16.2.3/en/lab.png" alt="SSD Lab in Pro showing History and SMART" /></a><br />
      <sub><strong>SSD Lab in Pro (13 tools)</strong></sub>
    </td>
    <td width="50%" align="center">
      <a href="https://raw.githubusercontent.com/Tarkin94-a11y/ssd-gentle-refresh/main/assets/screenshots/v16.2.3/en/heatmap.png"><img src="https://raw.githubusercontent.com/Tarkin94-a11y/ssd-gentle-refresh/main/assets/screenshots/v16.2.3/en/heatmap.png" alt="Before and after heatmap of slow bytes" /></a><br />
      <sub><strong>Before / after heatmap</strong></sub>
    </td>
  </tr>
</table>

[**Get the Windows app**](https://github.com/Tarkin94-a11y/ssd-gentle-refresh/releases/latest) · [First scan](https://github.com/Tarkin94-a11y/ssd-gentle-refresh/blob/main/docs/GUIDE_16_EN.md) · [Changelog](https://github.com/Tarkin94-a11y/ssd-gentle-refresh/blob/main/CHANGELOG.md) · [Why older files can read slowly](https://github.com/Tarkin94-a11y/ssd-gentle-refresh/blob/main/docs/GUIDE_16_EN.md#retention) · [Czech docs](https://github.com/Tarkin94-a11y/ssd-gentle-refresh/blob/main/README_CS.md)

[Download the 47-second demo (MP4, v15.0.3 · simulated data)](https://raw.githubusercontent.com/Tarkin94-a11y/ssd-gentle-refresh/main/assets/videos/wizard-v15.0.3-en.mp4)

## More tools for my setup

| Project | What I use it for |
| --- | --- |
| [**OLED Care**](https://github.com/Tarkin94-a11y/oled-care) | Hide static desktop elements, dim the background and black out selected areas of an OLED display. |
| [**Strix 300 Control**](https://github.com/Tarkin94-a11y/strix-300-control) | Control the ASUS ROG Strix Fusion 300 headset from the system tray, check live levels and mute the mic with a hotkey. |
| [**SignalRGB · ENDORFY Thock V2 CZ**](https://github.com/Tarkin94-a11y/signalrgb-endorfy-thock-v2-cz) | Map lighting to the wired 104-key Czech layout. An unofficial plugin for model EY5C015. |

## Tried one of these on your PC?

I welcome feedback in English or Czech. For [SSD Gentle Refresh discussions](https://github.com/Tarkin94-a11y/ssd-gentle-refresh/discussions), a read-only result is useful too. Share the SSD model, connection, app version and what happened when you repeated the scan. Please leave out serial numbers and personal file paths.