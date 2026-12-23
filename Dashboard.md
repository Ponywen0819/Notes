---
cssclasses: dashboard
---

# Dashboard

> [!tip]- 用法
> - **看板卡片**：`Tasks/` 資料夾一任務一筆記（模板 `Templates/Task`），拖曳卡片會自動改 frontmatter 的 `status`
> - **視圖切換**：看板工具列左边的下拉選單可切換 **Due List**（未完成、照到期日排）／ **Overdue**（即時过滤出已過期任务）
> - **日常捕捉**：Cmd+P →「開啟今天的每日筆記」，在 `## Tasks` 區寫 `- [ ]`，有期限就加 📅 到期日（如 `📅 2026-12-27`）
> - **排版**：阅读模式（reading view）下是网格版面；Cmd+E 切回编辑模式则是普通文档流
> - **專案視覺**：卡片與表格的 icon＋顏色由 `Tasks.base` 的 `pbadge` 公式定義（Lucide inline SVG + 顏色，同一行）；新增專案就在公式加一段 if
> - **日曆**：默认收齐在看板区块**右缘细条**，点细条展开；拖面板**右下角**可调宽；拖卡片到别天＝改到期日，双击空白日子＝建任务笔记
> - **子任務**：任務筆記的 `## 子任務` 區一行一個 `- [ ]`，未完成的会自動彙整到下面「📋 子任務」區

> [!todo]+ ⏰ 今日與過期
> ```tasks
> not done
> due before tomorrow
> sort by due
> ```

> [!note]+ 📥 Daily 捕捉箱
> ```tasks
> not done
> path includes Daily
> ```

> [!example]+ 🗂 任務看板
> ![[Tasks.base#Kanban]]
>
> > [!calendar]- 📅 日曆
> > ![[Tasks.base#Calendar]]

> [!subtask]+ 📋 子任務
> ```tasks
> not done
> path includes Tasks
> ```
