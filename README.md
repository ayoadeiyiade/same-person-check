# Same person check

Compare two photos and see whether they show the same person. Runs entirely in the browser: photos are never uploaded, searched, named or stored.

One-to-one comparison only. No search, no names, no location. A consent tick is required before comparing.

Face models come from [face-api.js](https://github.com/vladmandic/face-api) (MIT) and are bundled in `public/models`. A strict Content-Security-Policy in `vercel.json` lets the page load only its own files.

Face matching makes mistakes and is less accurate for some skin tones, ages, lighting and angles. Do not use it as sole proof of identity or for security or legal decisions.

Deploy as a static site with output directory `public`.
