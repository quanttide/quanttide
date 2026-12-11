# context 子模块追平远端（2026-12-11）

## 结论
`data/context`（quanttide-context-of-founder）已快进到远端最新 `241ad3d`，本地零未推提交，落后 40 个提交一次性追平。

## 操作序列
1. 公开主仓 `~/repos/quanttide/defaults/quanttide-founder`：`git status` 干净，`main...origin/main` 齐平。
2. `data/context` 首次 `git fetch origin` 失败：全局 git 配了 `http.proxy = http://127.0.0.1:7897`，但该端口无进程监听（clash/mihomo/v2ray 均未运行），GitHub 443 走本地代理直连被拒。
3. 验证网络：DNS 把 github.com 解析到 57.155.223.240（污染段）；gitee / baidu 200 正常；`ssh -T git@github.com` 认证成功（Hi Guo-Zhang）。
4. 绕过方式：`git -c http.proxy= -c url."git@github.com:".insteadOf="https://github.com/" fetch origin` → 拉通，远端 main 到 `241ad3d`。
5. `git merge --ff-only origin/main` 完成快进：16 files changed, 256 insertions。
6. 变更分布：`default/journal` 6、`execute/profile` 3，另有 `think/`、`read/`（essay、journal、tutorial）、`media/`、`infra/`、`execute/journal` 各 1。

## 现状与未动项
- 子模块 `data/context`：工作树干净，已与 origin/main 齐平。
- 主仓：工作树显示 ` M data/context`（指针 6596581 → 241ad3d），**未提交、未推送**，待拍板。
- 未执行的后续：`qtfounder asset maintain` 把 context 里的日志按 `<域>/YYYY-MM/` 搬入 `data/journal` 等资产仓。本次只做拉取，未搬运。

## 环境坑（建议固化）
git 全局 http(s).proxy 指向 7897，代理未启动时所有 GitHub https 操作直接失败，且报错只写「Failed to connect to github.com port 443 via 127.0.0.1」不提示代理本身没跑。可靠通路是 SSH（22 直连可用），临时用 `url."git@github.com:".insteadOf` 覆盖即可，不必改 remote。

---

# 追加：`qtfounder asset maintain` 已执行

`--dry-run` 预览后真跑，结果与预览一致：已移动 16、当天不移动 1、目标已存在 0、无法归位 8、目标布局异常 0。

## 落位明细（16 条）
- `default/journal/2026-12-03..09.md`（7 个）→ `data/journal/default/`，字节数依次 2814 / 2002 / 71 / 683 / 544 / 758 / 1114
- `execute/journal/2026-12-08.md` → `data/journal/execute/`（**仅 2 字节，内容近乎空**）
- `read/journal/2026-12-10.md` → `data/journal/read/`（987 B）
- `product/journal/2026-12-03.md` → `data/journal/product/`（93 B）
- `execute/profile/quanttide-{course,human,infra}.md` → `data/profile/execute/`（144 / 107 / 211 B）
- `product/profile/English.html` → `data/profile/product/`（195594 B）
- `read/essay/语用学与阅读.md` → `docs/essay/read/`（3958 B）
- `read/tutorial/workflow.md` → `docs/tutorial/read/`（7187 B）

复验：16 个目标文件全部存在且非零字节；`data/context` 内对应源文件已删除，只剩当天 `default/journal/2026-12-11.md` 未动。

## 各子模块未提交状态（按仓分列）
- `data/context`：12 个 ` D` 删除
- `data/journal`：9 个 `??` + `read/` 新增目录
- `data/profile`：4 个 `??`（execute 3 + product 1）
- `docs/essay`：`?? read/`
- `docs/tutorial`：`?? read/`
- 主仓：`data/context` 指针（6596581 → 241ad3d）仍未提交

## 无法归位的 8 个（需手动搬或补契约）
`infra/2026-12-06.md`、`create/2026-12-03.md`、`media/2026-12-03.md`、`media/2026-12-08.md`、`ROADMAP.md`、`think/2026-12-09.md`、`think/2026-12-03.md`、`market/2026-11-28.md`

其中 `think/`、`create/`、`market/`、`media/`、`infra/` 在契约里没有对应落点，`ROADMAP.md` 属于文档不是日志。契约登记前每次 maintain 都会继续报这 8 条。

## 待拍板
1. 五个子模块各自 commit + push，再回主仓提交推指针（三层推）。
2. 8 个无法归位条目：手动搬 or 补契约（`src/asset/default-contract.toml`）。

---

# 追加：8 条无法归位已手动搬完

## 根因（不是契约缺项）
契约 `apps/qtfounder/src/cli/src/asset/default-contract.toml` 的 intake 边是 `context → memory / flip`：`data/context/<域>/<资产>/<文件>` 翻成 `data/<资产>/<域>/<文件>`。这 8 条写成 `data/context/<域>/<日期>.md`，缺了中间那层资产名，所以工具判「无法归位」，跟登记不登记无关。

## 处理方式
先就地补层级再让 maintain 归位，不手抄目标路径（避免落点靠人记）：
- `infra|create|media|think|market/2026-*.md` → 各自 `<域>/journal/`（`git mv`，6 个）
- `ROADMAP.md` → `media/roadmap/ROADMAP.md`（内容为「重新定义创意与新媒体的边界，把美食的改回去」，无日期、属下一步措置，判 media 域的 roadmap）
- 然后 `qtfounder asset maintain` 真跑

## 归位结果（8 条全部到位，字节数与源一致）
`data/journal/infra/2026-12-06.md`（3043）、`data/journal/create/2026-12-03.md`（4837）、`data/journal/media/2026-12-03.md`（950）、`data/journal/media/2026-12-08.md`（146）、`data/journal/think/2026-12-09.md`（276）、`data/journal/think/2026-12-03.md`（335）、`data/journal/market/2026-11-28.md`（602）、`data/roadmap/media/ROADMAP.md`（68）

`create`、`market` 两个域是本次新建的目录，data/journal 此前没有。

## 复验
`qtfounder asset maintain --check` 二跑：待移动 0、无法归位 0、目标布局异常 0，只剩当天 `default/journal/2026-12-11.md` 不动。context 里已无平铺内容，残留的只有仓级 AGENTS/README/CHANGELOG/CONTRIBUTING。


