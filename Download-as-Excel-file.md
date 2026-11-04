The **Download as Excel file** feature exports the data grid to an `.xlsx` file that looks like what you see on screen. (*available from v3.2*, `Premium`)

---

## How to Export the Data Grid to Excel

### Step 1: Show the download button

Select the Gantt visual and open the **Format** pane. Expand the **Download as Excel file** card and turn it **On**.


### Step 2: Download the file

Click the **Download as Excel file** button on the visual. The file is saved to your downloads folder.


> **Note:** Without a valid Premium license, the button is disabled. See [[Using Premium Features](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Using-Premium-Features)](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Using-Premium-Features).

---

## What Is Exported

The Excel file keeps the data grid as it is shown in the visual:

- **Hierarchy:** Parent and child tasks keep their levels.
- **Expand/collapse markers:** Shows which rows are parents.
- **Dates:** Exported as Excel dates, so you can sort, filter and calculate with them.
- **Number formats:** Numbers keep the format strings from your model.
- **Header colors:** Column headers keep the colors set in the Format pane.
- **WBS codes:** Included when the [[WBS column](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Column-Options#wbs-column)](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Column-Options#wbs-column) is turned on.


---

## Button Settings

Under the **Download as Excel file** card you can set:

- **Position:** Where the button is placed on the visual.
- **Style:** How the button looks.
- **Size:** The size of the button.
- **Border:** Adds a border around the button.
- **Auto-hide:** Hides the button until you hover over the visual, so it doesn't cover the chart.
