# 下线 qtfounder asset maintain（代码 + 引用）

完成时间：2026-12-11 23:00 +08。四层已推并逐层回读：qtfounder `1d82b7f` → context `b0c7441` → quanttide-founder `571a56c` → 根仓 `79eb94f`。

---

# 一、代码实现

| 改动 | 文件 |
|---|---|
| 整文件删除（含 8 个单测与「当天保护／目标冲突／布局异常」三套判定） | `src/cli/src/asset/maintain.rs` |
| 去掉 `pub mod maintain`、`Maintain` 子命令变体、`run` 对应分支；模块头注释改写 | `src/cli/src/asset/mod.rs` |
| `estate_root` 原样迁入模块根（`pub(super)`，`catalog` 依赖它，不能一起删）；文档注释补一句来历 | `src/cli/src/asset/mod.rs` |
| `super::maintain::estate_root` → `super::estate_root`；头注释去掉「与 maintain 同一个根」 | `src/cli/src/asset/catalog.rs` |
| 注释里 `asset::maintain::estate_root` → `asset::estate_root` | `src/cli/src/git/common.rs` |
| 契约读模型的 5 个入口原无消费者，标 `#[allow(dead_code)]` 保留并写理由：`Asset::layout`、`Asset::is_memory`、`Asset::is_exit`、`Contract::exit`、`Contract::memory` | `src/cli/src/asset/contract.rs` |

保留那 5 个入口而不删的判断：它们描述的是契约本身（二十种资产的角色与布局），不是 maintain 的实现；删掉会让「契约说 role 是 memory」这件事在代码里说不出话。clippy `-D warnings` 下用 `#[allow(dead_code)]` 加理由注释，与本仓 `core/exit.rs` 的既有做法一致。

# 二、文档引用

qtfounder CLI：

- `docs/user-guide/asset.md`：删整个第五节（maintain），入口数「五个」改「四个」，`## 六、契约在哪` 顺位改成五；axiom 那节里「`maintain` 搬动 context 之前」改成「整理 context 之前」。
- `README.md` 命令表、`docs/index.md` 命令索引：去掉 maintain 描述。
- `docs/dev-guide/journal.md`：「不覆盖（同 `asset maintain` 的规矩）」→ 去掉括号里的引用。
- `skills/code-review/SKILL.md`：示例原先拿 `src/asset/maintain.rs` 的 `plan_on`／`print_text` 当教学案例（55 处锚点、认知负荷 22），已删文件不能再当例子。改为实跑 `qtfounder code review src/asset` 拿到的真数据（38 处锚点、`contract.rs:300` 认知负荷 16、`contract.rs:214` 错误信息过短），标注实测日 2026-12-11。
- `CHANGELOG.md`：新增 `## [Unreleased]` 的 `### Removed`，四条记下线、`estate_root` 迁移、读模型保留、文档同步。

data/context（`quanttide-context-of-founder`）：

- `AGENTS.md` 四处：规则源改成「资产契约 + 手工流程」（原写 `src/meta/default-contract.toml` 已过时，更正为 `apps/qtfounder/src/cli/src/asset/default-contract.toml`）、记忆集去向去掉命令、分集规则改「手工搬（领域与资产调换前后两段）」、日志落位改「当天写的留在原地继续录入」；工作流第 2、3 步从「跑 --check 校验 / 跑 maintain 搬」改成「先核目录层级与契约去向 / 隔天手工搬，先查同名冲突」。
- `README.md`：概述、日志落位、数据流三处，数据流图里三行 `→ qtfounder asset maintain →` 改成 `→ 手工搬 →`。
- `CONTRIBUTING.md` 三处：当天文件留原地、去向以契约为准、去掉命令与 `--dry-run/--check` 参数说明，改写成「搬动只移动文件，提交与指针更新另行执行；先看目标有没有同名文件，有就不覆盖、把冲突报出来」。
- `default/README.md`：规则源改契约，删掉 `qtfounder asset maintain --dry-run / 搬` 的 bash 块。
- `CHANGELOG.md`：`[Unreleased]` 加一条记这次规则改写与路径更正。

本地技能（4 个文件）：

