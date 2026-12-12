# Lost Hills Web 🏛️

![Licence](https://img.shields.io/badge/licence-all%20rights%20reserved-lightgrey?style=flat-square) ![Live](https://img.shields.io/badge/live-losthills.net-brightgreen?style=flat-square) ![Shadewater Labs](https://img.shields.io/badge/Shadewater%20Labs-%E2%9A%97%EF%B8%8F-6b4fa2?style=flat-square)

[Lost Hills Online](https://losthills.net/) is the restored 1993 municipal network of a fictional town in Washington.

## Your first visit

The Clerk’s Office recommends starting with the paperwork. For once, that’s good advice.

1. **[Collect your conference packet](https://losthills.net/conference.html).** Find the 11am keynote on Monday, May 17. Remember its title.
2. **[Stop by CommunityNet](https://losthills.net/community.html).** Look for the *SASC 1993* board. Check who last posted there, and when.
3. **[Read the local paper](https://losthills.net/news.html).** Find that keynote title in the headlines. Compare the opening day the city planned with the one the paper remembers.

You can take it from there. Please return the packet to the Clerk’s Office on your way out.

## 📟 Inside the archive

The city pages, public notices, local businesses and restricted records should feel like somebody found a backup tape in a filing cabinet and decided the town deserved one more login prompt.

- Presents a fictional municipal web portal as if recovered from an old civic network.
- Collects public city pages, business listings, council material, conference pages, and community notices.
- Includes restricted/archive pages that deepen the world without making the repo hard to navigate.
- Uses static HTML/CSS/JS so the artifact stays portable and durable.
- Keeps the design language intentionally period-specific: banners, local ads, civic seals, tiled backgrounds, and practical page names.

## 🧰 Stack

- Static HTML
- CSS
- Vanilla JavaScript
- WebP image assets
- Vercel deployment configuration

## 🚦 Repository Status

Static production artifact. Most changes are content, visual texture, links, or deployment metadata.

## ⚙️ Local Preview

Because this is a static site, you can preview it with any local static server.

```shell
npx serve .
```

Then open the local URL printed by the command.

## 🗺️ Project Map

```text
index.html          Home page
*.html              Public city, directory, news, and civic pages
restricted/         In-world restricted archive pages
assets/             Images, ads, banners, seals, webcams, and texture assets
styles.css          Global visual system
site.js             Site behavior
robots.txt
sitemap.xml
vercel.json
```

## 🔦 Key Surfaces

- `index.html` sets the homepage and primary metadata.
- `styles.css` carries the period UI language.
- `site.js` contains site behavior; keep it small and easy to inspect.
- `restricted/` contains in-world archive material that should remain deliberate.
- `assets/` contains the site's visual identity and faux-local ephemera.

## 📚 Documentation

- `docs/PROJECT-BRIEF.md`
- `docs/MAINTENANCE.md`
- `README.md`
- `CONTRIBUTING.md`
- `SECURITY.md`
- `CHANGELOG.md`

## 🗄️ Content Notes

The fiction depends on the details. Preserve the municipal/archive tone, date logic, internal links, and deliberately period-specific texture when editing.

## 🚀 Deployment

The site is configured for static hosting. Keep canonical URLs, sitemap entries, and robots rules aligned with the deployed domain.

## ✅ Review Checklist

- Preview locally.
- Run `python scripts/check_site.py` — check internal links, `srcset` and CSS `url()` references. Every public page belongs in
  `sitemap.xml`, nothing under `restricted/` is advertised. CI runs the same check on
  every pull request and push to `main`.
- Review image paths and alt text where present.
- Keep the tone bureaucratic, local, and restored rather than modernized.

---

## 📄 Licence

All rights reserved. This repository is public so the work can be read and referenced, not relicensed. The code, copy, and creative assets remain © Brin Shadewater / Shadewater Labs. If you want to use something here, ask.
