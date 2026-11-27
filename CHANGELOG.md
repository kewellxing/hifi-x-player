# Changelog

All notable user-facing changes to **HIFI X Player** for macOS are documented in this file.

---

## [1.2.3] (Build 51) — 2026-11-27

### Added
- **Batch 16K FFT Album & Folder Lossless Audit (`⌘⇧B`):** Recursively scan your current playlist or dropped album folders (including CUE deduplication and uncompressed `.dsf` / `.dff` / `.ape` / `.flac` / `.wav` / `.aiff` / `.alac`) on a throttled background queue that never interrupts playback. Includes risk-first vs. track-order sorting, optional Hi-Res 23–40 kHz extension checks, interactive **2× Retina PNG Album Audit Card** export (Obsidian / Translucent styles), **RFC-4180 CSV** reports, track auditioning, and one-click **"Play Clean Only"** to skip suspect lossy transcodes.
- **One-Click Signal Path Share Card (`⌘⇧S`):** Render crisp 2× Retina PNG share cards (Obsidian brushed metal or Translucent frosted glass) featuring album artwork, real-time signal chain (Source → Pipeline → Core Audio / DAC → Integrity), and strictly honest verified evidence (12-case PCM CRC, loopback, auto-synced 16K FFT mini spectrum, and verified `REF 95/100` digital reference score when established).
- **Menu Bar Mini Player:** Live sample-rate / DSD status badge in the macOS menu bar with a seekable click/drag progress bar, live 30fps updates while open (even when the main window is minimized), quick transport controls, trial status access, and quick Share Card button.
- **Native Monkey's Audio (`.ape`) Support:** Sample-exact 8/16/24-bit lossless decoding backed by the official BSD-3-Clause Monkey's Audio SDK, complete with APEv2 metadata, embedded artwork, APE + CUE sheet splitting, and 16K FFT source-quality inspection.
- **DSD DoP v1.1 Passthrough & 64-bit Linear-Phase DSD → PCM:**
  - Per-DAC opt-in DoP v1.1 passthrough (`0x05` / `0xFA` framing inside 24-bit PCM) for DSD64 / DSD128 / DSD256 with exclusive/sample-rate/volume safety interlocks and anti-pop DoP silence frames.
  - Multi-stage 64-bit linear-phase DSD → PCM decimation (DSD64 / 128 / 256 / 512), `0 / +3 / +6 dB` gain presets, `-0.3 dBFS` soft-knee protection, zero-DC `0x69`/`0x96` startup/seek initialization, and selectable **50 kHz (SACD standard) / 30 kHz / Off** Kaiser ultrasonic low-pass filtering.
- **Gapless Repeat All:** Seamless gapless album looping for same-sample-rate playlists.
- **60-Minute Full-Feature Free Trial:** Actual-playback trial timer with non-overlapping bottom-left status capsule, `⌘L` license dialog shortcut, and one-click purchase/redeem links.

### Improved
- **Disc UI & Artwork Refinement:** Centered single-line top technical spec pill, refined titanium stylus and tonearm cradle, borderless hover-reveal lyrics stage, unobstructed full album cover presentation (walnut center label shown only when artwork is absent), and embedded ID3v2 artwork extraction for `.dsf` / `.dff` / `.wav`.
- **Smooth Main-Thread Hygiene:** Offloaded periodic playlist and trial persistence onto background serial queues while preserving synchronous flush on quit.

---

## [1.2.0] — 2026-11-14

- Added single-track **16K Blackman-Harris FFT lossless source-quality inspection** beside the track title, keeping all analysis completely isolated from the DAC playback path.
- Added conservative three-level source grading, high-frequency spectrum graph, estimated cutoff frequency, steepest drop, and residual-energy evidence.
- Improved first-import flow so the output device is confirmed immediately before playback.

---

## [1.1.8] — 2026-11-13

- Enlarged and refined the Disc technical-information strip for readability.
- Eliminated duplicate startup Keychain reads while retaining offline device-bound Ed25519 license verification.

---

## [1.1.7] — 2026-11-13

- Rebuilt the stereo field monitor with Phase state, Stereo Width, Image position, and independent L/R dB level meters.

---

## [1.1.6] — 2026-11-13

- Expanded desktop skins to a balanced 1120×760 canvas with a wider 479pt diagnostic sidebar ordered by playback quality → track/DAC/format → PCM verification.

---

## [1.1.4] — 2026-11-13

- Replaced dense stereo trails with a clean low-density phosphor stereo point cloud and borderless Disc lyrics integration.

---

## [1.1.3] — 2026-11-12

- Parallel Chinese & international lyric search across NetEase, QQ Music, and LRCLIB with strict artist filtering and cross-provider deduplication (opt-in only; local `.lrc` / `.txt` always supported offline).

---

## [1.1.2] — 2026-11-11

- Added automatic **Shared Compatibility Mode** for Mac built-in speakers, headphone jack, Bluetooth, AirPlay, and Float-only devices, clearly labelled as non-Bit-Perfect.

---

## [1.1.1] — 2026-11-11

- Rebranded to **HIFI X Player** with a new macOS app icon inspired by the vinyl platter, spectrum ring, and transport controls.

---

## [1.1.0] — 2026-11-11

- Added offline Ed25519 device-bound licensing stored in macOS Keychain (permanent use on one Mac + 1 year of updates, zero online check-ins).

---

## [1.0.0 – 1.0.10] — 2026-11-07 to 2026-11-10

- Initial public macOS release with Core Audio Hog Mode, 12-case PCM CRC verification (44.1–192 kHz, 16/24-bit), automated hardware matrix testing, 30 Hz transient-aware 120-band logarithmic spectrum, animated metallic tonearm, four procedural atmosphere skins, and bilingual EN / 中文 interface.
