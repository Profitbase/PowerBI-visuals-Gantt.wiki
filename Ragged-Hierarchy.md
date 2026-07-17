If your task hierarchy contains missing intermediate levels (for example, a project where some tasks do not belong to sub-phases), the Gantt chart might render these as blank rows. The **Ragged Hierarchy** settings card allows you to automatically clean up your grid by hiding these empty rows.

---

## Ragged Hierarchy Options

### Hide Blank
Toggle this setting to display or hide empty grouping levels in your data grid.

* **Off (Blank Rows Displayed):** By default, Power BI displays empty rows for any missing parent levels in your hierarchy, which can make the chart look disconnected.
  
  ![Hierarchical grid displaying blank intermediate parent rows](https://github.com/Profitbase/PowerBI-visuals-Gantt/assets/82056309/5c219b12-2fa3-430d-88ac-3ef73a6332c7)

* **On (Blank Rows Hidden):** Enabling this option automatically collapses the blank spaces, showing the underlying child tasks directly under their nearest active parent level.

  ![Hierarchical grid with blank rows hidden](https://github.com/Profitbase/PowerBI-visuals-Gantt/assets/82056309/90bf2734-f3c6-46a8-b36a-303d4f6f5294)

To activate this setting, open the **Format** pane, expand the **Ragged hierarchy** card, and toggle the **Hide blank** switch to **On**.

![Ragged hierarchy Hide Blank settings card in the Format pane](https://github.com/Profitbase/PowerBI-visuals-Gantt/assets/82056309/61eabedb-ce28-4ab1-a769-c3213b61a46a)
