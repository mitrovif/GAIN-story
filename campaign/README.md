# GAIN 2026 campaign calendar

Internal page with the post copy and videos for the GAIN 2026 LinkedIn campaign.
Once this folder is in the repository, it is published at https://egrisstats.github.io/GAIN-story/campaign/

| Path | What it is |
|---|---|
| `index.html` | The calendar: timeline, list and Videos views. |
| `videos/` | The exported MP4s (add them, see below). Until a file is there, its player shows a mock-up. |
| `live/` | The live HTML versions of each film, with the runtime and assets they need. |

## Adding the videos

Export each design as MP4 (Share → Export → Video), save it in `videos/` under exactly this name, then add the name to `HAVE` in `index.html` so the calendar stops marking it missing:

| File | Export from |
|---|---|
| `teaser-1080x1350.mp4` | GAIN 2026 Teaser 1080x1350.dc.html |
| `teaser-1920x1080.mp4` | GAIN 2026 Teaser 1920x1080.dc.html |
| `hero-1080x1350.mp4` | GAIN Hero Film v3 1080x1350.dc.html |
| `hero-1920x1080.mp4` | GAIN Hero Film v3 1920x1080.dc.html |
| `qa-1080x1350.mp4` | GAIN 2026 QA 1080x1350.dc.html |
| `qa-1920x1080.mp4` | GAIN 2026 QA 1920x1080.dc.html |
| `case-study-1080x1350.mp4` | GAIN 2026 Case Study 1080x1350.dc.html |
| `case-study-1920x1080.mp4` | GAIN 2026 Case Study 1920x1080.dc.html |
| `commission-1080x1350.mp4` | GAIN 2026 Commission 1080x1350.dc.html |
| `commission-1920x1080.mp4` | GAIN 2026 Commission 1920x1080.dc.html |
| `countdown-1-week-1080x1350.mp4` | GAIN 2026 Countdown 1 - 1 week 1080x1350.dc.html |
| `countdown-1-week-1920x1080.mp4` | GAIN 2026 Countdown 1 - 1 week 1920x1080.dc.html |
| `countdown-3-days-1080x1350.mp4` | GAIN 2026 Countdown 2 - 3 days 1080x1350.dc.html |
| `countdown-3-days-1920x1080.mp4` | GAIN 2026 Countdown 2 - 3 days 1920x1080.dc.html |
| `countdown-last-day-1080x1350.mp4` | GAIN 2026 Countdown 3 - Last day 1080x1350.dc.html |
| `countdown-last-day-1920x1080.mp4` | GAIN 2026 Countdown 3 - Last day 1920x1080.dc.html |

GitHub refuses files over 100 MB; all of these should be well under that.

## Note on access

GitHub Pages sites are public, even when the link is only shared internally. If the films must stay private before launch, keep them in SharePoint instead and share that link.
