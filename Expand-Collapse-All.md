The conditional expand and collapse feature allows you to define rules to dynamically expand or collapse specific rows in your task hierarchy. This helps you control the initial presentation of large, complex Gantt charts by automatically collapsing sections that meet certain criteria (such as tasks under a specific department or grouping) while keeping others expanded.

---

## How to Set Expansion Conditions

### Step 1: Enter Edit mode
Click the ellipsis (`...`) in the top-right corner of the visual container in Power BI and select **Edit** to open the visual's custom options menu.

### Step 2: Configure expansion rules
In the edit workspace, select the expansion configuration options to define your conditions:
1. Select the column you want to base your rule on (for example, "Grouping").
2. Set the rule condition (such as "contains" or "equals").
3. Enter the text value to match (for example, "Website").
4. Choose whether to **Expand** or **Collapse** the matching rows.

![Defining rules to collapse rows under specific conditions](https://github.com/user-attachments/assets/635b1fe5-72e2-4f28-9ac9-224afc296870)