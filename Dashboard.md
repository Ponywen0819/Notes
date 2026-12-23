---
cssclasses: dashboard
---

# Dashboard

> [!tip]- 用法
> - **工作卡片**：`Tasks/` 一份工作一筆卡片（最小單位，模板 `Templates/Task`），拖曳卡片會自動改 frontmatter 的 `status`
> - **層級**：`project`＝專案（如 Industrial-Claw）、`group`＝分組（如 pipeline 名）；「📊 專案進度」表按這兩欄 rollup
> - **視圖切換**：看板工具列左边的下拉選單可切換 **Due List**（未完成、照到期日排）／ **Overdue**（即時过滤出已過期任务）
> - **日常捕捉**：Cmd+P →「開啟今天的每日筆記」，在 `## Tasks` 區寫 `- [ ]`，有期限就加 📅 到期日（如 `📅 2026-12-27`）
> - **排版**：阅读模式（reading view）下是网格版面；Cmd+E 切回编辑模式则是普通文档流
> - **專案視覺**：卡片與表格的 icon＋顏色由 `Tasks.base` 的 `pbadge` 公式定義（Lucide inline SVG + 顏色，同一行）；新增專案就在公式加一段 if
> - **日曆**：默认收齐在看板区块**右缘细条**，点细条展开；拖面板**右下角**可调宽；拖卡片到别天＝改到期日，双击空白日子＝建任务笔记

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
> > [!side]- 📅🌳 側欄
> > ```dataviewjs
> > setTimeout(() => {
> >   const side = document.querySelector('.callout[data-callout="side"]');
> >   if (!side) return;
> >   const content = side.querySelector('.callout-content');
> >   if (!content) return;
> >   if (!content.querySelector('.side-tabs')) {
> >     const tabs = document.createElement('div');
> >     tabs.className = 'side-tabs';
> >     const mk = (label, tab) => {
> >       const b = document.createElement('button');
> >       b.textContent = label;
> >       b.className = 'side-tab-btn';
> >       b.setAttribute('data-for', tab);
> >       b.addEventListener('click', () => { side.dataset.tab = tab; try { localStorage.setItem('dashboard-side-tab', tab); } catch (e) {} });
> >       return b;
> >     };
> >     tabs.appendChild(mk('📅 日曆', 'cal'));
> >     tabs.appendChild(mk('🌳 任務樹', 'tree'));
> >     content.insertBefore(tabs, content.firstChild);
> >   }
> >   let saved = 'tree';
> >   try { saved = localStorage.getItem('dashboard-side-tab') || 'tree'; } catch (e) {}
> >   side.dataset.tab = saved;
> > }, 0);
> > ```
> > ![[Tasks.base#Calendar]]
> > ```dataviewjs
> > const files = dv.app.vault.getMarkdownFiles().filter(f => f.path.startsWith("Tasks/"));
> > const fmOf = f => (dv.app.metadataCache.getFileCache(f)?.frontmatter) || {};
> > const resolveParent = (v, from) => {
> >   if (!v) return null;
> >   if (typeof v === "object" && v.path) return v.path;
> >   const s = String(v).trim().replace(/^\[\[|\]\]$/g, "");
> >   const dest = dv.app.metadataCache.getFirstLinkpathDest(s, from.path);
> >   return dest ? dest.path : null;
> > };
> > const pathSet = new Set(files.map(f => f.path));
> > const children = new Map();
> > const roots = [];
> > for (const f of files) {
> >   const pp = resolveParent(fmOf(f).parent, f);
> >   if (pp && pathSet.has(pp)) {
> >     if (!children.has(pp)) children.set(pp, []);
> >     children.get(pp).push(f);
> >   } else { roots.push(f); }
> > }
> > const ico = f => { const s = String(fmOf(f).status || "todo").toLowerCase(); return s === "done" ? "✓" : (s.includes("progress") ? "◐" : "○"); };
> > const lines = [];
> > const render = (f, d) => {
> >   const fm = fmOf(f);
> >   const ind = "  ".repeat(d);
> >   if (children.has(f.path)) {
> >     lines.push(ind + "- 📁 **[[" + f.basename + "]]**（" + (fm.status || "") + "）");
> >   } else {
> >     lines.push(ind + "- " + ico(f) + " [[" + f.basename + "]]");
> >   }
> >   (children.get(f.path) || []).slice().sort((a, b) => a.basename.localeCompare(b.basename)).forEach(k => render(k, d + 1));
> > };
> > const byProject = new Map();
> > for (const r of roots) { const p = fmOf(r).project || "（未指定專案）"; if (!byProject.has(p)) byProject.set(p, []); byProject.get(p).push(r); }
> > for (const [proj, rs] of [...byProject.entries()].sort((a, b) => a[0].localeCompare(b[0]))) {
> >   lines.push("- 🗂 **" + proj + "**");
> >   rs.slice().sort((a, b) => a.basename.localeCompare(b.basename)).forEach(r => render(r, 1));
> > }
> > dv.paragraph(lines.join("\n"));
> > ```

> [!info] 📊 專案進度
> ```dataviewjs
> const files = dv.app.vault.getMarkdownFiles().filter(f => f.path.startsWith("Tasks/"));
>
> // ── Phase 0: 自動判定容器/叶子——被當 parent 指向的是容器，寫进 container 欄位 ──
> // kanban view 用 container != true 过滤掉容器，只摆叶子（可执行任务）
> const parentPaths = new Set();
> const resolveParent = (v, from) => {
>   if (!v) return null;
>   if (typeof v === "object" && v.path) return v.path;
>   const s = String(v).trim().replace(/^\[\[|\]\]$/g, "");
>   const dest = dv.app.metadataCache.getFirstLinkpathDest(s, from.path);
>   return dest ? dest.path : null;
> };
> for (const f of files) {
>   const fm = dv.app.metadataCache.getFileCache(f)?.frontmatter || {};
>   const pp = resolveParent(fm.parent, f);
>   if (pp) parentPaths.add(pp);
> }
> for (const f of files) {
>   const fm = dv.app.metadataCache.getFileCache(f)?.frontmatter || {};
>   const want = parentPaths.has(f.path);
>   if (fm.container !== want) {
>     try { await dv.app.fileManager.processFrontMatter(f, (front) => { front.container = want; }); } catch (e) {}
>   }
> }
>
> // ── Phase 1: 專案進度表 ──
> const stats = new Map();
> for (const f of files) {
>   if (parentPaths.has(f.path)) continue;  // 容器（有子卡）不計為工作
>   const fm = dv.app.metadataCache.getFileCache(f)?.frontmatter || {};
>   const proj = fm.project || "（未指定專案）";
>   const group = fm.group || "";
>   const status = String(fm.status || "todo").toLowerCase();
>   if (!stats.has(proj)) stats.set(proj, { todo: 0, inprog: 0, done: 0, groups: new Set(), upd: 0 });
>   const s = stats.get(proj);
>   if (status === "done") s.done++;
>   else if (status.includes("progress")) s.inprog++;
>   else s.todo++;
>   if (group) s.groups.add(group);
>   s.upd = Math.max(s.upd, f.stat.mtime);
> }
> const rows = [...stats.entries()].map(([p, s]) => {
>   const total = s.todo + s.inprog + s.done;
>   const d = new Date(s.upd);
>   const upd = s.upd ? d.getFullYear() + "-" + String(d.getMonth() + 1).padStart(2, "0") + "-" + String(d.getDate()).padStart(2, "0") : "—";
>   return [p, s.todo, s.inprog, s.done, total, s.groups.size ? [...s.groups].join("、") : "—", upd];
> });
> rows.sort((a, b) => (b[2] + b[1]) - (a[2] + a[1]) || b[4] - a[4]);
> dv.table(["專案", "待辦", "進行中", "已完成", "任務", "分組", "最近更新"], rows);
> ```
