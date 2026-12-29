# Vape Connect — Graphic Design Collection

![Vape Connect thumbnail](assets/thumbnail/behance_thumbnail_808x632.jpg)

A Behance-style case study of **72 original graphic designs**: 17 wide banners, 3 hero cards and 52 educational infographics. The project explores visual communication through editorial layout, information hierarchy, typography and composition.

> This repository is a **design portfolio presentation** of completed work. It is not a marketing campaign and contains no purchase calls to action or consumption recommendations. The artwork's subject matter is age-restricted (vaping / nicotine products); it is shown here for its design only.

**Live preview:** enable GitHub Pages (see below) and open `index.html`.

## Contents
| Path | What it is |
|---|---|
| `index.html` | Responsive web preview of the full case study (GitHub Pages ready) |
| `assets/sections/` | 19 export-ready presentation sections, 1400 px wide JPG |
| `assets/thumbnail/` | Behance project thumbnail, 808 × 632 |
| `assets/motion/` | 6 motion sequences, MP4 (1280×720, 30 fps) and GIF |
| `docs/` | Design system, motion specs, asset audit, upload order, asset manifest (CSV) |

## Sections
1. 01 — Cover
2. 02 — Introduction
3. 03 — Visual Identity
4. 04 — Editorial Design
5. 05A — Information Hierarchy
6. 05B — Process Series
7. 05C — Comparison Design
8. 05D — Twin Editions
9. 06A — Graphic Compositions
10. 06B — Hero Frames
11. 06C — Banner System
12. 07A — Gallery Devices 1
13. 07B — Gallery Devices 2
14. 07C — Gallery Eliquid Nicsalts
15. 07D — Gallery Technique Safety
16. 07E — Gallery Pouches 1
17. 07F — Gallery Pouches 2
18. 08 — Motion Storyboard
19. 09 — Closing

## Design system
Signal Red `#EB0000` · Deep Black `#0A0A0B` · Off-White `#F3F1ED` · Neutral Grey `#8A8A8F` — Space Grotesk (headlines) and Inter (supporting text) on a 1400 px grid with 56 px margins. Details in [`docs/DESIGN_SYSTEM.md`](docs/DESIGN_SYSTEM.md).

## Motion
- **Title reveal** — [`M1_title_reveal.mp4`](assets/motion/M1_title_reveal.mp4) · [`M1_title_reveal.gif`](assets/motion/M1_title_reveal.gif)
- **Infographic scroll** — [`M2_infographic_scroll.mp4`](assets/motion/M2_infographic_scroll.mp4) · [`M2_infographic_scroll.gif`](assets/motion/M2_infographic_scroll.gif)
- **Banner slide** — [`M3_banner_slide.mp4`](assets/motion/M3_banner_slide.mp4) · [`M3_banner_slide.gif`](assets/motion/M3_banner_slide.gif)
- **Detail zoom** — [`M4_detail_zoom.mp4`](assets/motion/M4_detail_zoom.mp4) · [`M4_detail_zoom.gif`](assets/motion/M4_detail_zoom.gif)
- **Light / dark wipe** — [`M5_twin_wipe.mp4`](assets/motion/M5_twin_wipe.mp4) · [`M5_twin_wipe.gif`](assets/motion/M5_twin_wipe.gif)
- **Closing** — [`M6_closing.mp4`](assets/motion/M6_closing.mp4) · [`M6_closing.gif`](assets/motion/M6_closing.gif)

Specs: [`docs/MOTION_SPECS.md`](docs/MOTION_SPECS.md).

## Publish with GitHub Pages
1. Create a new repository on GitHub (e.g. `vape-connect-case-study`).
2. From this folder run:
   ```bash
   git init && git add . && git commit -m "Vape Connect case study"
   git branch -M main
   git remote add origin https://github.com/<your-username>/vape-connect-case-study.git
   git push -u origin main
   ```
3. In the repo: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)`**.
4. Your site will be live at `https://<your-username>.github.io/vape-connect-case-study/`.

## License
All rights reserved — see [`LICENSE`](LICENSE).
