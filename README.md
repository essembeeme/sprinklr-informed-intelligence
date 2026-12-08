# Informed Intelligence

A scroll-driven web experience on the future of AI in customer service and Sprinklr's Informed Intelligence.

## Run locally
Open `index.html` through any static server, for example `npx serve .`
(Opening the file directly also works, but the logos load from `/assets`, so a server is best.)

## Deploy to Vercel
1. Push this folder to a GitHub repository.
2. In Vercel, choose **Add New › Project** and import the repository.
3. Framework preset: **Other**. Leave the build command and output directory empty.
4. Deploy.

## Presenting
- Scroll, or use → / ← (or a clicker) to step through each beat.
- Press **N** for speaker notes.
- Link straight to a scene with a hash, e.g. `/#informed` or `/#finale`.

## Files
- `index.html` – the whole experience (HTML, CSS and JS in one file)
- `assets/sprinklr-logo.png` – logo for light mode
- `assets/sprinklr-logo-reversed.png` – logo with an off-white wordmark for dark mode
- `assets/sprinklr-mark.png` – droplet mark, used for the corner mark and favicon
- `vercel.json` – clean URLs and long-lived caching for assets
