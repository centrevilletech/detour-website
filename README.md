# Detour Website

Marketing site for the [Detour WordPress plugin](https://github.com/centrevilletech/detour). Static site built with [Hugo](https://gohugo.io/), no theme, no framework. Hand-rolled HTML, CSS, and SVG with a road-construction visual identity.

Two pages: the Detour landing page (`/`) and the Centreville Tech services page (`/centreville-tech/`).

## Local development

```bash
hugo server
```

Then open <http://127.0.0.1:1313/>.

## Production build

```bash
hugo --minify
```

Output is written to `public/`.

## Project layout

```
.
├── PLAN.md                 # Original project brief and acceptance checklist
├── hugo.toml               # Site config, params, SEO defaults
├── content/                # Markdown front matter for the two pages
│   ├── _index.md
│   └── centreville-tech.md
├── layouts/
│   ├── _default/           # baseof.html, single.html
│   ├── index.html          # Custom home (Detour) layout
│   └── partials/           # head, header, footer, schema-*, page-centreville-tech
└── static/
    ├── css/main.css        # Single hand-written stylesheet (design system in :root)
    ├── img/                # OG image, locally-hosted Simple Icons SVGs
    ├── favicon.svg
    └── robots.txt
```

## Design system

`static/css/main.css` is organized around a token-driven design system declared at the top of the file in `:root`. Token groups:

- `--color-*` palette + shorthand aliases (`--orange`, `--asphalt`, etc.)
- `--font-*` four font families (display / condensed / body / code)
- `--fs-*` t-shirt scale + named display sizes
- `--space-*` 9-step spacing scale
- `--rule-*`, `--shadow-*`, `--radius-*` border treatments
- `--card-*` card system (padding, gaps, dividers)
- `--section-*` section vertical rhythm
- `--btn-*` button system

To change the look site-wide, edit `:root`. To add a component, build it from the same tokens.

## Theme

Construction zone: DOT orange, asphalt black, reflective yellow, concrete page background. Stardos Stencil for headlines, Oswald for labels and tags, IBM Plex Sans for body. Real MUTCD highway-green-on-white reference markers for section labels. SVG signs and roads, no images. No em dashes anywhere in the rendered output.

## SEO

Per-page title, meta description, canonical, OG, Twitter card. Sitemap and robots.txt. JSON-LD per page:

- Both pages: `WebSite` + `Organization` (Centreville Tech)
- Home: `SoftwareApplication` (Detour plugin) with offers, requirements, feature list, license
- Services: `ProfessionalService` with `hasOfferCatalog` + `BreadcrumbList`

## Credits

Detour is a fork of [All 404 Redirect to Homepage](https://wordpress.org/plugins/all-404-redirect-to-homepage/) by wp-buy, GPL-2.0-or-later. Icons in the requirements grid are [Simple Icons](https://simpleicons.org/) (MIT). Inline UI icons are Lucide-style line icons.

Made with care in Alabama by [Centreville Tech](https://centrevilletech.com).
