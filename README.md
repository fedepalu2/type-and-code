# Type and Code

An interactive creative-coding experiment exploring the relationship between typography, sound and device motion.

## What it does

The sketch converts text outlines into points and draws animated graphics around them using p5.js. Microphone amplitude changes the size and distribution of the graphics; device orientation changes the selected text, scale and colour. Controls adjust microphone sensitivity and point density.

## Run locally

From the repository root, serve the files with a local HTTP server:

```sh
python -m http.server 8000
```

Open `http://localhost:8000` and select **Inizia**. Allow microphone access and, on supported devices, motion sensor access. Browser support and permissions vary; mobile access may require HTTPS. The interface is currently in Italian.

## Code guide

- `code.js` — sketch-specific drawing rules, typography and mapping of audio/motion inputs.
- `sketch.js` — p5.js lifecycle, font sampling and rendering loop.
- `modules/` — audio, orientation, input, density and text-layout controllers.

This is an experimental interactive artwork, not a production library. The repository includes framework files and bundled assets; no blanket open-source licence is asserted here. Check the original terms before redistributing third-party material.
