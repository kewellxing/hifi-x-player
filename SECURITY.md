# Security Policy

## Verifying Official Downloads

Official HIFI X Player macOS builds are distributed exclusively through:

- **Official Website:** [https://www.hifixplayer.com/](https://www.hifixplayer.com/)
- **Official GitHub Releases:** This repository's **Releases** page

Every official `.dmg` release includes a matching `.sha256` checksum file. Always verify the SHA-256 hash before opening the disk image:

```bash
shasum -a 256 -c HiFiXPlayer-1.2.3-universal.dmg.sha256
```

## Reporting a Vulnerability

If you discover a security or privacy issue in HIFI X Player, please report it privately rather than opening a public issue:

1. **GitHub Security Advisories (preferred):** Open the repository's **Security** tab → **Advisories** → **Report a vulnerability**.
2. **Email:** Send details to [privacy@hifixplayer.com](mailto:privacy@hifixplayer.com) or [support@hifixplayer.com](mailto:support@hifixplayer.com).

Please do not post private license tokens, machine codes, customer order data, or exploitable security details in public GitHub issues.

## Privacy Note

- HIFI X Player plays your local audio files offline and does not require an account.
- Offline Ed25519 licenses are verified locally on your Mac with no periodic online check-in.
- Online lyric search is **disabled by default** and only queries third-party lyric providers if you explicitly opt in.
- Full privacy policy: [https://www.hifixplayer.com/privacy.html](https://www.hifixplayer.com/privacy.html)
