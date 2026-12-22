# Interactive California Housing Explorer

## Initial reviewed plan

Complete the two stubs in `assignment7.ipynb` to provide an independently testable grid-summary function and an interactive California housing explorer. Keep all Python implementation in the notebook's designated calculation and interface cells. Use the existing `draw_california(ax)` outline and the course housing CSV; preserve the input DataFrame.

The calculation will apply inclusive `HouseAge` and `MedInc` ranges combined with AND, map observations to fixed 0.25-degree cells from origin `(-125, 32)` within `[-125,-114) × [32,42.5)`, and return nonempty cells as `ix`, `iy`, `n`, and median USD. The interface will display these medians over the supplied outline, update when either filter changes, report counts and click details, and support reset.

Use Matplotlib `RangeSlider`s and a `Button` with the map rendered in Matplotlib, using the notebook's `ipympl` widget backend.

## Planned work

1. Implement `summarize_cells` and numerical helpers in the designated calculation cell.
2. Implement `launch_explorer` and its controls, callbacks, map updates, click details, and reset in the designated interface cell.
3. Verify calculations and UI behavior, run the notebook, create the two required PNG snapshots, and append actual checks and limitations below.

## Requirements and considerations

- Preserve the fixed map domain, grid origin, 0.25-degree cell size, and lower-inclusive/upper-exclusive boundaries. Leave empty grid cells uncolored and keep map color limits fixed to the full dataset's min/max in USD.
- Default both filters to the full dataset; label `MedInc` in its original units. Handle empty selections, empty-cell clicks, and clicks outside the grid without exceptions or stale details.
- Reset must restore full filter ranges, the full map view, and clear the selected-cell details while retaining ordinary pan/zoom behavior.
- Verify filter endpoints and AND behavior, grid edge/domain handling, returned columns for empty and nonempty selections, input immutability, observation counts, clicks, and reset.
- Submit `outputs/map_default.png` (all rows, median) and `outputs/map_filtered.png` (`HouseAge` 20–40 and `MedInc` 3–6, median), then restart the kernel and run all cells.
- `ipympl` is listed in `requirements.txt`; the active project environment currently imports it successfully.
- Existing/uncommitted notebook and output changes predate this feature work; preserve them and make only task-scoped edits.

## Implementation summary and verification

- Implemented the grid summarizer with inclusive AND filters, fixed-origin indices, half-open domain boundaries, nonempty-cell medians in USD, and a stable empty result schema.
- Implemented the Matplotlib explorer with clipped `pcolormesh`, full-dataset color limits, live range sliders, selected counts, current-filter click details, outside/empty-cell handling, and Reset.
- The launch cell uses `plt.show()` so the active `ipympl` backend renders its interactive canvas instead of adding a static `display(fig)` image alongside it.
- Targeted checks passed for exact grid edges/domain exclusion, inclusive filter endpoints and AND behavior, empty result schema, and input immutability.
- Interactive checks passed on the course CSV: 20,640 observations initially; 5,775 for `HouseAge` 20–40 and `MedInc` 3–6; filtered updates, click details, outside-grid messaging, empty selection, reset, and full-view restoration.
- Generated `outputs/map_default.png` and `outputs/map_filtered.png`.
- Restarted execution in the project `.venv` and ran all 9 code cells with no errors; the launch cell saved one interactive widget-view output. `ipympl` loaded successfully, replacing the stale earlier missing-module output.
- `git diff --check` passed. The final PNGs were regenerated and visually checked: the default map reports 20,640 observations and the specified filtered map reports 5,775.
- No remaining implementation limitations identified.
