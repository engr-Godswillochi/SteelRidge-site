# Steel Ridge website

One-page download site for the Steel Ridge Android game. Plain static files, no build step.

- `index.html`: the whole page (styles and a small script inline)
- `download/SteelRidge-v0.5.0.apk`: the APK people download
- `img/`, `media/`: screenshots, icon, link-preview image, hero gameplay clip
- `vercel.json`: serves the APK as an Android download

## Deploy on Vercel

Import this folder as a new project (Framework preset: **Other**, no build command, output directory `.`), or run `npx vercel` here.

## New APK version

1. Put the new file in `download/` (e.g. `SteelRidge-v0.6.0.apk`) and delete the old one.
2. In `index.html`, replace every `0.5.0` with the new version (download links, the install step and the version labels), and the size if it changed.
3. Redeploy.

## Link previews

WhatsApp and other apps need the full address of the preview image. After the first deploy, change
`<meta property="og:image" content="/img/og.jpg">` in `index.html` to your site's address, e.g.
`https://your-site.vercel.app/img/og.jpg`, and redeploy.
