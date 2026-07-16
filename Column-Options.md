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