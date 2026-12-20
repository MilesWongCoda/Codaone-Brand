# Coda One — 2026 Editorial Social Campaigns

Print-ad style social assets for Coda One ("Write with help. Still sound like you."). Each static campaign day is rendered for Instagram (4:5), Pinterest (2:3), and X (16:9), with mobile-high-readability typography. Vertical reels are 1080×1920, 30 fps, H.264 + AAC 48 kHz.

Official palette: forest green `#1F3B2C`, gold `#C9A227`, cream `#F7F3E9`.

## Layout

| Path | Contents |
|---|---|
| `month01/` | Month 1 static pack: `ig/`, `x/`, `pinterest/` (30 days × 3 = 90 PNGs), `contact-sheet-month1.png`, `manifest.json`, `month1-schedule.csv`, plus `videos/` with 3 Month 1 reels (Day 02, 07, 14) |
| `month02/` | Month 2 static pack: 28 days × 3 = 84 PNGs, `contact-sheet-month02.png`, `manifest.json`, `month02-schedule.csv` |
| `month03/` | Month 3 static pack: 31 days × 3 = 93 PNGs, `contact-sheet-month03.png`, `manifest.json`, `month03-schedule.csv` |
| `month07/` | Month 7 static pack: 31 days × 3 = 93 PNGs, `contact-sheet-month07.png`, `manifest.json`, `month07-schedule.csv` |
| `videos/` | 33 vertical reels for Months 02–12 (3 per month) in `month02/` … `month12/`, plus `year-videos-manifest.json` and `year-videos-schedule.csv` |
| `viral-pilot/` | Viral Pilot pack: 5 short vertical videos (9–15 s), plus `viral-pack-manifest.json` and `viral-pack-schedule.csv` |

Totals: 360 static PNGs + 4 contact sheets, 36 vertical reels (3 + 33), 5 viral pilot videos.

## Formats

- Instagram `ig/day-NN.png`: 1080×1350
- X `x/day-NN.png`: 1600×900
- Pinterest `pinterest/day-NN.png`: 1000×1500
- Reels and viral videos: 1080×1920 (9:16)

## Copy and scheduling

Each static pack's `manifest.json` holds the full campaign copy, templates, and photo prompts per day. The `monthNN-schedule.csv` files hold daily headlines and per-platform captions (X post, Instagram caption, Pinterest title and description) with the matching file paths. Video manifests and schedules list each reel's headline, duration, and repo-relative file path.

## How to use

1. Pick the day's PNG from `ig/`, `pinterest/`, or `x/`, or the reel from `month01/videos/` or `videos/monthNN/`.
2. Pair it with the matching caption row in the pack's schedule CSV.
