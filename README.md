# ME1670 Perspective Trainer

Live at [me1670.martinjacobson.com/perspective-trainer](https://me1670.martinjacobson.com/perspective-trainer/), served from a copy in `me2110/me1670-tutorials`. After a change here, clone or pull this repo beside the Pages checkout and run `publish_site.py --index-only` from `me2110/ME1670` (`src/clickthrough/`), which copies `index.html` in. This repo's own Pages address forwards there.

A single-file web app for practicing 2-point perspective, built for ME1670 Introduction to Engineering Graphics & Design at Georgia Tech. Open `index.html` in any modern browser. Nothing to install, and no data leaves the page.

## Exercises

- **Build a figure.** Construct a cube, a rectangular prism or a cylinder from a given front edge. Lines color themselves by where they point: blue to the length VP, orange to the width VP, green for vertical, red for neither. Ellipses are placed with a center dot, a minor axis handle (drag it out to the VP to check its aim) and a degree slider. **Check my work** scores Rules 35%, Construction 45% and Proportion 20%, then overlays the correct construction. The figure bar under the drawing picks the next figure.
- **Proportion drill.** Drag the two verticals until the box reads as a cube. Letting go shows the module you drew and the true cube.
- **Ellipse drill.** A random vertical or horizontal cylinder with the VPs off the page. Set the axis and degree of the near ellipse, then the far one. Each is scored against the true projected circle.
- **Cutting edges.** A random solid of boxes added and cut away, sometimes with a cylindrical hole or rounded notch. Click lines to make them bold. A cutting edge is one where one of the two faces meeting there is turned away from you, so you see past it.

Feedback appears in a strip under the drawing. Scores are for practice only and are not stored. The Build tab can download a PNG with the student's name, setup and score.

## Modes

- **On the page (ruled):** the VPs are on the sheet and lines snap to them.
- **Off the page (by eye):** the VPs are off the sheet and lines are graded on their angle.

## Linking a setup

The URL carries the setup, so a specific problem can be assigned:

| Link | Opens |
|---|---|
| `?fig=cube&mode=ruled&seed=1234` | One exact build problem. Figures: `cube`, `prismL`, `prismW`, `prismH`, `cylV`, `cylL`, `cylW` |
| `?tab=drill&mode=eye` | Proportion drill |
| `?tab=ellipse` | Ellipse drill |
| `?tab=cut` | Cutting edges drill |

**Copy link to this setup** on the Build tab copies the current problem's link.

## Hosting

The app is one self-contained HTML file. It runs from GitHub Pages, from a Canvas file opened in a new tab, or from a downloaded copy. It loads Roboto Flex from Google Fonts and falls back to the system font offline.

## Notes for editing

- No `confirm()`, `alert()` or `prompt()`. Browsers block them in embedded frames such as Canvas, so the app uses an Undo toast.
- Grading tolerances are at the top of the script in `TOL`, with the proportion band in `PROP_FULL` and `PROP_ZERO`.
- The cutting edges drill uses exact geometry. `ceInside` tests a point against added boxes, cut boxes and cut cylinders. `ceRay` casts sight lines. `ceSilhouette` decides line weight in 3D. Views where any piece is under `CE_MIN_VIEW` (20 px on the 1200 px sheet) are rerolled.
- Ellipse grading accepts either the drafting convention (center at the diagonal crossing, minor axis on the cylinder axis) or the true projected ellipse.
