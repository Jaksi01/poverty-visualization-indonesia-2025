# Initial design brief

## Goal

Help a desktop reader compare poverty levels and changes across Indonesia's 38 provinces in 2025. The intended reading sequence moves from levels, to scale, to change, to the relationship between two changes.

## 2D view-only dashboard

Target: one static 1920 x 1080 PNG, four views, no interaction.

| View | Proposed chart | Reader question | Perceptual rationale |
|---|---|---|---|
| A | Paired dot plot: March and September poverty rate by province, sorted by September rate | Q1 and supports Q3 | Aligned position on one scale supports accurate comparison between periods and quick scanning for extremes. |
| B | Horizontal bars for September count, sorted descending | Q2 | Position and length support magnitude comparison and make the largest count easy to locate. |
| C | Diverging dot plot of change in poverty rate, with a zero reference line | Q3 | A shared zero reference makes direction visible; sorting supports visual search. |
| D | Scatter plot: change in poverty rate versus change in number of people in poverty, with zero lines on both axes | Q4 | Point position in four quadrants exposes same-direction and opposite-direction changes. |

### Visual rules to test

- Keep the 38 provinces in a consistent, documented order in views A and C where practical.
- Use a neutral base palette. Use one restrained accent to draw attention to selected findings; do not rely on color alone to encode increase/decrease.
- Label axes and units directly. Use percentage points for rate change and thousand people for count change.
- Start bar scales at zero. Show zero reference lines for change charts.
- Avoid map-only comparisons: the questions ask for precise ranking and change comparisons.
- Check text at presentation size, grayscale rendering, and common color-vision deficiencies.

## Immersive view-only version

Use the same data, measures, and four reader questions. Arrange the four fixed panels around one declared home position:

- Forward: view A, the two-period rate comparison.
- Left: view B, September count.
- Right: view C, rate change.
- Behind or to the far right: view D, relationship between changes.

All answers should be available by turning the viewer's head or making at most one named viewpoint move. No buttons, menus, hover labels, or gaze-triggered content. Test text size and panel distance from the declared home position; prevent panels from occluding one another.

## Applying Ware

This design uses perceptual principles associated with Colin Ware's *Information Visualization: Perception for Design* (4th ed.):

- Use position on a common scale for comparing values across provinces and periods.
- Use length for count comparisons, with a zero baseline.
- Use a salient but limited accent to guide attention to selected marks without competing with the data.
- Use consistent grouping, alignment, and ordering to reduce repeated visual search.
- In the immersive scene, treat viewing distance, visual angle, and occlusion as part of the encoding and test readability from the home position.

These are design hypotheses to evaluate against the rendered charts and scene, not numerical findings from the dataset.

## Open decisions

- Final title and concise takeaway after the data is validated.
- Province ordering for views A and C.
- Whether view D labels all points or only selected outliers, subject to legibility.
- Final panel placements and distances after a scene prototype is available.
