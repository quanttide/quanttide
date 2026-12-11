# qtcloud-asset CLI 新增 maintain 子命令（实现记录）

对象：`domains/quanttide-asset/apps/qtcloud-asset`，`src/cli`。
完成时间：2026-12-11 22:30 +08。三层已推：qtcloud-asset `807d439` → quanttide-asset `d650a83` → 根仓 `8c7b7bf`（逐层回读一致）。

---

# 一、功能定义

`qtcloud-asset maintain`：按契约 `.quanttide/asset/contract.yaml` 的 `assets[].path` 给仓库的资产目录对账，报三类差异。

- **缺失**：契约登记了、目录不存在
- **未登记**：契约声明过的父目录下、契约没登记的子目录
- **空目录**：登记过的资产目录里的空目录

默认只对账、不动文件系统；`--apply` 建缺失目录，`--apply --prune-empty` 清空目录；`--json` 结构化输出；有待办且未落盘时退出码 1（与 `validate` 一致，可直接进 CI）。

# 二、改了什么

| 文件 | 改动 |
|---|---|
| `src/maintain.rs` | 新增，约 460 行（含 8 个单元测试）：`MaintainPlan` / `plan` / `plan_at` / `apply` / `MaintainArgs` / `execute` |
| `src/contract.rs` | `AssetConfig` 补 `title` / `category` / `path` / `description` 四个字段 |
| `src/lib.rs` | 导出 `maintain` 模块 |
| `src/main.rs` | 注册 `Command::Maintain` |
| `tests/integration_test.rs` | 新增 3 个 CLI 端到端测试：只对账不改盘、`--apply` 建目录、`--json` 输出 |
| `README.md` | Commands 列表加一行 + 新增 `maintain` 用法段（含两处例外说明） |
| `CHANGELOG.md` | `[Unreleased]` 加两条（命令 + 契约字段补齐） |
| `STATUS.md` | 更新日期、命令数（五→六）、测试数（56 → 76 实测） |

`contract.rs` 那一处是**前提而非附带**：`AssetConfig` 原来只声明 `type` / `provider` / `metadata`，契约里写的 `path`、`title`、`category`、`description` 被 serde 静默丢弃——`path` 读不进来，`maintain` 就没有对账依据。

# 三、实测验收

- `cargo test`：**48 单元 + 28 集成 = 76 全过**（原 68）
- `cargo fmt --check`：通过
- `cargo clippy --all-targets --locked -- -D warnings`：零警告
- 在真实仓上跑（`apps/qtcloud-asset`）：

```text
缺失目录 1
  docs/add
未登记目录 2
  docs/dev-guide
  manifests/k8s
空目录 0
退出码 1
```

# 四、真实仓报出的三处差异（待你判）

1. **`docs/add` 缺失**：契约登记为「架构设计文档」，实际目录不在。契约正文里 `# 参考：docs/add/contract.md` 也指向这个路径，说明它曾经存在或本该存在——要么补目录，要么把这条资产摘掉。
2. **`docs/dev-guide` 未登记**：目录实际有内容（`roadmap.md`，就是从 ROADMAP 降级来的那份），契约 `assets` 里没有对应条目。
3. **`manifests/k8s` 未登记**：契约登记了 `manifests/docker` 与 `manifests/iac`，k8s 那层漏了。

# 五、调试过程中修掉的两个设计坑（都来自真实仓暴露，不是单元测试能想到的）

1. **`oss://` 被当成目录**：契约里 `oss_buckets` 的 `path: oss://`，去掉末尾斜杠后成了 `oss:`，被报成缺失目录。已改为含 `://` 的路径不参与文件系统对账（远端资产）。
2. **未登记与空目录的噪音**：契约里既有 `path: src/cli`（cli_docs）又有 `path: src/cli/src`（cli_code），于是 `src/cli` 下的 `scripts/`、`skills/`、`app/`、`target/` 全被报成未登记，`target/` 里几十个 `…/out` 空目录也全被扫出来。已改为：父目录自己就是一个资产时不再要求其子目录登记；构建产物与缓存目录（`target`、`node_modules`、`dist`、`build`、`vendor`、`venv`、`__pycache__`）与隐藏目录一律不进入扫描；空目录结果去重（原来同一路径会重复出现）。

