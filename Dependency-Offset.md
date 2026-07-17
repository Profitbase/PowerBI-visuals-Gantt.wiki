The **Dependency Offset** setting automatically schedules dependent tasks on your timeline based on their predecessor relationships. When enabled, it dynamically shifts the start dates of successor tasks to align with the schedule of their predecessor tasks.

---

## 1. How Dependency Offset Works

To illustrate this feature, consider two tasks with a **Finish-to-Start (FS)** dependency, meaning the first task must finish before the second task can start.

### Offset Disabled (Off)
When Dependency Offset is turned off, dependent tasks remain at their originally scheduled start dates in your dataset, regardless of when their predecessor tasks actually finish. This can result in gaps or overlaps on your timeline.

![Task schedule with Dependency Offset disabled](https://github.com/user-attachments/assets/4c8fba6a-e659-4442-9d9e-5ec3c0b1ec50)

### Offset Enabled (On)
When you turn Dependency Offset on, the visual automatically shifts the start date of the successor task to align directly with the end date of its predecessor task, ensuring a continuous schedule.

![Task schedule automatically shifted with Dependency Offset enabled](https://github.com/user-attachments/assets/88f6896a-40c7-4ab1-bda7-3a0db89b1a72)

---

## 2. Formatting Options

### Dependency Offset Toggle
You can enable or disable this scheduling behavior in the Format pane:
1. Select the Gantt visual.
2. Open the **Format** pane.
3. Locate the **Dependency offset** card and switch the toggle **On** or **Off** (default is Off).
