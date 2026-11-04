Under the **Column Options** card in the Format Pane, you can configure the following:

![Column Options card](https://github.com/user-attachments/assets/c9711ce8-c952-4396-9ab8-e9aa289363d2)

* **Visible Columns** — Sets the default number of columns visible to the left of the splitter line. _Default is 1 column._
* **Store sorting state** — A toggle switch (`On`/`Off`). When enabled, the visual stores and persists your last-clicked column sorting preference (column and direction) when the report is reloaded.
* **Column Widths (px)** — Custom pixel widths for each bound column:
  * **Tasks Column Width (px)**: Controls the width of the main Tasks hierarchy column.
  * **<Column Name> Column Width (px)**: Dynamically generated numeric fields for each column added to the *Additional Columns* well (e.g. *Manager Column Width*).
* **Reset to default** — Restores all settings in this card (widths, visible columns count, and sort persistence) to their default factory settings.

---

### Based on these fields

The columns available in the options card are generated based on the fields you drag into the following data wells:

**Tasks and Hierarchy:**
Supplies the primary task name and hierarchy levels.

![Tasks and Hierarchy field well](https://user-images.githubusercontent.com/82056309/194158201-58409919-76fc-4ca0-9e1f-faa677cf369b.png)

**Additional Columns:**
Supplies any additional fields you want to view as separate grid columns.

![Additional Columns field well](https://user-images.githubusercontent.com/82056309/194158479-1282f157-1465-4c8e-952f-eabf07c68b01.png)

---

### Rendered Output

Here is the result showing **3 columns** visible, with widths set individually:

![Gantt Data Grid with 3 columns](https://user-images.githubusercontent.com/82056309/194158354-dab8bd25-bc26-4fe3-82b0-26bf17978342.png)

### WBS Column

Turn on **Show WBS Column** to add a Work Breakdown Structure (WBS) column to the data grid. The column gives every task a numbered code based on where it sits in the hierarchy, so you can refer to a task by its code (e.g. *2.3.1*) instead of its name.

- **Show WBS Column**: Toggle (`On`/`Off`). Adds the WBS column to the data grid. *Default is Off.*
- **WBS Column Width (px)**: Sets the width of the WBS column.

**How codes are built**

Each hierarchy level adds one number to the code. Top-level tasks are numbered 1, 2, 3 and so on, and each child continues its parent's code:

| WBS | Task |
|---|---|
| 1 | Planning |
| 1.1 | Requirements |
| 1.2 | Design |
| 2 | Execution |
| 2.1 | Build |
| 2.1.1 | Backend |

**Sorting**

Click the WBS column header to sort by WBS code. Codes sort in hierarchy order, so 1.10 comes after 1.9.

**Where WBS codes appear**

WBS codes are included in:
- Tooltips
- Excel export
- [PDF Export](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/PDF-Export)

> **Note:** Available from version 3.2.0.0.