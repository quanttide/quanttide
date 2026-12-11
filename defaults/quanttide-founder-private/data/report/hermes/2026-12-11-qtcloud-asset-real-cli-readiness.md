# qtcloud-asset CLI 现状与迭代条件（正确的对象）

对象：`~/repos/quanttide/domains/quanttide-asset/apps/qtcloud-asset`（仓 `git@github.com:quanttide/qtcloud-asset.git`，资产域 `quanttide-asset` 的子模块），只看 `src/cli`。
实测：2026-12-11 22:00+08。

> 更正记录：同日早前那份 `2026-12-11-qtcloud-asset-cli-readiness.md` 查的是 `defaults/quanttide-tech/apps/qtcloud`（量潮云产品仓），对象错了，结论不适用于本仓，已改名作废。
> 错因：用关键词「qtcloud」搜到什么就当成目标，没有对全名 `qtcloud-asset` 做精确查找；当天的 grep 输出里其实已出现 `domains/quanttide-market/apps/qtcloud-market`，明示了 `qtcloud-<域>` 命名模式，看到却没顺着推；动手前也没有用一句话确认对象，直接编译 + 写报告，整轮作废。

---

# 一、现状（实测）

## 产品形态
量潮数字资产云：Provider(Go，只读发现阿里云 OSS 桶与对象) ← SDK → Studio(Flutter Web 可视化) + CLI(Rust 本地资产扫描、验证、归档)。README 里三件套分工清楚：Provider 只读、Studio 展示、CLI 本地干活。

## CLI 代码面
- `src/cli` 共 **1846 行 Rust**（lib + bin 双 target：`lib.rs` 导出 8 个模块，`main.rs` 186 行）。
- 模块：`contract.rs` 225、`file_op.rs` 266、`validate.rs` 298、`oss.rs` 258、`scanner.rs` 232、`workflow.rs` 137、`oss_cmd.rs` 135、`render.rs` 101。
- 命令（clap derive）：`run`（归档工作流，含 `--dry-run`/`--verbose`/`--pattern`）、`scan`、`validate`、`config`（show/list）、`oss`(list/ls/url)、`version`。
- 依赖：`clap 4`、`serde`、`serde_json`、`serde_yaml`、`anyhow`、`walkdir`、`glob`、`ureq`；dev: `tempfile`。
- 版本 `0.1.0-alpha.2`（2026-07-30 发布），`VERSION`/`STAGE` 硬编码在 `main.rs`。

## 契约
- 仓内 `.quanttide/asset/contract.yaml`（218 行），分 `assets:`（brd/prd/ixd/add/qa/user_docs/cli_docs…）与 `skills:`（archive-journal、archive-contracts、test、lint）两段。
- `contract.rs` 已有 load / load_at / find_root（含从子目录向上查找的测试）。
- `skills` 段现在还是「命令级」描述（archive-journal 直接写 `mv …`），没有可执行引擎。

## 构建与测试（实测全绿）
| 项 | 结果 |
|---|---|
| `cargo --config 'http.proxy=""' test` | **22 秒**，**69 个测试全过**（单元 + 25 集成 + doc） |
| 首次编译 | 约 1 分钟量级（依赖已在缓存，含 serde_yaml 0.9.34、ureq 2.12.1、anyhow、walkdir、glob） |
| 工具链 | rustc/cargo 1.97.1，rustfmt + clippy 已装 |
| 契约测试 | `test_contract_find_root`、`test_contract_find_root_from_subdir`、`test_contract_not_found` 等均在 |

## 已有能力（比 qtfounder 的 asset maintain 强）
`file_op.rs` 已带 **回滚**、**空目录清理**、dry-run；`--json` 输出；契约三层查找。STATUS.md 里写的「56 测试、契约解析器/验证未开始」已过期——实际 69 测试，`validate.rs` 已是 298 行实现。

## CI
`.github/workflows/` 只有 `deploy.yml` 与 `deploy-provider.yml`，**没有任何 workflow 跑 cargo**——fmt/clippy/test 三道闸门都没有，也没人拦发版前的测试。

## 已知技术债
- Python 遗留：`src/cli/main.py`、`src/cli/__init__.py`、`src/cli/app/`（render.py/scanner.py/validator.py），STATUS.md 自己标注「待移除」。
- `STATUS.md` 更新于 2026-08-16，与实际代码脱节（版本、测试数、完成度三项都落后）。
- 契约 `skills` 段不可执行，`archive-journal` 之类只是文本命令。

---

# 二、条件是否允许迭代

**允许，而且这条路比 `defaults/quanttide-tech/apps/qtcloud` 那条顺得多。**

理由：`lib.rs` 存在 → 可以写单元测试而不只是 CLI 集成测试；契约就在仓内 yaml、已有解析与查找；`file_op` 已具备事务性动作（回滚、清空目录）；22 秒一轮测试，反馈快。加 `maintain` 子命令是纯增量：登记到 `Command` 枚举 + 新建 `maintain.rs` + 在 `lib.rs` 导出模块 + 契约里加对应 `skills`/`assets` 条目。

# 三、动手前该补的三件（都在半天内）

1. **给 CLI 加 CI 闸门**：现在没有任何 workflow 跑 cargo，等于改坏了没人知道。加一条 `on: [push, pull_request]`，跑 `cargo fmt --check`、`cargo test`、`cargo clippy -- -D warnings`，工作目录 `src/cli`。
2. **清掉 Python 遗留**：`main.py`、`__init__.py`、`app/` 三处，留着会让后来者（和 AI）分不清哪个是正本。
3. **更新 STATUS.md**：版本、测试数、已完成项三处都落后于代码，写 maintain 之前先把它对齐，否则规划判断会基于假数据。

# 四、写 maintain 时可直接复用的东西

- `file_op::archive_product(src, dst, pattern, dry_run)` —— 已有 dry-run 与回滚语义，maintain 的搬移动作应该复用它或按它的形状扩，不要再写一套 `fs::rename`。
- `contract::Contract::load/load_at/find_root` —— 落点规则从 yaml 读，别在代码里写死路径。
- `validate.rs` 的声明式策略校验 —— 搬完的验收可以直接挂钩子，不必新造。
- 集成测试方式：`tests/integration_test.rs` 已有 CLI 端到端测试范式（`test_cli_run_success`、`test_cli_run_dry_run`、`test_cli_version`），新命令照抄这个写法。

# 五、与 qtfounder 那份的关系

两边是不同产物、不同契约格式：founder 的 asset maintain 是 `data/context → data/<资产>/<域>/` 的收件箱归位，契约是 toml；qtcloud-asset 的 run 是「本地目录 → archive」的归档工作流，契约是 yaml，还管 OSS 可视化。
若要把归位能力搬到 qtcloud-asset，正确做法不是复制 founder 的 `maintain.rs`（那是 toml + 硬编码 SCAFFOLD + UTC 当天判定），而是按 qtcloud-asset 自己的契约与 file_op 语义重写；founder 那份值得借鉴的只有两点：计划与执行分离（`plan`/`plan_on` 纯函数、时间可注入）、以及「落点由契约算出来，不靠人记」。
