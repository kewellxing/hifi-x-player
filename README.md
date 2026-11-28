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
  <a href="https://github.com/kewellxing/hifi-x-player/releases/latest"><img src="https://img.shields.io/badge/Download-v1.2.3_Universal_DMG-35c48c?style=for-the-badge" alt="Download Latest Release"></a>
  <img src="https://img.shields.io/badge/macOS-13.0%2B_(Apple_Silicon_%26_Intel)-1f2428?style=for-the-badge&logo=apple&logoColor=white" alt="macOS 13+ Universal">
  <a href="https://www.hifixplayer.com/buy.html"><img src="https://img.shields.io/badge/License-60--Min_Free_Trial_%7C_One--Time_$11.22-2b3137?style=for-the-badge" alt="Pricing"></a>
</p>

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="https://www.hifixplayer.com/dac-compatibility.html">DAC Compatibility</a> · <a href="https://www.hifixplayer.com/macos-bit-perfect-guide.html">Bit-Perfect Guide</a> · <a href="CHANGELOG.md">Changelog</a>
</p>

---

<p align="center">
  <img src="assets/app-preview-en.jpg" alt="HIFI X Player macOS Main Disc Interface" width="100%">
</p>

> **About this repository:** HIFI X Player is commercial, closed-source macOS software. This official public repository hosts verified **GitHub Releases** (Universal `.dmg` + `SHA-256` checksums), public **changelogs**, **USB DAC compatibility reports**, and **community issue tracking**.

---

## Why HIFI X Player?

Most macOS audio players either route audio through the macOS system mixer (silently resampling everything to one fixed rate) or claim "bit-perfect" with a static badge you cannot verify.

**HIFI X Player** takes an engineering-first approach: it talks directly to your USB DAC via **Core Audio Exclusive (Hog Mode)**, switches hardware sample rates automatically per track, and **proves** what actually happened in your signal path—complete with **12-case PCM CRC verification**, **underrun counting**, and **16K FFT lossless source auditing**—for a **one-time payment** with zero subscription and zero account lock-in.

## Key Features

### 1. Verifiable Bit-Perfect Audio Engine
- **Core Audio Exclusive (Hog Mode):** Takes exclusive ownership of USB Audio Class 2.0 DACs, bypassing the macOS system mixer and digital volume attenuation.
- **Automatic Native Sample-Rate Switching:** Switches your DAC seamlessly across **44.1 / 48 / 88.2 / 96 / 176.4 / 192 kHz** (and device-supported rates) with **zero silent resampling**.
- **Honest Signal-Path Diagnostics:** Live inspection of Source Format, Output Plan, Physical/Virtual Core Audio Format, Hog Mode, Digital Volume, Buffer Underruns (`0` required for sample-exact status), 12-case PCM CRC verification, and optional Loopback testing.
- **Shared Compatibility Mode:** Automatically switches to non-exclusive playback on Mac built-in speakers, 3.5 mm headphone jack, Bluetooth, or AirPlay—and clearly labels the output as **non-Bit-Perfect**.

### 2. Broad Lossless & Hi-Res Format Support
- **PCM Lossless:** `FLAC`, `WAV`, `AIFF`, `ALAC`, and native **Monkey's Audio (`.ape`)** 8/16/24-bit bit-exact decoding with APEv2 metadata, embedded cover art, and `.cue` sheet splitting.
- **DSD Audio (`.dsf` / `.dff`):**
  - **DoP v1.1 Native Passthrough (per-DAC opt-in):** Bit-exact `0x05` / `0xFA` framing inside 24-bit PCM carrier for DSD64 / DSD128 / DSD256 with exclusive/volume safety interlocks and anti-pop silence frames.
  - **Multi-Stage 64-bit Linear-Phase DSD → PCM:** Adapts DSD64 / 128 / 256 / 512 to your DAC's highest supported 44.1 kHz-family rate, with `0 / +3 / +6 dB` gain presets, `-0.3 dBFS` soft-knee protection, and selectable **50 kHz (SACD standard) / 30 kHz / Off** linear-phase Kaiser ultrasonic low-pass filtering.
- **Gapless Playback:** Sample-accurate gapless album transitions and seamless Repeat All looping for same-rate playlists.

### 3. Batch 16K FFT Lossless Audit & Signal Path Share Card
- **Single-Track & Batch Album Audit (`⌘⇧B`):** Scans your playlist or recursively inspects album folders using repeated 16K Blackman-Harris FFT analysis (supporting PCM, APE, and uncompressed DSD) on a throttled background queue that never interrupts playback. Detects suspicious lossy-to-lossless transcodes, measures optional Hi-Res 23–40 kHz extension, exports **2× Retina PNG Album Audit Cards** and **CSV reports**, and offers one-click **"Play Clean Only"**.
- **One-Click Signal Path Share Card (`⌘⇧S`):** Generates crisp 2× Retina PNG cards (Obsidian brushed metal or Translucent frosted glass) showing album art, real-time audio chain, and only genuinely verified evidence (12-case CRC, 16K FFT mini spectrum, and verified `REF 95/100` digital reference score when established).

