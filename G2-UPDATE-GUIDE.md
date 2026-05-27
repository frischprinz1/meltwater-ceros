# G2 Seasonal Update Guide

## Overview
Each season we update G2 badges and text across two experience directories.

## Target directories
- `experience-g2-media-monitoring/`
- `experience-g2-pr-analytics/`

## Files to modify per experience

### 1. `media/experience-version-{hash}.js`
| Change type | What to update |
|---|---|
| **Season label** | `title` + `textContent` -- change e.g. `SPRING 2026` to `SUMMER 2026` |
| **Grid date** | `textContent` -- change e.g. `February 17, 2026` to `April 28, 2026` |
| **Badge SVGs** (9-10 per file) | Replace `media/{old_season}/` path and map filenames by type suffix |
| **Grid chart** | `{old_season}/grid.png` to `{new_season}/grid.png` |
| **Leader chart** | `{old_season}/leader{s}_chart.png` to `{new_season}/leader{s}_chart.png` |
| **PDF link** | Only if user says to -- `downloadable_pdf/{old_season}_G2_...` to `{new_season}_G2_...` |

### 2. `index.html` (noscript section)
- Season label: e.g. `FALL 2025` to `SUMMER 2026`
- Grid date: e.g. `May 27, 2025` to `April 28, 2026`

## Badge filename mapping strategy
- Compare suffix types between old referenced badges and new season folder's badges
- Match by pattern: `{Category}_{Type}_{Segment}_{Region}.svg`
- Prioritize matching on `{Type}_{Segment}` (e.g. `MomentumLeader_Leader`, `Leader_Enterprise_Leader`)
- Badges without a direct match need human judgement for best comparable swap
- Flag any unused new badges and any unmapped old badges

## Notes
- PDF links are only updated if explicitly requested
- Grid/leader chart images are provided by user each season
- The `title` field in PR Analytics JS may still show an older season -- only update `textContent`
- The `textSpans` `index`/`length` values may need adjustment if text length changes
