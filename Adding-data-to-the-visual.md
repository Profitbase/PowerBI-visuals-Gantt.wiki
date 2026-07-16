You add data to the visual by dragging and dropping fields from the Power BI data model onto the different buckets in the **Build visual** pane.

| Category | Data Bucket | Expected Data Type | Required? | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **1. Core Setup** | [Tasks and Hierarchy](#tasks-and-hierarchy) | `Text / Category` | **Yes** | Defines row names and collapsible parent-child groupings |
| | [Start Date](#start-date) | `Date / DateTime` | **Yes** | Sets the beginning (left edge) of the taskbar |
| | [End Date](#end-date) | `Date / DateTime` | **Optional** | Sets the end (right edge) of the taskbar (requires Duration if empty) |
| | [Duration](#duration) | `Numeric / Integer` | **Optional** | Defines task length (requires End Date if empty) |
| **2. Progress** | [Progress](#progress) | `Numeric (0–100)` | No | Draws progress completion fill inside the taskbars |
| | [Progress Base](#progress-base) | `Numeric / Date` | No | Defines baseline comparison values for progress percentages |
| **3. Baselines & Milestones** | [Planned Start / End Date](#planned-start-and-end-date) | `Date / DateTime` | No | Draws thin orange baseline bars under taskbars for plan vs. actual |
| | [Milestones](#milestones) | `Date / DateTime` | No | Places milestone shapes (diamonds, circles) on specific dates |
| | [Milestone Details](#milestone-details) | `Text / Value` | No | Supplies labels and tooltip text for milestones |
| **4. Connections & Links** | [Primary Connect To](#primary-connect-to) | `Text (Task ID)` | No | Draws dependency connector lines from predecessor tasks |
| | [Primary Connect Type](#primary-connect-type) | `Text (FS, SS, etc.)` | No | Sets the relationship type of the dependency connector line |
| **5. Grid & Customization** | [Additional Columns](#additional-columns) | `Any` | No | Renders extra columns in the data grid beside task names |
| | [Tooltip Fields](#tooltip-fields) | `Any` | No | Appends custom fields to the task hover tooltips |
| | [Data Labels](#data-labels) | `Any` | No | Displays fields as text annotations on or next to the taskbars |
| **6. Events & Rules** | [Dynamic Event](#dynamic-event) | `Date / DateTime` | No | Places dynamic vertical event lines across the timeline |
| | [Dynamic Event Label](#dynamic-event-label) | `Text` | No | Captions the dynamic vertical event lines |
| | [Conditions](#conditions) | `Any` | No | Supplies values to conditional formatting rules |

---

## 1. Core Fields (Required to Build a Chart)

These fields are the minimum needed to render the rows and bars on your timeline.

### Tasks and Hierarchy
`Expected Type: Any`

Add a text field here to display names in the first column of the data grid. Dragging multiple fields into this bucket automatically creates a collapsible row hierarchy of grouped tasks (e.g., *Phase* then *Task*).

***

### Start Date
`Expected Type: Date`

Field defining the start point of each taskbar in the chart. 
* _This field must be a Date or Date/Time._

***

### End Date
`Expected Type: Date`

Field defining the end point of the bar. If this is left empty, tasks will be represented as milestone shapes (dots) on their start dates unless a **Duration** is supplied.
* _This field must be a Date or Date/Time._

***

### Duration
`Expected Type: Numeric`

An alternative to using an *End Date*. If your task starts at the *Start Date* and lasts for a set length of time (e.g., 2 weeks), place the duration field here and configure the **Duration Unit** (seconds to years) in the Format pane.

![image](https://user-images.githubusercontent.com/82056309/194148283-58e13a4b-c9f6-4fca-991f-3e4c678272e5.png)

---

## 2. Progress Tracking

### Progress
`Expected Type: Numeric`

Add a field here to display progress fills inside the taskbars on the chart.
* _Field must be a value between 0 and 100 (or a decimal between 0.0 and 1.0, which scales automatically)._

![image](https://user-images.githubusercontent.com/82056309/194149456-61f5dc94-a9b7-46bb-ace8-893f78dba861.png)

***

### Progress Base
`Expected Type: Numeric / Date`

Add a field here to display progress against a target baseline. You can use a single numeric field, or two date fields to define a progress start and end window.
* _Field must be a number or a pair of dates._

---

## 3. Baselines & Milestones

### Planned Start and End Date
`Expected Type: Date`

Add fields here to show when a task was originally planned to start and end. This draws a thin, distinct baseline bar directly beneath each actual task bar for tracking plan vs. actual.
* _Fields must be Dates or Date/Times._ 

![image](https://user-images.githubusercontent.com/82056309/194150785-f3068b9a-c679-4097-a08c-47ceb6762bd3.png)

***

### Milestones
`Expected Type: Date`

Add date fields to show milestones on tasks. You can add multiple fields to this bucket if a task has several milestone dates. Milestones display as shapes (diamonds, circles, etc.) on specific dates.
* _Fields must be Dates or Date/Times._

![image](https://user-images.githubusercontent.com/82056309/194153335-ed9393e2-211f-4869-ba1d-840dc05c2f8b.png)

***

### Milestone Details
`Expected Type: Any`

Fields mapped here are matched by position to the dates in the **Milestones** bucket. They supply the labels or tooltip descriptions for those milestones.

![image](https://github.com/Profitbase/PowerBI-visuals-Gantt/assets/82056309/018a3d0b-cbf2-4cdc-bdd5-bdf7335a97d7)

---

## 4. Connections & Dependencies

### Primary Connect To
`Expected Type: Text`

Add a task ID or task name reference here to display dependency connector lines. If one task is dependent on another, it draws a line linking the predecessor to the successor.
* _Field must be a text-based reference to the predecessor task's unique ID._

![image](https://user-images.githubusercontent.com/82056309/194154282-55f26f8c-312c-4dba-84b5-2c3e2939ab60.png)

***

### Primary Connect Type
`Expected Type: Text`

Specifies how the connector line behaves. 
* _Field must be a text string matching one of the following link codes: `FS`, `FF`, `SS`, `SF` (or their long names: `FinishStart`, `FinishFinish`, `StartStart`, `StartFinish`)._

---

## 5. Visual Customization & Tooltips

### Additional Columns
`Expected Type: Any`

Fields added here will display as extra data columns in the left table grid beside your task names.

***

### Tooltip Fields
`Expected Type: Any`

Add fields here to append extra custom data rows to the tooltip pop-up when users hover over bars in the chart.

***

### Data Labels
`Expected Type: Any`

Add fields here to display text labels directly on or next to the taskbars. If multiple fields are added, the visual separates them with a divider (e.g. `|` or `,`).

![image](https://user-images.githubusercontent.com/82056309/194156481-60e37a06-1bd1-4654-a722-3c16bfc69a9c.png)

---

## 6. Events & Conditions

### Dynamic Event
`Expected Type: Date`

Add a date field here to draw vertical event lines across the timeline dynamically based on dates in your dataset.
* _Field must be a Date or Date/Time._

***

### Dynamic Event Label
`Expected Type: Text`

Supplies the descriptive text label printed alongside each dynamic event line.

***

### Conditions
`Expected Type: Any`

Accepts values or measures to be used in conditional formatting color rules. This bucket feeds calculations to your color formatting without rendering the raw data values directly.

---

### All Buckets Overview

![image](https://github.com/Profitbase/PowerBI-visuals-Gantt/assets/82056309/b629edea-04d8-467e-b24d-007c4b129ce1)

![image](https://github.com/Profitbase/PowerBI-visuals-Gantt/assets/82056309/1b63364b-e0a9-457e-987f-0851f57c1a5d)