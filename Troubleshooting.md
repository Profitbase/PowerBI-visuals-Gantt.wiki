Something not looking right in your Gantt chart? Find the symptom below and work through the checks in order. Most problems come down to a field in the wrong data bucket or a setting in the Format pane, so the fix is usually quick.

> [!TIP]
> Many setup questions are also answered in the [Frequently Asked Questions (FAQ)](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Frequently-Asked-Questions-%28FAQ%29). For a full list of data buckets and what they expect, see [Adding data to the visual](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Adding-data-to-the-visual).

**Jump to:** [Data and setup](#data-and-setup) · [Dates and the timeline](#dates-and-the-timeline) · [Duration](#duration) · [Progress and baselines](#progress-and-baselines) · [Dependencies](#dependencies) · [Milestones and events](#milestones-and-events) · [Rows and columns](#rows-and-columns) · [Licensing and Premium features](#licensing-and-premium-features) · [PDF and Excel export](#pdf-and-excel-export) · [Versions and new features](#versions-and-new-features) · [Edit Mode](#edit-mode) · [Still stuck?](#still-stuck)

---

## Data and setup

### The visual is empty or only shows the landing page

The visual needs at least two fields before it can draw anything:

1. A text field in **Tasks and Hierarchy**. This gives each row its name.
2. A date field in **Start Date**. This sets where each taskbar begins.

Check that the field in **Start Date** has a Date or Date/Time data type in your model. A date stored as text will not be read as a date.

See [Adding data to the visual](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Adding-data-to-the-visual).

### Tasks show as dots instead of bars

A task has no length unless it gets an end. Add one of these:

- A date field in **End Date**, or
- A number field in **Duration**, with the right unit set in the **Duration** card. See [Duration](#duration) below.

If both buckets are empty, every task is drawn as a single point on its start date.

### Some tasks are missing from the chart

- **Blank start date:** A task with no value in **Start Date** has nowhere to be drawn on the timeline. Check the source data for blanks.
- **Filters:** Report, page and visual filters in Power BI apply to the Gantt chart too. Viewers can also filter the grid with the toolbar **Search** box and the column **Filters**. See [Toolbar](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Toolbar-%28Zoom,-search-and-filter%29).
- **A custom date filter is active:** A **Date Range** or **Dynamic Date Range** filter shows only the tasks in that window. Click the **X** next to the **Select Custom Filter** dropdown to clear it. See [Custom date filters](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Custom-date-filters).
- **Collapsed parents:** The tasks may be there but hidden under a collapsed parent row. See [Rows open collapsed or expanded when I don't expect them to](#rows-open-collapsed-or-expanded-when-i-dont-expect-them-to).

### There are blank rows with expand arrows in the grid

Your hierarchy is ragged: some tasks sit at a deeper level than others, and Power BI fills the missing levels with blank rows.

Open the **Ragged hierarchy** card in the Format pane and turn **Hide blank** **On**. Child tasks then attach to their nearest non-blank parent.

See [Ragged hierarchy](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Ragged-Hierarchy).

---

## Dates and the timeline

### The chart opens at today, not at my project

By default, the timeline scrolls to today when the report opens. If your project is in the past or the future, it can look empty.

- Open the **Focus time** card and set **Scroll Position** to **Start of the chart** to scroll to the first task.
- Or pick a **Custom date**, or a **Period Before/After Today**.

See [Focus time](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Set-Focus-time).

You can also click **Zoom To Fit** on the toolbar to fit the whole project in view. See [Toolbar](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Toolbar-%28Zoom,-search-and-filter%29).

### The timeline opens at the wrong zoom level

Open the **Timeline** card, turn **Zoom Level** **On**, and set the **Default Value** (for example Month or Week).

See [Timeline](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Timelines).

### Weeks start on the wrong day

Open the **Timeline** card and change **Week start day**. This only shows when the timeline is zoomed to week level.

### Dates show in the wrong format

Open the **Date Format** card and pick a format from the **Format** list, or choose **Custom** to type your own. This controls dates in tooltips, data labels and grid columns.

See [Date format](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Date-Format).

### The today line is missing

Open the **Today Line** card and turn **Today Line** **On**. If it is on but hard to see, check that **Transparency** is not set close to 100%.

See [Today line](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Today-Line).

---

## Duration

### Taskbars are much too long or too short

When you use the **Duration** bucket, the visual needs to know what the numbers mean. Open the **Duration** card and check **Unit**. A value of `5` is five days with **Days**, but five hours with **Hours**.

See [Duration](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Duration).

### Tasks end one day early

By default, the end date is not counted as a full day, so a task from Monday to Friday counts as 4 days.

Open the **Duration** card and turn **Include Last Day** **On**. The same task then counts as 5 days and the bar covers Friday.

### Tasks end later than expected, or skip weekends

**Exclude Days Off from Task Duration** is turned on in the **Days Off** card. Weekends and your custom holidays are then left out of task lengths, so a 4-day task that starts on a Thursday finishes on Tuesday.

Turn it **Off** if you want calendar days. See [Days off](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Days-Off).

### The duration on parent rows is not what I expect

From version 3.2, the **Duration** card has two settings for parent rows:

- **Calculation method:** **Start to End** gives the span from the earliest child start to the latest child end. **Sum of children** adds up the child durations, which is useful for total effort.
- **Exclude blanks:** When **On**, days between child tasks where nothing is running are left out.

Both settings also follow **Include Last Day** and your days off. See [Duration](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Duration).

---

## Progress and baselines

### Progress shows over 100%, or the bars are fully shaded

Progress values must be between `0` and `1`, where `0.5` means 50%. If your data stores percentages as whole numbers (such as `50`), divide by 100 in your model.

If some tasks are truly over 100%, open the **Chart Options** card and turn **Show 100 % as max** **On** to cap the display at 100%.

See [Progress](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Progress).

### Some tasks always show 0% progress

You have a field in the **Progress Base** bucket. Once that bucket is used, any task with a blank or zero base value shows 0% and is left out of its parent's progress. It does not fall back to calendar duration.

Fill in the base value for those tasks, or remove the field from **Progress Base**.

### Parent progress looks wrong

By default, parent progress is weighted by each child's calendar length, so a 10-day task counts ten times as much as a 1-day task. To weight by effort or budget instead, add a field to **Progress Base**. See [Progress](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Progress).

### Baselines don't show

- Both **Planned Start Date** and **Planned End Date** must be filled. If either is empty, no baseline is drawn.
- Baselines are shown on child task rows only. They do not roll up to parent rows.

See [Baselines](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Baseline-formatting-%28Planned-start-end-date%29).

---

## Dependencies

### Dependency lines don't show

- The field in **Primary Connect To** must hold the predecessor task's unique ID, and that value must match the task as it appears in the visual. A typo, extra space or a different ID format means no line.
- If you use **Primary Connect Type**, each value must be one of the supported codes: `FS`, `SS`, `FF` or `SF`, or their long names (such as `FinishStart`).

See [Adding data to the visual](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Adding-data-to-the-visual) and [Manual dependencies](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Manual-dependencies).

### Tasks have moved away from the dates in my data

**Dependency offset** is turned on. It moves each successor task so it lines up with its predecessor. Open the **Dependency offset** card and turn it **Off** to draw tasks at their own dates.

See [Dependency offset](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Dependency-Offset).

### A watermark appeared after adding a dependency by double-clicking

Dependencies added in the **Task Information** dialog are a Premium feature. See [Licensing and Premium features](#licensing-and-premium-features).

---

## Milestones and events

### Milestone labels don't show

Labels come from the **Milestone Details** bucket. If that bucket is empty, turning on **Show Label** does nothing. Fields in **Milestone Details** are matched by position to the dates in **Milestones**.

Also check **Label type** in the **Milestone** card. **Tooltip** only shows the text on hover.

See [Milestones](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Milestones).

### Event lines are hidden behind the taskbars

Events are drawn behind taskbars by default. To bring them forward, change the layer setting in the **Event Marker** or **Event Range** card. With **In Front of Taskbars**, use **Transparency** so the taskbars stay visible.

See [Event markers and ranges](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Events).

### Dynamic event lines have no labels

Add a text field to the **Dynamic event label** bucket, next to the date field in **Dynamic event**.

See [Dynamic event markers](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Dynamic-Event-Markers).

---

## Rows and columns

### My additional columns don't show in the grid

By default only the **Tasks** column is visible. Open the **Column Options** card and raise **Visible Columns**.

See [Additional columns](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Additional-columns) and [Column options](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Column-Options).

### Rows open collapsed or expanded when I don't expect them to

- **Default expand rows** and **Default expand to level** in the **Chart Options** card decide how rows look the first time the report opens.
- From version 3.2, if **Store Expansion State** is **On**, the visual remembers the rows you expanded or collapsed and uses that instead of the defaults. Turn it **Off** if you want the defaults every time.
- Expand and collapse rules set up in Edit Mode can also open or close rows that match a condition. See [Expand / collapse all](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Expand-Collapse-All).

See [Chart options](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Chart-Options).

### A column is sorted when the report opens

**Store sorting state** in the **Column Options** card is on, so the visual keeps the last sort. Turn it **Off**, or click **Reset to default** in the card.

### The WBS column is missing

Open the **Column Options** card and turn **Show WBS Column** **On**. It is available from version 3.2.

See [WBS column](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Column-Options#wbs-column).

### URLs show as plain text

Open the **Web URL** card and turn **Show** **On**. Turn on **URL Icon** to show an icon instead of the full link.

See [Web URL](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Web-URL).

### A report page tooltip doesn't appear

The tooltip page itself must allow it. On that page, open **Page information** and turn **Allow use as tooltip** **On**. Then select the page under **General → Tooltips** on the Gantt visual.

See [Tooltip (report page)](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Tooltip-%E2%80%90-Reportpage).

---

## Licensing and Premium features

### A watermark covers the visual

The watermark shows when a Premium feature is set up but the person viewing the report has no valid license. Premium features include:

- Edit Mode features: [Group columns](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Group-Columns), [Conditional formatting](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Conditional-Formatting), [Events](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Events), [Days off](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Days-Off) and [Custom date filters](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Custom-date-filters)
- [Manual dependencies](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Manual-dependencies)
- [Legend](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Legend), [PDF export](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/PDF-Export) and [Download as Excel file](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Download-as-Excel-file) (from version 3.2)

To fix it, either remove the Premium settings or get a license. How you apply the license depends on where you bought it.

**Bought through Microsoft AppSource**

There is no license key. Microsoft checks the license for you.

1. Make sure a license is assigned to each user in the Microsoft 365 admin center, under **Billing → Licenses**.
2. Make sure the user is signed in to Power BI with the account that has the license.
3. If the license was assigned while the report was open, close and reopen the report.

**Enterprise or Embedded license from Profitbase**

1. Select the Gantt visual and open the **Format** pane.
2. Expand the **License** card.
3. Paste the whole key into the **License key** field. If the watermark stays, copy the key again: a missing character is the most common cause.
4. If it still stays, the key may have expired. Contact the person who manages your Profitbase agreement.

See [Using premium features](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Using-Premium-Features).

### The PDF export or Excel download button is greyed out

Both buttons are disabled without a valid Premium license. See [A watermark covers the visual](#a-watermark-covers-the-visual) above.

---

## PDF and Excel export

### There is no PDF export button

1. Open the **Toolbar** card and turn **PDF export** **On**.
2. PDF export is available from version 3.2. If you can't find the setting, see [Versions and new features](#versions-and-new-features).

See [PDF export](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/PDF-Export).

### The PDF export is blocked or fails

Exports are limited to **30 MB**. Filter the data or zoom out on the timeline, then export again.

### The timeline in the PDF is too small to read

The PDF is always one page, sized to fit the whole chart, and uses the zoom level on your screen. For long projects, click **Zoom To Fit** before exporting.

### Characters are missing in the PDF

PDF export supports standard Latin characters only. Emoji and special symbols may be left out or replaced with plain text.

### There is no Download as Excel file button

1. Open the **Download as Excel file** card and turn it **On**.
2. If **Auto-hide** is on, the button only shows when you hover over the visual.
3. The feature is available from version 3.2.

See [Download as Excel file](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Download-as-Excel-file).

### WBS codes are missing from the export

Turn on the [WBS column](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Column-Options#wbs-column). WBS codes are only exported when the column is shown.

---

## Versions and new features

### I can't find a feature described in this wiki

New versions are published on GitHub before they reach AppSource. Features marked *available from v3.2*, such as [Legend](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Legend), [PDF export](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/PDF-Export), [Download as Excel file](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Download-as-Excel-file) and the [WBS column](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Column-Options#wbs-column), may not be in the AppSource version yet.

To use the newest version, download the `.pbiviz` file from the [GitHub Releases page](https://github.com/Profitbase/PowerBI-visuals-Gantt/releases) and follow [Getting the visual](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Getting-the-visual).

### I imported the new .pbiviz file but nothing changed

Power BI swaps a directly imported file for the public AppSource version. The new version must instead be registered as an **organizational visual** by a Power BI admin, and then imported from the **Organizational store** tab under **Get more visuals**.

See [Getting the visual](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Getting-the-visual).

---

## Edit Mode

### Edit Mode is slow with a large dataset

Open the **EditMode Options** card and use **Limit Row Count** to load fewer rows while you work. This only affects Edit Mode, not what viewers see.

See [Edit Mode](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Edit-Mode-%E2%80%90-custom-options).

### The field I need is not in the conditional formatting list

- Rules can only use fields that are in the visual. To use a field without showing it, add it to the **Conditions** bucket. See [Conditions bucket](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Conditions-bucket).
- Color scales need a numeric field. Text fields can't drive a color scale.

See [Conditional formatting](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Conditional-Formatting).

### Colors look different in high contrast

That is expected. When a Power BI high contrast theme is on, the visual switches to the theme's colors on its own. There is nothing to set up.

See [High contrast](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/High-contrast).

---

## Still stuck?

- Read the [Frequently Asked Questions (FAQ)](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Frequently-Asked-Questions-%28FAQ%29).
- Watch the [Video tutorials](https://github.com/Profitbase/PowerBI-visuals-Gantt/wiki/Video-tutorials).
- Contact Profitbase at `pbi.visuals@profitbase.com`. Tell us which version of the visual you use, what you expected to see, and what you see instead. A screenshot helps.
