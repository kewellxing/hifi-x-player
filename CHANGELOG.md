# Changelog

All notable user-facing changes to **HIFI X Player** for macOS are documented in this file.

---

## [3.1.0] (Build 310) — 2026-12-19

### Added & Improved
- **OpenSubsonic / Navidrome Lossless NAS Client:** Native direct connection (no Finder SMB mount required) with salted MD5 authentication, **macOS Keychain** credential storage, strict `format=raw` un-transcoded FLAC / WAV / DSD streaming, configurable **1 / 2 / 5 / 10 GB LRU disk cache**, and offline NAS/external-drive mount protection.
- **2048-Tap 16× Upsampler & Real-Time PCM → DSD256 DoP v1.1 (`⌘E`):** Upgraded the optional 64-bit IEEE-754 AudioDSP engine to **16× (768 kHz) 2048-tap Kaiser-Bessel polyphase upsampling** (Sinc-M / Apodizing / MinPhase / Closed-Form) and real-time **5th/7th-order Sigma-Delta PCM → DSD64/128/256 DoP v1.1** with HQPlayer-style `-3 dB` soft-knee headroom, tightened Lee stability bounds, and strict `44.1 kHz`-family DoP v1.1 guardrails (automatic fallback to 64-bit PCM upsampling on `48k/96k/192k` sources).
- **3D Vinyl Record Shelf, Luminous Word-by-Word Lyrics & Smart Playlists:** Added native mouse-wheel/trackpad 3D vinyl crate browsing, **Enhanced LRC / YRC word-by-word karaoke lyrics** with cover-tinted glow, **8 dynamic smart playlists** (SQLite v3 activity tracking), and an anti-mismatch multi-provider **Online Cover Art Search Engine**.
- **True-RTA Spectrum & Lossless CPU Optimization:** Fixed the `s.deviceRate` tap-rate scaling mismatch on upsampled/DSD streams and upgraded `Analyzer` to Kaiser-Sinc anti-aliased same-family decimation with peak-bin True-RTA scaling (`0.0%` ultrasonic aliasing). Reduced background idle CPU from **44.3% to 2.3%** and memory from **421 MB to 360 MB** while preserving full 60 FPS foreground animations.

---

## [3.0.0] (Build 300) — 2026-12-07

### Added & Improved
- **Industrial Studio 3.0 Console (`1240×800`):** Machined brushed-titanium studio console featuring a 33.3 RPM 3D vinyl platter, calibrated **Baerwald-A S-shaped tonearm geometry** (`<1.8°` tracking error across the entire disc), 384 kHz dual-mirror 8192-pt FFT spectrum, live stereo phase radar, and ~80% lower transparent GPU overdraw.
- **Optional 64-bit IEEE-754 AudioDSP Studio (`⌘E`):** Planar-double 10-band Parametric EQ + built-in AutoEQ headphone library, 2×/4×/8× polyphase integer upsampling (linear & minimum phase), natural head-shadow Crossfeed, True-Peak Limiter, and 24-bit TPDF dither—automatically bypassed in strict `0-ULP` Bit-Perfect mode with honest signal-path reporting.
- **14.52× End-to-End Vectorized & Lock-Free Engine:** Apple Silicon 128-byte cache-line isolated SPSC ring buffer with zero-copy `32-bit Int` passthrough, **189.4× faster** Music Library aggregation & instant **Spotlight Quick Search (`⌘K`)**, 64K Blackman-Harris windowed source-quality seeks, and faster DSD / Scarlet Book SACD `.iso` (DST) / APE decoding.

---

## [1.3.0] (Build 53) — 2026-12-03

- Added a dedicated **Music Library (`⌘⇧L`)** powered by SQLite + FSEvents watched folders with Album Cover Wall, Artists, All Tracks, format filters, and instant search.
- Added native **Scarlet Book SACD `.iso`** playback supporting both uncompressed DSD64 and **DST lossless compression** (DoP v1.1 passthrough and 64-bit DSD→PCM filtering).
- Added a Core Audio Mastering-grade compatibility resampler for non-switchable devices while keeping Strict Exclusive Mode 100% zero-resampling, plus ID3v2-prefixed FLAC support.

---

## [1.2.4] (Build 52) — 2026-11-30

- Added Built-in **My Playlists (`⌥⌘S`)** with exact CUE subtrack restoration and UTF-8 `.m3u8` import/export, plus a redesigned dark single-screen DAC onboarding wizard and instant menu bar language sync.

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
