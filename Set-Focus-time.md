The **Focus Time** settings card in the Format pane allows you to control the default timescale scroll position when users open your report. You can configure the visual to align automatically around the current date, a specific custom date, or a calculated period relative to today.

---

## 1. Focus Period Options

### Today
The default setting. The Gantt chart will always center its timeline scroll position around the current date. It will show a short period before today and a longer period after today to give users immediate context.

![Timeline focused around today's date](https://github.com/user-attachments/assets/7b653e0d-890c-4b3f-b109-d29078caf9eb)

### Custom Date
Aligns the timeline to a specific, hardcoded date of your choice when the report opens.

![Timeline focused around a custom date](https://github.com/user-attachments/assets/9dc82659-91ac-4ae8-bb44-9de41978b047)

### Period Before/After Today
Calculates the focus time dynamically by shifting the view window forward or backward by a specific number of days relative to the current date.

![Period before/after today configuration options in the Format pane](https://github.com/user-attachments/assets/549aa1b6-684f-483f-b3f9-58bb573955e1)

![Timeline offset by number of days before/after today](https://github.com/user-attachments/assets/340b8291-ebd7-4703-adbc-4dabb2fc1fc1)

---

## 2. Default Scroll Position

### Scroll Position
Choose whether the chart scrolls to your configured Focus Time or to the start of the schedule when the report loads.

*(New in Gantt v3.1)*

Select the default scroll behavior from the **Scroll Position** dropdown:
* **Focus Time:** Scrolls the timeline to center on the date calculated by your configured Focus Period options (such as *Today* or a *Custom Date*).
* **Start of the chart:** Automatically scrolls the timeline to the start date of the first task in your schedule.

![Scroll Position dropdown setting](https://github.com/user-attachments/assets/1ce22549-13d0-40ce-94a8-d5d3f846028e)