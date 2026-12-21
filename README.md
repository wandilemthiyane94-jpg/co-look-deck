# co-look deck

A click-through web version of the co-look presentation
(Roman Bellisari, Anqi Wang, Wandile Mthiyane · Harvard GSD, Fall 2026).

**Open it:** https://wandilemthiyane94-jpg.github.io/co-look-deck/

- Click (or → / space) for the next slide, click the left third (or ←) to go back, swipe on a phone.
- **G** or *All slides* shows every slide; **F** goes full screen.
- Link to a single slide with `#n`, e.g. `…/co-look-deck/#16` for the city dashboard.

## How it's built

Plain HTML, no build step. Slides are exported from the Figma page `v_final_final_final` (file *Phygital*) at 2×
and saved as WebP in `slides/` (`sNN.webp`, numbered from s00). The moving parts sit on top as real media in `media/`:

| slide | media | Figma layer |
|---|---|---|
| 1 | `colook-part1.mp4`: the 2:27 film, play button, with sound (`s00.webp` is its poster frame) | colook-part1_v3 |
| 3 | `s02-route.mp4`: the GSD → SEAS route map | charles_halftone_blue |
| 4 | `s03-deaths-chart.mp4`, `s03-donut.mp4` | cyclist_deaths_chart, intersections_donut |
| 6 | `s05-we-built-co-look.mp4` + `s05-title.png` / `s05-caption.png` (text that sits above the video) | we built co-look v9b |
| 10 | `s09-lidar-sweep.mp4` (loops) | lidar sweep |
| 15 | `s14-bars-to-city-hall.mp4` | bars to city hall v10 |
| 17 | `s16-anim.gif` (riders sketch) | |
| 23 | `s22-anim.gif` (cyclist line drawing) | |

Video layers play muted from the start each time their slide opens and hold on the last frame. The still underneath
is Figma's own export, so nothing jumps while a video loads. Videos are re-encoded with ffmpeg
(`-crf 24 -preset slow -an`; the map and lidar ones are cropped to the part the slide shows).

Still missing (slides show Figma's still frame): `reality_road_dual_v3` (slide 8), the four phone screen recordings
(slides 11–14), and the dashboard recording (slide 16).

To update a slide, re-export it from Figma at 2× and replace `slides/sNN.webp` (and the `sNN-t.webp` thumbnail).
Slide order and titles are the `SLIDES` list at the bottom of `index.html`.
