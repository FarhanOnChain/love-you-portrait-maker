# Till the letters become you

Upload your pfp. It gets rebuilt from **"I love you" written thousands of
times in 52 languages** — every letter coloured from the pixel underneath it.
Zoom in and the portrait dissolves into phrases; zoom out and the face
emerges. Made only with code.

**Live demo:** <!-- TODO: replace with your deployed URL, e.g. https://your-project.vercel.app -->
`https://ilyportrait.vercel.app/`

![demo](demo.gif) <!-- TODO: drop a demo.gif / screenshot in the repo root, or delete this line -->

## Features

- **Upload-only, private by design** — your picture is processed entirely in
  your browser. Nothing is uploaded to a server; there is no server.
- **Interactive canvas portrait** — smooth damped zoom (mouse wheel, pinch,
  `+`/`−`, double-tap), drag to pan with inertia.
- **Search** — type a word, phrase fragment, or language name (e.g. `amo`,
  `ich liebe`, `bengali`, ভালোবাসি). Matches highlight in gold and the
  camera flies to each one; step through with `‹ ›`, Enter, or arrow keys.
- **Language filter** — all 52 languages in a dropdown.
- **Hover / tap any letter** — tooltip shows the phrase and its language.
- **Square output** — pfps are square, so the portrait is too (1080×1080).
- **Two downloads**
  - *Picture* — a 1080×1080 PNG of your portrait.
  - *Interactive* — a single self-contained HTML file with your portrait
    embedded; zoom and search work offline, forever, no hosting needed.
- **Share** — one-tap share to X, copy-link, and remake with another picture.
- Optional `@username` rendered in crimson at the bottom of the portrait.

## How it works

1. Your uploaded picture is drawn to an offscreen canvas and sampled
   pixel-by-pixel.
2. Rows of "I love you" phrases (52 languages, Latin/Cyrillic/Greek/Hebrew/
   Arabic/Bengali/Devanagari/CJK/Thai scripts) are laid over it —
   roughly 23,000 characters. Each character takes the colour of the pixel
   beneath it, with a brightness lift so dark hair/suits read on black and
   edge-darkening so eyes, brows, nose and mouth survive.
3. A camera (scale + centre) renders the mosaic: zoomed out it draws a
   pre-rendered bitmap; as phrases become readable it crossfades to live
   canvas text (viewport-culled), so deep zoom stays razor sharp.
4. The camera chases its target with frame-rate-independent exponential
   damping, which is what makes the zoom feel smooth instead of steppy.

Everything lives in **one file**: `index.html`. No build step, no
dependencies, no framework.

## Run it locally

Just open `index.html` in a browser. That's it.

Or serve it:

```bash
npx serve .
# then open the printed localhost URL
```

## Deploy on Vercel

1. Push this repo to GitHub.
2. Go to [vercel.com](https://vercel.com) → **Add New → Project** →
   import this repository.
3. Deploy with the default settings — no build command, no environment
   variables, nothing to configure.
4. Vercel gives you a live URL like `https://your-project.vercel.app`.
   Put it in the **Live demo** line at the top of this README.

Prefer the CLI?

```bash
npm i -g vercel   # once
vercel --prod     # from the repo root
```

It also works as-is on Netlify, GitHub Pages, Cloudflare Pages, or any
static host — it's a single static file.

## Fork it / make it yours

Fork the repo, then edit `index.html`. The fun knobs:

### Change the phrases / languages

Find the `LANGS` array near the top of the `<script>`:

```js
const LANGS = [
  ["English","I love you"],["French","Je t'aime"],["Spanish","Te amo"],
  // ... 52 entries
];
```

Each entry is `["Language name", "phrase"]`. Add, remove, or replace entries
freely — the language dropdown, search, and random phrase picker all read
from this array (`LANGS.length`), so any count works. Want a different
concept entirely? Swap every phrase for e.g. "gm", song lyrics, or your
community's slogan, and update the landing copy + share text to match.

> Note: the landing page, meta tags, and share text mention "52 languages".
> If you change the count, update those strings too (search for `52`).

### Other tweaks

- **Colours / theme** — CSS variables and hex values in the `<style>` block
  (background `#050406`, crimson accent `#d63452`).
- **Credit line** — the `BY FarhanOnChain` byline in the landing card.
  Keeping a credit is appreciated (see below), but the MIT license lets you
  change it.
- **Density** — `FONT_PX` / `ROW` constants control letter size and row
  spacing. Smaller = denser mosaic, more phrases.
- **Canvas size** — `W` / `H` constants (default square 1080×1080).
- **Share text** — search for `make yours` in the script.

## Credit

Created by **[FarhanOnChain](https://x.com/FarhanOnChain)**.
If you fork this, deploy your own version, or post a portrait you made with
it, a credit / tag is appreciated — it helps the original reach more people.

## License

[MIT](LICENSE) — free to use, fork, modify, and deploy, including
commercially. Just keep the copyright notice.
