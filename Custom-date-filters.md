Custom date filters let you add predefined date ranges or shortcuts to the top of your Gantt visual. This allows report viewers to quickly jump to specific milestones or zoom the timeline into important project phases with a single click.

---

## 1. Custom Date Filter Types

You can configure three different types of date filters in **Edit Mode**:

![Custom Date Filter Types](https://github.com/user-attachments/assets/256550d8-f560-4445-8d15-aa9ab94b0836)

### Specific Date
Jumps the timeline scroll position directly to a single, chosen date.
* *Example:* Jump to `Jan 1st 2025` to inspect the project at the start of the year.

![Specific Date Setup](https://github.com/user-attachments/assets/54eec405-900b-4fe9-85c4-62cd4cece20c)

### Date Range
Filters the timeline to show only the tasks that occur between two fixed dates.
* *Example:* Display only tasks falling within `Q1` (from `01/01/2025` to `31/03/2025`).

![Date Range Setup](https://github.com/user-attachments/assets/a3607292-956b-4083-896a-0a8253826276)

### Dynamic Date Range (Relative Dates)
Creates a moving filter range based on a reference date (such as Today, the start of the current week, the start of the current month, or the start of the current year).
* *Example:* Show a window of the `Next 75 days` from `Today`. As time moves forward, the filter window moves with it automatically.

![Dynamic Date Range Setup](https://github.com/user-attachments/assets/f51c2ac3-83d2-40ea-bbf5-0f976e89bcfa)

---

## 2. Enabling Custom Filters

Once you have created your custom filters in Edit Mode, you need to toggle them on to display them on the report canvas:
1. Select the Gantt visual and open the Power BI **Format Pane** on the right.
2. Expand the **Custom Filters** card.
3. Switch the **Show Custom Filters** toggle to **On**.

![Show Custom Filters Toggle](https://github.com/user-attachments/assets/8165f52f-cde5-445e-a36e-2affdc4298dc)

---

## 3. How Report Viewers Use Custom Filters

When enabled, a **Select Custom Filter** dropdown appears in the visual's top toolbar:

![Custom Filter Toolbar Dropdown](https://github.com/user-attachments/assets/41320b2b-ce5f-4693-80b7-064be21dfbd5)

Report viewers can click this dropdown to select any of your predefined filters. The timeline will instantly adjust to display the selected date window:

![Custom Filter Selection](https://github.com/user-attachments/assets/477cdc15-4ec0-443e-911f-91d0a59833ab)

* **To clear the filter** and return to the default view, viewers can simply click the **X** icon next to the dropdown menu.