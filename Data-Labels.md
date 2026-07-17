Data labels allow you to display important task details directly on the Gantt chart itself. This makes it easier for report viewers to understand your project schedule at a glance without needing to hover over individual bars to view tooltips.

## 1. Adding Data Labels to Your Visual

By default, data labels are not displayed on your Gantt chart. If the **Data Labels** field well is empty, your tasks will show as clean bars with no additional text.

![No data labels shown when the Data Labels field well is empty](https://user-images.githubusercontent.com/82056309/205650019-a7012ceb-3144-403b-b06f-86e0bd2a65ff.png)

To display data labels, drag the fields you want to show into the **Data Labels** field well. By default, the field name is shown alongside the value (for example, `Manager: Sara`).

![Adding a field to the Data Labels field well](https://user-images.githubusercontent.com/82056309/205650289-9ac23b02-8719-42c4-968c-219d376056d6.png)

![Tasks showing the default data labels](https://user-images.githubusercontent.com/82056309/205650369-38c9b16e-9764-45df-bf19-09606564a217.png)

---

## 2. Displaying Multiple Fields in a Label

If you want to display more than one piece of information for each task, you can add multiple fields to the **Data Labels** field well. When multiple fields are active, the visual will combine their values and separate them using a vertical bar (`|`).

![Adding multiple fields to the Data Labels field well](https://user-images.githubusercontent.com/82056309/205651016-1366c2ee-85f5-4c02-ae13-96029846ab64.png)

![Tasks showing multiple values separated by a vertical bar](https://user-images.githubusercontent.com/82056309/205650944-c52a9463-0030-4e1f-995e-6cdc8cf6b6fb.png)

---

## 3. Customizing the Style and Content of Data Labels

You can adjust how the data labels look and what content they show. In the **Format** pane, expand the **Data Labels** section to customize the following settings:

* **Data Labels (Toggle)**: Turns data labels on or off for the entire Gantt visual.
* **Alignment**: Choose where the labels are placed relative to the task bars (**Right**, **Left**, or **Center**).
* **Font Size**: Set the text size for the labels.
* **Font Color**: Set the text color.
* **Display Background**: Toggle to show a background box behind labels to improve readability.
* **Background Color**: Choose the color of the background box *(visible only when Display Background is turned On)*.
* **Transparency (%)**: Set the transparency level of the background box *(visible only when Display Background is turned On)*.
* **Show Field Names**: Toggle to show or hide the names of the fields next to the values (for example, displaying `Manager: Sara` when On, or just `Sara` when Off).
* **Show Field Prefixes**: Toggles whether Power BI's automatic aggregation prefixes (such as "First" or "Last") are shown before the field names.

![Data Labels formatting options in the Format pane](https://github.com/user-attachments/assets/14baa228-ba8e-43b9-9a76-dda52419848d)

Below is an example of customized settings, showing how adjusting alignment, font size, and enabling a background color makes the labels stand out.

![Customized Data Labels formatting settings](https://github.com/user-attachments/assets/6512e03a-00df-40fe-945b-377aa3b3694f)

![Tasks displaying styled data labels with customized formatting](https://user-images.githubusercontent.com/82056309/205652915-1912ace4-0f39-4d6a-a2be-87dcad3cae88.png)