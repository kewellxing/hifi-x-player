<p align="center">
<img src="assets/app-icon.png" alt="HIFI X Player App Icon" width="112" height="112">
</p>

<h1 align="center">HIFI X Player</h1>

<p align="center">
<strong>Verifiable Bit-Perfect Local Hi-Fi Music Player for macOS</strong><br>
Native Core Audio Exclusive (Hog Mode) · Automatic Sample-Rate Switching · PCM / FLAC / APE / DSD (DoP v1.1) · 16K FFT Lossless Audit
</p>

<p align="center">
<a href="https://www.hifixplayer.com/"><img src="https://img.shields.io/badge/Website-hifixplayer.com-d4a259?style=for-the-badge" alt="Website"></a>
<a href="https://github.com/kewellxing/hifi-x-player/releases/latest"><img src="https://img.shields.io/badge/Download-v1.3.0_Universal_DMG-35c48c?style=for-the-badge" alt="Download Latest Release"></a>
<img src="https://img.shields.io/badge/macOS-13.0%2B_(Apple_Silicon_%26_Intel)-1f2428?style=for-the-badge&logo=apple&logoColor=white" alt="macOS 13+ Universal">
<a href="https://www.hifixplayer.com/buy"><img src="https://img.shields.io/badge/License-60--Min_Free_Trial_%7C_Early_Access_$11.99-2b3137?style=for-the-badge" alt="Pricing"></a>
</p>

<p align="center">
<strong>English</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="https://www.hifixplayer.com/dac-compatibility">DAC Compatibility</a> · <a href="https://www.hifixplayer.com/macos-bit-perfect-guide">Bit-Perfect Guide</a> · <a href="CHANGELOG.md">Changelog</a>
</p>

---

<p align="center">
<img src="assets/app-preview-en.jpg" alt="HIFI X Player macOS Main Disc Interface" width="100%">
</p>

> **About this repository:** HIFI X Player is commercial, closed-source macOS software. This official public repository hosts verified **GitHub Releases** (Universal `.dmg` + `SHA-256` checksums), public **changelogs**, **USB DAC compatibility & setup notes**, and **community issue tracking**.

---

## Why HIFI X Player?

Most macOS audio players either route audio through the macOS system mixer (silently resampling everything to one fixed rate) or claim "bit-perfect" with a static badge you cannot verify.

**HIFI X Player** takes an engineering-first approach: it talks directly to your USB DAC via **Core Audio Exclusive (Hog Mode)**, switches hardware sample rates automatically per track, and **proves** what actually happened in your signal path—complete with **12-case PCM CRC verification**, **underrun counting**, and **16K FFT lossless source auditing**—for a **one-time payment** with zero subscription and zero account lock-in.

## Key Features

### 1. Verifiable Bit-Perfect Audio Engine
- **Core Audio Exclusive (Hog Mode):** Takes exclusive ownership of USB Audio Class 2.0 DACs, bypassing the macOS system mixer and digital volume attenuation.
- **Automatic Native Sample-Rate Switching:** Switches your DAC seamlessly across **44.1 / 48 / 88.2 / 96 / 176.4 / 192 kHz** (and device-supported rates) with **zero silent resampling**.
- **Honest Signal-Path Diagnostics:** Live inspection of Source Format, Output Plan, Physical/Virtual Core Audio Format, Hog Mode, Digital Volume, Buffer Underruns (`0` required for sample-exact status), 12-case PCM CRC verification, and optional Loopback testing.
- **Shared Compatibility Mode & Mastering Resampler:** Automatically switches to non-exclusive playback with a Core Audio Mastering-grade resampler on Mac built-in speakers, 3.5 mm headphone jack, Bluetooth, or AirPlay—clearly labeled as **non-Bit-Perfect**, while Strict Exclusive Mode remains **100% zero-resampling**.

