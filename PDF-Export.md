The **PDF export** feature allows report authors and viewers to export the entire Gantt chart—including the data grid and the full timeline—into a single-page PDF document that matches your on-screen visual styling. (*available from v3.2*, `Premium`)

> **Note:** Without a valid Premium license, the PDF export button is disabled. See [Using Premium Features](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Using-Premium-Features).
---

## How to Export Your Gantt Chart to PDF

### Step 1: Enable PDF export in formatting settings
Select the Gantt visual and open the **Format** pane. Expand the **Toolbar** card and toggle the **PDF export** switch to **On**.

![The Toolbar card — turn PDF export On to show the button.](https://github.com/user-attachments/assets/44147d6f-6ce4-46aa-903b-22b6c2af906f)

### Step 2: Trigger the export from the toolbar
Click the **PDF export** button on the top-left toolbar of the Gantt chart. Power BI will generate and download the PDF file (named `GanttChart_YYYY-MM-DD.pdf`).

![The toolbar with the PDF export button next to the collapse / expand and zoom buttons.](https://github.com/user-attachments/assets/1aabb0a9-9691-47df-a82c-b9eb855f4f04)

> [!TIP]
> Click the image below to download the full-resolution Gantt Chart PDF. The export is from the example above.

[![Click to view full PDF document](https://github.com/user-attachments/assets/77edc92e-b48e-4e35-aeda-ee553d080821)](https://github.com/user-attachments/files/30088562/powerBiVisualsGanttDF45C9AD71594918A1FE8463F5F57380_GanttChart_2026-07-16.pdf)

---

## Key Benefits

* **Single-Page Fit:** The export automatically sizes the PDF page to fit the entire chart. It will not split your Gantt chart across multiple pages.
* **Exports All Rows:** Every row in your project is exported, including those currently scrolled out of view.
* **Timeline Preservation:** The PDF maintains the exact Year / Month / Week / Day scale active on your screen.
- **Maintains Styling:** The export matches your Format pane settings and includes:
  - Data grid, including [WBS codes](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Column-Options#wbs-column)
  - Timeline
  - Task bars and milestones, with their colors and shapes
  - [Legend](<link>) panel
  - Data labels
  - Baselines
  - Dependencies
  - Events
  - Days off
  - Today line
  - [Web links](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Web-URL), which stay clickable in the PDF

---

## Tips and Limitations

* **Optimizing Wide Timelines:** For very wide timelines, click **Zoom To Fit** on the toolbar before exporting. This ensures the timeline scale is readable when fitted onto a single page.
* **Export Size Limit:** The visual limits exports to **30 MB**. If your export is blocked, apply data filters or zoom out on the timeline before exporting.
* **Special Characters Support:** Only standard Latin characters are supported. Emoji and custom symbols may be omitted or replaced with plain text.