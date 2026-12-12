# 清理低频技能（default profile 本地库）

时间：2026-12-12。依据：`~/.hermes/state.db` 的 messages 表统计 `skill_view` 调用历史（238 次、65 个不同技能名）+ 各技能 SKILL.md 的 mtime + 技能间引用关系。

# 一、清了 7 个（移入 `~/.hermes/skills/.archive/`，不是硬删）

| 技能 | 原路径 | 历史加载次数 | 建/改时间 | 理由 |
|---|---|---|---|---|
| spike | software-development/ | 0 | 2026-10-08 | 从 stock 抄来的副本，一次没加载；stock 里还有同版 |
| systematic-debugging | software-development/ | 0 | 2026-10-08 | 同上 |
| humanizer | creative/ | 0 | 2026-07-29 | 同上 |
| react-testing | 根级 | 0 | 2026-12-05 | 零加载，无技能引用 |
| disk-cleanup | 根级 | 0 | 2026-11-20 | 零加载，无引用 |
| video-production | creative/ | 1 | 2026-11-20 | 仅 1 次 |
| local-model-install | 根级 | 1 | 2026-11-20 | 仅 1 次；引用它的两个技能同时归档 |

活跃技能 37 → **30**；归档区 4 → **11**。

沿用既有归档惯例（`.archive/` 下平铺 `<name>/SKILL.md`），恢复只需 `mv .archive/<name> <原路径>`。

# 二、顺手修的既有死链（上次归档没清引用）

验归档区原名与活跃技能的引用关系时，发现四处指向已归档技能的死链：

- `document-restructure` → `evidence-check`（"Don't use for" 里那条核对数字的处置，整句删掉）
- `execute-archive` → `related_skills: ["thera-cli", "kanban-tasks"]`（两个都已归档，整行删）
- `usability-review` → `related_skills: ["thera-cli"]`（整行删）

# 三、因本次归档同步改的引用（4 个文件）

- `pi-coding-tasks`：`related_skills: [spike]` 整行删
- `document-restructure`：`related_skills: [humanizer, repo-family-push]` → `[repo-family-push]`
- `interactive-prototype-verification`：`["usability-review", "react-testing"]` → `["usability-review"]`；"Don't use for" 里 React 补测试那句删掉
- `site-visual-narrative`：`related_skills` 去掉 video-production；"Don't use for" 里对外视频分镜那句删掉

复查：11 个已归档技能名在活跃 SKILL.md 里**零残留**；`skills_list` 返回 30 个、frontmatter 全部可解析。

# 四、看着低频但没动的 3 个

- `usability-review`（1 次）：被 `design-profile-authoring`、`scope-positioning`、`site-visual-narrative`、`interactive-prototype-verification`、`document-restructure` 五个活跃技能引用，删了立刻断链
- `github-auth`（1 次）、`github-repo-management`（1 次）：被 `github-issues`、`repo-family-push`、`repo-family-lookup`、`founder-content-triage` 引用；且 stock 里已无同版实体，本地这两份是唯一正本

判据：加载次数少只说明没被独立读过，被别的技能派发的用不上这个口径。

# 五、没动的部分

- stock 包内 58 个（`~/.hermes/hermes-agent/skills`）：升级会覆盖，按既有约定只记录不动手；其中 27 个本机工具未装或用不上，另有 3 个（github-auth/issues/repo-management）在 `.bundled_manifest` 里留着旧账（实体已搬本地）
- 其它 profile 的技能库（quanttide 58、quanttide-founder 58、iguo 17、repairer 17）：不属本 profile
- 本周新建或刚大改的 4 个（quanttide-cli-release、data/design/gallery-profile-authoring）：零加载是因为刚建，不是低频

---

# 六、归档落点已改为私有仓（本轮追加）

技能归档不再留本地：`~/.hermes/skills/.archive/` 里 11 个（本轮 7 个 + 上轮遗留 4 个：evidence-check、kanban-tasks、thera-cli、webnovel-research）全部移进 `~/repos/quanttide-founder-private/data/archive/hermes/skills/`，按原相对路径落位（`software-development/`、`creative/`、根级），并在该目录 `manifest.json` 追加 11 条 entries 与一轮 rounds，`README.md` 记本轮 37 → 30 的结论。本地 `.archive/` 目录已删除——此后技能归档只落私有仓一处，恢复用 `cp -a` 回 `~/.hermes/skills/<原相对路径>`。

私有仓 `bfe2229` 已推，回读一致。归档流程同步写进 `hermes-agent-skill-authoring/references/audit-and-cleanup.md` 第 4 条（原文写的是移到本地 `.archive/`，不改会让下一轮又往本地建第二个归档区）。
