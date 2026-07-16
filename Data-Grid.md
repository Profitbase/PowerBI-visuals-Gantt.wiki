The **Data Grid** formatting card allows you to style the left panel of your Gantt visual. You can set custom background colors for each level of your task hierarchy, customize the column headers, format text styles for parent and child rows, and display row totals.

---

## 1. Hierarchy Level Background Colors

You can set a different background color for each level of your task hierarchy. The visual automatically detects how many fields you have dragged into the **Tasks and Hierarchy** bucket and creates a matching color picker for each one:

![Data Grid Background Color Pickers](https://user-images.githubusercontent.com/82056309/194162112-7eced5af-12f7-41b1-9aed-81c40fb9c991.png)

For example, if you have three fields under **Tasks and Hierarchy**:

![Tasks and Hierarchy Bucket](https://user-images.githubusercontent.com/82056309/194162220-dcc67ad4-23bb-43a8-88c9-7cbc4895b458.png)

The background colors you pick will apply in order from the top-level parent rows down to the lowest subtasks:

![Data Grid Background Colors Applied](https://user-images.githubusercontent.com/82056309/194162395-54555ff4-9fd7-4614-a692-b9d6002a1eb2.png)

---

## 2. Formatting the Header Row

You can customize the appearance of the column header row at the top of the data grid using three settings:
* **Header Background Color**: Fills the background of the header bar.
* **Header Font Color**: Sets the color of the column title text.
* **Header Font Size**: Adjusts the title text size.

![Header Styling Options](https://user-images.githubusercontent.com/82056309/194163078-54d32f6e-91db-4b6c-9af3-c2f87aa5b8c6.png)

This allows you to create high-contrast headers to separate column titles from your task rows:

![Formatted Header Row](https://user-images.githubusercontent.com/82056309/194163447-d1e20e24-9549-4d8e-9cda-3385a8396b21.png)

---

## 3. Node Customization (Parent vs. Child Rows)

You can apply separate text styles for parent rows (which contain subtasks) and leaf rows (the lowest level tasks with no children). 

To do this, select either **Root Node** (parents) or **Child Node** (leaves) from the customization dropdown to reveal their formatting options:

### Root Node (Parent Rows)
Selecting **Root node** lets you customize:
* Font Color, Font Size, and Font Style (Default, Bold, Italic, Underline) for all parent rows.
* **Expanded Node Background Color**: The background fill color of a parent row *only* when it is expanded.
* **Expanded Node Font Color**: The text color of a parent row *only* when it is expanded.

![Root Node Settings](https://user-images.githubusercontent.com/82056309/196695823-c464272c-8c79-43d8-ba9d-a845899c4eab.png)

When applied, parent text styles (e.g. bold teal text) stand out:

![Root Node Formatting Applied](https://user-images.githubusercontent.com/82056309/196695877-3291eade-5f9b-4c56-adf3-8c8afc5117b5.png)

You can also make expanded parent rows use a distinct background color (like grey) so open sections of your project are easier to spot:

![Expanded Parent Row Background Applied](https://user-images.githubusercontent.com/82056309/196697160-a00318f3-b189-4286-9168-9e7df993dfa0.png)

![Expanded Node Background Settings](https://user-images.githubusercontent.com/82056309/196697220-3453ab1c-ffdf-4074-859c-81f91b421e52.png)

### Child Node (Lowest-Level Task Rows)
Selecting **Child node** allows you to set the Font Color, Font Size, and Font Style (Default, Bold, Italic, Underline) specifically for your lowest-level tasks:

![Child Node Settings](https://user-images.githubusercontent.com/82056309/196704653-92ef9c6b-538f-4f43-8f67-b0427d6bb769.png)

For example, you can set child tasks to render with underlined text:

![Child Node Formatting Applied](https://user-images.githubusercontent.com/82056309/196704730-50591980-3cdf-44c6-942c-2714ee33aed8.png)

---

## 4. Show Row Totals

*(New in Gantt v3.x)*

The **Show Row Totals** toggle adds aggregate/summary values to parent rows in numeric columns. 
* **When turned Off (default)**: Parent rows will not show numeric summaries in the grid.
* **When turned On**: Parent rows automatically show the sum or roll-up values of all their children for numeric columns.