# 六、未做（本次范围外，需你定）

- CLI 仍无 CI 闸门：`.github/workflows/` 只有 `deploy.yml` 与 `deploy-provider.yml`，没有 `cargo fmt/test/clippy`。
- Python 遗留三处未清：`src/cli/main.py`、`src/cli/__init__.py`、`src/cli/app/`。
- 未动根 `AGENTS.md` 的子模组表、`docs/dev-guide/roadmap.md` 的任务清单（要不要把 maintain 记进 roadmap 由你定）。

---

# 七、发版收尾：cli/v0.1.0-alpha.3

## 版本判断
发 `cli/v0.1.0-alpha.3`，不起 0.2.0。依据：已推的 tag 只有 `cli/v0.0.1`、`cli/v0.1.0-alpha.1`、`cli/v0.1.0-alpha.2`——**0.1.0 正式版从未发过**，两个 alpha 都是目标版本 0.1.0 的预发布序列。本次新增子命令并入同一条序列；现在另起 0.2.0，将来读 tag 历史会以为中间发过一版正式版又跳了 minor。0.x 阶段没有兼容承诺，命令名、输出结构、退出码定死之后才是 0.1.0 正式版。

## 改了什么
| 文件 | 改动 |
|---|---|
| `src/cli/Cargo.toml` | `version` → `0.1.0-alpha.3`（版本唯一事实源） |
| `src/cli/src/main.rs` | 删 `VERSION`/`STAGE` 两个硬编码常量，改 `env!("CARGO_PKG_VERSION")`；阶段从版本串里取，正式版不再显示「阶段」行 |
| `src/cli/CHANGELOG.md` | `[Unreleased]` 折叠为 `## [0.1.0-alpha.3] - 2026-12-11`，补「命令」段；`oss` 那条一并归入本版 |
| `src/cli/STATUS.md` | 最新版本与版本历史表加 alpha.3 行 |
| `.github/workflows/release-cli.yml` | 新增：tag 校验（tag 版本 == Cargo.toml、CHANGELOG 必须有对应节）→ fmt/test/clippy → 五平台矩阵构建 → 建 Release（预发布自动标 prerelease）→ 上传资产 |
| `src/cli/Cargo.lock` | 随版本更新 |

五平台与 `src/cli/README.md` 下载表一一对应：`x86_64-unknown-linux-gnu`、`aarch64-unknown-linux-gnu`（交叉编译，apt 装 `gcc-aarch64-linux-gnu`）、`aarch64-apple-darwin`、`x86_64-apple-darwin`、`x86_64-pc-windows-msvc`。

## 验证（本地实测）
- `cargo build --release --locked`：17 秒通过
- `qtcloud-asset version` → `qtcloud-asset-cli v0.1.0-alpha.3` / `阶段: alpha.3`
- `cargo test`：48 单元 + 28 集成全过；`cargo fmt --check` 通过；`clippy --all-targets --locked -D warnings` 零警告
- 按 workflow 的原命令在本地模拟打包：`tar.gz` 内为 `qtcloud-asset` 二进制，解包后能跑并自报 alpha.3
- workflow 的 `check` 段在本地跑等价命令：`tag=0.1.0-alpha.3 cargo=0.1.0-alpha.3`，CHANGELOG 节存在

## 三层推送（已逐层回读）
qtcloud-asset `ad1ffd0`（tag `cli/v0.1.0-alpha.3` 同点）→ quanttide-asset `49742e5` → 根仓 `5184d09`；远端 SHA 与本地 HEAD 三处一致，指针 root→49742e5、asset→ad1ffd0。

## 未验证（诚实标记）
`https://api.github.com/repos/quanttide/qtcloud-asset/releases/tags/cli/v0.1.0-alpha.3` 在推送后 3 分钟内持续 404——Release 尚未出现。无法判断是 workflow 仍在跑（五平台构建常需 5-10 分钟）、失败，还是仓内 Actions 未启用：`gh` 的 token 已失效（`gh auth status` 报 token invalid），`actions/runs` 接口匿名不可查，GitHub 网页需要人看。
要命令行复核，先 `gh auth login -h github.com`，之后可查 `gh run list -R quanttide/qtcloud-asset` 与 `gh release view cli/v0.1.0-alpha.3 -R quanttide/qtcloud-asset`。

