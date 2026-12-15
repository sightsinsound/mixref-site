# mixref-site

Landing page for MixRef, a Mac app that compares a bounce with reference tracks and ranks what to fix first.

Plain static HTML, served by GitHub Pages from `main` / root. No build step.

- `index.html`: the whole page (CSS inline).
- `assets/`: screenshots rendered from the app with demo data (made-up track names), plus `cover.png` (also the Gumroad cover) and `themes.png`.
- Buying: every "Buy" button links to the Gumroad product (https://sightsound.gumroad.com/l/mixref). The app is delivered by Gumroad, not hosted here.

Preview locally:

```bash
python3 -m http.server 8765
```
