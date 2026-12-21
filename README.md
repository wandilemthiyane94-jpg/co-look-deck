# co-look deck

A click-through web version of the co-look presentation
(Roman Bellisari, Anqi Wang, Wandile Mthiyane · Harvard GSD, Fall 2026).

**Open it:** https://wandilemthiyane94-jpg.github.io/co-look-deck/

- Click (or → / space) for the next slide, click the left third (or ←) to go back, swipe on a phone.
- **G** or *All slides* shows every slide; **F** goes full screen.
- Link to a single slide with `#n`, e.g. `…/co-look-deck/#15` for the city dashboard.

## How it's built

Plain HTML, no build step. Slides are exported from the Figma page `v_final_final_final` (file *Phygital*) at 2×
and saved as WebP in `slides/` (slide n is `sNN.webp`). The two animated sketches sit on top as GIFs in `media/`:

| slide | media |
|---|---|
| 16 | `s16-anim.gif` (riders sketch) |
| 22 | `s22-anim.gif` (cyclist line drawing) |

To update a slide, re-export it from Figma at 2× and replace `slides/sNN.webp` (and the `sNN-t.webp` thumbnail).
Slide order and titles are the `SLIDES` list at the bottom of `index.html`.
