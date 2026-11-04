The **Chart Options** card controls formatting settings like fonts, row height, gridlines, default hierarchy expansion, and taskbar borders.

---

## 1. Chart Formatting Settings

You can configure the following basic layout and design options in the Format pane under the **Chart Options** card:

* **Font Family:** Sets the font family used for all text in the data grid and timeline headers.
* **Row Height:** Sets the height of each row in the grid and timeline in pixels.
* **Default expand rows:** Choose whether parent tasks are expanded or collapsed by default when first opening the report.
* **Default expand to level:** Sets how many levels of the task hierarchy are expanded by default.
- **Store Expansion State:** Remembers which rows are expanded or collapsed and restores them after a reload or page switch. (*available from v3.2*)
* **Show Grid:** Toggle to show or hide horizontal grid lines in the data table.
* **Show Timeline Grid:** Toggle to show or hide vertical and horizontal background grid lines on the timeline chart area.
* **Grid color / Timeline Grid Color:** Sets the line color of the grid lines.
* **Timeline Grid Weight:** Sets the line thickness in pixels for the timeline grid lines.
* **Multi Taskbar:** When ON, a collapsed parent taskbar splits to show gaps between child tasks. When OFF, it displays as one solid bar.
* **Show Child Task Borders / Show Parent Task Borders:** Adds outline borders around taskbars. _Only displayed when Multi Taskbar is enabled._
* **Timeline Grids:** Choose timeline grid line direction (`Horizontal`, `Vertical`, or `Both`).
* **Show 100 % as max:** Caps displayed task progress values at 100% in tooltips.

---

## 2. Advanced Layout Features

### Default Expand Rows
* Turn **Default expand rows** ON to automatically expand parent tasks.
* Set **Default expand to level** to `0` to only show the root level parent tasks, keeping sub-tasks collapsed.

![Default expand rows settings and results](https://github.com/user-attachments/assets/eb7ddb9a-efd4-4a00-b626-c2257a64879d)

---

### Store Expansion State (*available from v3.2*)

Turn **Store Expansion State** ON to keep rows expanded or collapsed the way you left them. The visual remembers the state when you:

- Expand or collapse a single row
- Use [Expand/Collapse All](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Expand-Collapse-All)

The stored state is restored when the report is reloaded or when you switch back from another report page.

**Working with Default expand rows:** *Default expand rows* and *Default expand to level* decide how the rows look the first time the report opens. After you expand or collapse a row, the stored state is used instead.

---

### Multi Taskbar
When parent tasks are collapsed, this option controls how gaps between underlying child tasks are represented:
* **Expanded State (Reference):** The parent bar spans from the earliest start date to the latest end date of its child tasks.

  ![Gantt chart parent row expanded](https://github.com/user-attachments/assets/a7bcbbaa-c947-405f-8014-c1059dcd1e5d)

* **Collapsed (Multi Taskbar ON):** Splits the collapsed parent bar to show scheduled gaps between child tasks.

  ![Collapsed parent row with Multi Taskbar enabled](https://github.com/user-attachments/assets/1d1c36e9-cc12-438d-8bab-0e8a4f1e8325)

* **Collapsed (Multi Taskbar OFF):** Displays the collapsed parent as a single solid bar, ignoring gaps.

  ![Collapsed parent row with Multi Taskbar disabled](https://github.com/user-attachments/assets/14c33605-944f-4834-8626-3687cf43bdde)

---

### Font Family and Row Height

* **Arial, Rows 32 pixels height, Grid On (Default):**

  ![Chart grid with default Arial font and 32px height](https://user-images.githubusercontent.com/82056309/194159886-698ff62c-0e7e-40e4-b48b-d8d7dc4c2f74.png)

* **Segoe UI Semibold, Rows 28 pixels height, Grid Off:**

  ![Chart grid with Segoe UI Semibold font and 28px height](https://user-images.githubusercontent.com/82056309/194161031-e7c6ce90-898e-4a88-933f-73b0bdbc575c.png)