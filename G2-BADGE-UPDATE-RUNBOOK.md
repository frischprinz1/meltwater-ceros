# G2 Badge Update Runbook

## 1. Get the Repository

Clone the repository and enter it:

```bash
git clone https://github.com/frischprinz1/meltwater-ceros.git ceros-experience
cd ceros-experience
```

Install the project's Wrangler dependency:

```bash
npm ci
```

Create a working branch for the seasonal update:

```bash
git checkout main
git pull origin main
git checkout -b update/g2-winter-2027
```

## 2. Collect the New G2 Assets

Obtain the following for both PR Analytics and Media Monitoring:

- Badge SVGs.
- `grid.png`.
- `leader_chart.png`.
- The new Grid data date.
- Updated G2 report or PDF URLs, if applicable.
- Confirmation of any badge mappings that do not have a like-for-like replacement.

## 3. Add the New Season's Assets

Add the assets to season-specific directories:

```text
experience-g2-pr-analytics/media/winter_2027/
experience-g2-media-monitoring/media/winter_2027/
```

Follow the existing asset naming convention:

- `PRAnalytics_*.svg`
- `MediaMonitoring_*.svg`

## 4. Update PR Analytics

1. Add the PR Analytics SVGs and chart PNGs to `experience-g2-pr-analytics/media/winter_2027/`.
2. Update `experience-g2-pr-analytics/media/experience-version-668431a7173ff.js`.
3. Replace `media/fall_2026/` asset references with `media/winter_2027/`.
4. Match badges by type and segment, for example `Leader_Enterprise_Leader` or `MomentumLeader_Leader`.
5. Update the Grid data date, report links, season label, and chart/image container dimensions.
6. Update the noscript season label in `experience-g2-pr-analytics/index.html`.

## 5. Update Media Monitoring

1. Add the Media Monitoring SVGs and chart PNGs to `experience-g2-media-monitoring/media/winter_2027/`.
2. Update `experience-g2-media-monitoring/media/experience-version-66fed17dcfd75.js`.
3. Replace `media/fall_2026/` asset references with `media/winter_2027/`.
4. Update the Grid data date, Grid/report link, image/container dimensions, and any shifted highlight element.
5. Check each badge mapping individually. For Winter 2027, two placements intentionally changed from `BestRelationship_Mid-Market` to `MediaMonitoring_Leader_Leader.svg`.
6. Update the exported/noscript season copy in `experience-g2-media-monitoring/index.html` where applicable.

## 6. Verify Changes

Review the changes before deploying:

```bash
git status
git diff --check
git diff -- experience-g2-pr-analytics experience-g2-media-monitoring
```

Preview locally if needed:

```bash
npx wrangler pages dev . --local
```

Verify every badge, both chart images, report links, dates, headings, and badge-to-label pairings at desktop and mobile widths.

## 7. Commit and Deploy

Commit the completed update:

```bash
git add experience-g2-pr-analytics experience-g2-media-monitoring
git commit -m "update G2 badges for winter 2027"
git push -u origin update/g2-winter-2027
```

Authenticate to Cloudflare if the machine has not already been authenticated:

```bash
npx wrangler login
```

Deploy the repository root to the existing Cloudflare Pages project:

```bash
npx wrangler pages deploy . --project-name=meltwater-experience
```

The repository also provides these Wrangler aliases:

```bash
npm run wl       # List Cloudflare Pages projects
npm run wh       # Wrangler help
npm run wd -- .  # Deploy a directory
```
