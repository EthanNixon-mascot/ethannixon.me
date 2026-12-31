# ethannixon.me

Bold dark editorial portfolio for Ethan Nixon showcasing personal engineering projects (**PayCycle**, **Fragside**) and company work (**FRAGBOSS**), with **per-project telemetry** (GitHub PRs, commits, active users, and monthly unique visitors).

## Included Prototypes

Open `index.html` locally (or via Cloudflare Pages preview) to compare all four directions:

1. **`prototypes/01-monograph.html` — Editorial Monograph**  
   A24/architectural magazine styling with oversized serif masthead, vermilion accent, expandable dossiers, live interactive PayCycle pay-period simulator, and clickable Fragside 15m spray-pattern canvas.
2. **`prototypes/02-kinetic-index.html` — Kinetic Index**  
   Swiss brutalist split-screen layout with sticky left project rail, keyboard `1–3` switching, and toggleable `Preview / Telemetry / Cloudflare Hook` views.
3. **`prototypes/03-specimen-gallery.html` — Specimen Gallery**  
   Museum exhibition plate gallery with horizontal snap scrolling and a keyboard-navigable Case Study Theater modal.
4. **`prototypes/04-signal-workbench.html` — Signal Workbench**  
   Minimalist console layout pairing a clean per-project telemetry matrix with an interactive sandbox and beacon JSON contract viewer.

## Current Per-Project Stats (Verified from GitHub)

| Project | Scope | GitHub PRs | Commits | Active Users | Monthly Uniques |
| :--- | :--- | ---: | ---: | :--- | :--- |
| **PayCycle** | Personal (private) | 6 | 11 | Beacon ready | Cloudflare slot |
| **Fragside** | Personal (public) | 7 (6 + 1) | 19 (13 + 6) | Beacon ready | Cloudflare slot |
| **FRAGBOSS** | Company work | Org / private | — | Beacon ready | Cloudflare slot |

## Planned Cloudflare Architecture

- **Hosting:** Cloudflare Pages serving `ethannixon.me` (zero build overhead required for static prototypes, or upgrade the winning direction to Vite/React/Astro later).
- **Telemetry endpoint (future):** Cloudflare Pages Function (`/api/projects/:slug`) combining:
  - Cached **GitHub REST API** PR/commit counts per project
  - **Cloudflare Web Analytics / GraphQL API** for monthly uniques where available
  - Lightweight **project beacons** (`POST /api/beacon`) stored in Cloudflare KV or D1 for live active-user counts

### Example Beacon Contract

```json
{
  "project": "fragside",
  "activeUsers": 38,
  "uniqueVisitorsMonth": 640,
  "source": "cloudflare-analytics"
}
```

## Portrait Photo

Each prototype includes a dedicated portrait slot ready for your photograph once you pick a winning direction.
