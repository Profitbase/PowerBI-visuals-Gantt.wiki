Dynamic event markers allow you to display key milestones or timelines (such as deadlines, company holidays, project phases, or release dates) as vertical lines running across your Gantt chart. Because these event markers are driven dynamically by your dataset, they automatically adjust as your data model updates.

---

## How to Configure Dynamic Event Markers

### Step 1: Set up your source data structure
To drive event markers dynamically, structure your data model to include a table with the event dates and descriptions. These dates do not need to link directly to individual task rows, as they are drawn across the entire visual.

![Example of event markers dataset structure](https://github.com/Profitbase/PowerBI-visuals-Gantt/assets/82056309/8808aeef-8987-4b09-976c-dc17a8ce695d)

### Step 2: Add fields to the event buckets
Drag the fields you want to use from your data model into the data buckets in the **Build visual** pane:
* **Dynamic event:** Drag your date field here to define where the vertical lines are drawn on the timeline.
* **Dynamic event label:** Drag the text field containing your event descriptions here to label each vertical line.

![Dynamic event and Dynamic event label data buckets](https://github.com/Profitbase/PowerBI-visuals-Gantt/assets/82056309/100b9f64-c246-48fd-a9a5-29ea027fd602)

---

## How to Style Event Markers

### 1. Format Pane Settings
You can customize how the event marker lines and text labels look in the Format pane:
1. Select the Gantt visual.
2. Open the **Format** pane.
3. Locate the **Dynamic Events** card.

From this card, you can adjust settings like label orientation, font colors, line style, and font sizes to ensure the markers are visible and clear.

![Dynamic Events settings in the Format pane](https://github.com/user-attachments/assets/c0d4d555-5a4a-46d8-b98a-fe225f136460)

### 2. Timeline Display
Once configured, the event markers appear as vertical dashed lines across your timeline, showing the labels next to each marker.

![Dynamic event markers displayed on the Gantt timeline](https://github.com/Profitbase/PowerBI-visuals-Gantt/assets/82056309/28156677-68e7-49ba-89bf-2093b5ba5878)
