# digidigi.ee

Website of Digidigi MTÜ, an Estonian non-profit association promoting cybersecurity
and information security awareness. Live at <https://digidigi.ee/>.

## How it works

Plain HTML and CSS with no build step and no JavaScript. GitHub Pages publishes the
`main` branch on every push, and the `CNAME` file binds the site to digidigi.ee.

| File | Purpose |
|---|---|
| `index.html` | The English home page, served at `/`. This is the default language |
| `about/`, `what-we-do/`, `organisation/`, `contact/` | English sub-pages, each an `index.html` in its own folder |
| `et/index.html` | The Estonian home page, served at `/et/` |
| `et/meist/`, `et/tegevus/`, `et/yhing/`, `et/kontakt/` | Estonian sub-pages, in the same order as the English ones |
| `style.css` | One stylesheet shared by both pages and `404.html` |
| `404.html` | Shown for any address that does not exist; written in both languages |
| `logo.svg` | Temporary "DD" logo |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` | Browser tab and home-screen icons, drawn from the logo |
| `og-image.png` | Preview image shown when the link is shared |
| `robots.txt`, `sitemap.xml` | For search engines |
| `.well-known/security.txt` | Security contact, per RFC 9116 |
| `_config.yml` | Tells GitHub Pages which files to publish |

## Two languages

Every page exists twice, in English and in Estonian, as plain HTML files with the same
structure. There is no generator, so **every content change has to be made in both
language versions**, and a change to the top bar or footer in all ten pages.

The sub-page texts restate the statutes (purpose, activities, membership, governance,
use of income). Keep them in line with the statutes filed in the business register.

- English stays at `/` because that address is already known to search engines and
  is the one submitted for review. `hreflang="x-default"` points to it as well.
- Each page names itself in `<link rel="canonical">` and lists both languages in
  `<link rel="alternate" hreflang="…">`. The same pairs are repeated in `sitemap.xml`.
- The EN | ET switch in the top bar and the link in the footer are plain links.
- `et/index.html` reaches the shared files with `../` (`../style.css`, `../logo.svg`).
  The sub-pages and `404.html` use paths starting with `/`, so preview them through a
  local server (below), not by opening the files directly.
- The organisation's details (name, registry code, VAT number, address, e-mail) appear
  in the header line, the "Organisation details" section, the footer and the JSON-LD
  block of both pages. They must match the
  [business register entry](https://ariregister.rik.ee/est/company/80666302/Digidigi-MT%C3%9C) exactly.

## Styles

All colours, fonts, sizes, spacing and radii are custom properties in the `:root`
block at the top of `style.css`; the rules below it only refer to those variables.
To apply a new design system, change the values there.

## Preview locally

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/> and <http://localhost:8000/et/> and follow the links.

## Keep up to date

- `.well-known/security.txt` has an `Expires` date of 1 November 2027. Move it forward
  before then, and change the contact once a domain mailbox exists.
- `sitemap.xml` lists all ten pages with a `lastmod` date each. Update it when page content changes
  and add both language versions when a page is added.
- `og-image.png` carries English text and is used for both languages.
- The PNG and ICO icons are rendered from the SVG files. Regenerate them if the logo changes.
- GitHub Pages skips folders that start with a dot, except `.well-known`, which
  `_config.yml` allows. Keep it that way so local tool settings are never published.

## Reporting a security issue

See <https://digidigi.ee/.well-known/security.txt>.

## Design system

The look follows the Digidigi design system, direction "Signaal": deep navy brand surfaces,
signal-blue links and icons, Space Grotesk for headings and Inter for text. All values are
custom properties in `:root` at the top of `style.css`.

- `fonts/` holds the self-hosted font files (SIL Open Font License, licence texts alongside),
  so the site loads nothing from third-party servers.
- Activity icons are inline SVG line icons (24 px grid, 1.75 stroke). Do not use emoji as icons.
- `logo.svg` and `favicon.svg` use the system colours; `favicon.ico` and `apple-touch-icon.png`
  are rendered from `favicon.svg`. `og-image.png` still shows the earlier colours.
- The contact address is info@digidigi.ee (Google Workspace).
