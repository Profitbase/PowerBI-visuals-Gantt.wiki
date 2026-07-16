_Available from v3.2_

The **PDF export** feature allows you to export your entire Gantt chart—including the data grid and the full timeline—into a single-page PDF document that matches your on-screen visual styling.

---

## Steps to activate PDF export

1. Select the Gantt visual and open the **Format** pane.
2. Expand the **Toolbar** card and toggle **PDF export** to **On**.
3. Click the **PDF export** button on the top-left toolbar of the Gantt chart.
4. Power BI will generate and download the PDF file (named `GanttChart_YYYY-MM-DD.pdf`).

![The Toolbar card — turn PDF export On to show the button.](https://github.com/user-attachments/assets/44147d6f-6ce4-46aa-903b-22b6c2af906f)

![The toolbar with the PDF export button next to the collapse / expand and zoom buttons.](https://github.com/user-attachments/assets/1aabb0a9-9691-47df-a82c-b9eb855f4f04)

> [!TIP]
> Click the image below to download the full-resolution Gantt Chart PDF. The export is from the example above.

[![Click to view full PDF document](https://github.com/user-attachments/assets/77edc92e-b48e-4e35-aeda-ee553d080821)](https://github.com/user-attachments/files/30088562/powerBiVisualsGanttDF45C9AD71594918A1FE8463F5F57380_GanttChart_2026-07-16.pdf)

---

## Key Benefits

- **Single-Page Fit**: The export automatically sizes the PDF page to fit the entire chart. It will not split your Gantt chart across multiple pages.
- **Exports All Rows**: Every row in your project is exported, including those currently scrolled out of view.
- **Timeline Preservation**: The PDF maintains the exact Year / Month / Week / Day scale active on your screen.
- **Maintains Styling**: The export preserves your custom bar colors, milestone shapes, grid formatting, and markers (such as days-off, today line, and baselines).

---

## Tips & Licensing

### Optimizing Wide Timelines
For very wide timelines, click **Zoom To Fit** on the toolbar before exporting. This ensures the timeline scale is readable when fitted onto a single page.


### Export Limits
- **File Size**: The visual limits exports to **30 MB**. If your export is blocked, apply data filters or zoom out on the timeline before exporting.
- **Special Characters**: Only standard Latin characters are supported. Emoji and custom symbols may be omitted or replaced with plain text.