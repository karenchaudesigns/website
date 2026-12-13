# Karen Chau Designs (`www.karenchaudesigns.com`)

Main website for **Karen Chau Designs**, built with Jekyll for GitHub Pages and styled with the shared **Crisp Maker Lab** design system alongside dedicated subdomain repositories:

- **Learn & Tutorials:** [`learn.karenchaudesigns.com`](https://learn.karenchaudesigns.com) (`karenchaudesigns/website-learn`)
- **3D Model Catalog:** [`models.karenchaudesigns.com`](https://models.karenchaudesigns.com) (`karenchaudesigns/3d-model-catalog`)
- **Sell (Print & Profit):** [`sell.karenchaudesigns.com`](https://sell.karenchaudesigns.com) (`karenchaudesigns/website-sell`)
- **Shop:** [`shop.karenchaudesigns.com`](https://shop.karenchaudesigns.com) (`karenchaudesigns/website-shop`)
- **Blog & Studio Notes:** [`blog.karenchaudesigns.com`](https://blog.karenchaudesigns.com) (`karenchaudesigns/blog`)

---

## Repository Structure

```text
website/
├── _config.yml                 # Site settings, announcement bar, links & preview_links registry
├── _data/
│   ├── site_links.yml          # Community, social, 3D platform, Zazzle, and Ko-fi support links
│   └── featured.yml            # Homepage "New & Featured" feed
├── _includes/
│   ├── brand-icon.html         # Reusable SVG logos for social, 3D, and open-source platforms
│   ├── header.html             # Sticky navigation bar + KC hex mark (uses link-url.html key=)
│   ├── footer.html             # Multi-column footer + disclosures
│   ├── link-url.html           # Auto-switches between preview_links (github.io) and custom-domain links
│   └── theme-toggle.html       # Light/dark toggle synced via localStorage ('kcd-theme')
├── _layouts/
│   ├── default.html            # Base HTML shell, theme bootstrap, OG/Twitter/JSON-LD, GA4, shared scripts
│   └── link_redirect.html      # Preview/custom-domain-aware single-hop redirect layout
├── assets/
│   ├── favicon.svg             # Shared KCD favicon
│   ├── apple-touch-icon.png    # iOS home-screen touch icon
│   ├── css/style.css           # Core Crisp Maker Lab design tokens & shared components
│   └── images/                 # Homepage, About, and OG preview images
├── about/                      # About Me (/about/)
├── connect/                    # Community directory & embedded contact form (/connect/)
├── legal/                      # Privacy Policy (/legal/privacy-policy/) & Disclaimer (/legal/disclaimer/)
├── redirects/                  # Legacy Google Sites & split-subdomain redirects (/learn/, /shop/*, /sell/*, /twitch/overlays/, /blog/*, /3d/*)
├── robots.txt                  # Search engine rules pointing to sitemap.xml
├── 404.html                    # Custom 404 page + client-side subdomain fallback redirects
└── Gemfile                     # github-pages & webrick dependencies
```

---

## Content Editing Workflow

- **Update the homepage announcement banner:** Edit `announcement:` in `_config.yml`.
- **Feature a new model, video, or blog recap on the homepage:** Add an item to `_data/featured.yml`.
- **Update social, community, or 3D platform links:** Edit `_data/site_links.yml`.
- **Edit Learn, Shop, Sell, or Twitch Overlays content:** Edit their dedicated repositories (`website-learn`, `website-shop`, `website-sell`, `blog`).

---

## Local Preview

```bash
bundle install
bundle exec jekyll serve --livereload
```

Then open `http://127.0.0.1:4000`.

---

## GitHub Pages & Custom Subdomain Cutover

`url` and `baseurl` are intentionally omitted from `_config.yml` in `website`, `website-learn`, `website-shop`, and `website-sell` so GitHub Pages (`jekyll-github-metadata`) automatically:

- Uses `preview_links` (`https://karenchaudesigns.github.io/website*`) while testing on `karenchaudesigns.github.io`
- Switches to production `links` (`https://www|learn|shop|sell.karenchaudesigns.com`) as soon as custom domains are configured in **Settings → Pages**

### Cutover Checklist

1. Verify all preview deployments (`karenchaudesigns.github.io/website/`, `/website-learn/`, `/website-shop/`, `/website-sell/`).
2. In your DNS provider, point `www`, `learn`, `shop`, and `sell` `CNAME` records to `karenchaudesigns.github.io` (and keep apex `@` forwarding consistently).
3. In each repo's **Settings → Pages**, set its custom domain (`www.karenchaudesigns.com`, `learn.karenchaudesigns.com`, `shop.karenchaudesigns.com`, `sell.karenchaudesigns.com`), click **Save**, wait for TLS provisioning, and enable **Enforce HTTPS**.
4. Once `learn.`, `shop.`, and `sell.karenchaudesigns.com` are live, update the cross-site nav/footer links in `karenchaudesigns/blog` and `karenchaudesigns/3d-model-catalog` to point directly to the new subdomains instead of `www.karenchaudesigns.com/learn|shop|sell/`.
