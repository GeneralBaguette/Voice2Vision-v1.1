# Voice2Vision

Voice2Vision is a static HTML app for visualising spoken descriptions as flowing particle shapes. It listens through the browser microphone, detects fresh visual descriptions as a story is read aloud, queues new hidden AI-generated height maps while listening continues, and samples those maps so brighter foreground regions attract more particles while darker background regions stay sparse.

## Features

- Browser-only app: `index.html`, `styles.css`, and `app.js`.
- Live speech recognition in Chromium browsers via the Web Speech API.
- Simultaneous listen-and-generate loop with a small scene queue.
- Intelligent cue extraction that skips repeated or non-visual narration.
- Microphone level drives subtle particle motion while someone reads.
- Pollinations image generation endpoint creates higher-detail hidden height maps.
- Layered prompts request background, midground, foreground, and subject depth.
- The AI image is never shown; it is only sampled in memory on a canvas.
- Manual text prompt fallback for browsers without speech recognition.
- Local procedural fallback if the image generator is unavailable.

## Run locally

Use a local web server so microphone permissions work reliably:

```bash
python -m http.server 5173
```

Then open `http://localhost:5173`.

## Deploy on GitHub Pages

1. Push this repository to GitHub.
2. Open the repository settings.
3. Go to **Pages**.
4. Select the main branch and the repository root.
5. Open the published HTTPS URL.

Microphone access requires `https://` or `localhost`.

## Generator notes

The app uses Pollinations because it offers a direct no-key image endpoint:

```txt
https://image.pollinations.ai/prompt/{prompt}
```

The app prompts it for a high-detail layered grayscale height map with dark background, mid-gray midground, and bright foreground subject regions, then samples pixel brightness and edge contrast. If you add an API key in the settings panel for a Pollinations account, use only a browser-safe publishable key beginning with `pk_`; never put a secret `sk_` key in a public GitHub repository.

Some browsers block direct pixel reads from generated cross-origin images. If the direct request is rejected, the app retries through the free Images.weserv.nl image cache so the canvas can safely read pixel brightness without a custom backend.

## Reading aloud

For book visualisation, start listening and read normally. The app keeps listening while image generation runs, watches for new visual descriptions after short speech pauses, and queues fresh shapes when the story moves to a new scene. If a passage has dialogue or abstract narration, type a stronger scene cue manually and press **Shape particles** or `Ctrl`/`Cmd` + `Enter`.
