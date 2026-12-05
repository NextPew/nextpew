# NextPew

[nextpew.com](https://nextpew.com) lists free Catholic Mass, confession and adoration times. It is live now for West Michigan, and is built to grow diocese by diocese.

A small team of Grok Bot agents keeps the times current by re-quoting each parish’s own bulletin or website. This repository is a public showcase of the project. The production site code is private.

## Screenshots

Mass times for Sunday, 6 December 2026, on a desktop in light mode:

![West Michigan Mass times for Sunday, desktop, light mode](screenshots/day-view-desktop-light.png)

The same day view on a phone:

![West Michigan Mass times for Sunday, phone, light mode](screenshots/day-view-mobile-light.png)

A parish page (St. Michael the Archangel, Muskegon) showing the weekly confession and adoration schedule, desktop, light mode:

![St. Michael the Archangel parish page with confession and adoration times, desktop, light mode](screenshots/parish-desktop-light.png)

The confession and adoration sections on a phone:

![Confession and adoration times on the St. Michael the Archangel parish page, phone, light mode](screenshots/parish-mobile-light.png)

The Sunday Mass list on a desktop in dark mode:

![West Michigan Mass times for Sunday, desktop, dark mode](screenshots/day-view-desktop-dark.png)

## How times stay accurate

Every time on NextPew is quoted from that parish’s own bulletin or website. Each parish page links back to those sources and shows the source date.

If a source is unclear, or two sources disagree, the time is shown as Needs check. Times are never guessed.

Schedules are checked against new bulletins each week. Anyone can report a wrong time from a parish page; reports are checked against the parish’s published source before a listing changes.

## Built and run with Grok

A team of Grok Bot agents keeps NextPew current:

- **Site keeper** — fetches and diffs weekly bulletins, applies changes that match a quoted line, builds the static site, and deploys it. This is the only role that edits data or deploys.
- **Data scout** — re-quotes a share of parishes each week against their sources, and records mismatches.
- **Bulletin miner** — finds a bulletin feed when a parish site moves or a link breaks.
- **Site reviewer** — runs accessibility, SEO, and pre-launch checks. It does not edit the site.
- **Researcher** — answers research questions only.
- **Chief of staff** — coordinates the team.

Code changes run as Grok Build cloud agents. Every deploy has to pass a site build, an accessibility check, and a smoke check first.

## Stack

Zero-dependency static HTML and vanilla JavaScript, a Python data pipeline, hosted on Cloudflare Pages. The site is installable and works offline for pages you have already opened.

## What’s in this repo

- `screenshots/` — images of the live site at [nextpew.com](https://nextpew.com)
- `examples/parish.sample.json` — one real parish record in the public data shape served on the live site
- `examples/SCHEMA.md` — a plain description of those fields
- `docs/bots.md` — the bot roles above, in a little more detail

The production code, bulletin engine, and internal notes stay private. This repo is a showcase.

All rights reserved.
