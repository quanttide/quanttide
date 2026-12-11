# qtfounder asset maintain 设计缺陷审视 + qtcloud-asset maintain 设计约束

审视对象：`apps/qtfounder/src/cli/src/asset/maintain.rs`（545 行，含测试）、`contract.rs`（397 行）、`default-contract.toml`、`core/contract.rs`（契约三层查找）。
实测环境：2026-12-11，+08 时区，仓族 `~/repos/quanttide`。

---

# 一、会错搬或丢数据的缺陷（云端移植前必须处理）

## 1. 「当天」按 UTC 判，+08 用户凌晨写的当天日志会被立刻搬走
`today()` 注释写「今天的日期，`YYYY-MM-DD`（UTC）」，实现是 `secs / 86_400` 过 `civil_from_days`，无时区参数、无 `--today` 覆盖（`plan_on` 只在测试里注入口子）。
后果：北京 00:00–07:59 区间 UTC 仍是前一天。用户 12-12 凌晨 3 点写 `default/journal/2026-12-12.md`，跑一次 maintain，`today()` 返回 `2026-12-11`，该文件被判「不是今天」直接搬进 `data/journal/default/`；用户随后继续往这份还没写完的日志里追加，就有了「已搬的半天」与「新写的半天」两份分叉。
同机验证：`date` = 2026-12-11 21:29 +08，`date -u` = 13:29 UTC，差 8 小时。

## 2. 「当天」只认平铺的单文件名，与「按月」改造正面冲突
`is_today` 要求 `rest.len() == 1` 且 `trim_end_matches(".md") == today`。
- 文件放进月目录（`default/journal/2026-12/2026-12-11.md`）→ `rest.len() == 2`，不认，当天文件当场搬走；
- 带后缀的当天文件（`2026-12-11-session-<id8>.md`，正是 qtfounder-report 插件的命名）→ 不认，同样搬走。

「落点改按月」若不连带修 `is_today`，等于把当天保护关掉一半。收件箱侧要不要跟着分月，必须在同一决策里定死。

## 3. 冲突只报不处理，且永久卡住
`target.exists()` → 进 `plan.conflicts`，跳过，无内容比对、无合并、无策略。
- 重复搬运同一批（幂等重跑）会把每条都报成冲突；
- 目标已存在且内容改过时，静默保留旧版，新版留在 context，没人知道谁赢；
- `conflicts` 参与退出码，与「无法归位」混在一个 1 里，长期噪音里真问题被淹没。

## 4. 移动非原子、执行无记录、不可续
`move_file`：先 `fs::rename`，失败回落 `fs::copy` + `fs::remove_file`。
- copy 中途失败 → 目标留半文件；
- copy 成功、remove 失败 → 两份并存；
- `execute` 顺序执行 `plan.moves`，中途报错即 `?` 返回，已搬几条、还剩几条没有落盘记录，Plan 也不持久化。
- 无临时文件 + rename 的原子写法，无 intent/commit 两段式。

## 5. git 完全不参与，子模块边界无人守
全部操作走 `std::fs`，不看 git 索引、不判断目标目录是不是独立子模块。
- 每次搬完都要人肉到各个子模块 `git add` + commit + push（本次实测：`data/context`、`data/journal`、`data/profile`、`docs/essay`、`docs/tutorial`、`data/roadmap` 六个仓逐一提交，再由父仓、根仓补指针）；
- `target.exists()` 看工作区文件、不看索引：目标仓工作区被删但索引仍在时会覆盖写入，未提交的本地差异被截断；
- 目标目录若是未初始化的子模块（工作区空目录），`create_dir_all` 会把它建成普通目录，文件写进一个不被任何仓跟踪的位置——文件不丢但也不在任何仓里。

