# 4K Streaming Bitrate Calculator

A small, dependency-free web page that estimates whether a home connection can carry HD, Full HD or 4K video streams on several screens at once. Open `index.html` in any browser, or deploy the folder as-is to GitHub Pages, Vercel or Neocities.

Nothing is sent anywhere: the calculation runs in the browser.

## How the calculator works

1. You enter the download speed you **measured on the streaming device** (not the speed on your internet bill).
2. A safety factor is applied for the connection type: 0.95 for Ethernet, 0.80 for 5/6 GHz Wi-Fi, 0.52 for 2.4 GHz Wi-Fi. These are planning assumptions, not measured losses.
3. The result is compared with a planning value per stream: 5 Mbps (HD), 10 Mbps (Full HD), 25 Mbps (4K), multiplied by the number of screens.

| Quality | Planning value per stream | Typical codec |
|---|---|---|
| HD 720p | 5 Mbps | H.264 |
| Full HD 1080p | 10 Mbps | H.264 / HEVC |
| 4K UHD 2160p | 25 Mbps | HEVC (H.265) / AV1 |

## Legal 4K media players compared

All players below are legitimate, widely used software. They play media you have the right to watch: your own files, network shares, or streams from services you subscribe to.

| Player | Platforms | 4K / HEVC | Live TV + EPG | Price | Notes |
|---|---|---|---|---|---|
| VLC | Windows, macOS, Linux, Android, iOS | Yes | M3U playlists, basic | Free, open source | The universal fallback; plays almost anything |
| Kodi | Windows, macOS, Linux, Android, Fire TV | Yes | Via PVR add-ons | Free, open source | Very flexible; setup takes time |
| Plex | Most TVs, streamers, mobile | Yes (server dependent) | With a tuner and Plex Pass | Free / paid tiers | Best for a personal media library |
| Jellyfin | Most platforms | Yes (server dependent) | With a tuner or M3U | Free, open source | Self-hosted Plex alternative |
| Infuse | Apple TV, iOS, macOS | Yes, incl. Dolby Vision | No | Free / Pro subscription | Polished player for Apple devices |
| MX Player | Android | Yes (hardware dependent) | No | Free with ads / Pro | Good hardware decoding on Android |

## Checklist: smooth 4K playback

**Network**
- [ ] Speed measured on the TV or streaming device, in the evening
- [ ] Ethernet cable to the main TV, or 5 GHz Wi-Fi
- [ ] Router in the open, not in a cupboard or behind the TV
- [ ] Large downloads and console updates paused while watching

**Device**
- [ ] Device decodes HEVC (H.265) in hardware
- [ ] TV input supports 4K at 60 Hz (check which HDMI port)
- [ ] At least 1 GB of free storage on the streaming device
- [ ] Display set to Auto resolution; frame-rate matching on

**Bitrate**
- [ ] About 25 Mbps of steady bandwidth per 4K stream
- [ ] Headroom of 30–50% for peaks (fast sport, busy scenes)
- [ ] Full HD on second screens if the budget is tight

**Programme guide (EPG)**
- [ ] EPG source set in the player
- [ ] Guide updates once a day
- [ ] Time zone in the player matches the device

## Deploy

- **GitHub Pages:** push this folder to a repository, then Settings → Pages → Deploy from branch → `/ (root)`.
- **Vercel:** `vercel deploy` in this folder (no build step; framework preset "Other").
- **Neocities:** upload `index.html` in the dashboard.

## Printable guides (PDF)

- [Canada 4K streaming setup guide](guides/canada-4k-streaming-setup-guide.pdf) (English)
- [Smart-tv klaar voor 4K: installatiegids](guides/smart-tv-4k-setup-nl.pdf) (Nederlands)

## Related

Region-specific versions of this calculator, with notes for local internet providers:

- Canada: [TiviPlay 4K streaming check](https://tiviplay.pro/4k-streaming-check/)
- Netherlands: [4K streaming check (Dutch)](https://iptvnetherlands.si/4k-streaming-check/)

## License

MIT. Use, copy and adapt freely.
