# ConflictBrief.com

**Real-time global conflict intelligence and geopolitical analysis.**

[![Live Site](https://img.shields.io/badge/Live-conflictbrief.com-dc2626?style=for-the-badge)](https://conflictbrief.com)
[![Built with Astro](https://img.shields.io/badge/Built_with-Astro-bc52ee?style=for-the-badge&logo=astro&logoColor=white)](https://astro.build)
[![Deployed on Cloudflare](https://img.shields.io/badge/Deployed_on-Cloudflare_Pages-f38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://pages.cloudflare.com)

---

ConflictBrief is an automated OSINT-powered news site that aggregates, analyzes, and publishes intelligence on active global conflicts. It delivers 24/7 coverage of geopolitical events, military developments, and international security — cutting through noise to surface what matters.

## Coverage Regions

| Region | Focus Areas |
|--------|-------------|
| **Russia-Ukraine** | Eastern front operations, drone warfare, sanctions, NATO posture |
| **China-Taiwan** | Indo-Pacific tensions, military drills, US-China trade weaponization |
| **Middle East** | Israel-Gaza, Iran nuclear diplomacy, Yemen/Houthi, Syria |
| **Global** | NATO expansion, nuclear threats, emerging hotspots, Arctic security |

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    OSINT Sources                        │
│  ISW · Kyiv Independent · Telegram OSINT · Reuters     │
└──────────────────────┬──────────────────────────────────┘
                       │
              ┌────────▼────────┐
              │   n8n Workflows │  Automated ingestion,
              │   (Automation)  │  analysis, and publishing
              └────────┬────────┘
                       │
              ┌────────▼────────┐
              │   Astro (SSG)   │  Static site generation
              │   Content Layer │  Markdown + frontmatter
              └────────┬────────┘
                       │
              ┌────────▼────────┐
              │   Cloudflare    │  Global CDN, edge caching,
              │   Pages + R2    │  image hosting
              └─────────────────┘
```

## Features

**Content Pipeline**
- Automated article publishing via n8n workflows from curated OSINT sources
- Structured frontmatter with categories, regions, featured images, and SEO metadata
- WordPress-to-Astro migration pipeline (`4,000+` articles converted)

**Live Intel Radar**
- Real-time OSINT feed with tactical radar UI
- Severity-classified intelligence items (low / medium / high / critical)
- Polling backend with live updates

**Interactive Tools (pSEO)**
- [Nuclear Blast Radius Calculator](https://conflictbrief.com/tools/nuclear-blast-radius/) — 195 city-specific pages
- [Military Acronym Database](https://conflictbrief.com/tools/military-acronyms/) — searchable with individual acronym pages
- [NATO Phonetic Alphabet](https://conflictbrief.com/tools/nato-phonetic-alphabet/) — interactive converter
- [Military Time Converter](https://conflictbrief.com/tools/military-time-converter/) — 12h/24h conversion
- [Zulu Time Clock](https://conflictbrief.com/tools/zulu-time/) — live UTC reference

**SEO Infrastructure**
- Internal linking engine with context-aware anchor text
- Schema.org structured data (Article, FAQ, BreadcrumbList, WebApplication)
- Metadata factory for consistent OpenGraph/Twitter cards
- Dynamic sitemap with per-page priority and lastmod from frontmatter
- RSS feed, IndexNow integration

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | [Astro](https://astro.build) v5 (static output) |
| Hosting | [Cloudflare Pages](https://pages.cloudflare.com) |
| Images | Cloudflare R2 |
| Automation | [n8n](https://n8n.io) (self-hosted) |
| Intel Feed | Python backend → REST API |
| Analytics | Google Analytics 4 |
| Search | Google Search Console + IndexNow |

## Design

Military-tactical aesthetic with:
- **Bebas Neue** display headings + **Barlow** body text
- Glass morphism panels and HUD-style corner brackets
- Animated radar sweep on homepage hero
- Severity-coded intelligence cards (green → red)
- Responsive grid layout optimized for scan-reading

## Performance

- Static HTML generation — zero client-side JS framework overhead
- Edge-cached globally via Cloudflare CDN
- Inline critical CSS, code-split vendor chunks
- Compressed HTML output
- Image hosting on R2 with CDN delivery

## Other Projects

| Project | Description |
|---------|-------------|
| [Best4That](https://best4that.com) | AI-powered product recommendations |
| [Voices of the Bible](https://voicesofthebible.app) | Biblical RAG chatbot with 40+ personas |
| [MechanicGPT](https://mechanicgpt.com) | AI automotive diagnostics |
| [Can I Take This](https://canitakethis.com) | Drug & supplement interaction checker |
| [Golden Horizons](https://goldenhorizons.io) | AI consulting studio |
| [Hunter Passport](https://hunterpassport.app) | Digital hunting license wallet |
| [Phireso](https://phireso.com) | AI photo transformation studio |

## License

All content and source code is proprietary. This repository exists as a project overview.

Copyright 2025-2026 ConflictBrief.com. All rights reserved.

---

Built by [tcbuilds](https://github.com/tcbuilds) | [Golden Horizons Studio](https://goldenhorizons.io)
