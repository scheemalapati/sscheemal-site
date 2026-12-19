# sscheemal.com

Single-file portfolio. No build step: `index.html` plus `assets/`.

## Preview locally
    python3 -m http.server 8000     # then open http://localhost:8000

## 1. Put it on GitHub
    git init -b main
    git add .
    git commit -m "Initial site"
    # create an empty repo on github.com (e.g. sscheemal-site), then:
    git remote add origin https://github.com/<your-username>/sscheemal-site.git
    git push -u origin main

## 2. Connect Cloudflare Pages
1. Cloudflare dashboard > Workers & Pages > Create > Pages > Connect to Git; pick the repo.
2. Framework preset: None. Build command: leave empty. Build output directory: `/`.
3. Save and deploy. You get a `*.pages.dev` preview URL.

## 3. Point sscheemal.com at it
1. If the domain is registered elsewhere: Cloudflare > Add a site > sscheemal.com (Free plan), then change the nameservers at your registrar to the two Cloudflare gives you.
2. Pages project > Custom domains > add `sscheemal.com` and `www.sscheemal.com`. Cloudflare creates the DNS records.
3. Redirect www to the main address: Rules > Redirect Rules > `www.sscheemal.com` to `https://sscheemal.com`, status 301.
4. SSL/TLS: set to Full. HTTPS is automatic; allow up to a few hours for DNS.

## Swap images later
Drop a file into `assets/` with the exact filename, then:
    git add assets && git commit -m "Add images" && git push
The live site updates in about a minute.

## Unpublish
Pages project > Settings > delete the project, or remove the custom domain.

## Before going live
- Replace the contact placeholders in `index.html` (search `your-email@example.com` and `@your-handle`).
- Review landscape-04, -09, -12 for visible house numbers.
- Anyone with the link can forward it.
