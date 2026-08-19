# Water · Light · Sound — a refraction studio

An interactive, browser-based studio for making **sound and vibration visible through water and light** — inspired by the photography of artist [Sasha vom Dorp](https://www.sashavomdorp.com) (*15.15 Hz*).

**▶ Live demo:** https://water-light-refraction.netlify.app
**What's new / overview:** https://water-light-refraction.netlify.app/overview.html

It's a single self-contained HTML file — no build step, no dependencies, no backend. Just open it.

## What it does

- **Two render modes** — reflective liquid, or transparent water with caustics
- **Four wave models** — radial ripples (transducer), cymatics/Chladni figures, interference, ambient chop
- **Light & color** — up to three movable colored lights, a full diffraction-grating rainbow spectrum, and full control of the liquid's own color
- **Soft-focus & glow (bokeh)** and long-exposure **trails** for a photographic look
- **Sound** — built-in tone generator, plus live **microphone** or **drag-in MP3**, with frequency-band reactivity (bass → ripples, mids → interference, treble → cymatics)
- **Capture & share** — save stills (PNG), record video with sound, and generate shareable scene links
- **Presets** that recreate vom Dorp's signature looks (Spectrum, Bokeh, Crystalline)

See the [overview page](https://water-light-refraction.netlify.app/overview.html) for the full feature list and version history.

## Run it locally

It's just a static file. Either:

```bash
# open directly
open index.html

# ...or serve it (needed if your browser blocks WebGL over file://)
python3 -m http.server 8777
# then visit http://localhost:8777
```

Requires a browser with **WebGL2** (any modern Chrome, Safari, Firefox, Edge).

## Files

- `index.html` — the app (the whole thing)
- `overview.html` — the landing / "what's new" page
- `Water-Light-Sound-Overview.md` — plain-text feature summary

## Deploy your own

Any static host works. Drag the folder onto [Netlify Drop](https://app.netlify.com/drop), enable **GitHub Pages** on your fork (Settings → Pages → deploy from `main`, root), or use Cloudflare Pages / Vercel. No configuration needed.

## Credit

A tribute to the work of **Sasha vom Dorp** (sashavomdorp.com). This is a stylized, real-time *simulation* — not his actual photographs. Please keep the attribution if you build on it.

## License

[MIT](LICENSE) — do whatever you like, just keep the copyright line.
