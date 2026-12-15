# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

### Added

- **Chapter 16: The Rule Said Local. The Code Had a Fallback.** — Keeping Elder and Ollie separate, finding a cloud fallback in a privacy-first setup, enforcing local-only inference in code, and four gaps between merging and running.
- **Chapter 13: What's Next** — A June reflection revisited in November after the watchdog and logging investigations.

- **Ops Console theme** (#67): JetBrains Mono + Inter, dark by default with a light palette, green accent. Sister theme to docs.eldertree.xyz (amber).
- **Status bar** above the nav from the existing cluster status data; says `checking…`, `live`, `cached <date>` or `status unavailable` rather than implying live data.
- **Chapter log** on the home page and `/chapters/`, generated from chapter headings and frontmatter (`kind`, reading time) by `.vitepress/theme/chapters.data.ts`.
- **Featured stories** from `portfolio:` rank 1–3, the same source as `stories.json`.
- **Chapter pager** (prev/next by chapter number) generated from the same data, replacing VitePress's sidebar-based pager.
- **Chapter meta row** (kind, number, reading time, tags) and an optional **record panel** (`record:` frontmatter + `<RecordPanel />`), first used in Chapters 12 and 14.

### Changed

- Chapters read as articles: the docs-style sidebar is gone; the generated pager, "On this page" and the chapter log replace it. Fonts drop from four families to two; no gradient headings.
- New optional frontmatter: `kind` (incident · audit · build · decision) on published chapters.

### Removed

- `ClusterGlance`, `FeaturedStories` (hand-kept list), `HomeNarrative` and `.vitepress/sidebar.ts`.

### Fixed

- Use the supplied Control Center screenshot and article-specific metadata for Chapter 11 link previews.

### Changed

- Update Chapter 11 with the supplied November 24 Control Center screenshot, descriptive alt text and a dated status caption. Explain the React → backend health API → Kubernetes flow and introduce Elder as the backend API that serves the Control Center.

### Added

- Publish `stories.json`, a feed of chapters marked with `portfolio: <rank>`, so raolivei.me can list stories without its own copy. Add reviewed descriptions for Chapters 1, 2, 8, 10, 11 and the BIND9 interlude; the post-deploy check verifies the feed revision (#63).
- **Chapter 12: The Tuesday Night Apocalypse** — Preserve the reviewed watchdog investigation, evidence limits and chapter navigation.
- **Chapter 11: The Control Center** — Preserve the reviewed story as a focused change against current main, with chapter navigation and valid draft references.
- Verify the deployed revision and launch pages after publication.

### Added

- Reviewable editorial release queue, two LinkedIn drafts and a manual measurement worksheet, excluded from the public site.

### Fixed

- Give Chapter 12 an article-specific social title, description and canonical sharing URL so shared links no longer preview as the blog homepage (#61).
- Give Chapters 7 and 14 article-specific social titles, descriptions and canonical sharing URLs.

### Changed

- **Chapter 10: Building Ollie** — Correct the story against dated implementation and incident evidence; preserve the documented experience without unsupported scenes, guarantees, or recovery claims.

### Changed

- **Chapter 9: The Tailscale Treachery** — Correct the story against dated implementation and incident evidence; preserve the documented experience without unsupported scenes, guarantees, or recovery claims.

### Changed

- **Chapter 8: The Great Deployment Disaster** — Correct the story against dated implementation and incident evidence; preserve the documented experience without unsupported scenes, guarantees, or recovery claims.

### Changed

- **Chapter 7: Watching It All** — Correct the story against dated implementation and incident evidence; preserve the documented experience without unsupported scenes, guarantees, or recovery claims.

### Fixed

- Correct the published build chronology, Vault/ESO and tunnel descriptions, reusable-workflow history, application ownership and scaling claims. Distinguish configured recovery from verified results and historical deployment from current serving state. Keep the November story's one-second comparison tied to run creation timestamps.
- Use the confirmed public Grafana entry point where dashboard access is relevant.

### Added

- Link the cluster banner to the confirmed public Grafana sign-in page.

### Fixed

- Remove LAN-only links, hostnames, and API fallbacks from public homepage widgets; replace the Chapter 2 hero shortcut with Browse chapters.

### Changed

- Promote the November issue-audit story to Chapter 14, preserving the reserved Chapters 7–13. Move its sidebar and overview entry into The Journey; keep a moved-page link at the published interlude URL.

### Changed

- Rework the November issue-audit interlude in a more direct, personal voice, retaining the dated evidence and limits of each conclusion.

### Added

- **Issue audit interlude** — The November 6, 2026 investigation of cancelled CI, inactive workflows, and actual failed steps; evidence-based GitHub Issue closure and the distinction between merging and deployment verification.

### Fixed

- **Chapter overview** — List the published Chapter 6 and identify Chapters 7–13 as the remaining chapter PRs.

### Changed

- **Eldertree navigation** — Link the home page’s Runbook and Control Center references to their public sites; add shared Blog, Runbook, and Control Center footer navigation on every page, including chapters with a sidebar.
- **Chapter 1 rewrite** — Reworked *The Moment I Decided to Own My Infrastructure* into a more personal, lived-in voice; trimmed the AI-generated tells (rule-of-three cadence, fragment lists, bolded aphorisms, symmetric pros/cons tables). Same facts, timeline, and structure; the *The Vision* section is now *What I thought I was building, versus what I built*.
- **BIND9 story renumbered** — `02-why-we-dropped-pihole-for-bind9` → `interlude-why-we-dropped-pihole-for-bind9`; Chapter 2 reserved for *First Boot* (PR #19). Stub left at old URL.

### Added

- **Chapter 5: Scaling Decisions, Not YAML** — [`chapters/05-scaling-decisions-not-yaml.md`](chapters/05-scaling-decisions-not-yaml.md): copy-paste workflow drift across ~15 repos, FluxCD as the deploy source of truth, the `github-workflows` reusable-workflow repo (`docker-build`, `python-ci`, `static-site-pages`, `version-check`), the five over-abstracted workflows that got deleted, Flux image automation instead of a GitOps glue workflow, and the `@main` blast-radius tradeoff. Rewritten from the stale draft against the current state of `github-workflows` and `pi-fleet`; sidebar entry added after Chapter 4, and Chapters 3–5 surfaced on the chapters index.
- **Chapter 4: Keeping Secrets** — [`chapters/04-keeping-secrets.md`](chapters/04-keeping-secrets.md): the near-miss API-key commit, Vault dev → production → HA (Raft), policy-based access, automated unseal, Tailscale vs WireGuard, Cloudflare Tunnel, and TLS everywhere. Sidebar entry added after Chapter 3. Written in the human voice (not the AI-generated draft prose).
- **Interlude** — [`chapters/interlude-why-we-dropped-pihole-for-bind9.md`](chapters/interlude-why-we-dropped-pihole-for-bind9.md): Pi-hole → BIND9 cutover (June 2026); not Chapter 2 (reserved for *First Boot*, PR #19).

### Changed

- **Journey highlights** — Pi-hole → BIND9 + port-53 lessons link to interlude (not Chapter 2).
- **Legacy archive ch.8/ch.14** — Editorial notes point to interlude; Pi-hole sections marked historical.
- **Chapter 1 footer** — Next link → Chapter 2 *First Boot* (PR #19).

- **Deploy workflow** — Build and Pages deploy on Eldertree self-hosted runners (`runs-on: self-hosted`) instead of GitHub-hosted.
- **Podcast archived** — Move `podcast/` to `.archive/podcast/`; remove Podcast nav, sidebar, and home CTAs until the audio series is rewritten.
- **Cluster banner node badges** — Show K8s Ready (`Ready` / `Not ready`) from Control Center instead of static scheduling tiers (`stable`/`unstable`); live pill reads **Live** / **Cached** / **Offline**.
- **Cluster banner node list** — Topology driven by the live/cached K8s node list; `data/cluster.ts` enriches known nodes (IPs, roles) only.
- **Cluster banner readability** — Raise contrast on node IPs, stat labels, VIP addresses, stack chips, footer timestamp, and Control Center hint text.
- **Cluster banner (home)** — Replace flat “at a glance” strip with a featured homelab box: live node topology, stats, stack chips, and prominent Control Center CTA.
- **Home page (LinkedIn launch)** — Hero copy matches Chapter 1 pitch; featured cards lead with Ch.1 + Ch.18 chapter links; cluster glance uses public `control.eldertree.xyz` API for live node badges; Control Center public URL in ops links; refresh `cluster-status.json` fallback.
- **Nav cleanup** — Remove archived technical chapters (01–20) from sidebar; only the new story-driven series is listed. Legacy deep links (e.g. Ch.18) stay published but out of sidebar.

### Fixed

- **Cluster banner false STABLE** — Static fallback no longer marks node-2/3 as stable when the API is unreachable; down nodes from live/cached payloads show **Not ready** (red) instead of scheduling tier labels.
- **Legacy deep link** — Republish `/chapters/18-reusable-workflows` (not in sidebar) so LinkedIn and other shared URLs keep working after the nav cleanup.
- **Deploy workflow queued forever** — `build` used `self-hosted` but the only ARC scale set (`ollie-eldertree`) registers runners for `raolivei/ollie` only. Build on `ubuntu-latest` instead (VitePress static site; cluster-status sync no-ops without kubectl on GHA).

### Added

- **Live cluster glance:** node STABLE/UNSTABLE badges refresh at runtime from `https://elder.eldertree.local/api/public/cluster/nodes`, then `/cluster-status.json`, with static fallback from [`data/cluster.ts`](data/cluster.ts). Optional refresh: [`scripts/sync-cluster-status.sh`](scripts/sync-cluster-status.sh) (kubectl).

### Changed

- **Cluster at a glance:** link to Eldertree Control Center (`control.eldertree.local`, LAN/Tailscale) in the ops links row.
- **Deploy workflow:** optional `scripts/sync-cluster-status.sh` pre-build step (no-op in GHA when kubectl/cluster unavailable; uses committed `public/cluster-status.json`).
- **Home hero typography:** [Fraunces](https://fonts.google.com/specimen/Fraunces) display for the title, [DM Sans](https://fonts.google.com/specimen/DM+Sans) for the “Build diary” eyebrow (body unchanged).
- **Eldertree logo:** official artwork ([`assets/logo-source.png`](assets/logo-source.png)) recolored to blog teal via [`scripts/recolor-logo.py`](scripts/recolor-logo.py); flood-fill removes white canvas/halos; brighter ramp for dark UI; [`public/logo-full.png`](public/logo-full.png) (home), [`public/logo.png`](public/logo.png) (nav/favicon).
- **Home spacing:** more horizontal padding on the custom home layout so hero copy is not flush with the viewport edge.
- **Home layout:** replaced VitePress default hero + blurred `banner.svg` with custom `HomePage.vue` (compact header, crisp logo, no side-by-side banner).
- User-facing copy no longer refers to the GitHub repository by internal repo name.

## [Previous]

### Added (2026-06)

### Added

- Narrative-first home page: **Start here** cards, **Cluster at a glance**, **Featured stories**.
- [`podcast/index.md`](podcast/index.md) — audio series landing page.
- New [`public/banner.svg`](public/banner.svg) aligned with [`logo.svg`](public/logo.svg) (tree + three HA nodes, brand teal).

### Changed

- Blog identity repositioned as **build diary** (chapters, war stories, podcast); ops links out to docs and Grafana.
- Replaced Eldertree Control Center with slim `ClusterGlance` + `FeaturedStories` components.
- Site title, hero copy, nav (Podcast, Runbook), footer, and OG metadata updated for narrative positioning.

### Removed

- Home-page runbook browser, docs pillars grid, and git-heuristic stat dashboard.
- `presync` from default `dev`/`build` (optional scripts remain for data refresh).
