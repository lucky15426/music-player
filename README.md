# Wedding Music Widget

A production-ready, embeddable HTML music widget for Canva websites.

## Features

- 🎵 Transparent background — blends into any Canva embed
- 💿 Animated vinyl record with smooth CSS rotation
- ▶️ Click / tap to play · click again to pause · resumes from same position
- ✨ Subtle amber glow ring while playing
- ⌨️ Keyboard accessible (Space, Enter)
- 📱 Touch support for mobile (iOS Safari, Android Chrome)
- 🚀 Zero dependencies — pure HTML, CSS, Vanilla JS
- ⚡ Lazy audio load (`preload="metadata"`)
- 🔧 Configurable audio source via `?src=` query param

## Project structure

```
music-player/
├── index.html   — Widget markup
├── style.css    — Transparent styling + animations
├── script.js    — Playback logic
├── music.mpeg   — Your wedding audio file
└── README.md    — This file
```

## Local preview

Open `index.html` directly in your browser — no server required.

For the best experience run a simple local server:

```bash
# Python 3
python -m http.server 5500

# Node (npx)
npx serve .
```

Then open http://localhost:5500

## Deploy to Vercel

1. Push this folder to a GitHub repository.
2. Go to [vercel.com](https://vercel.com) → **New Project** → import the repo.
3. Leave all settings as default — Vercel will detect a static site.
4. Click **Deploy**.
5. Copy the production URL (e.g. `https://your-widget.vercel.app`).

## Embed in Canva

1. Open your Canva design.
2. Click **+** → **Embed** → **Enter URL**.
3. Paste your Vercel URL.
4. Resize/position the embed over your vinyl graphic.
5. Set the embed background to **transparent** in Canva's embed settings.

## Custom audio source

To use a different audio file without redeploying, append `?src=` to the widget URL:

```
https://your-widget.vercel.app/?src=https://cdn.example.com/song.mp3
```

## Accessibility

- `aria-label` toggles between "Play Wedding Music" and "Pause Wedding Music"
- `aria-pressed` reflects playback state
- `role="button"` + `tabindex="0"` ensure keyboard focus
- Space and Enter keys toggle playback

## Browser support

| Browser | Supported |
|---------|-----------|
| Chrome 80+ | ✅ |
| Safari 13+ | ✅ |
| Firefox 75+ | ✅ |
| Edge 80+ | ✅ |
| Mobile Chrome | ✅ |
| Mobile Safari (iOS 13+) | ✅ |

## Customisation tips

| What | Where | How |
|------|-------|-----|
| Rotation speed | `style.css` | Change `9s` in `animation: spin 9s` |
| Vinyl size | `style.css` | Adjust `min(300px, 80vw)` |
| Label text | `index.html` | Edit `.label-title` and `.label-sub` content |
| Glow colour | `style.css` | Edit the RGBA values in `.glow-ring` |
| Audio file | `index.html` | Change `src` attributes in `<audio>` |
