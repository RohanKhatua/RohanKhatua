# Hi, I'm Rohan 👋

Full-stack developer building useful things for the web and exploring how software works under the hood. Former Technical Director at [ACM-VIT](https://github.com/ACM-VIT).

[Portfolio](https://rohankhatua.dev) · [LinkedIn](https://linkedin.com/in/rohankhatua) · [X](https://twitter.com/krutons_05)

<!-- WEEKLY-START -->
## This week on GitHub

*Week of Nov 30 – Dec 6 · 49 commits · 36 PRs merged*

A shipping week: the portfolio, the meeting-place finder and the HN reader all got redesign passes, and a few side projects went from scaffold to first release — a Rust chess engine, an F1 strategy tool and a great-circle route planner.

- **[RohanKhatua/hackernews](https://github.com/RohanKhatua/hackernews)** — 31 commits. Redesigned the reader to match the rohankhatua.dev board, moved the newsletter sign-up to the top of the feed on phones, turned AI/SEO crawlers away before render to cut Worker usage, and finished the Prisma 7 and Tailwind v4 migrations.
- **[RohanKhatua/port2](https://github.com/RohanKhatua/port2)** — 15 PRs merged. Rebuilt the portfolio as a chessboard home page with the résumé generated from one LaTeX source, described every project once in `lib/projects.ts`, added hourly health checks (public up-dot, private `/status`) and preview deploys from GitHub Actions, and made the link-preview cards work everywhere, including WhatsApp's square crop.
- **[RohanKhatua/meet-me-in-the-middle](https://github.com/RohanKhatua/meet-me-in-the-middle)** — 6 PRs merged. Rehosted the meeting-place finder on Cloudflare with a transit-map redesign, auto-deploys on merge, a Bengaluru hero with a draggable meeting point, keyboard-friendly quick search and fixes for the join dialog and touch dragging on phones.
- **[RohanKhatua/flight-display](https://github.com/RohanKhatua/flight-display)** — 6 commits. Shipped a web departure board at flights.rohankhatua.dev, swapped adsb.fi for adsb.lol and OpenSky keys, backed off rate-limited feeds, and clamped negative barometric altitudes to 0 ft.
- **[RohanKhatua/asteroid](https://github.com/RohanKhatua/asteroid)** — 3 commits. Finished the Go interpreter — Pratt parser, evaluator and a Result tab — and added a browser playground for the lexer and parser.
- **[RohanKhatua/metro-lines](https://github.com/RohanKhatua/metro-lines)** — 3 commits. New: schematic metro maps drawn from OpenStreetMap and deployed to Workers, with screen-pixel strokes and label hiding when zoomed out.
<!-- WEEKLY-END -->

## What I work with

- **Languages:** TypeScript, JavaScript, Go, Rust, Python, C++ and Dart
- **Web & mobile:** React, Next.js, Node.js, Tailwind CSS and Flutter
- **Data & infrastructure:** PostgreSQL, MongoDB, Docker, AWS and Cloudflare

## Selected projects

**[Hacker News — But Better](https://github.com/RohanKhatua/hackernews)**  
A redesigned Hacker News reader with a newsletter, recommendations and a responsive interface. Built with Next.js, TypeScript, Prisma and PostgreSQL.

**[Meet Me in the Middle](https://github.com/RohanKhatua/mmitm)**  
A Rust backend that recommends meeting places for groups, considering travel time and fairness.

**[Flight Display](https://github.com/RohanKhatua/flight-display)**  
A configurable Python CLI that displays nearby aircraft on an airport-style departure board.

**[Asteroid](https://github.com/RohanKhatua/asteroid)**  
An interpreter project in Go, built while following *Writing an Interpreter in Go*.
