# 工作记录仪 / Work Timeline Tracker

[简体中文](#简体中文) · [English](#english)

🌐 **[在线使用 / Live Demo](https://seaout.github.io/worklog-timeline/)**

## 简体中文

### 快速开始

1. 点击上方「在线使用」，或下载 [index.html](./index.html) 后用 Chrome 或 Edge 离线打开。

2. 点击「＋ 阶段」建立分类，再点击「＋ 任务」填写名称、所属阶段、开始日期和结束日期。

3. 点击时间轴上的任务条，在下方的「任务详情」编辑日期、状态、阶段、描述和子任务。右侧「每日记录」填写当天的内容。

4. 编辑结束后点击顶部「保存 JSON」，确认浏览器已经下载文件。下次打开 HTML 时，点击「导入 JSON」选择这份文件继续使用。

> 刷新、关闭页面或新建工作区前，点击「保存 JSON」备份任务、每日记录和日历方案。

### 时间轴与任务

#### 阶段和轨道

* 阶段左侧的「⋮⋮」是排序握柄，上下拖动它可调整阶段顺序。点击小色块可更改阶段颜色，点击阶段名称可编辑或删除阶段。

* 日期不重叠的多个任务可以放在同一轨道。将任务拖到其他轨道、轨道之间或另一个阶段，可改变它的位置。出现日期重叠时会自动建立新轨道。

* 删除阶段会一并删除其中的任务。删除阶段或单个任务前，页面都会提示确认。

#### 拖动任务

| 操作 | 结果 |
| ---------- | -------------------- |
| 左右拖动任务条中部 | 起止日期一起移动，任务持续天数不变 |
| 拖动任务条左端或右端 | 只调整开始日期或结束日期，任务最短为一天 |
| 上下拖动任务条 | 更换轨道，或拖到另一阶段 |

需要精确调整日期时，可在「任务详情」直接填写起止日期。

选中任务后按 **Ctrl+C**（macOS 为 **⌘C**）复制，移动日期游标，再按 **Ctrl+V**（macOS 为 **⌘V**）粘贴。副本从游标日期开始，保持原任务的持续天数和所属阶段。原轨道可容纳时沿用原轨道，日期重叠时新建轨道。已关联的任务粘贴后，副本也归入同一个主任务。

#### 继续任务与归并

* 点击「继续任务」为已有主任务新增一段执行记录，可切换「按时间排列」或「按任务归集」。双击任务条可查看该主任务的执行记录、累计耗时和当前状态。
* 用 **Ctrl/⌘+单击** 或 **Shift+拖动时间轴空白处** 多选任务，在「任务详情」中选择「归并 / 重新归类」或「解除关联」。

#### 日期与缩放

* 「显示起点」「显示终点」可设置时间轴的可见范围，填写后点击「设定范围」。

* 拖动「缩放」滑块或点击两侧的加减按钮，可改变每天在时间轴上的宽度。按住 **Alt** 并在时间轴上滚动鼠标滚轮，会以鼠标位置为中心缩放。

* 点击或拖动顶部日期标尺可移动日期游标，也可使用「查看日期」、前后一天按钮或「今天」。

* 在时间轴空白处按住鼠标拖动，可横向浏览。右侧「每日记录」会跟随日期游标。

### 每日记录

右侧按「今日完成」「遇到的问题」「明日计划」「备注」记录内容。前三组可以逐条添加，条目自动编号。在条目末尾按 **Enter** 新增下一条，按 **Shift+Enter** 在当前条内换行，空条目按 **Backspace** 可删除。点击「载入昨日计划 → 今日完成」会把昨天非空的计划复制到今天的完成列表，并跳过今天已有的相同文本。

「当日相关任务」显示起止日期覆盖当天的任务，点击可跳转到任务详情。点击右侧按钮可折叠任务列表。

点击「每日记录」标题旁的日期信息可锁定记录日期，再点一次解除锁定。缩窄侧栏时会隐藏周期名称，保留周次和日期类型。

### 日历管理

* 在「设置 → 日历管理」中新建、复制或删除方案，设置周期起止日期、默认工作日和周次规则。
* 单击或框选日期。按 **Ctrl/⌘** 可多选，按 **Shift** 可连续选择。也可输入起止日期并点击「选中范围」，再批量设置工作日、休息日、节假日或调休上班。
* 在「颜色设置」中调整配色，点击「保存并使用」后同步到时间轴日期表头。

### 搜索与界面设置

顶部搜索框可查找阶段、任务名称和描述、子任务，以及日志条目和备注。点击结果可跳到对应任务或日期。底部和侧边的分隔条可调整任务详情与日志的大小，双击分隔条恢复默认尺寸，两栏也可以分别收起。

在「设置」中可调整语言、主题、界面颜色、界面缩放和字体大小。显示设置保存在当前浏览器。

### 保存、导入和导出

| 功能 | 用途 |
| ----------------- | -------------------------------------------------------- |
| 保存 JSON | 下载工作区备份，包含任务、每日记录、日历方案和时间轴视图 |
| 导入 JSON → 替换当前数据 | 用所选备份覆盖当前工作区，并恢复时间轴视图。替换前可先备份当前工作区 |
| 导入 JSON → 合并到当前数据 | 可一次选择多个 JSON 备份合入当前工作区，时间轴会扩展到涵盖导入的数据 |
| 导出 Markdown | 导出任务和日志的阅读版，恢复工作区请使用 JSON |

合并完成后，点击「保存 JSON」保存一份完整备份。

### 快捷键

| 快捷键 | 操作 |
| -------------------------------- | ------------------------- |
| Ctrl+S（macOS：⌘S） | 下载完整 JSON |
| Ctrl+F（macOS：⌘F） | 聚焦应用内搜索框 |
| Ctrl+C（macOS：⌘C） | 复制当前选中的任务 |
| Ctrl+V（macOS：⌘V） | 从当前日期游标粘贴任务副本，保持持续天数和所属阶段 |
| Delete | 删除当前选中的任务，先弹出确认窗口 |
| Ctrl+Z（macOS：⌘Z） | 撤销最近的内容修改 |
| Ctrl+Shift+Z 或 Ctrl+Y（macOS：⌘⇧Z） | 重做 |

更多快捷键见「设置」底部。

## English

### Quick start

1. Open the live demo above, or download [index.html](./index.html) and open it offline in Chrome or Edge. To switch languages, select **Settings → Interface language → English**.

2. Select **＋ Phase** to create a group, then **＋ Task** to enter its name, phase, start date, and end date.

3. Select a task bar to edit its dates, status, phase, description, and subtasks in **Task details**. Write entries for the selected date in the **Daily journal**.

4. Select **Save JSON** and confirm that your browser downloaded the file. Next time, open the HTML and choose **Import JSON** to continue.

> Use **Save JSON** to back up tasks, journal entries, and calendar plans before refreshing, closing the page, or starting a new workspace.

### Timeline and tasks

#### Phases and lanes

* Drag the “⋮⋮” handle to reorder phases. Select the small square to change a phase’s color, or its name to edit or delete the phase.

* Tasks with nonoverlapping dates can share a lane. Drag a task onto another lane, between lanes, or into another phase to move it. If dates overlap, the app creates a new lane.

* Deleting a phase also deletes its tasks. The page asks for confirmation before deleting a phase or task.

#### Dragging tasks

| Action | Result |
| --------------------------------------- | ---------------------------------------------------------------- |
| Drag the center of a task left or right | Move its start and end together without changing its duration |
| Drag the left or right edge | Change the start or end date |
| Drag a task up or down | Change its lane or phase |

Enter start and end dates in **Task details** for precise adjustments.

Select a task and press **Ctrl+C** (**⌘C** on macOS), move the date cursor, then press **Ctrl+V** (**⌘V** on macOS). The copy starts at the cursor and keeps the original duration and phase. If the dates overlap another task in the original lane, the copy goes into a new lane. Copies of linked tasks stay in the same parent task.

#### Continuing and grouping tasks

* Select **Continue task** to add a record to an existing parent task. Use **By time** or **By task** to switch views. Double-click a task bar to see the parent task’s records, total days, and current status.
* Use **Ctrl/⌘+click** or **Shift+drag from an empty area** to select multiple tasks. Use **Group / reassign** or **Unlink** in **Task details**.

#### Dates and zoom

* **Start** and **End** beside **＋ Task** set the visible timeline range. Enter both dates and select **Set range**. This changes the view, not task dates.

* Use the **Zoom** slider or its plus and minus buttons to change the width of each day. Hold **Alt** while scrolling over the timeline to zoom around the pointer.

* Click or drag along the date ruler to move the date cursor. You can also use **View date**, the previous/next day buttons, or **Today**.

* Drag an empty area of the timeline to scroll horizontally. The **Daily journal** follows the date cursor.

### Daily journal

The journal has **Completed today**, **Issues encountered**, **Tomorrow’s plan**, and **Notes**. The first three sections contain numbered entries. Press **Enter** to add an entry, **Shift+Enter** for a line break in the current entry, or **Backspace** in an empty entry to remove it. **Copy yesterday’s plan → completed today** copies nonempty plan entries without duplicating identical text or changing yesterday’s entries.

**Tasks on this day** lists tasks whose date ranges include the selected date. Select a task to open its details, or use the button on the right to collapse the list.

Click the date information beside **Daily journal** to lock the journal date. Click it again to unlock. In a narrow sidebar, the week and day type remain visible while the period name is hidden.

### Calendar management

* Under **Settings → Calendar management**, create, duplicate, or delete plans and set period dates, default workdays, and week numbering.
* Click or drag to select dates. Hold **Ctrl/⌘** to add dates or **Shift** to select a range. You can also enter dates and choose **Select range**. Apply a workday, rest day, holiday, or make-up workday to the selection.
* Adjust the palette under **Calendar colors**, then select **Save and use** to apply it to the timeline date header.

### Search, appearance, and language

Search the phase and task names, descriptions, subtasks, journal entries, and notes from the top bar. Select a result to open its task or date. Drag the horizontal and vertical dividers to resize the details and journal panels. Double-click a divider to restore its default size.

Use **Settings** to change the language, theme, interface colors, UI scale, or font size. Display preferences are saved in the current browser.

### Save, import, and export

| Action | Purpose |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Save JSON | Download a workspace backup containing tasks, journal entries, calendar plans, and the timeline view |
| Import JSON → Replace current data | Open a backup and restore its timeline view. Save the current workspace first if needed. |
| Import JSON → Merge into current data | Combine one or more backups and expand the visible range to include the current range, all imported ranges, and actual task and journal dates |
| Export Markdown | Download tasks and journal entries for reading. Use JSON to restore a workspace. |

After a merge, use **Save JSON** to download a complete backup.

### Keyboard shortcuts

| Shortcut | Action |
| ----------------------------------- | -------------------------------------------------------------------------- |
| Ctrl+S (macOS: ⌘S) | Download the complete JSON |
| Ctrl+F (macOS: ⌘F) | Focus the app’s search box |
| Ctrl+C (macOS: ⌘C) | Copy the selected task |
| Ctrl+V (macOS: ⌘V) | Paste a task starting at the date cursor, retaining its duration and phase |
| Delete | Delete the selected task after confirmation |
| Ctrl+Z (macOS: ⌘Z) | Undo the latest content change |
| Ctrl+Shift+Z or Ctrl+Y (macOS: ⌘⇧Z) | Redo |

More shortcuts are listed at the bottom of **Settings**.