## 6. 契约与 estate 各自向上找，可能落在不同仓
- 契约走 `core::contract::find`：`--rules` → 环境变量 → cwd 向上三条相对路径 → `~/.config/qtfounder/<域>/`；
- estate 走 `estate_root`：cwd 向上第一个直接含契约 `source.path` 的目录。
仓族里 **50+ 个仓都有 `data/context`**（每个 `domains/*`、每个 `defaults/*` 都有），而 `src/asset/default-contract.toml` 全族只有 founder 那一份，其它仓落到用户级 `~/.config/qtfounder/asset/default-contract.toml`（实测与仓库版逐字一致）。
后果：在 game 仓跑 maintain，契约来自用户级、estate 来自 game 仓，语义上「用 founder 的契约搬 game 的内容」；两份契约一旦漂移（用户级是随手复制的，无版本约束），落点就会按旧规则算，且无任何一致性校验。

---

# 二、粗糙但不致命的设计选择（云端会放大）

## 7. 无作用域参数、无锁
没有任何 `--domain` / `--asset` / `--path` 过滤，一次扫全仓 context；「只搬我这一批」靠人肉按路径筛（技能 reference 里就这么写）。
无并发保护：两个会话同时跑，A 的 plan 基于旧快照，B 先搬走 → A 的 `rename` 失败、回落 copy 报错，留下半搬状态。多租户下这会直接变成互相搬走在途文件。

## 8. SCAFFOLD 名单硬编码在代码里
`const SCAFFOLD: [&str; 7]`（README/CHANGELOG/AGENTS/CONTRIBUTING/LICENSE/myst.yml/.gitignore）写死在 `maintain.rs`，而契约自称「资产图式事实源」。
`index.md` 不在名单里——docs 类仓普遍有 `index.md`，一旦出现在 context 就直接报「无法归位」。新增任何仓级文件都要改代码 + 发版。

## 9. 退出码语义糊，机器难消费
`issues || pending` → 1，把 conflicts、unclassified、nested、check 模式下的「有待搬」四种性质压成同一个 1；CI 无法区分「该搬」与「出错」。
`--json` 里 `conflicts` 是拼好的字符串 `"rel -> target"`，没有 from/to/hash 结构；`steps` 才有结构。程序消费得自己再切字符串。

## 10. 不清理空目录
把 `context/<域>/<资产>/` 搬空后不 `rmdir`。实测 founder 的 `data/context` 现存 **20 个空目录**（`infra/journal`、`create/journal`、`media/roadmap`、`default/insight`、`read/essay`……）。git 不跟踪空目录所以仓里看不见，但下次人看工作区会以为那里还有内容。

## 11. 布局二义 + layout 字段只在 source 生效
`classify` 对「域在前」与「资产在前」两种顺序都认。当域名恰好等于资产名时构成二义，而仓族里这些域名真实存在：`read`、`media`、`think`、`product`、`work`、`write`、`game` 都是既有域，同时 `journal`/`profile`/`insight` 等是资产名。`read/journal/x.md` 与 `journal/read/x.md` 都「合法」，实际按第一个命中解释，错位无提示。
`Asset.layout` 只校验了 source（`source.layout != "domain-asset"` 报错），记忆资产的 `asset-domain` 值从不参与计算——落点一律按 `<资产仓>/<域>/` 硬算，于是 layout 对记忆仓是个死字段。

## 12. 其它细节
- 非 UTF-8 文件名被 `segments()` 静默跳过，不报不计；
- `today()` 的 `civil_from_days` 测试只覆盖 1970-01-01 与 2024-01-01，无月末、闰日、时区边界用例；
- `--check` 名字误导：它不是「只整理与校验」，就是 dry-run 加上「有待搬则退 1」；
- TOCTOU：dry-run 与实际执行之间没有源文件指纹，两次之间文件变化不检测。

---

# 三、写 qtcloud-asset maintain 的设计约束

qtcloud 现状（`defaults/quanttide-tech/apps/qtcloud/src/cli`）：Rust + clap，`Commands` 目前只有 `skills`（内嵌 skill 安装），有 `core::exit` 做退出码单点定义，依赖 `qtcloud-devops-cli`。加 `asset` 子命令是扩这套骨架，不是重写。

