Starting in Gantt v3.x, you can copy data directly from the Gantt chart's data grid and paste it into external applications like Microsoft Excel, Word, or emails. 

The copied data keeps its original structure, spacing, and formatting.

---

## How to Copy and Paste Data

### Step 1: Select the cells you want to copy
To select cells in the data grid:
* **Select a range**: Click and drag your cursor across the cells (task names, managers, dates, etc.) that you want to copy.
* **Select multiple rows**: Hold the `Ctrl` key (or `Cmd` on Mac) while clicking on different cells.
* **Select a block**: Click on the first cell, hold the `Shift` key, and click on the last cell of the block.

The selected cells will be highlighted in blue:

![Selecting cells in the Gantt grid](https://github.com/user-attachments/assets/5d8f98fd-8730-42f2-a08d-846b63f3ed98)

### Step 2: Copy the selection
Press the standard copy keyboard shortcut:
* **Windows**: `Ctrl + C`
* **Mac**: `Cmd + C`

### Step 3: Paste into Excel or another tool
Open your target application (like Microsoft Excel) and press the paste shortcut:
* **Windows**: `Ctrl + V`
* **Mac**: `Cmd + V`

The pasted text will maintain its grid alignment, group hierarchy (indentation), bold styling, and cell background colors:

![Pasted data in Excel](https://github.com/user-attachments/assets/18e07798-d998-4264-b78f-991cc67f593d)

---

## What is Preserved when Pasting?

When you copy and paste data from the Gantt grid, the following formatting is preserved:
* **Column and Row Structure**: Data stays organized in its correct columns and rows.
* **Text Formatting**: Bold, italic, and colored text are carried over exactly as they appear in the visual.
* **Group Styles**: Summary/parent rows retain their background fill colors so that the visual hierarchy remains easy to read.
* **Hierarchy Indentation**: Child tasks remain indented under their parent groups to preserve the tree structure.