### 2. Broad Lossless, DSD & SACD ISO Support
- **PCM Lossless:** `FLAC` (including ID3v2-prefixed FLAC files), `WAV`, `AIFF`, `ALAC`, and native **Monkey's Audio (`.ape`)** 8/16/24-bit bit-exact decoding with APEv2 metadata, embedded cover art, and `.cue` sheet splitting.
- **Native Scarlet Book SACD `.iso` (Uncompressed & DST):** Directly reads stereo SACD `.iso` images (2048/2064-byte sectors), supporting both uncompressed DSD64 and **DST lossless compression** via a clean-room ISO/IEC 14496-3 Subpart 10 C decoder—with full DoP v1.1 passthrough and 64-bit DSD→PCM filtering.
- **DSD Audio (`.dsf` / `.dff`):**
- **DoP v1.1 Native Passthrough (per-DAC opt-in):** Bit-exact `0x05` / `0xFA` framing inside 24-bit PCM carrier for DSD64 / DSD128 / DSD256 with exclusive/volume safety interlocks and anti-pop silence frames.
- **Multi-Stage 64-bit Linear-Phase DSD → PCM:** Adapts DSD64 / 128 / 256 / 512 to your DAC's highest supported 44.1 kHz-family rate, with `0 / +3 / +6 dB` gain presets, `-0.3 dBFS` soft-knee protection, and selectable **50 kHz (SACD standard) / 30 kHz / Off** linear-phase Kaiser ultrasonic low-pass filtering.
- **Gapless Playback:** Sample-accurate gapless album transitions and seamless Repeat All looping for same-rate playlists.

### 3. Batch 16K FFT Lossless Audit & Signal Path Share Card
- **Single-Track & Batch Album Audit (`⌘⇧B`):** Scans your playlist or recursively inspects album folders using repeated 16K Blackman-Harris FFT analysis (supporting PCM, APE, and uncompressed DSD) on a throttled background queue that never interrupts playback. Detects suspicious lossy-to-lossless transcodes, measures optional Hi-Res 23–40 kHz extension, exports **2× Retina PNG Album Audit Cards** and **CSV reports**, and offers one-click **"Play Clean Only"**.
- **One-Click Signal Path Share Card (`⌘⇧S`):** Generates crisp 2× Retina PNG cards (Obsidian brushed metal or Translucent frosted glass) showing album art, real-time audio chain, and only genuinely verified evidence (12-case CRC, 16K FFT mini spectrum, and verified `REF 95/100` digital reference score when established).

### 4. Dedicated Music Library, Tactile UI & Menu Bar Mini Player
- **Dedicated Music Library (`⌘⇧L`) & `.m3u8` Playlists (`⌥⌘S`):** SQLite + FSEvents watched folders with Album Cover Wall, Artists, All Tracks, audiophile format filters (`DSD` / `Hi-Res` / `Lossless`), instant search, UTF-8 `.m3u8` import/export, and automatic Library launch after DAC selection when starting with an empty queue.
- **Six Curated Skins:** Disc (vinyl turntable with animated metallic tonearm & 120-band logarithmic spectrum), **Pocket** (portable Hi-Fi DAP style), plus four procedural atmosphere themes (**Dawn Titanium**, **Velocity Ice**, **Moonlit Orbit**, **Rain Neon**).
- **Menu Bar Mini Player:** Live sample-rate / DSD status badge in the macOS menu bar with a seekable progress bar, transport controls, and quick Share Card access.
- **Bilingual & Privacy-First:** Instant **English / 中文** UI toggle; online lyrics search (LRCLIB, NetEase, QQ Music) is **disabled by default** until you explicitly opt in; local `.lrc` / `.txt` lyrics work 100% offline.

<details open>
<summary><strong>Signal Path Verification Card &amp; Pocket DAP Mode</strong></summary>
<br>
<table>
<tr>
<td width="66%" align="center">
<img src="assets/signal-path-card.jpg" alt="HIFI X Player Signal Path Share Card"><br>
<sub><strong>One-Click Signal Path Share Card (<code>⌘⇧S</code>)</strong> — 2× Retina PNG showing verified DAC chain, 12/12 CRC, 16K FFT Hi-Res extension, and REF 95/100</sub>
</td>
<td width="34%" align="center">
<img src="assets/skin-pocket-en.jpg" alt="HIFI X Player Pocket DAP Spectrum Mode"><br>
<sub><strong>Pocket DAP Mode</strong> — Compact portable Hi-Fi layout with live logarithmic spectrum &amp; DR meter</sub>
</td>
</tr>
</table>
</details>

---

## Download & Installation