## 照抄的部分
- `plan` / `plan_on` 把「算计划」做成纯函数、时间可注入——这是全文件最好的设计，云端要保留并扩成「计划对象可序列化、可回放」。
- `estate_root` 刻意不问 git（注释给了理由：子模块的 `--show-toplevel` 是自己不是 estate 根）。云端同理：不要用「是不是 git 仓」来定根。

## 必须改掉的部分
- **时间**：服务端禁用 `Utc::now` 判「当天」。接口收 `as_of` + `tz`，以客户端本地日为准；离线多日补写、跨日、跨月、夏令时都要有明确规则并写进契约。
- **作用域与并发**：计划必须带作用域（租户/仓/域/资产/路径），默认不扫全量；按 source 路径加租约（或乐观锁），执行前逐个比对源内容 hash，不一致整体放弃——别让两个任务互相搬在途文件。
- **冲突升为一等语义**：内容 hash 三方比较 + 显式策略（保留双方 `keep-both` / 以源为准 / 以目标为准 / 待人工裁决），返回机器可读结构（from、to、hash、原因是「同名」还是「内容不同」），供 UI 呈现给人批。不要像现在这样只报一个字符串。
- **事务与幂等**：每个文件一个幂等键（内容 hash + 源路径）；执行分 intent → apply → confirm 三段，任一阶段失败可续、可回滚；跨存储（对象存储/用户仓/S3）用「复制 → 校验摘要 → 标记 → 延迟删除」，源未删即视为未完成。执行日志不可变：谁、何时、把什么从哪搬到哪——多租户下这是审计的底座。
- **契约版本化**：每次计划把契约版本 + 内容哈希记进结果，否则回放不可重现。契约校验要做全（现在只校验 source.layout 与 intake 边）：path 互斥/嵌套、资产名与 category 对应、layout 对记忆仓也要生效、relation 图连通性、SCAFFOLD 类白名单入契约而非代码。
- **git 边界**：现在「git 不参与」在单人本地还能靠人补，云端不能照抄。二选一并在契约里写明：服务端托管 git（要管凭证、要处理并发提交）或服务端只产出 plan + patch，提交交给 CI/流水线。
- **索引与记录同步**：qtfounder 完全不管 README 索引、相对链接、CHANGELOG，全靠人补（本次实测就是手工补 `data/roadmap/CHANGELOG.md`、别的仓靠人肉同步）。云端应把「落位 + 索引更新 + 变更记录」当一个事务产物，否则文件到位而索引失效。
- **落位形态一次定死**：平铺 or `YYYY-MM` 月目录，写进契约字段（如 `period = "month"`），并让计划显式产出「存量迁移」动作——现在 19 个 journal 域里 12 个有平铺、7 个有月目录，形态混杂本身就是证据（default: flat 32 / month 9；think: flat 2 / month 2）。

## 平台层要注意
大小写敏感、超长路径、软链、Windows 保留名、非 UTF-8 文件名，云端 Linux + 客户端 Win/Mac 混合时要在入口做 normalize 并落策略；批量上限与进度回传（几千文件时 UI 只看计数、结果分页）；结构化输出 + 每次执行一份报告（moved/conflict/skip/耗时），给 UI 与审计共用同一份。

---

# 四、判断

- qtfounder 版最该先修的是 **1、2、3**：它们直接把「今天的日志」搬错、把「改过的内容」静默留旧版，其余缺陷都能带着走。
- 云端版最不能照抄的是 **5（git 不参与）** 和 **7（无作用域、无锁）**：单人本地是省事，多人云端是事故。
- 「按月」这件事单独看是落点规则，实际牵动三处：落点计算、`is_today` 当天保护、存量迁移。三处不同时改，会出现「新文件进月目录、当天保护失效、老文件仍平铺」的三代同堂。
