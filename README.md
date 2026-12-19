<p align="center">
<img src="assets/app-icon.png" alt="HIFI X Player App Icon" width="112" height="112">
</p>

<h1 align="center">HIFI X Player</h1>

<p align="center">
<strong>Verifiable Bit-Perfect Local Hi-Fi Music Player for macOS</strong><br>
Native Core Audio Exclusive (Hog Mode) · Industrial Studio 3.0 Console · PCM / FLAC / APE / DSD / SACD ISO · Optional 64-bit DSP · FFT Lossless Audit
</p>

<p align="center">
<a href="https://www.hifixplayer.com/"><img src="https://img.shields.io/badge/Website-hifixplayer.com-d4a259?style=for-the-badge" alt="Website"></a>
<a href="https://www.hifixplayer.com/studio"><img src="https://img.shields.io/badge/Web_Lab-Try_3D_Console_in_Browser-68d4e8?style=for-the-badge" alt="Try Web Lab"></a>
<a href="https://github.com/kewellxing/hifi-x-player/releases/latest"><img src="https://img.shields.io/badge/Download-v3.1.0_Universal_DMG-35c48c?style=for-the-badge" alt="Download Latest Release"></a>
<img src="https://img.shields.io/badge/macOS-13.0%2B_(Apple_Silicon_%26_Intel)-1f2428?style=for-the-badge&logo=apple&logoColor=white" alt="macOS 13+ Universal">
<a href="https://www.hifixplayer.com/buy"><img src="https://img.shields.io/badge/License-60--Min_Free_Trial_%7C_Early_Access_$11.99-2b3137?style=for-the-badge" alt="Pricing"></a>
</p>

<p align="center">
<strong>English</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="https://www.hifixplayer.com/studio">Web Lab (Try in Browser)</a> · <a href="https://www.hifixplayer.com/dac-compatibility">DAC Compatibility</a> · <a href="https://www.hifixplayer.com/macos-bit-perfect-guide">Bit-Perfect Guide</a> · <a href="CHANGELOG.md">Changelog</a>
</p>

---

<p align="center">
<img src="assets/app-preview-3.1.0.jpg" alt="HIFI X Player 3.1 Industrial Studio Console" width="100%">
</p>

> **▶ Try in Browser (No Download):** Experience the **[1:1 Industrial Studio 3.0 Web Lab](https://www.hifixplayer.com/studio)** directly in your browser (100% local decoding, zero server upload) — spin the 3D vinyl turntable, run a **16K Blackman-Harris FFT Fake-FLAC check**, and export a shareable PNG audit card. *(Note: Browser sandboxes force OS mixing; true `0-ULP` Bit-Perfect Hog Mode, DoP v1.1 DSD, and 64K batch album audits require the macOS Native App `v3.1.0`.)*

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

### 4. Industrial Studio 3.1 Console, OpenSubsonic / Navidrome NAS, 16× 64-bit DSP & PCM→DSD256
- **OpenSubsonic / Navidrome Lossless NAS Client:** Direct lossless connection (no Finder SMB mount required) using salted MD5 auth with passwords stored securely in **macOS Keychain**. Forces `format=raw` un-transcoded FLAC / WAV / DSD streaming through a configurable **1 / 2 / 5 / 10 GB LRU disk cache**, plus offline NAS/external-drive mount protection.
- **16× 2048-Tap Upsampler & Real-Time PCM → DSD256 DoP v1.1 (`⌘E`):** Optional IEEE-754 64-bit planar-double AudioDSP Studio featuring 10-band PEQ + AutoEQ, up to **16× (768 kHz) 2048-tap Kaiser-Bessel polyphase upsampling** (Sinc-M / Apodizing / MinPhase / Closed-Form), and **5th/7th-order Sigma-Delta PCM → DSD64/128/256 DoP v1.1** with HQPlayer-style `-3 dB` soft-knee headroom and strict 44.1 kHz-family DoP guardrails (auto-bypassed in strict `0-ULP` Bit-Perfect mode).
- **Industrial Studio 3.1 Console (`1240×800`) & True-RTA Spectrum:** Machined brushed-titanium console with 33.3 RPM 3D platter, calibrated **Baerwald-A tonearm** (`<1.8°`), **luminous word-by-word lyrics** (Enhanced LRC / YRC), **True-RTA Kaiser-Sinc anti-aliased spectrum** (zero ultrasonic aliasing on DSD/Hi-Res, fixed `s.deviceRate` scaling), and **~2.3% idle background CPU** with full 60 FPS foreground animations.
- **3D Vinyl Record Shelf, 8 Dynamic Smart Playlists & Cover Art Engine (`⌘⇧L`):** Native mouse-wheel/trackpad 3D vinyl crate browsing, SQLite v3 activity tracking (`Loved`, `Rediscover`, `Golden Ear`, `DSD`, etc.), anti-mismatch multi-provider cover art search engine, `⌘K` Spotlight search, and UTF-8 `.m3u8` playlists.
- **Menu Bar Mini Player:** Live sample-rate / DSD status badge in the macOS menu bar with a seekable progress bar, transport controls, and quick Share Card access.
- **Bilingual & Privacy-First:** Instant **English / 中文** UI toggle; online lyrics search (LRCLIB, NetEase, QQ Music) is **disabled by default** until you explicitly opt in; local `.lrc` / `.txt` lyrics work 100% offline.

<details open>
<summary><strong>Signal Path Verification Card</strong></summary>
<br>
<p align="center">
<img src="assets/signal-path-card.jpg" alt="HIFI X Player Signal Path Share Card" width="72%"><br>
<sub><strong>One-Click Signal Path Share Card (<code>⌘⇧S</code>)</strong> — 2× Retina PNG showing verified DAC chain, 12/12 CRC, FFT Hi-Res extension, and REF 95/100</sub>
</p>
</details>

---

## Download & Installation

- **Latest Release:** [`HiFiXPlayer-3.1.0-universal.dmg`](https://github.com/kewellxing/hifi-x-player/releases/latest) (6.8 MB · Apple Silicon `arm64` + Intel `x86_64`)
- **System Requirements:** macOS 13.0 Ventura or later
- **Official Mirror:** [www.hifixplayer.com](https://www.hifixplayer.com/)

### Install via Homebrew

```bash
brew install --cask kewellxing/tap/hifi-x-player
```

### Verify Download Integrity (SHA-256)

Every official release ships with a `.sha256` file. Verify your download before opening:

```bash
shasum -a 256 HiFiXPlayer-3.1.0-universal.dmg
```

Expected SHA-256 for **v3.1.0 (Build 310)**:
```text
73e2acc92227a169f653b9abcecea8e66d90ba26d7cfd054262600887fbe35fc
```

### First-Launch Note (Early-Access Build — Not Yet Apple Notarized)

> This early-access release is **not yet notarized with an Apple Developer ID**, so macOS Gatekeeper will show a standard unverified-developer warning on first launch. You can verify the exact SHA-256 checksum above before opening.

1. Open `HiFiXPlayer-3.1.0-universal.dmg` and drag **HIFI X Player.app** into your **Applications** folder.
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