- **Latest Release:** [`HiFiXPlayer-1.3.0-universal.dmg`](https://github.com/kewellxing/hifi-x-player/releases/latest) (5.0 MB · Apple Silicon `arm64` + Intel `x86_64`)
- **System Requirements:** macOS 13.0 Ventura or later
- **Official Mirror:** [www.hifixplayer.com](https://www.hifixplayer.com/)

### Install via Homebrew

```bash
brew install --cask kewellxing/tap/hifi-x-player
```

### Verify Download Integrity (SHA-256)

Every official release ships with a `.sha256` file. Verify your download before opening:

```bash
shasum -a 256 HiFiXPlayer-1.3.0-universal.dmg
```

Expected SHA-256 for **v1.3.0 (Build 53)**:
```text
0b63d44c25c6e26427df7440e3e6ef197ad4bd462fda2751133323e538d7fc17
```

### First-Launch Note (Early-Access Build — Not Yet Apple Notarized)

> This early-access release is **not yet notarized with an Apple Developer ID**, so macOS Gatekeeper will show a standard unverified-developer warning on first launch. You can verify the exact SHA-256 checksum above before opening.

1. Open `HiFiXPlayer-1.3.0-universal.dmg` and drag **HIFI X Player.app** into your **Applications** folder.
2. Double-click **HIFI X Player.app** (if macOS blocks it, click **Done** / **OK**).
3. Open **System Settings → Privacy & Security**, scroll down to the **Security** section, and click **Open Anyway** next to *"HIFI X Player was blocked"*.

---

## Free Trial & Licensing

- **60-Minute Full-Feature Free Trial:** Every download includes **60 minutes of actual playback time** (paused/idle time does not count) with full Bit-Perfect, DoP, 16K FFT Audit, and Share Card features unlocked—no account or credit card required.
- **One-Time Purchase (No Subscription):** Early-Access **US$11.99 / ¥88** per Mac (regular **US$19.99 / ¥148** after Apple notarization; early buyers upgrade to the notarized build at no extra cost) — permanent offline Ed25519 license stored locally in your macOS Keychain, including **1 year of free updates**. Existing versions never stop working after 1 year, and there is **no periodic online check-in**.
- **Purchase or Redeem:** [Buy License](https://www.hifixplayer.com/buy) · [Redeem Code](https://www.hifixplayer.com/redeem)

---

## USB DAC Compatibility

HIFI X Player natively supports **most standard USB DACs on the market** via macOS Core Audio (**USB Audio Class 2.0 / UAC2**) — driver-free — plus Mac built-in speakers, 3.5 mm headphone jack, AirPlay, and Bluetooth:

| Device Type | Connection | PCM & DSD (DoP) Support | Compatibility | Output Path & Setup Notes |
| --- | --- | --- | --- | --- |
| **Most Standard USB DACs & Audio Interfaces** | USB-C / USB-A (UAC2) | Native PCM up to your DAC's supported rates; opt-in DSD DoP v1.1 if supported | **Supported · Driver-Free** | Core Audio Exclusive (Hog Mode) & automatic sample-rate switching. Keep macOS volume at 100% and disable onboard DAC PEQ if enabling DoP. |
| **PCM-Only USB DACs** | USB-C / USB-A (UAC2) | Native PCM up to your DAC's supported rates (DSD decoded to 24-bit PCM) | **Supported · PCM Mode** | Leave opt-in DoP OFF so HIFI X Player decodes DSD via its 64-bit SACD ultrasonic LPF to clean 24-bit PCM. |
| **Mac Built-In Speakers / 3.5 mm Jack / AirPlay / Bluetooth** | Internal / Wireless Core Audio | Device-supported shared PCM rates | Shared Mode | Plays smoothly without an external USB DAC (labelled Shared Compatibility Mode). |

**Own a USB DAC?** Try HIFI X Player free for 60 minutes with your own setup — see the full [macOS USB DAC Compatibility & DoP Guide](https://www.hifixplayer.com/dac-compatibility).

---

## Community, Support & Feedback

- **DAC Setup Questions:** [Support Page](https://www.hifixplayer.com/support) · [Open an Issue](../../issues)
- **Bug Reports:** [Open a Bug Report](../../issues/new?template=bug-report.yml)
- **Feature Requests:** [Request a Feature](../../issues/new?template=feature-request.yml)
- **Direct Support:** [support@hifixplayer.com](mailto:support@hifixplayer.com) · [Support Page](https://www.hifixplayer.com/support)
- **Security Issues:** See [SECURITY.md](SECURITY.md)

---

<p align="center">
<sub>© 2026 HIFI X Player. All rights reserved. Local music, clearly played.</sub>
</p>
