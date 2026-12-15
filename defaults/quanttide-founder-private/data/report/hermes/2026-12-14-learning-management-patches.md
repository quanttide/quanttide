# 学习管理档案：补「加分」与「班委周会」两段

日期：2026-12-14
落点：`domains/quanttide-consult/data/profile/learning-management/`

## 做了什么

按用户给的两段补丁原文嵌入，未改写措辞，只做了两处版式归一：小节标题用粗体行（`**加分**` / `**班委周会**`）而不是 `##`，避免在四段体例外多出一个标题级；原补丁的 `•` 项目符改成仓内通用的 `-`。

- `engage.md` 处方：插在作业循环五步之后、「两个支撑挂在循环上」之前（用户给的锚点是「处方 engage 在班作业循环之后」，按字面取此位；若要挪到处方末尾，一个词即可）。
- `offboard.md` 处方：插在三条出口规则之后、`## 反馈` 之前。
- `CHANGELOG.md`：`[Unreleased]` 下新增一条 Changed，记两段补丁与两处未动的口径。

## 未动的口径（用户明确要求）

- 事实源分层：课堂与课程云为主，其次 GitHub，再其次飞书，日常通知群公告置顶——原文两句（`index.md`、`onboard.md`）逐字保留，全文无「单一事实源」字样。
- 「总结归班助」：`index.md` 与 `engage.md` 两处原句未动；新补丁二用「班助做总结并回流」「班助整理」，与之同口径。

## 验收实测

```
四段齐全（^## 困境|原因|处方|反馈）：五篇各 4，且总标题数也是 4（无多余标题）
grep 单一事实源/单一源：无
grep 总结归班助：index.md、engage.md 各 1；补丁二另写「班助做总结」「班助整理」
分层事实源原句：index.md、onboard.md 各 1，未改
```

远端回读（`git show origin/main:<path>`）：engage 含「第二个人经手」、offboard 含「班委周会」、五篇四段各 4、`单一事实源` 0、CHANGELOG 只有一个 `[Unreleased]`。

## 三层推送

| 层 | 仓 | 提交 | 远端 SHA == HEAD |
|---|---|---|---|
| 子模块 | quanttide-profile-of-consulting-management | `5e0a858` | 是 |
| 父仓 | quanttide-consult | `12da29e` | 是 |
| 根仓 | quanttide | `f8595d75` | 是 |

根仓 `git status --short` 条数动手前后均为 9，只装了 `domains/quanttide-consult` 一条。

## 留给用户的一处口径张力

补丁二第 5 条把「准入、晋升、清退」列为上交创始人的边界个案举例，而 `index.md` 反馈节的判据是「准入、晋升、清退、付费区别是否还要逐个问创始人——要问，就是还没写明白」。两者可自洽（成文规则内的不问、规则外的个案才上交），但举例正好压在那条判据点名的三件事上，读者可能读成矛盾。已按原文嵌入，未代改。

## 非本次路径的自检条目（未动，属其它会话）

`qtfounder git submodule check --pushed` 在父仓报 `data/journal` 未推送 1 个提交；根仓报 13 个子模块有问题（quanttide-auth、quanttide-data、quanttide-docs、quanttide-media、quanttide-operation 等）。均不在本次改动路径上，按仓族规矩不代推。
