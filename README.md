# Links Page Builder

A tiny, free, no-account tool for making a **dot.-style personal links page** — a banner,
a circular profile photo, tabbed link lists, light/dark mode — and downloading it as a
single self-contained `index.html` you can host anywhere (GitHub Pages, Netlify, any static host).

No backend. No tracking. No subscription. Everything runs in your browser.

## Use it

1. Open the builder (`index.html`) — either the hosted version or locally (see below).
2. Fill in your **accent color, name, photo, tagline, tabs and links**.
3. Watch the **live preview** on the right update as you type.
4. Click **⬇ Download my page** — you get an `index.html`.
5. Host that file (see "Publish your page" below).

Tip: use **Save config (.json)** to keep a backup of your setup, and **Load config** to edit it again later.

## Run the builder locally

Because it loads `template.html`, open it through a small web server (not `file://`):

```bash
# from this folder
python -m http.server 5500
# then visit http://127.0.0.1:5500/
```

## Publish your page (free, GitHub Pages)

1. Create a new GitHub repo (e.g. `my-links`).
2. Upload your downloaded `index.html` to the repo root.
3. Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   pick `main` / `root`, save.
4. Your page goes live at `https://<username>.github.io/my-links/` within a minute.

### Point an NFC tag / wristband at it
Use a free app like **NFC Tools** to write a *URL record* with your Pages link. Leave the
tag **unlocked** so you can change it later. (Locking is permanent.)

## Customize further
- All markup, CSS and rendering live in **`template.html`**. The builder only swaps the
  `CONFIG` block between `/*CONFIG_START*/` and `/*CONFIG_END*/`.
- Want a new link icon? Add an SVG (or emoji) to the `ICONS` map in `template.html` and add
  its name to `ICON_TYPES` in `index.html`.

## Notes on branding
This tool ships with **no third-party logos or trademarked art**. The default green is just a
color. If you theme your page after a brand, keep it personal, use your own/free assets, and
add a disclaimer in the footer field.

## License
MIT — do whatever you want. Fork it, remix it, share it.
