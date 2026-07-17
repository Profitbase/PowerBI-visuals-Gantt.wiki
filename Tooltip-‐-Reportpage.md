The Gantt visual supports using custom Power BI report pages as tooltips. When report consumers hover over a row in the data grid or timeline, the custom tooltip page will display, automatically filtered to the specific task they are highlighting.

---

## How to Enable Report Page Tooltips

### Step 1: Configure your custom tooltip page
Before linking the page to your Gantt chart, ensure your target report page is configured to act as a tooltip. Under the formatting options for the report page itself, navigate to **Page Information** and toggle **Allow use as tooltip** to **On**.

![Configuring page settings to allow use as tooltip](https://github.com/user-attachments/assets/a920bacf-9cf1-454c-9bad-16ea53ef3236)

### Step 2: Select the tooltip page on the Gantt visual
1. Select the Gantt visual on your report canvas.
2. In the **Format** pane, click on the **General** tab.
3. Locate and expand the **Tooltips** card.
4. Set the **Type** to **Report page** and select your custom page from the **Page** dropdown.

![Selecting report page tooltip in the General Format options](https://github.com/user-attachments/assets/e5dad180-f886-4b39-9f53-f105eb758648)

### Step 3: Hover to display the tooltip
Hover your mouse cursor over any task in the data grid or timeline. The visual will render your custom report page tooltip, showing context-specific information filtered for the selected task.

![Hovering over a task row to display a custom report page tooltip](https://github.com/user-attachments/assets/4f3a5114-010f-4973-902e-bc0be4a67a6f)
