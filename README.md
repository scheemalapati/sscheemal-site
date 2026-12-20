# sscheemal.com — Sai Cheemalapati Photography & Film

Static single-page site: `index.html` + `assets/`. No build step, no framework.

## Publish with Cloudflare Pages

1. Push this folder's contents to the Git repository root (`index.html` at repo root).
2. Cloudflare dashboard → **Workers & Pages → Create application → Pages → Import an existing Git repository** → select the repo.
3. Build settings:
   - Production branch: `main`
   - Framework preset: **None**
   - Build command: `exit 0`
   - Build output directory: `/`
4. After the first deploy, open the `*.pages.dev` address and check the page.
5. In the Pages project → **Custom domains**, add `sscheemal.com` and `www.sscheemal.com`. Let Cloudflare create the DNS records itself — do not hand-add a `www` CNAME first, it can break the association.

Every later push to `main` auto-deploys.

## Contact

Published email: sai.cheemalapati@yahoo.com (temporary; replace with domain email when ready). Instagram: @sscheemal.

Instagram (@sscheemal) and the iStock portfolio link are already live.

## Adding portraiture pictures later (up to 6)

Portraiture currently shows 2 frames; the grid is designed for 6.

1. Export web-size JPEGs: sRGB, long edge about 1320–1600px, quality ~85, no GPS/location metadata.
2. Save into `assets/` with descriptive names, e.g. `portraiture-03-kids-event.jpg`.
3. In `index.html`, in the Portraiture section, copy one `<figure class="tile tall">…</figure>` block, update `src`, `alt`, `data-cap`, and the `<figcaption>`. A comment in that section marks the spot.
4. When Portraiture reaches 5–6 frames, change `<div class="grid two">` to `<div class="grid">` so it matches the other sections (3 across).
5. Commit and push — Cloudflare deploys automatically.

## Replacing any picture

Drop the new file into `assets/` and update the matching `<img src>` in `index.html`. Keep the necklace frame's `contain` class — it displays the white-background catalog shot undistorted at its true 3:2 ratio.

## Notes

- Images in `assets/` are web-size (max 1600px long edge) with EXIF/GPS stripped. Keep RAW/original files out of the repo.
- The Christmas house frame has the small house number on the garage door cloned out in the copied asset for privacy (verified at 3× zoom; mailbox shows no number).
- Videos are click-to-play YouTube facades (nothing loads from YouTube until a visitor presses play), each with a Watch on YouTube fallback link.


Note: published index.html embeds web-size images for reliable deployment; source assets are maintained by Akkayya and will be split into assets/ when direct git push is available.
