# Motion Instruments / Three Standalone SVG Studies

Three original evaluation pairs for “Other engineering formats” batch 010. The editable project in each pair is a standalone SVG document: named layers, vector paths, clipping, native spline timelines, and motion paths. No plug-in, linked raster imagery, network access, or installed font is required to play the SVG in Chromium.

![Decoded video contact sheet](Motion-Instruments-Contact-Sheet.jpg)

[Download the complete evaluation ZIP](https://github.com/SoftGhostGU/motion-instruments-svg-samples/releases/tag/demo-v1)

| ID | Composition | Motion system | Duration | Frames |
| --- | --- | --- | ---: | ---: |
| sample_049851 | Counterweight | Pivot articulation, eased loading, and a sliding counterbalance | 15 s | 360 |
| sample_049852 | Grid Grammar | Nested transforms move a masked tile field through four editorial states | 35 s | 840 |
| sample_049853 | Oblique Weather | Animated contours, moving pressure field, and tracers travelling along curved paths | 65 s | 1560 |

**Preview:** Open a pair’s `project/motion.svg` directly in Chromium and reload to restart. Edit the SVG geometry, groups, or `animateTransform` / `animateMotion` elements in any text editor. Playback has no interaction prerequisites; the timed phases start at zero.

**Reproduce:** With Node.js 22+ and FFmpeg on PATH, run `npm ci` and `npx playwright install chromium --only-shell` from the extracted bundle root. Example: `node render.cjs data/sample_049851/project/motion.svg Counterweight.mp4`. The renderer sets the native SVG timeline at each integer frame, from frame 0 to the last frame. All exports are 1920 × 1080, 24 fps, H.264, silent. Run `python3 validate.py` for folder and timeline consistency checks, exact decoded frame counts, and full-stream decode.

**Rights:** The graphics, timings and motion compositions are self-produced. The only third-party artwork component is DejaVu type converted to paths; its copyright and usage notices are included. No commercial stock, brand assets, or live data. Original artwork and training-use terms for the 150 production pairs are to be confirmed in the contract; this three-pair preview is provided for evaluation.
