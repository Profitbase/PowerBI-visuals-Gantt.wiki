The **Duration** settings card in the Format pane allows report authors to control how task duration values are computed, aggregated, and displayed across the Gantt grid and timeline.

If you map a numerical field in the **Duration** data bucket (instead of or alongside an *End Date*), the visual uses these settings to calculate your timeline taskbars.

![Duration data bucket in the Build visual pane](https://github.com/Profitbase/PowerBI-visuals-Gantt/assets/82056309/0a4ae5dc-43b3-4c4c-ad99-a3eea74a35f9)

---

## Duration Options

You can customize your duration layout and arithmetic under the **Duration** card in the Format pane.

![Duration settings in the Format pane](https://github.com/user-attachments/assets/6d2d8b2d-f7a6-41f0-8140-25e520ac6643)

### Include Last Day
Toggle this switch to **On** to include the final date as a full day in duration math.
* **Off (Default):** A task starting on Monday and ending on Friday is calculated as **4 days**.
* **On:** A task starting on Monday and ending on Friday is calculated as **5 days** (treating the end date as a full working day).

### Unit
Select the timescale unit used to calculate and display task lengths. Available units include:
* *Seconds*
* *Minutes*
* *Hours*
* *Days*
* *Weeks*
* *Months*
* *Years*

### Calculation method (_available from v3.2_)
Choose how duration is calculated and aggregated for parent (group) rows:
* **Start to End:** Calculates parent row duration as the simple chronological span from the earliest child task's start date to the latest child task's end date.
* **Sum of children:** Aggregates parent duration as the mathematical sum of the duration values of all its direct child tasks. This is useful for tracking total person-hours or total effort spent across multiple parallel tasks.

### Exclude blanks (_available from v3.2_)
Toggle this switch to **On** to ignore tasks with empty or null duration values when aggregating parent row durations (especially when using the *Sum of children* calculation method).
