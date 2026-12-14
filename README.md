<div align="center">
  <img src="./logo.png" alt="NoirPitch Logo" width="220" />
  <h1>NoirPitch — NoirSuite</h1>
  <p>A browser-based web app for adjusting <strong>Pitch</strong>, <strong>Speed/Tempo</strong>, <strong>Slowed + Reverb</strong>, <strong>Reverb Only</strong>, and <strong>Clean Volume Boost</strong>, wrapped in a minimalist <strong>Liquid Glass</strong> interface.</p>
</div>

---

**NoirPitch** is part of the **NoirSuite** ecosystem. Packaged as a single self-contained HTML file with automatic Light/Dark mode adaptation and mobile-first optimization, it processes all audio locally in your browser without uploading files to any server.

## Key Features

- **Universal Audio & Video Support:** Plays MP3, WAV, FLAC, M4A, AAC, OGG, Opus, MP4, WebM, MOV, MKV, and more with a built-in video player.
- **4 Audio Processing Modes:**
  - **Vinyl *(Linked)*:** Adjusts speed (`0.50x – 2.00x`) and pitch together naturally like a turntable.
  - **Independent *(Pitch / Tempo)*:** Powered by a stereo phase-locked **WSOLA 4x Overlap-Add** engine to shift pitch (`-12.0` to `+12.0 st`) without changing speed, or change tempo while keeping the original key.
  - **Reverb *(Isolated)*:** Keeps original speed and pitch while applying **Warm Studio Reverb** (`1.35s` tail with a `280 Hz` pre-reverb high-pass filter), plus an optional **100% Wet** toggle.
  - **Slowed + Reverb:** Combines smooth deceleration with warm studio ambience, with dedicated **Reverb** and **Room Size** sliders.
- **Dual-Engine Playback:** Uses continuous native C++ interpolation via `AudioBufferSourceNode` for audio files (`≤ 55MB`) so **Slowed** and **Nightcore** play smoothly without stuttering, automatically falling back to streaming playback for videos and larger files.
- **Clean Volume Boost (`0% – 200%`):** Defaults to **`105% (+5%)`** upon loading a track, routed through a **4-stage Mastering Loudness Maximizer** (dynamic speaker-protection high-pass `28–48 Hz`, Glue Compressor, Brickwall Limiter, and `4x-oversampled` Safety Ceiling) to boost loudness without clipping or speaker rattle.
- **Quick Presets:** `Original` · `Reverb` · `Slowed` · `S+Reverb` · `Nightcore` · `+2 st` · `-2 st`.
- **Advanced: Bass & Filters *(Hidden by Default)*:** Tucked inside the **Settings** drawer, including **Bass Boost (5 levels)**, **Auto-Leveler**, **Bass Only**, **Vocal Remover**, and **Mono Bass**.
- **Cover Art & High-Quality Export:** Automatically extracts embedded artwork (MP3/WAV, M4A/MP4, FLAC, and video frames), syncs with the **Media Session API**, and exports **16-bit `.WAV`** files matching your exact live effects and volume settings.
- **Multilingual & Mobile-First:** Supports **36 languages** (including RTL) and is tailored for compact mobile screens (`320px – 390px`).

## Desktop Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `Space` | Play / Pause |
| `↑` / `↓` | Volume Up / Down (`±5%`, up to `200%`) |
| `←` / `→` | Seek Backward / Forward `15s` |
| `[` / `]` | Decrease / Increase Speed (`±0.05x`) |
| `-` / `=` | Pitch Down / Up (`±1 semitone`) |
| `1` / `2` / `3` / `4` | Switch Mode (`Vinyl` / `Independent` / `Reverb` / `S+Reverb`) |
| `R` | Reset to Original (`1.00x`, `0.0 st`) |
| `M` | Mute / Unmute |
| `S` | Toggle Settings Drawer |
| `H` | Hide / Show UI (Minimal Mode) |
| `F` | Toggle Fullscreen |

## Deployment

1. Place your logo image in the same directory as `logo.png` (or update the path in `<img src="./logo.png" ... />`).
2. Upload `index.html`, `logo.png`, and `README.md` to **GitHub Pages**, **Cloudflare Pages**, **Vercel**, or **Netlify** for instant use on desktop and mobile.

## Author & Contact

- **Author:** NNTW *(NoirSuite)*
- **TikTok:** [@nnt.nw](https://www.tiktok.com/@nnt.nw)
- **Feedback Email:** `noirsuite@hotmail.com`