### 4. Tactile Audiophile UI & Menu Bar Mini Player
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

- **Latest Release:** [`HiFiXPlayer-1.2.3-universal.dmg`](https://github.com/kewellxing/hifi-x-player/releases/latest) (4.4 MB · Apple Silicon `arm64` + Intel `x86_64`)
- **System Requirements:** macOS 13.0 Ventura or later
- **Official Mirror:** [www.hifixplayer.com](https://www.hifixplayer.com/)

### Install via Homebrew

```bash
brew install --cask kewellxing/tap/hifi-x-player
```

### Verify Download Integrity (SHA-256)

Every official release ships with a `.sha256` file. Verify your download before opening:

```bash
shasum -a 256 HiFiXPlayer-1.2.3-universal.dmg
```

Expected SHA-256 for **v1.2.3 (Build 51)**:
```text
1036ba73f469b9d65942c394fa3b237b71a7ddd2655af384bd679e437c82ff27
```

### First-Launch Note (Early-Access Build — Not Yet Apple Notarized)

> This early-access release is **not yet notarized with an Apple Developer ID**, so macOS Gatekeeper will show a standard unverified-developer warning on first launch. You can verify the exact SHA-256 checksum above before opening.

1. Open `HiFiXPlayer-1.2.3-universal.dmg` and drag **HIFI X Player.app** into your **Applications** folder.
2. Double-click **HIFI X Player.app** (if macOS blocks it, click **Done** / **OK**).
3. Open **System Settings → Privacy & Security**, scroll down to the **Security** section, and click **Open Anyway** next to *"HIFI X Player was blocked"*.

---

## Free Trial & Licensing

- **60-Minute Full-Feature Free Trial:** Every download includes **60 minutes of actual playback time** (paused/idle time does not count) with full Bit-Perfect, DoP, 16K FFT Audit, and Share Card features unlocked—no account or credit card required.
- **One-Time Purchase (No Subscription):** **US$11.22 / ¥77** per Mac — permanent offline Ed25519 license stored locally in your macOS Keychain, including **1 year of free updates**. Existing versions never stop working after 1 year, and there is **no periodic online check-in**.
- **Purchase or Redeem:** [Buy License](https://www.hifixplayer.com/buy.html) · [Redeem Code](https://www.hifixplayer.com/redeem.html)

---

## Verified USB DAC Compatibility

HIFI X Player works with standard macOS **USB Audio Class 2.0 (UAC2)** DACs without extra drivers. Every entry below reflects real Core Audio observations rather than marketing assumptions:

| Device | Interface | Observed Rates | Exclusive Hog Mode | Observed Verdict |
| --- | --- | --- | --- | --- |
| **Topping DX5 II** | USB-C / UAC2 | 44.1 – 192 kHz (16/24-bit) | **PASS** | `BIT-PERFECT · 24-BIT SAMPLE-EXACT` (12/12 PCM matrix, 32-bit int physical, 0 underruns) |
| **Standard UAC2 USB DACs** *(Topping, SMSL, FiiO, Schiit, Chord, iFi, RME, etc.)* | Direct USB / UAC2 | Device-supported native PCM & DoP rates | Supported | Automatic exclusive strict path when integer physical format is exposed |
| **Mac Built-In Speakers / 3.5 mm Jack** | Internal Core Audio | Device-supported native rates | Shared Mode | Compatible (clearly labelled non-Bit-Perfect) |
| **BlackHole 2ch** | Virtual Loopback | 44.1 – 192 kHz | Loopback | `LOOPBACK VERIFIED` (optional digital pipeline check) |

**Own a USB DAC?** Test it free for 60 minutes and [submit a USB DAC Compatibility Report](../../issues/new?template=dac-compatibility.yml) so we can add your verified hardware to the community matrix!

---

## Community, Support & Feedback

- **USB DAC Compatibility Reports:** [Submit DAC Report](../../issues/new?template=dac-compatibility.yml)
- **Bug Reports:** [Open a Bug Report](../../issues/new?template=bug-report.yml)
- **Feature Requests:** [Request a Feature](../../issues/new?template=feature-request.yml)
- **Direct Support:** [support@hifixplayer.com](mailto:support@hifixplayer.com) · [Support Page](https://www.hifixplayer.com/support.html)
- **Security Issues:** See [SECURITY.md](SECURITY.md)

---

<p align="center">
  <sub>© 2026 HIFI X Player. All rights reserved. Local music, clearly played.</sub>
</p>
