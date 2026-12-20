# Plan: Assignment 7 Section 7.8 Interactive Housing Explorer

## Problem

Implement the complete interactive California housing explorer in
`assignment7.ipynb`, using the supplied Census outline and the fixed
0.25-degree geographic grid. The implementation must cover every required map,
filter, selection, status, reset, calculation, output, and verification behavior
specified by Section 7.8.

## Current state

- `assignment7.ipynb` loads `california_housing.csv` and
  `california_boundary.json`.
- `draw_california(ax)` is provided and creates the land patch, compound
  California boundary, geographic limits, latitude-aware aspect, and a clipping
  patch.
- The `summarize_cells` function and `launch_explorer` function remain placeholders.
- The launch cell catches `NotImplementedError` but does not display an implementation.
- Earlier cells import NumPy, pandas, Matplotlib, ipympl, and supporting display tools.

## Scope

Fill the provided calculation and interface function cells and launch cell,
plus add the required reviewed plan and generated PNG outputs. Reuse existing
helpers and avoid unrelated notebook changes.

## 1. Real California map background

1. Use `draw_california(ax)` for the land, coastline/boundary, geographic limits,
   and latitude-aware aspect.
2. Add the geographic heatmap after the base drawing, above ocean and land patches.
3. Render occupied 0.25-degree cells and mask or make empty cells transparent.
4. Clip the heatmap Artist to the `PathPatch` returned by `draw_california(ax)`.
5. Keep the California boundary in a high z-order above the heatmap.
6. Preserve Matplotlib pan/zoom and set/reset axis bounds explicitly.

## 2. Fixed geographic grid and prices

1. Implement `summarize_cells(frame, age_range=None, income_range=None,
   cell_size=0.25)`.
2. Copy the input frame for filtering and leave the original unchanged.
3. Use fixed origin `(-125, 32)` and lower-inclusive/upper-exclusive edges.
4. Restrict results to `[-125,-114) × [32,42.5)`.
5. Calculate zero-based indices with:
   `ix=floor((Longitude+125)/0.25)` and
   `iy=floor((Latitude-32)/0.25)`.
6. Apply optional `HouseAge` and `MedInc` filters with inclusive endpoints and
   AND semantics.
7. Group selected observations by indices and calculate `n` and
   `median_usd=median(MedHouseVal)*100000`.
8. Return only nonempty cells with exactly `ix`, `iy`, `n`, `median_usd`
   columns in that order.
9. Return an empty frame with the same four-column schema if no observations
   or cells remain.
10. Keep numerical helpers and calculation logic in the provided Calculation
    function cell.

## 3. Two range filters

1. Add Matplotlib `RangeSlider` controls or equivalent supported controls for
   `HouseAge` and `MedInc`.
2. Default both sliders to the full dataset ranges.
3. Apply inclusive endpoints and AND semantics.
4. Label income in its original `MedInc` units.
5. Update the existing interface in place without rerunning a launch cell.
6. Refresh the selected observation count after every filter update.
7. Clear or refresh stale cell details after filtering.

## 4. Cell click details

1. Attach a Matplotlib click callback to the canvas.
2. Convert clicked coordinates into grid indices using origin `(-125,32)` and
   cell size 0.25 degrees.
3. Reject clicks outside the fixed grid/domain with a clear status message.
4. For an occupied cell, show lower/upper longitude and latitude bounds and the
   current filtered median in dollars.
5. Use only the current filter result for details.
6. Handle empty selections, empty cells, and outside-grid clicks clearly so stale
   details cannot remain.

## 5. Status and reset

1. Show the selected observation count.
2. Keep status usable for an empty selection and avoid exceptions.
3. Add a Reset button restoring:
   - the full HouseAge range,
   - the full MedInc range,
   - the full map view,
   - and cleared selection/details.
4. Return an explorer object from `launch_explorer(frame)` that retains the
   figure, controls, callbacks, and update state.

## 6. Fixed colour scale

1. Calculate fixed limits from the full frame:
   `MedHouseVal.min()*100000` and `MedHouseVal.max()*100000`.
2. Keep limits unchanged across slider updates.
3. Add a colorbar labeled in USD.
4. Use the same normalization for every filter state.

## 7. In-place interface update design

1. Create the figure once in `launch_explorer(frame)`.
2. Call `draw_california(ax)` once, then maintain the heatmap, colorbar, status,
   and detail text Artists.
3. Update heatmap values and mask data in place rather than recreating the layout.
4. Each filter callback will:
   - calculate the filtered frame,
   - call `summarize_cells`,
   - update selected observation status,
   - update heatmap cells,
   - clear stale details,
   - redraw the canvas.
5. The Reset callback will update both sliders and restore the view/details.

## 8. Plan and snapshot integration

1. Preserve this implementation plan at `outputs/InteractiveMapPlan.md`.
2. Add an implementation summary after coding, listing actual changes, checks,
   and remaining limitations.
3. Save:
   - `outputs/map_default.png` for all rows,
   - `outputs/map_filtered.png` for HouseAge 20-40 and MedInc 3-6.
4. Put all executable Python code in notebook code cells.
5. Keep calculation logic in the provided Calculation function cell and UI logic
   in the provided Interface function cell.

## Verification plan

1. Restart the kernel and run all cells from top to bottom.
2. Independently test `summarize_cells` for:
   - full data,
   - each filter separately,
   - combined inclusive filters,
   - empty selections,
   - lower and upper grid-edge handling,
   - unchanged input frame,
   - the exact empty schema.
3. Verify fixed grid indexing, origin, domain, and boundary semantics.
4. Verify:
   - no heatmap colour appears over ocean or outside California,
   - coastline/boundary remains visible,
   - pan/zoom remains usable,
   - Reset restores full filters, view, and details,
   - empty and outside-grid clicks are clear.
5. Verify fixed USD normalization and status count across filter changes.
6. Inspect both PNG snapshots and the notebook diff for completeness and unintended edits.

## Implementation summary

- Implemented `summarize_cells` with the fixed California domain/grid, inclusive
  age and income filters, USD medians, input preservation, and an empty-result
  schema.
- Implemented the interactive, land-clipped heatmap, fixed USD color scale,
  range sliders, click details, observation status, and Reset behavior. Added a
  notebook cell to export the default and requested filtered PNG snapshots.
- Checks performed: executed all 20 notebook cells in a fresh kernel without
  cell errors; ran focused assertions for grid edges, filters, empty results,
  input preservation, clipping, color limits, click feedback, and reset; checked
  notebook validity and whitespace; generated and inspected both snapshots.
- Remaining limitations: the supplied Census outline is intentionally coarse
  and modern. The geographic coordinates are retained for display and should
  not be interpreted as projected distance or area. Browser-specific widget
  interactions were not manually tested; slider and click callbacks were
  exercised programmatically.
