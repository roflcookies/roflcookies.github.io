# Starship sprite orientation

The overhead and underside views freeze during a steady yaw sweep because the renderer uses the selected column to calculate rotation. Each pole has a single sprite in column zero. That selects the right artwork, but it also makes the yaw contribution to rotation zero for the entire turn. The standalone viewer reproduced the freeze and demonstrated a fix using the same two sprites.

## Reading the sheet

The supplied atlas has a 7 × 7 grid with 37 occupied cells. Using zero-based coordinates, row 0 contains the overhead view at column 0. Rows 1 through 5 each contain seven views. Row 3 is the level ring. Row 6 contains the underside view at column 0. The renderer samples pitch in 30° steps and folds a full yaw turn into a half-turn for column selection. The other half uses reflected views.

The artwork already contains some rotation. In an oblique row, the long axis of the saucer ellipse changes orientation across the columns. An early viewer experiment forced the bow to follow projected travel and gave a worse result. A 180° rotation at one end of a ring, by itself, was insufficient evidence of an error.

## What the viewer changed

| View | Frame selection | Rotation in the viewer |
| --- | --- | --- |
| Overhead | Row 0, column 0 throughout | Rotate by −yaw |
| Underside | Row 6, column 0 throughout | Rotate by +yaw |
| Five intermediate rings | Nearest sampled row and column | Keep the site's column-based rotation, including zero on the level ring |

These signs use the viewer's yaw convention and clockwise-positive canvas rotation. The pole angle follows continuous yaw even between sampled headings. To reproduce the difference, select **Top** or **Bottom**, then drag horizontally through a full turn. The selected cell should stay fixed while the ship turns. In the site simulation, steering also adds a temporary bank, so steady yaw with zero bank isolates this behavior.

Two other details affect comparisons. First, crossing 0° or 180° can toggle reflection while the same bow or stern cell is still selected. The viewer keeps a consistent reflection for each of those shared endpoint cells. Second, the site applies a 64 px inset on every edge of an 840 px tile. The viewer's full-tile crop preserves artwork near the edge. This crop can be tested independently of rotation.

The shared header loads the multi-ship renderer. Its pole selection, rotation, and steering bank are in the animation loop. [Header loader](docs/header-component.js#L181) · [Frame selection and transforms](docs/ship-background.js#L183) · [Tile crop](docs/ship-background.js#L59)

## Verification and limits

Chromium tests used an asymmetric test atlas with a colored landmark. At each pole, the landmark landed at the expected screen position for 25 yaw angles, including 359°. Pixel comparisons also covered both yaw seams on all five intermediate rings. A marker near a tile edge verified the difference between the full tile and the inset.

The supplied sheet provided the visual reference. The cloud proxy denied access to the hosted sheets, so the pixel checks used the test atlas. In-plane rotation supplies all headings at an exact pole. Intermediate pitches still depend on the available artwork. A generated attempt at ±75° repeated too much of the neighboring silhouettes to establish reliable new views.
