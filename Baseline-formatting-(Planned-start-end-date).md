Adding date fields to the **Planned Start Date** and **Planned End Date** data buckets adds a baseline to your tasks, allowing you to compare your original project schedule against actual progress.

![Planned Start and End Date data buckets](https://github.com/Profitbase/PowerBI-visuals-Gantt/assets/82056309/f21bbd71-6433-48a3-bd22-aa4f5693f42a)

---

## 1. Baseline Features and Requirements

### Thinner Bar Display
The baseline is illustrated as a thinner bar (defaulting to an orange-brown shade) drawn directly **underneath** each actual taskbar so you can see schedule differences at a glance.

![Baseline bar shown underneath the taskbar](https://github.com/Profitbase/PowerBI-visuals-Gantt/assets/82056309/95c11c57-f387-4ea9-b4b7-53f9e132f35d)

### Requires Both Fields
Baseline bars will only appear on the timeline if **both** the *Planned Start Date* and *Planned End Date* buckets are filled. If either is left empty, the baseline bar will not display.

### Baseline Tooltips
Hovering your mouse cursor over a baseline bar in the chart displays a tooltip showing the task's planned start date, finish date, and duration.

### Child Tasks Only
Baselines are shown only on individual task rows. They do not summarize or combine into parent grouping rows.

---

## 2. Formatting Options

Under the **Baselines** card in the Format pane, you have the following controls to style your baselines:

![Format pane options for Baselines](https://github.com/Profitbase/PowerBI-visuals-Gantt/assets/82056309/d980d651-2ee3-4c60-9edc-463840f379e8)

### Fill Color
Sets the interior color of the baseline bar. If not set, it defaults to the standard orange-brown shade.

### Border Color
Sets the color of the thin outline around the baseline bar to help it stand out against the background and actual taskbars.

### Reset to Default
Instantly clears all custom colors in this card and restores the default styling.