# VANTA 1.0.0

VANTA 1.0.0 is the first functional Debian release. It supports YouTube URL playback and search, queues, and standard mpv transport features.

## Verified on the target Chromebook

- A 120-second YouTube H.264 1280×720, 30 fps playback run advanced 120.03 seconds, with zero renderer or decoder drops and no cache-paused samples.
- Mean CPU use was 16.07% of one core and mean RSS was 274.33 MiB. RSS includes mapped shared libraries and is not directly comparable with earlier anonymous-plus-shared measurements.
- Seeking to 170 seconds resumed at 172.87 seconds after three seconds.
- Debian package remove/reinstall preserved the user's library data. The installed launcher and desktop entry were verified, and no VANTA or mpv player process remained after normal close.

## Known limitations

- The current controls and panels are opaque and do not yet match the approved visual design. Telemetry is available from Settings but hidden by default.
- The full-app Chrome/mpv resource comparison has not been repeated on the stable package. Earlier measurements belong to earlier builds and conditions.
- The tested playback acceptance floor is 720p30; this release does not claim reliable 1080p60 playback on the reference Chromebook.

VANTA's Debian package depends on yt-dlp 2026.12.06 or later. The companion `yt-dlp_2026.12.06_all.deb` package installs the official [yt-dlp 2026.12.06 executable](https://github.com/yt-dlp/yt-dlp/releases/tag/2026.12.06), whose SHA-256 was verified against the upstream release checksum.