- `repo-family-push`：`references/asset-relocation.md` 整篇重写成手工版（盘点→只搬本批→落位跟现状→跨子模块用 rm+add→登记索引→清源→复核→推送，附「补层判据」替代原来的「无法归位」概念）；`SKILL.md` 的 When to Use 一条同步改。
- `founder-content-triage`：第六节标题去掉命令名，删「装契约」「探针摸 flip」两条前置与 bash 命令块，保留 flip 规则、当天留 default 的判断、五个坑（改成不依赖工具输出的说法）与收尾两条验收。
- `cli-interface-design` 及其 `references/migration-command-safety.md`：举例里的 `asset maintain` 换成通用说法（收件箱归位、日志同步、素材迁移）。

# 三、验证

- `cargo check`（含 `--all-targets`）：零 warning（原先 3 个死代码 warning 随 `#[allow(dead_code)]` + 理由注释消掉）。
- `cargo test`：8 个测试 binary 全绿，**348 个测试零失败**。
- `qtfounder asset --help`：只剩 contract／catalog／relation／axiom 四个入口。
- 本机两份安装的旧二进制（`~/.local/bin/qtfounder` 11-11、`~/.cargo/bin/qtfounder` 11-03）都还带 maintain，已用新 release 构建替换，替换后 `asset --help` 不再列 maintain。

# 四、保留未动（有意）

- 历史 CHANGELOG 里所有 `qtfounder asset maintain` 字样（qtfounder CLI、founder 主仓、context、insight／intention／journal 各仓）——那是发生过的事实，改了就是篡改历史。
- `defaults/quanttide-tech/apps/qtadmin` 的 `domain asset maintain`：那是另一份独立实现（泛化版），13 处「从 `qtfounder asset maintain` 泛化而来」是溯源陈述，与本次下线无关，保留。
- `quanttide-founder-private/data/report/hermes/` 下本次相关的 5 份报告：留痕。
- 技能 `repo-family-push/references/asset-relocation.md` 里一句「2026-12-11 起 `qtfounder asset maintain` 已下线」：有意保留的说明，防止后来者再去找命令。

# 五、未做（需拍板）

四个域仓的收件箱文档还引用这条命令，各 2 处（`AGENTS.md` + `CONTRIBUTING.md`）：

- `domains/quanttide-game/data/context`
- `domains/quanttide-drama/data/context`
- `domains/quanttide-create/data/context`
- `domains/quanttide-comic/data/context`

跨域仓改动按约定要单独许可，故未动。改法与 founder 的 context 一致（去命令、写手工流程、纠契约路径）。

# 六、影响

归位从此是手工动作：没有 dry-run 预览，落点靠「资产契约 + 看一眼目标域现状」。context 的四份规则文档已按这个口径改写，规则源路径也一并纠正了（原先写的 `src/meta/default-contract.toml` 在 `meta` 子命令淘汰后就不存在了）。

---

# 七、发版：cli/v0.2.0

依据 `cli/v0.1.0` 那笔提交写明的规矩「此后破坏性改动跳中间位」——删子命令是破坏性，bump minor 而非补丁位；也没到冻结命令集的 1.0.0。

- `src/cli/Cargo.toml`：`version` 0.1.0 → 0.2.0（唯一事实源，clap 的 `--version` 自动跟随）
- `src/cli/CHANGELOG.md`：`[Unreleased]` 折叠为 `## [0.2.0] - 2026-12-11`，四条 Removed 归入本版
- tag `cli/v0.2.0`（lightweight，与既有 cli/* 一致）→ 远端 `123773d`
- 三层指针：qtfounder `123773d` → quanttide-founder `60f159d` → 根仓 `5770cdf`，逐层回读一致
- 本机两份安装（`~/.local/bin`、`~/.cargo/bin`）已换成 0.2.0 的 release 构建，`qtfounder --version` 输出 `qtfounder 0.2.0`、`asset --help` 只剩四个只读入口

## 按用户要求未做

不做 CI：`.github/workflows/ci.yml` 一行未动，仍只跑 Provider(Go) 与 Terraform。Rust 侧的 fmt/test/clippy 只有本地手跑；`crates.io` 上也无 `qtfounder-cli`，tag 只作标记，二进制靠手工分发。
