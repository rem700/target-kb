# Targeted Ads Knowledge Base

A beginner-friendly knowledge base about targeted social media ads (Meta: Facebook / Instagram / Threads, plus TikTok), up to date as of November 2026.

**Live site:** https://rem700.github.io/target-kb/

Built with MkDocs Material. Six languages: Russian (default), English (`/en/`), Ukrainian (`/uk/`), German (`/de/`), Spanish (`/es/`), Czech (`/cs/`).

## Sections
- **Getting started:** basics and numbers, glossary, interface names (EN/RU/UK/HU), choosing a platform, setting up from scratch, payment/invoices/taxes
- **Launching ads:** Meta Ads Manager, warm audiences and the funnel, creatives, filming on a phone, copywriting formulas, ads in several languages, landing pages, click-to-chat ads, new placements, tracking, TikTok
- **Growth and analysis:** reading reports, tests and problems, benchmarks, seasonal calendar, organic + paid, AI in practice, non-obvious things
- **Practice:** a full example campaign, playbooks by business type, templates, working with a contractor, problem cases, Meta support and outages
- **Rules:** restrictions and moderation, law and transparency (EU)
- **What's new:** changelog of platform updates

Every page ends with a **Sources** list and a "Checked" date. Abbreviations (CPM, CTR, CAPI…) show a tooltip on hover.

## Structure
```
docs/ru/   — Russian version (main)
docs/en/   — English
docs/uk/   — Ukrainian
docs/de/   — German
docs/es/   — Spanish
docs/cs/   — Czech
mkdocs.yml — site settings
.github/workflows/deploy.yml — automatic publishing to GitHub Pages
```
File names are the same in all language folders, so the language switcher opens the same page in another language.

## Publishing
Every push to `main` rebuilds and publishes the site automatically (1–2 minutes). Progress is visible in the Actions tab. GitHub Pages source is set to **GitHub Actions** (Settings → Pages).

## How to add content
- **Edit a page:** change the `.md` file in `docs/ru/`, then make the same change in `docs/en/`, `docs/uk/`, `docs/de/`, `docs/es/` and `docs/cs/`.
- **New page:** create a file with the same name in all language folders (e.g. `google-ads.md`) and add it to the `nav` section in `mkdocs.yml` (menu groups are translated via `nav_translations`). The `# Heading` on the first line becomes the menu title. End the page with a `## Sources` list, a "Checked" date and the tooltip include line, e.g. `--8<-- "abbr-en.md"` (tooltip texts live in `includes/`).
- **No translation yet?** Put the file only in `docs/ru/`: other languages will show the Russian version in its place.
- **Platform changes** go to `99-changelog.md`, newest at the top.
- **Reliability tags:** (official) — from the platform's own help or blog; (practice) — specialists' experience, not confirmed by the platform; (own test).

## Automatic checks
- **On every push** (`deploy.yml`): `scripts/check_structure.py` verifies that all languages have the same pages, every page is in the nav and has a "Checked" date and the tooltip include; then `mkdocs build --strict` fails on broken internal links.
- **Every Monday** (`links.yml`): external links are checked; if any are broken, a GitHub issue is opened.

## Other site features
- **Edit button** (pencil icon) on every page opens the file on GitHub for editing in the browser.
- **Diagrams** are written in Mermaid inside ```` ```mermaid ```` blocks.
- **Page descriptions** for search engines and social previews are taken from the first paragraph automatically (`hooks/page_description.py`); set `description:` in a page's front matter to override.

## SEO

- Every page has a hand-written `description:` in its front matter (max 160 characters, checked in CI). It becomes the meta description, `og:description` and the JSON-LD description. Write it for search: what the page answers, with the words people actually type.
- Home pages also set `seo_title:` for a keyword-rich `<title>`.
- `hooks/seo.py` makes hreflang links absolute, adds `x-default` (Russian) and adds JSON-LD (`WebSite`, `TechArticle`, `BreadcrumbList`).
- `overrides/main.html` adds Open Graph / Twitter tags with `og:locale` and a per-language preview image from `overrides/assets/og/`.
- The sitemap (`sitemap.xml`) is built automatically with all languages.

## Local preview
```
pip install -r requirements.txt
mkdocs serve
```
Open http://127.0.0.1:8000
