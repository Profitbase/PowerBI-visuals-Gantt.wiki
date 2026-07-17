To build a Gantt chart in Power BI, you assign fields from your dataset to specific data buckets in the **Build visual** pane. This guide provides an overview of each data bucket, what type of data it expects, and how it impacts the layout and features of your chart.

| Category | Data Bucket | Recommended Data Type | Required? | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **1. Core Fields** | [Tasks and Hierarchy](#tasks-and-hierarchy) | Text / Category | **Yes** | Defines row names and collapsible parent-child groupings |
| | [Start Date](#start-date) | Date / Time | **Yes** | Sets the beginning (left edge) of the taskbar |
| | [End Date](#end-date) | Date / Time | **Optional** | Sets the end (right edge) of the taskbar (requires Duration if empty) |
| | [Duration](#duration) | Number / Integer | **Optional** | Defines task length (requires End Date if empty) |
| **2. Progress Tracking** | [Progress](#progress) | Number (0 to 1) | No | Draws progress completion fill inside the taskbars |
| | [Progress Base](#progress-base) | Number / Date | No | Defines baseline comparison values for progress percentages |
| **3. Baselines & Milestones** | [Planned Start and End Date](#planned-start-and-end-date) | Date / Time | No | Draws thin orange baseline bars under taskbars for plan vs. actual |
| | [Milestones](#milestones) | Date / Time | No | Places milestone shapes (diamonds, circles) on specific dates |
| | [Milestone Details](#milestone-details) | Text / Value | No | Supplies labels and tooltip text for milestones |
| **4. Connections & Dependencies** | [Primary Connect To](#primary-connect-to) | Text (Task ID) | No | Draws dependency connector lines from predecessor tasks |
| | [Primary Connect Type](#primary-connect-type) | Text (FS, SS, etc.) | No | Sets the relationship type of the dependency connector line |
| **5. Visual Customization & Tooltips** | [Additional Columns](#additional-columns) | Any | No | Renders extra columns in the data grid beside task names |
| | [Tooltip Fields](#tooltip-fields) | Any | No | Appends custom fields to the task hover tooltips |
| | [Data Labels](#data-labels) | Any | No | Displays fields as text annotations on or next to the taskbars |
| **6. Events & Conditions** | [Dynamic Event](#dynamic-event) | Date / Time | No | Places dynamic vertical event lines across the timeline |
| | [Dynamic Event Label](#dynamic-event-label) | Text | No | Captions the dynamic vertical event lines |
| | [Conditions](#conditions) | Any | No | Supplies values to conditional formatting rules |

---

## 1. Core Fields

These fields are the minimum setup required to render rows and taskbars on your timeline.

### Tasks and Hierarchy
* **Suggested Data Type:** Text or Category

Add a text field here to display names in the first column of the data grid. Dragging multiple fields into this bucket automatically creates a collapsible hierarchy of grouped tasks (for example, grouping by *Phase* and then by *Task*).

### Start Date
* **Suggested Data Type:** Date or Date/Time

This field defines the beginning point of each taskbar on the timeline.

### End Date
* **Suggested Data Type:** Date or Date/Time

This field defines the ending point of the taskbar. If you leave this empty, the task will be represented as a milestone shape (such as a dot) on its start date, unless you provide a **Duration**.

### Duration
* **Suggested Data Type:** Number

An alternative to using an *End Date*. If your task starts at the *Start Date* and lasts for a set length of time (such as 2 weeks), place the duration field here. You can configure the duration unit (ranging from seconds to years) in the Formatting pane.

![Duration configuration example](https://user-images.githubusercontent.com/82056309/194148283-58e13a4b-c9f6-4fca-991f-3e4c678272e5.png)

---

## 2. Progress Tracking

### Progress
* **Suggested Data Type:** Number (between `0` and `1`)

Add a field here to display progress completion fills directly inside the taskbars. For example, a value of `0.5` represents a 50% completed task.

![Progress tracking bar fill](https://user-images.githubusercontent.com/82056309/194149456-61f5dc94-a9b7-46bb-ace8-893f78dba861.png)

### Progress Base
* **Suggested Data Type:** Number or Date

Add a field here to display progress against a target baseline. You can use a single numeric field, or two date fields to define a progress start and end window.

---

## 3. Baselines & Milestones

### Planned Start and End Date
* **Suggested Data Type:** Date or Date/Time

Add fields here to show when a task was originally scheduled to start and end. This draws a thin, distinct baseline bar directly beneath each actual taskbar, making it easy to track plan vs. actual performance.

![Planned versus actual timeline bars](https://user-images.githubusercontent.com/82056309/194150785-f3068b9a-c679-4097-a08c-47ceb6762bd3.png)

### Milestones
* **Suggested Data Type:** Date or Date/Time

Add date fields to show milestones on tasks. You can add multiple fields to this bucket if a task has several key dates. Milestones display as distinct shapes (such as diamonds or circles) on specific dates.

![Milestone icons on timeline](https://user-images.githubusercontent.com/82056309/194153335-ed9393e2-211f-4869-ba1d-840dc05c2f8b.png)

### Milestone Details
* **Suggested Data Type:** Any

Fields placed here are matched by position to the dates in the **Milestones** bucket. They supply the labels or hover tooltip descriptions for those milestones.

![Milestone labels and details example](https://github.com/Profitbase/PowerBI-visuals-Gantt/assets/82056309/018a3d0b-cbf2-4cdc-bdd5-bdf7335a97d7)

---

## 4. Connections & Dependencies

### Primary Connect To
* **Suggested Data Type:** Text (Task ID)

Add a task ID or task name reference here to display dependency connector lines. If one task is dependent on another, a line will draw linking the predecessor task to the successor task.
* *Note: The field must reference the predecessor task's unique ID.*

![Task dependency lines](https://user-images.githubusercontent.com/82056309/194154282-55f26f8c-312c-4dba-84b5-2c3e2939ab60.png)

### Primary Connect Type
* **Suggested Data Type:** Text

Specifies the type of relationship and how the connector line behaves. 
* *Note: The field must match one of the link codes: `FS` (Finish-to-Start), `FF` (Finish-to-Finish), `SS` (Start-to-Start), `SF` (Start-to-Finish), or their corresponding long names.*

---

## 5. Visual Customization & Tooltips

### Additional Columns
* **Suggested Data Type:** Any

Fields added here will display as extra columns in the data grid on the left side, right next to your task names.

### Tooltip Fields
* **Suggested Data Type:** Any

Add fields here to include custom data in the popup tooltip that appears when users hover over bars on the chart.

### Data Labels
* **Suggested Data Type:** Any

Add fields here to display text labels directly on or next to the taskbars. If multiple fields are added, the visual separates them with a divider (such as `|` or `,`).

![Data labels on timeline bars](https://user-images.githubusercontent.com/82056309/194156481-60e37a06-1bd1-4654-a722-3c16bfc69a9c.png)

---

## 6. Events & Conditions

### Dynamic Event
* **Suggested Data Type:** Date or Date/Time

Add a date field here to draw vertical event lines across the timeline dynamically based on dates in your dataset.

### Dynamic Event Label
* **Suggested Data Type:** Text

Provides the descriptive text label printed alongside each dynamic event line.

### Conditions
* **Suggested Data Type:** Any

Accepts fields or measures to be used in conditional formatting rules (e.g., custom color rules). This bucket feeds calculations to your color formatting without showing the raw data values directly on the chart.