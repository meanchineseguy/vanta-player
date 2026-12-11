# VANTA Player releases

This repository hosts downloadable Debian release assets for VANTA, a lightweight GTK3/libmpv YouTube player for Linux desktops.

## Install 1.0.0

Download both Debian packages from the [1.0.0 release](https://github.com/meanchineseguy/vanta-player/releases/tag/1.0.0), then install them together so apt can resolve VANTA's yt-dlp version requirement:

```sh
sudo apt install ./yt-dlp_2026.12.06_all.deb ./youtube-mpv-player_1.0.0_all.deb
```

The yt-dlp package requires Python 3.11 or later. VANTA also requires GTK3, libmpv2, and mpv from the distribution's package repositories. The release was verified on Lubuntu 26.04.1 running on an Acer Chromebook 311 C721.

## Scope

This is a binary release repository. VANTA 1.0.0 provides YouTube search and URL playback, queue and transport controls, fullscreen, captions, speed and quality selection. Its acceptance floor is stable 720p30 H.264 playback.

The current controls are opaque rather than translucent like the approved design, and telemetry is available from Settings but hidden by default. A visual refinement is planned for a later update. The 1.0.0 release notes describe the tested behavior and remaining limits.
