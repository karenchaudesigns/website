# Karen Chau Designs (`www.karenchaudesigns.com`)

Main website for **Karen Chau Designs**, built with Jekyll for GitHub Pages and styled with the shared **Crisp Maker Lab** design system alongside:

- **3D Model Catalog:** [`models.karenchaudesigns.com`](https://models.karenchaudesigns.com) (`karenchaudesigns/3d-model-catalog`)
- **Blog & Studio Notes:** [`blog.karenchaudesigns.com`](https://blog.karenchaudesigns.com) (`karenchaudesigns/blog`)

---

## Repository Structure

```text
website/
├── _config.yml                 # Site settings, announcement bar & centralized links registry
├── _data/
│   ├── site_links.yml          # Community, social, 3D platform, and Ko-fi support links
│   ├── featured.yml            # Homepage "New & Featured" feed
│   ├── learn.yml               # Learn quick links, 11 tutorial videos & 2 video series
│   ├── overlays.yml            # Open-source Twitch & OBS overlay repositories
│   ├── sell.yml                # Print & Profit 4-step guide, perks, and membership tiers
│   └── shop.yml                # Shop pillars, Zazzle stores/items, 3D prints, supplies, filament & promo codes
├── _includes/
│   ├── brand-icon.html         # Reusable SVG logos for social, 3D, and open-source platforms
│   ├── header.html             # Sticky navigation bar + KC hex mark (reads site.links.*)
│   ├── footer.html             # Multi-column footer + disclosures
│   ├── link-url.html           # Resolves relative paths or full external subdomain URLs
│   ├── shop-subnav.html        # Sub-navigation across /shop/* pages
│   ├── theme-toggle.html       # Light/dark toggle synced via localStorage ('kcd-theme')
│   └── youtube-card.html       # Click-to-play YouTube facade with chapters & model links
├── _layouts/
│   └── default.html            # Base HTML shell, theme bootstrap, OG/Twitter/JSON-LD, GA4, shared scripts
├── assets/
│   ├── favicon.svg             # Shared KCD favicon
│   ├── apple-touch-icon.png    # iOS home-screen touch icon
│   ├── css/style.css           # Core Crisp Maker Lab design tokens & shared components
│   └── images/                 # Local photography, OG preview card & shop brand logos (brands/)
├── learn/                      # Modular Learn section (/learn/, learn.css)
├── twitch/                     # Twitch Overlays hub (/twitch/overlays/)
├── sell/                       # Modular Sell section (/sell/, /sell/license/, sell.css)
├── shop/                       # Modular Shop section (/shop/*, shop.css)
├── about/                      # About Me (/about/)
├── connect/                    # Community directory & embedded contact form (/connect/)
├── legal/                      # Privacy Policy (/legal/privacy-policy/) & Disclaimer (/legal/disclaimer/)
├── redirects/                  # Legacy Google Sites URL redirects (/blog/*, /3d/*, /ducks/, /tip/, etc.)
├── robots.txt                  # Search engine rules pointing to sitemap.xml
├── 404.html                    # Custom 404 page + client-side /3d/* and /blog/* fallback redirect
└── Gemfile                     # github-pages & webrick dependencies
```

---

## Content Editing Workflow (with Antigravity)

Most routine updates only require editing YAML data files in `_data/` or `_config.yml`:

- **Update the homepage announcement banner:** Edit `announcement:` in `_config.yml`.
- **Feature a new model, video, or blog recap on the homepage:** Add an item to `_data/featured.yml`.
- **Add a YouTube tutorial or series episode:** Add an entry to `_data/learn.yml`.
- **Update authorized Etsy/local sellers or Print & Profit tiers:** Edit `_data/shop.yml` (`prints_3d`) or `_data/sell.yml`.
- **Add supplies, filaments, or promo codes:** Edit `_data/shop.yml`.

---

## Local Preview

If Ruby and Bundler are installed locally:

```bash
bundle install
bundle exec jekyll serve --livereload
```

Then open `http://127.0.0.1:4000`.

---

## GitHub Pages & Custom Domain Cutover (`www.karenchaudesigns.com`)

`url` and `baseurl` are intentionally omitted from `_config.yml` so GitHub Pages (`jekyll-github-metadata`) automatically serves the site cleanly both at `https://karenchaudesigns.github.io/website/` (when no custom domain/`CNAME` is set) and at `https://www.karenchaudesigns.com` (once the custom domain is configured).

1. Merge the pull request into `main`.
2. Preview at `https://karenchaudesigns.github.io/website/` while testing before DNS cutover.
3. When ready to switch `www.karenchaudesigns.com` away from Google Sites:
   - In GitHub repo **Settings → Pages**, enter `www.karenchaudesigns.com` under **Custom domain** and click **Save** (this adds `CNAME` back to `main`).
   - In your DNS provider, point the `www` CNAME record to `karenchaudesigns.github.io` and ensure the apex (`@`) forwards or resolves consistently with your DNS setup.
   - Wait for DNS/certificate verification, then enable **Enforce HTTPS**.

---

## Splitting `learn/`, `sell/`, or `shop/` into Separate Repos Later

Each major section (`learn/`, `sell/`, `shop/`) was built as a self-contained module with its own data file (`_data/<section>.yml`), folder, and section stylesheet (`<section>/<section>.css`).

To move a section (for example, `learn/` → `learn.karenchaudesigns.com`) into its own repository later:

1. **Create the new repo** (e.g. `karenchaudesigns/learn`) with a `CNAME` containing `learn.karenchaudesigns.com`.
2. **Copy the shared shell + section files** into the new repo:
   - `_layouts/default.html`, `_includes/` (`header.html`, `footer.html`, `theme-toggle.html`, `link-url.html`, plus `youtube-card.html` for Learn or `shop-subnav.html` for Shop)
   - `assets/css/style.css`, `assets/favicon.svg`, and any images used by that section
   - `_data/site_links.yml` and `_data/<section>.yml`
   - `<section>/*` (promoting `<section>/index.html` to root `index.html` if desired, or keeping `permalink: /`)
3. **Update `_config.yml` in `website`:**
   Change `links.learn` from `"/learn/"` to `"https://learn.karenchaudesigns.com"`. All header, footer, homepage, and cross-page links update automatically.
4. **Replace the moved folder in `website` with a `redirect_to` stub** in `redirects/`:
   ```yaml
   ---
   permalink: /learn/
   redirect_to: https://learn.karenchaudesigns.com/
   ---
   ```
   Wait until DNS and GitHub Pages are live on the new subdomain before activating the redirect stub.
