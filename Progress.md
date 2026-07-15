Visualizing progress helps report consumers quickly assess project completion and identify lagging tasks. In the Profitbase Gantt Chart visual, progress is rendered directly inside both parent and child taskbars.

To display progress, drag a numeric field from your data model into the **Progress** bucket.

* **Expected Values:** The values in the bound field must be numeric and range between `0` and `1` (which the visual translates as `0%` to `100%`).
* **Visual Representation:** The taskbars render with a shaded completion portion starting from the left edge of the bar.

### Progress Roll-up on Parent Rows

When a hierarchy is defined, parent/summary rows automatically calculate and roll up progress based on their children. Rather than a simple average, the visual aggregates the child tasks' progress weighted by their durations to show a representative progress bar for the entire phase.

### Color Customization

Under the **Chart Colors** card in the Format Pane, you can customize the progress shading color:
* **Parent Track Color:** Shading color for parent/summary row progress.
* **Child Track Color:** Shading color for child/leaf row progress.

### Capping Progress Values (Show 100% as max)
_available from v3.1_

If your source data contains progress values exceeding `1.0` (100%), the visual's tooltips, taskbars, and grid columns will normally display the raw values (e.g., 120%). To cap this display:

1. Open the **Format Pane**.
2. Expand the **Chart Options** card.
3. Toggle **Show 100 % as max** to **On** .
