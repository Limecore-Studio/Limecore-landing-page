# Limecore

Independent software studio website: home, one page per app (`/studydesk`, `/nexus`, `/limelog`), the blog, and the legal pages. Deployed via Vercel from `Limecore-Studio/Limecore-landing-page` on GitHub.

## TODO before HN / Show HN launch

- [x] ~~Migrate to a real domain~~ — live on **`limecore.dev`** (bought via Vercel 2026-07-26). `limecore.vercel.app` is kept as a redirect so the X-posted blog links and the F-Droid `WebSite` metadata keep resolving.
- [x] ~~Add LimeLog hero screenshot~~ — Lock in + Phases shipped.
- [x] ~~Add StudyDesk hero screenshot~~ — Grades + Pomodoro shipped.
- [x] ~~Open-source LimeLog and Nexus repos; wire real GitHub URLs into the card link slots.~~ — live and linked.
- [ ] **FAQ section** — five honest questions, not filler: is it free / who can see my data / why three apps instead of one / iOS / can I self-host. Doubles as `FAQPage` schema. Deferred from the 2026-08-14 site audit.
- [ ] **Structured data** — `Organization` for the studio, `SoftwareApplication` per app, `BlogPosting` on posts. **Not** `LocalBusiness`: Limecore is not a local service business, wrong entity type and reads as a spam signal. Deferred from the same audit.
- [ ] **Surface recent blog posts on the landing page** — internal-links win, and the posts function as the case studies a studio page would otherwise need.
- [x] ~~Flip on F-Droid links as submissions are accepted.~~ — all three live: StudyDesk (`com.StudyDesk.app`), Nexus (`com.limecore.nexus`), LimeLog (`com.limecore.workouttracker`).
- [x] ~~Add "Open in browser" links for the desktop web editions.~~ — live: `studydesk.limecore.dev` and `nexus.limecore.dev`, both git-connected Vercel projects deploying from each app's `main`. **No LimeLog web link** — it has no desktop shell. See `docs/handoff-web-apps.md`.
- [x] ~~Ship `/blog`~~ — live at `/blog/`. Posts: 001 "Vibe coding through high school", 002 "The moment three apps became an OS".
- [x] ~~Replace footer X and Email placeholders with real handle / address.~~ — `x.com/l1m3core` and `l1m3core@gmail.com` live across landing + blog.

## Stack

- Plain HTML/CSS/JS — no framework, no build step.
- Hosted via Vercel (static), auto-deploys from `main`.
- One stylesheet, `assets/css/site.css` (design tokens + components); self-hosted fonts in `assets/fonts/` (Oxanium, Space Mono, OFL).
- Screenshots in `assets/img/` (WebP); Open Graph images in `og/`.
