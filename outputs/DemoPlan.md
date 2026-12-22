# Plan: Housing value count histogram

## Problem and approach

Implement the notebook's `plot_price_histogram(frame, bins=20)` demo function in the DEMO FUNCTION cell of `assignment7.ipynb`. The CSV documentation says `MedHouseVal` is measured in USD 100,000, so convert the selected values to dollars before plotting. Draw a count histogram with Matplotlib bars, label the axes, return `(figure, axes)`, and do not mutate the supplied DataFrame.

## Todos

1. Implement the demo function in the existing notebook cell.
2. Verify the returned figure and axes, that the bar counts sum to the number of input rows, and that the input DataFrame is unchanged.

## Notes and scope

- Keep changes limited to the DEMO FUNCTION cell; do not edit the homework calculation or interactive-map cells.
- Preserve the default of 20 bins and show counts, not density.
- Exclude explicit bin-count validation; the notebook assigns it to a later Autopilot exercise.
- The notebook's data-loading cell currently records an `ipympl` import error. That interactive backend issue is unrelated to the histogram function and is not included in this plan.
