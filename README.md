# Unfinished Business Giveaways

An Instagram giveaway picker for **Unfinished Business Clothing** (Stockton, CA). Drop in a CSV of your post's comments, filter the entries, draw winners live, and share the result as an Instagram Story image or video, all in the Unfinished Business neon-lime look.

It's a static website: no server, no build step, no accounts, no API keys. Host it free on GitHub Pages.

## How it works

1. **Get the comments.** Open your post on instagram.com in Chrome or Edge with the **El Cejas Collector** extension installed, click the red **Collect comments** button (bottom left), and press **Download CSV** when it says Done.
2. **Drop the CSV** into the giveaway tool. Add your Instagram username so your own comments are left out.
3. **Check who entered.** Every comment is read and everyone who commented is entered once. A searchable list shows each person with an Entered ✓ badge, how many times they commented, the friends they tagged and all their comments.
4. **Draw** live with a countdown (up to 60 seconds), spinning names and confetti.
5. **Share** the certificate, a 9:16 Story image (Neon, Black or Light), or a **Story video** of the whole draw.

## Features

| | |
|---|---|
| **CSV in** | From the collector extension, AppSorteos, Instaloader or any spreadsheet. Comma, semicolon and tab files are detected automatically. |
| **Fair, simple entries** | Everyone who commented is entered once, so each person has the same chance. Only your own account is left out. |
| **Proof of entry** | Comments read, people entered and friends tagged, plus a searchable list of every participant and an entry-list CSV with all their comments. The certificate prints everyone who entered so people can find their name. |
| **Live draw** | Full-screen stage with your glowing logo, countdown, spinning names, winner ticket, confetti and sound. |
| **Winners & alternates** | Verify or disqualify each winner; the next alternate steps in automatically. |
| **Name your giveaway** | Set the name and prize before the draw and edit them any time on the Results page. |
| **Story image & video** | 1080×1920 PNG and MP4 (H.264, 30 fps, ~8 Mbps, AAC audio, under 60 s) made in your browser. |
| **Fairness proof** | Each draw shows its random seed and a SHA-256 fingerprint of the entry list, so anyone can re-check it. The Story image and video say how many comments were read and how many people entered. |
| **Bilingual** | English and Spanish. |

## Put it on GitHub

1. Create a repository (for example `UB-GIVEAWAYS`) and upload everything in this folder, keeping the folders (`index.html`, `css/`, `js/`, `assets/`, `.nojekyll`).
2. **Settings → Pages → Source: Deploy from a branch → main → / (root) → Save.**
3. After a minute it's live at `https://YOUR-USER.github.io/REPO-NAME/`.

Hosting this and the El Cejas tool on the same GitHub account is fine: this site keeps its own history and settings (`storagePrefix: "ub_"` in `js/config.js`).

## Customize

`js/config.js`: business name, logo and your Instagram username. To change the logo, replace `assets/logo.webp` (transparent background) and regenerate `js/logo-data.js` (used for the Story image and video):

```bash
python3 -c "import base64;d=base64.b64encode(open('assets/logo.webp','rb').read()).decode();open('js/logo-data.js','w').write('window.LOGO_DATA = \"data:image/webp;base64,'+d+'\";\n')"
```

Colors and fonts are in `css/brand.css` (and the tokens at the top of `css/styles.css`); all text is in `js/i18n.js` (English + Spanish).

## Files

```
index.html               giveaway tool + custom SVG icon set
css/styles.css           base styles
css/brand.css            Unfinished Business colors, fonts and logo glow
js/config.js             brand settings
js/i18n.js               English / Spanish text
js/app.js                giveaway logic, Story image
js/video.js              Story video renderer
js/logo-data.js          logo embedded for image/video export
js/vendor/mp4-muxer.js   MP4 muxer (MIT, by Vanilagy)
assets/                  logo (WebP + PNG) and favicon
```

## Privacy

Everything runs in your browser. Comments, results and videos are never uploaded anywhere.

## License

Code: MIT. `js/vendor/mp4-muxer.js` is MIT (see `js/vendor/mp4-muxer.LICENSE`). The Unfinished Business name and logo belong to Unfinished Business Clothing.
