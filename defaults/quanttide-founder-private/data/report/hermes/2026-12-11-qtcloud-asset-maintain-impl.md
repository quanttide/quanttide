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
