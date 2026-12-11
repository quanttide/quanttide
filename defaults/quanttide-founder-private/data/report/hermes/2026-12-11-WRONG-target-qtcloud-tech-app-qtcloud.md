> **作废（2026-12-11 22:00 +08）**：本文查错了对象——写的是 `defaults/quanttide-tech/apps/qtcloud`（量潮云产品仓，命令只有 skills），不是用户问的 `domains/quanttide-asset/apps/qtcloud-asset`。结论不适用，保留只为留痕。正确的见 `2026-12-11-qtcloud-asset-real-cli-readiness.md`。

# qtcloud-asset CLI 现状与迭代条件评估


对象：`~/repos/quanttide/defaults/quanttide-tech/apps/qtcloud/src/cli`（仓 `github.com/quanttide/qtcloud`）
实测时间：2026-12-11 21:30-21:50 +08。

---

# 一、现状（实测）

## 代码面
- `src/main.rs` 141 行；`src/core/exit.rs` 26 行（四码 OK/FINDINGS/USAGE/NOT_FOUND 冻结，与 qtfounder 同文件字节一致，带 `#[allow(dead_code)]` 与冻结锚点测试）；`src/core/mod.rs` 6 行。
- `Commands` 目前**只有 `skills`**（list / install），内嵌 `skills/qtcloud-devops-release/SKILL.md`。
- **没有任何 asset 相关代码**，也没有 asset 子命令骨架。
- `edition = "2021"`，`rustc 1.97.1`；依赖：`agent-skills-rs = "0.3"`、`clap = "4"`、`qtcloud-devops-cli = "0.11"`。
- 仓内**没有 `default-contract.toml`**（全族只有 founder 的 `apps/qtfounder/src/cli/src/asset/default-contract.toml`；用户级 `~/.config/qtfounder/asset/default-contract.toml` 实测与它逐字一致）。
- `.gitignore` 只忽略 `/target`；`Cargo.lock` 已入库。

## 构建与闸门（全部实测通过）
| 项 | 命令 | 结果 |
|---|---|---|
| 编译+测试 | `cargo --config 'http.proxy=""' test` | 4m27s 首次，1 个测试通过 |
| 格式 | `cargo fmt --check` | 通过 |
| lint | `cargo --config 'http.proxy=""' clippy --all-targets --locked -- -D warnings` | 15s，零警告 |
| 工具链组件 | `rustup component list --installed` | rustfmt、clippy、rust-src 齐 |
| crates.io 连通 | `curl index.crates.io/config.json` | 200 |
| GitHub https | — | **不通**（全局 http.proxy=127.0.0.1:7897 无进程监听）；SSH 22 通 |

## 环境坑（唯一硬阻塞，已知解法）
cargo 会继承 git 的 `http.proxy` 配置，于是 `cargo test` / `fetch` 直接报
`Failed to connect to index.crates.io port 443 via 127.0.0.1`。
`env -u http_proxy …` 清环境变量无效（不是环境变量来的），必须
`cargo --config 'http.proxy=""' …` 覆盖。离线模式也不可行——`qtcloud-devops-cli` 不在缓存里（`--offline` 报 no matching package）。
增量迭代速度：改一行后 `clippy` 15 秒，可接受。

## CI 现状
唯一跑 cargo 的是 `.github/workflows/release-cli.yml`，触发条件是 **push tag `cli/*`**，五段：check（validate-version + validate-changelog）→ quality-gates（fmt / `cargo test --locked` / clippy `-D warnings` / `publish --dry-run`）→ build-binaries（linux/macos/windows 三平台）→ upload-release-assets → publish-crate（预发布也推 crates.io）。
**合到 main 或开 PR 不跑任何测试**——迭代期间没有自动闸门。

## 规矩约束（来自本仓 AGENTS.md）
「范畴 / 资产（journal、profile 等记录与状态）住 quanttide-tech `data/` 数据层，**禁止移入本仓**，也禁止移出 `data/`」——asset maintain 只能操作仓外路径，这与云端形态天然一致。

---

# 二、允许迭代的判据

**允许。** 骨架极小（173 行）、命令只有 skills、asset 是纯增量；本地三道闸门全绿；缺的依赖本地缓存都有（`walkdir 2.5.0`、`serde 1.0.229`、`toml 0.8.23`、`tempfile 3.27.0`），加进 `Cargo.toml` 不需要等网络。唯一环境前提是每条 cargo 命令带 `--config 'http.proxy=""'`，加依赖后记得连 `Cargo.lock` 一起提交（CI 用 `--locked`）。

# 三、必须先拍板的三件事（不定就别开工）

## 1. 契约从哪来
三种形态写法完全不同：
- **内嵌二进制**（`include_str!("default-contract.toml")`，跟 skills 现在的做法一样）——适合发给终端用户的 CLI，改契约要发版；
- **从目标仓读**（qtfounder 的 `core::contract::find` 三层查找：`--rules` → 环境变量 → cwd 向上 → 用户级）——适合在仓族里跑；
- **随部署下发 / 服务端配置**——适合云端多租户，也是 qtcloud 服务的实际形态。
qtcloud 若无自有契约，落地时就会像现在这样借用 founder 的用户级那份，等于第二份事实源。往哪条走要定。

## 2. 实现从哪来（复用条件目前不具备）
`qtfounder-cli` 是 **bin crate，没有 lib target**，`asset` 模块不能作为依赖引用。三条路：
- **在 qtcloud 复制一份 asset 模块**：最快，但立刻产生第二份契约实现，正是「两份量法」漂移的老问题（qtfounder 自己的 `core/contract::find` 注释里就写着这个教训）；
- **先把 founder 的 asset 抽成 lib crate（如 `quanttide-asset`）发 crates.io，两边依赖**：干净，但要动一个已发布的仓、要连带改 qtfounder 的模块路径与发版节奏；
- **qtcloud 只做壳体、调外部 `qtfounder` 命令**：云端多一层进程依赖，不推荐。
倾向第二条，但它属于「动已完成发布的仓」，要批。

## 3. 发布节奏与 API 面冻结
退出码文件写明「命令、输出、退出码、落盘、契约」五面自 `cli/v0.1.0` 起冻结；而当前版本是 `0.1.0-alpha.1`，且 release-cli 对 `-alpha.*` 也真发布到 crates.io。
建议 asset 子命令在 alpha/beta 期间把命令名、输出结构、退出码映射定死再进 0.1.0，否则冻结后改动要发新版。

# 四、顺带发现的风险

1. **CI 缺 push/PR 闸门**：现在只有 tag 触发，日常改动零校验；建议这次一并加一条 `on: [push, pull_request]` 的 test/fmt/clippy job（不发布）。否则迭代期全靠本地手跑三条命令。
2. **两处代理配置互相牵连**：git 全局代理未启动既挡 github https 也挡 cargo。要么恢复代理进程，要么在 `~/.cargo/config.toml` 里显式写 `[http] proxy = ""`（本机全局），比每次手打参数稳。
3. **契约漂移无人管**：用户级那份现在与仓库版逐字一致，但没有任何机制保证——两边谁改都不会通知对方。云端版若用契约，必须版本化（记哈希）。
