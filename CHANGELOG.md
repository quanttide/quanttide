# CHANGELOG

所有显著变更都将记录在此文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)。

版本遵循语义化版本规范：0.0.x（探索期）→ 0.x.y（验证期）→ x.y.z（正式期）

---

## [Unreleased]

- 新建 Blender 适配仓库 `quanttide-blender` 与实验室仓 `quanttide-blender-lab`：适配仓挂 `examples/quanttide-blender-lab`；`adapters/` 与根 README 目录树、适配仓清单同步
- `qtcloud-infra` provider 与 cli 到 `0.1.0-alpha.2`，并登记 code／devops／infra 三个云的现网情况（82 条网关路由带参数声明与发布状态、6 条 CDN 域名带证书到期与 CNAME、9 条探测）：漂移归零、告警为零；网关 `ServiceTimeout` 由 60 改 60000（单位是毫秒，原值等于 60ms，数据一多就回 `D504TO`）
- 删除根 `.quanttide/docs/contract.yaml`（文档工程契约）与 `.quanttide/README.md` 的契约文件表：文档规范不再由根契约承载
- `qtfounder infra` 命令组下线、`qtcloud-infra` 起命令行端位（`src/cli`，`cli/v0.1.0-alpha.1`）：新 CLI 是纯 HTTP 客户端，调 provider 现有接口（`whoami`／`routes`／`desired`／`observed`／`drift`／`changes`），**不含本地订阅调度**；`quanttide-founder` 的 `.githooks/pre-commit` 随之改回直接 `qtfounder git hook run pre-commit`
- 各仓剩余的旧技能副本收尾删除（唯一正本仍在 `qtcloud-github` 仓 `assets/skills/`）：`domains/quanttide-asset` 与 `apps/qtcloud-asset`（`devops-commit`、`devops-release`）、`domains/quanttide-{course,econ,product}`（`devops-release`）、`domains/quanttide-think`（`devops-release-publish`）、`domains/quanttide-knowl`（`devops-release`）、`categories/quanttide-platform`（`devops-{commit,release}`，AGENTS 索引与 `devops-code`/`product-studio` 分工改新名）、`qtadmin` 仓（`devops-{commit,release}`，product-studio 分工改新名）（发布、提交、子模块、审查）归拢为 `qtcloud-github` 仓 `assets/skills/` 唯一正本，改名 `qtcloud-github-release`、`qtcloud-github-commit`、`qtcloud-github-submodule`、`qtcloud-github-audit`；正文取 `qtcloud-devops` 仓现行版本（`references/qtcloud.md` 随入 `qtcloud-github-release/references/`）。源侧副本删除：`defaults/quanttide-founder`（`git-commit`、`git-submodule`、`devops-release`、`devops-audit`，`.agents/skills/` 清空）、`defaults/quanttide-tech`（`devops-commit`、`devops-submodule`、`devops-release`、`devops-review`）、`qtadmin` 仓、`categories/quanttide-platform`、`domains/quanttide-devops/apps/qtcloud-devops`（`assets/skills/qtcloud-devops-{commit,submodule,release,review}` 与 `src/cli/skills/` 残留）；根 AGENTS.md SKILL 索引改指新名
- `adapters/quanttide-github` 挂载应用子模块 `apps/qtcloud-github`（量潮 GitHub 适配的可部署应用）
- `domains/quanttide-pay` 支付云核心本体按三个中心入规格仓并录入元云（qtcloud-meta）：商品中心（商品）、价格规则（价格规则、优惠券）、交易中心（账户、订单、代金券、交易、渠道）共九份本体 + 横向术语本体，落在 `ontology/{slug}.yaml`；术语实体录 38 条黄金记录（券类型、券状态、交易类型、适用范围、订单业务范围、结算方式、订单状态、支付状态、渠道、四条系统级计费规则与三条口径）、商品录 3 条（上架三件商品的价格）；订单本体按契约补支付面（`payment_status`、`channel`、`channel_txn_id`），金额口径定为事实层一律整数分（`_cents`）
- `domains/quanttide-meta` 量潮元云 **0.1.0 正式版**：应用仓 `qtcloud-meta` 五个端位同批收口（provider、cli、site、lite、studio，客户端 crates.io 同步发版），主仓打 `v0.1.0`；元云自己的三份核心本体（范畴、本体、黄金记录）入库并自举 20 条范畴，provider 按实体 slug 分片、读面公开加两条要身份云的写口，示例客户口径全清；平台仓应用表版本列同步
- 标准库元仓：`quanttide-index-toolkit` 改组为 `quanttide-core-toolkit`（包名 `quanttide-core`，补齐 Go / TypeScript / Dart / Rust / React 五个语言包）；入口层撤掉（索引不是库，找库入口在元仓包清单），`categories/quanttide-toolkit` 子模块路径、分层模型与 roadmap 同步
- 新建领域仓库 `quanttide-family`（家庭管理，域英文名 `family-management`），`domains/README.md` 目录树与领域清单同步
- health 与 drama 站点下线：删除 CDN 域名 `health.quanttide.com`、`studio.health.quanttide.com`、`drama.quanttide.com` 及 DNS CNAME，删除 OSS 桶 `qthealth-site`、`qthealth-studio`、`qtdrama-site`；仓库 `qthealth`、`qtdrama` 移交 quanttide-archive 归档，platform 与 `domains/quanttide-health`、`domains/quanttide-drama` 摘除子模块挂载，SSL 续期域名清单同步去掉两个 health 域名（`health.cloud.quanttide.com` 属 qtcloud-health，保留）
- 新建适配仓库 `quanttide-gitea`（Gitea 适配）与应用仓 `qtcloud-gitea`，`adapters/` 与根 README 目录树、适配仓清单同步
- 新建产品运营领域仓库 `quanttide-operation`（域英文名 `product-operation`），注册 20 个子模块：`apps/qtcloud-operation`、`packages/quanttide-operation-toolkit`、`examples/quanttide-operation-lab`、`data/` 十一项资产、`docs/` 六项文档；README 领域数 57 改 58，`domains/README.md` 目录树与领域清单补行
- 创始人语境里的 `operation/` 整片迁出至 `quanttide-context-of-product-operation`（产品运营领域语境仓）：课堂运营框架、运营云两端分工、阶段规划与当天日志；创始人与产品运营的上下文自此分离
- `AGENTS.md` 补「必查文档清单」第 0 步：查子模块先按 cwd 定位领域仓、读其 `.gitmodules`；四根表里 `categories/` 改述为跨领域聚合层、不承载事实源（此前写作「文档站、教程、手册、规范等」，会让同名范畴先命中聚合容器）
- 新建语用工程档案仓库 `quanttide-profile-of-pragmatic-engineering`：挂 `domains/quanttide-language` 的 `data/profile`，并在 `categories/quanttide-profile` 注册为 `domains/language`（README 目录树同步）
- 语用工程档案首批内容：`qtclass-lite/`、`qtconsult-lite/`——两个 lite 站点的文案语用走查（经验与不足各逐句对照）

## [1.4.0] - 2026-12-09

- `domains/quanttide-course` 业务数据全部出仓进 OSS：qtcloud-course lite `v0.1.0-rc.5`（课程清单改取学员站桶 `/catalog.json`，构建产物不再含课程名）、provider `v0.1.4`（seed 改读数据桶 `source/`，仓内 `data/` 删除）；Deploy Lite / Deploy Provider 全绿，`GET /courses` 由空数组恢复为 15 门课

- `domains/quanttide-course` lite `v0.1.0-rc.4`：AI写作课示例分工改回（对齐课堂 `provider/v0.1.5`）——课时 1 古代、课时 2 改现代、课时 3 改设定，rc.3 放错位置的现代示例与自由组合撤回；`lite.course.cloud.quanttide.com` 已刷新

- `domains/quanttide-course` lite `v0.1.0-rc.3` 上线课程云：AI写作课示例改现代夜市摆摊 × 落难女总裁（课时1、2 共用示例、自由组合移到课时3）；`lite.course.cloud.quanttide.com` 课件已刷新。发布阻塞一并修掉：组织级 `ALIYUN_ACCESS_KEY` 失效导致 Terraform `InvalidAccessKeyId`，在 qtcloud-course 仓级补设了有效密钥

- `domains/quanttide-course` AI写作课示例改为现代夜市摆摊 × 落难女总裁：课时1、2 共用同一示例（同一套骨架换壳后叙事逻辑一致），自由组合两个元素移到课时3（与约束卡同时生效）

- `domains/quanttide-game` 2048 分离独立仓：`apps/qtgame-merge` 的整局 2048 迁为新仓 `qtgame-2048`（双挂 `categories/quanttide-platform`），站点迁至 `2048.game.quanttide.com`（CDN 新接入、DNS CNAME、`*.game.quanttide.com` 证书入续期重绑清单），`qtgame-merge` 退为合并类游戏合集仓，`merge.game.quanttide.com` 指向同一站点继续可用；`qtcloud-game` 的 `games.json` 同步 repo 与站点字段

- `domains/quanttide-auth` 账号治理落地：线上清 13 条测试残留账号（16 → 3）、CEO办公室三人按「拼音用户名 + 随机密码」建号（`linliting`/`luoxiyun`/`mengjinman`，邮箱作登录凭证）并逐人飞书邮件发送账号密码、群内提醒查收验证，四人全部设为管理员；密码与邮箱口径写入 `domains/quanttide-auth` CHANGELOG

- `domains/quanttide-auth` `apps/qtcloud-auth` provider 运维端点系列（`provider/v0.1.0-beta.1` ~ `beta.3`）：`GET /admin/users` 列全量账号（剔除口令散列）、`PUT /admin/users/{login}/username`、`PUT /admin/users/{login}/email`、`PUT .../role`、`DELETE /admin/users/{login}`；运维接口不进网关，走 FC 直连 + `X-Admin-Token` 保持公网攻击面最小，`X-Admin-Token` 与 `admin` 口令取自 `quanttide-terraform-state`

- `domains/quanttide-auth` 站点上站：`src/lite` 改写为 React + Vite + TypeScript 并上 `lite.auth.cloud.quanttide.com`（`lite/v0.1.0-alpha.1`，`deploy-lite.yml` + `lite.tf`：私有 OSS + CDN 私有回源 + 强制 HTTPS + acme.sh DNS-01 单域名证书），随后修复登录遇网关 5xx（RDS 冷启动）直接失败的问题为唤醒自动重试（`lite/v0.1.0-alpha.2`）；`src/studio` 管理后台（Flutter）上 `studio.auth.cloud.quanttide.com`（`studio/v0.1.0-alpha.3`：系统账号页 + 冷启动唤醒重试）

- `domains/quanttide-auth` `apps/qtaccount` 移交 quanttide-archive 归档下线：仓库归档、域名 `qtaccount.*` 的 DNS 记录与 CDN 域名删除、OSS 存储桶删除，`quanttide-pay`/`quanttide-platform`/根仓的挂载与链接一并移除；platform 第二挂载点改指 React 版 `apps/qtcloud-auth`

- `qtgame-onet` **v0.1.0**（tag 触发发布）：官网 onet.game.quanttide.com 上线；TapTap 提审 `V-20261208`（App `1140579`，量潮连连看），资质三件（AI 声明、适龄 12、不处理个人信息）已提；game 指针 bump

- 新建应用 `qtgame-onet`（量潮连连看：8×6 盘面，两块同图两折以内连着就消，`src/index.html` 单文件零依赖）：挂 `domains/quanttide-game` 的 `apps/`，game 指针 bump；已上线 `onet.game.quanttide.com`（OSS 桶 `qtgame-onet-site` + CDN 私有回源），证书续期脚本补绑该子域

- 商务站下线：删除 CDN 域名 `business.quanttide.com`（含 DNS CNAME）与 OSS 桶 `qtbusiness-site`，撤掉 `qtcloud-business` 与 `qtbusiness` 指向该域名/桶的 `deploy-site` 流水线，组织主页移除「量潮商务中心」链接，`qtcloud-asset` 契约桶登记 34 → 33；`apps/qtbusiness` 从 `domains/quanttide-pay` 摘除（仓库已移交 quanttide-archive/qtbusiness 归档）；站点存储桶下线判定写入 `domains/quanttide-infra/docs/gallery`

- 新建应用 `qtcloud-drama`（量潮影视云——AI 短剧制作与运营的管理平台，骨架 README/CHANGELOG/LICENSE，Apache 2.0）：双挂 `domains/quanttide-drama` 的 `apps/` 与 `categories/quanttide-platform` 的 `apps/`，产品清单登记；首个 alpha 方向定为前期制作单（剧本拆场次与镜头、四态推进、导出镜头表）

- 新建 quanttide-library-of-drama-production 挂 `domains/quanttide-drama` 的 `data/library`：录入秘塔「全民开机」产品调研（C 端初稿工具，含对 B 端 qtcloud-drama studio 的参考边界）；drama 指针 bump

- 网络文学签约材料：`domains/quanttide-fiction` 的 `data/profile` 内容迁入 `default/`，新增 `urban-romance/`（`frontpage.md` 封面首页文案、`jinjiang.md` 签约申请表单字段）；新建 quanttide-library-of-fiction-production 挂 `domains/quanttide-fiction` 的 `data/library`，晋江签约申请规则总结落 `jingjiang/`（自 `domains/quanttide-write` 的 `data/library` 迁出）；fiction、write 双指针 bump

- `apps/qtweb` 迁至 quanttide-tech `apps/`：quanttide.com 门户归组织档案管理

- 新增影视制作档案仓 quanttide-profile-of-drama-production（挂 domains/quanttide-drama 的 data/profile）：`plays/`、`scripts/`、`images/`、`shots/` 四组自 quanttide-create 的 data/profile 移入，`images/` 更名 `concepts/`（对齐分镜脚本「概念图」叫法）；quanttide-create 与 quanttide-drama 双指针 bump
- 新增创始人短剧作品仓 quanttide-drama-of-founder（骨架同 comic-of-founder 体例：README、AGENTS、CHANGELOG、TODO、myst.yml、Pages 发布流线），一仓多挂：domains/quanttide-drama 的 assets/founder 与 defaults/quanttide-founder 的 assets/drama，双挂指针 bump
- 漫画分格迁仓：`quanttide-create` 的 `data/profile/panels` 迁入 quanttide-comic-of-founder，仓内按 作品 > 章节 > 格子 整理（`职场言情/1_咖啡厅重逢`、`2_雨夜未眠` 各四格，格子按格序重编号 `1.png` 起）；`qtcloud-create` lite 事实源改指新路径，`qtgame-love` 移除来源引用；`domains/quanttide-create`、`domains/quanttide-game`、`domains/quanttide-comic`、`defaults/quanttide-founder` 四指针 bump
- 新增创始人漫画作品仓 quanttide-comic-of-founder（骨架：README、AGENTS、CHANGELOG、TODO、myst.yml、Pages 发布流线），一仓多挂：domains/quanttide-comic 的 assets/founder 与 defaults/quanttide-founder 的 assets/comic，双挂指针 bump
- `domains/quanttide-org` 子模块指针 bump：原 qtorg 站点（`org.quanttide.com`）整体迁入 `apps/qtcloud-org` 的 lite——页面/组件/数据全量承接并发布 `lite/v0.1.0`（`lite.org.cloud.quanttide.com`）；`org.quanttide.com` 的 OSS 桶/CDN/DNS 已销毁、`apps/qtorg` 子模块卸载并归档仓库

- 新增 `apps/qtweb`（量潮开源社区）：quanttide.com 门户仓，呈现创始人、公司、联盟、实训基地等主体结构；qttech 部署同日迁 `tech.quanttide.com`（新桶 qttech-site + CDN 域名 + 静态托管，两站终点均已验证）

- `domains/quanttide-war`、`domains/quanttide-game` 子模块指针 bump：qtgame-war 推翻 Flutter 引擎与实验原型，改以孟良崮单文件 HTML 为基底并上站 war.game.quanttide.com；后续合入实验室定稿版（四支编制、两翼防线、炮火急袭）并拆除常驻教学层，context 草稿副本同步删除
- `domains/quanttide-agent` 子模块指针 bump：`data/profile` 的 zed 镜像新增 591ll（星枢无极，OpenAI-compatible）provider 共 24 模型，主力模型随本机同步为 zai GLM 5.3 Flash（API key 只存 OS keychain，不入库）
- 新增领域第二大脑 quanttide-fiction（量潮网络文学），挂载 domains/quanttide-fiction
- `domains/quanttide-game` 子模块指针 bump：quanttide-game-lab 移除 tycoon/war 实现与数据、`fixtures/` 迁 `tests/fixtures/`，专心 qtgame-love
- `qtcloud-game` 功能规划分拆：lite 只留结果侧（项目档案、看板显示、落地 1），过程侧（事实源、验收段、发布段、横切、落地 2/3）迁 `src/studio/doc/index.md`；双挂指针 bump
- `qtcloud-game` 初始化 `src/provider`（Go 服务端骨架：`/health` + Dockerfile + 路由测试）与 `src/cli`（Rust 客户端：`--server`/`--json` + `health` 探活，与本地 provider 打通）；双挂指针 bump
- `qtcloud-game` 初始化 `src/studio`（Flutter 工作台全平台骨架，analyze/test/build web 三绿）与 `src/site`（Vite + React 展示站，lint/test/build 三绿），附 `deploy-studio.yml` / `deploy-site.yml` 发布流水线（`studio/*`、`site/*` tag → OSS 桶 + CDN）；双挂指针 bump
- `qtcloud-market`、`qtcloud-create` 许可证由 CC BY 4.0 改为 Apache 2.0（LICENSE 与 README 同步），三处挂载指针 bump
- `qtcloud-game` 初始化 `src/lite` 只读展示站（qtclass 惯例：Vite + React + TS，标题页与测试，test/lint/build 三绿），附 `deploy-lite.yml` 发布流水线（`lite/*` tag → OSS 桶 + CDN）；双挂指针 bump
- 新建应用 `qtcloud-game`（量潮游戏云——游戏研发与运营的管理平台，骨架 README/CHANGELOG/LICENSE，Apache 2.0）：双挂 `domains/quanttide-game` 的 `apps/` 与 `categories/quanttide-platform` 的 `apps/`，产品清单同步登记
- `domains/quanttide-game` 新增子模块 `examples/quanttide-game-lab`（quanttide-game-lab，量潮游戏研发实验室：虚拟玩家智能体实验入口），README 补实验室表
- `defaults/quanttide-founder` → `domains/quanttide-game` 归档分拆：`data/archive` 的游戏主线归档 32 份（`game/` 29、`context/game/` 2、`profile/game/` 1）迁出至 `quanttide-archive-of-game-development`，按资产类型重排为十二类；源侧不留副本，各层指针更新
- `defaults/quanttide-founder` → `domains/quanttide-game` 日志分拆：`data/journal` 的 `game/` 分区 4 篇日志迁出至 `quanttide-journal-of-game-development`，按域/月重排（豫东战棋两篇入 `qtgame-war/`、研发反馈与奇迹暖暖构想两篇入 `default/`）；源侧不留副本，各层指针更新
- `domains/quanttide-game` 补全资产仓：新增 `data/archive`、`data/history`、`data/brochure`、`data/roadmap`、`data/insight` 与 `docs/bylaw`、`docs/specification`、`docs/handbook`、`docs/tutorial`、`docs/essay`（均对应 quanttide-{资产}-of-game-development，仓库初始化）；data/ 十一类与 docs/ 六类资产齐备，领域 README 改为数据/文档/应用三表
- `domains/quanttide-game` 新增子模块 `data/context`（quanttide-context-of-game-development，量潮游戏研发记忆）与 `data/journal`（quanttide-journal-of-game-development，量潮游戏研发日志）：仓库初始化，内容待补充
- `domains/quanttide-game` 新增子模块 `data/report`（quanttide-report-of-game-development，量潮游戏研发报告）：仓库初始化，内容待补充
- `defaults/quanttide-founder` → `domains/quanttide-game` 分拆：qtgame-love（恋爱游戏意图）与 qtgame-war（豫东战役战棋作战指令）两组内容迁出主体仓，落入 `quanttide-intention-of-game-development` 的 `qtgame-love/`、`qtgame-war/`；源仓 intention/roadmap 索引同步，各层指针更新，源侧不留副本
- `domains/quanttide-game` 新增子模块 `data/intention`（quanttide-intention-of-game-development，量潮游戏研发意图）：仓库初始化，内容待补充
- `domains/quanttide-game` 的 `apps/qtgame-tycoon` 发布 **v0.1.1**：一套源码多平台发布（自己官网 `dist/`、小红书 `dist-xhs/` + zip、TapTap `dist-taptap/` 三目标构建），移除 4399 渠道文案，小红书容器适配合入；GitHub Release v0.1.1
- `domains/quanttide-game` 新增子模块 `data/library`（quanttide-library-of-game-development，量潮游戏研发图书馆）：首收 `taptap/` 上架参考（H5 小游戏通道、上架流程、前置备案、物料规格、包体与 MCP 工具）与《TapTap 认证申请公函》模板
- 新增领域 `quanttide-comic`（漫画制作，英文名 comic-production）：领域第二大脑骨架并注册，参考 quanttide-drama
- quanttide-drama 中文命名改「影视制作」（原「戏剧制作」与 AI 短剧定位不符）：domains 清单行、域仓 README/AGENTS、TODO 同步；英文与仓名不变
- quanttide-create 定位补理由：高频迭代与中间过程记录，明确与 fiction（原文）、drama（成片）的分工
- 修订 quanttide-create 领域定位：用 AI 做内容的作坊（方法、半成品、未成形的项目），成片与上架归 drama；domains 清单行与域仓 README 同步
- 新建领域：quanttide-create（creative-work 创意工作）、quanttide-drama（drama-production 戏剧制作），注册入 domains 清单；勾选 TODO 中 quanttide-war 条目（已建）

### 新增

- 修订 `quanttide-drama` 领域定义：戏剧制作＝AI 短剧（含中长剧）的剧本、生成、成片、上架与复盘，原「排演、演出」舞台口径替换；domains 清单行与域仓 README/CHANGELOG 同步
- 新建领域 `domains/quanttide-game`（quanttide-game，游戏研发）并注册：挂载既有 `qtgame-tycoon`（模拟经营）与 `qtgame-war`（战旗，与兵旗推演域双挂）、新建业务入口 `qtgame`（React 网站：`/` 首页双游戏导航，`/tycoon` 模拟经营页收 HTML 版漫画手册链接）；站点按 quanttide-platform static-site 模式部署至 `game.quanttide.com`（OSS + CDN + 泛证书，main 提交自动发布）；domains/README 领域清单「核心技术工程」组课程研发后加行，根 README 领域数 52 → 53
- 新建领域 `domains/quanttide-audit`（quanttide-audit，审计管理）并注册：域仓挂载既有三仓——`docs/bylaw`（quanttide-bylaw-of-audit-management）、`packages/quanttide-audit-toolkit`（量潮审计工具箱）、`apps/qtcloud-audit`（量潮审计云）；domains/README 领域清单「职能与人力」组加行、目录树补 audit 并补回 market 漏行，根 README 领域数 51 → 52
- `domains/quanttide-business` 新增子模块 `examples/quanttide-business-lab`（quanttide-business-lab，商务拓展实验室）：商务云示例原型三页（p07-quotation-pricing、p10-quotation-tutorial、p14-customer-tier）自 `apps/qtcloud-business/examples/` 平移，源侧不留副本；实验室元仓 `categories/quanttide-laboratory` 双登记（`domains/quanttide-business-lab` + 实验室清单表），实验室 44 → 45

- `domains/quanttide-business` 新增子模块 `docs/bylaw`（quanttide-bylaw-of-business-development，商务拓展章程）：商务章程三篇（quotation、negotiation、payment-engineering）自 quanttide-bylaw-of-business-entity 的 `business/` 平移至 `intro/`；主体仓 bylaw 指针、导航与目录树同步

- `domains/quanttide-business` 新增子模块 `docs/handbook`（quanttide-handbook-of-business-development，商务拓展手册）：商务工作手册五篇（index、clarify、quotation、contract、negotiation）自 quanttide-handbook-of-business-entity 的 `qtdata/business/` 平移至 `intro/`，移除章程对照信息；主体仓 handbook 指针与导航同步

- `domains/quanttide-business` 新增子模块 `docs/essay`（quanttide-essay-of-business-development，商务拓展札记）：首篇工作论文提案《建立对客户的同理心》（商务谈判方法论，`negotitaion/customer-empathy.md`），自 `data/context/methodology/customer-perspective.md`《客户视角的关联性重构》重组迁入，源侧不留副本，context 指针同步

- `domains/quanttide-business` 新增子模块 `docs/gallery`（quanttide-gallery-of-business-development，商务拓展案例集）：业务线档案 `data/profile/quanttide-tech/`（qtclass、qtcloud、qtdata 共五篇）自 profile 仓迁入，源侧不留副本，profile 指针同步
- `domains/quanttide-crowd` 新增子模块 `apps/qtclass`（quanttide/qtclass，量潮课堂）：任务书归位课堂侧
- 新建领域仓库 `domains/quanttide-market`（quanttide-market，营销管理）：注册 `data/context`（quanttide-context-of-market-management，冷启动入口）与 `docs/tutorial`（quanttide-tutorial-of-market-management，教程聚合仓已有仓双挂）；领域清单归「品牌与运营」组，领域数 50 → 51
- `domains/quanttide-market` 补齐全套 20 类标准资产子模块（照量潮第二大脑 20 类定义）：`apps/qtcloud-market`、`packages/quanttide-market-toolkit`、`examples/quanttide-market-lab`、`data/` 新增十个、`docs/` 新增五个
- market 资产注册进范畴聚合仓：journal、roadmap、intention、insight、bylaw、specification、profile、handbook 八仓挂 `domains/market`（intention 为 `assets/market`），toolkit、laboratory 挂仓名路径，platform 挂 `apps/qtcloud-market`（教程聚合仓已有）
- 营销冷启动素材自 quanttide-meta 域迁入 quanttide-market 域：`data/journal` 六篇日志（2026-08-20 ~ 2026-11-03，含无声营销方法论与营销第二大脑）与《同理心》（归位 `data/insight`），源侧不留副本；`data/profile` 新增 `quanttide-tech/index.md` 与 `quanttide-academy/index.md`（内容、活动、渠道三线与实训基地教学实习模式，自日志提炼）
- `domains/quanttide-product` 补三子模块：`data/intention`（产品研发意图）、`data/roadmap`（产品研发路线图）、`docs/essay`（产品研发札记），三仓骨架初始化后注册
- `domains/quanttide-investor` 注册教程子模块 `docs/tutorial` → quanttide-tutorial-of-investor-relations，首篇《怎么根据问题判断投资人的水平与偏好》（判读投资人问题：当场记打在哪、隔天回看往哪钻）；教程聚合仓新增 `intro/investor-relations`（通识层 4 → 5，教程 74 → 75）
- `domains/quanttide-investor` 冷启动入口：注册语境子模块 `data/context`（quanttide-context-of-investor-relations，驱动层），照 relation/legal 惯例；其余资产按需创建不预建
- 新增领域仓库 `domains/quanttide-investor`（量潮投资者关系，investor-relations，`ir`）：初始化领域仓；领域清单表「业务与客户」组补登（仓名用完整单词 investor，不用缩写）；领域数 49 → 50
- `defaults/quanttide-alliance` 新增子模块 `apps/qtcrowd`（quanttide/qtcrowd，量潮众包平台），与 qtrecurit 同属联盟培养体系
- 新增领域仓库 `domains/quanttide-consult`（量潮咨询管理）：初始化领域仓，注册档案仓 `data/profile`（quanttide-profile-of-consulting-management，关系档案）；领域数 48 → 49，领域清单表补登咨询管理（consulting-management，`consult`）
- 新媒体运营领域新增三资产仓并注册子模块：`docs/gallery`（quanttide-gallery-of-social-media 案例集）、`docs/essay`（quanttide-essay-of-social-media 随笔）、`docs/bylaw`（quanttide-bylaw-of-social-media 章程），骨架照同类样本仓初始化；media 指针更新
- 新增领域仓库 `domains/quanttide-store`（量潮门店管理）：初始化领域仓，注册应用 `apps/qtstore`（量潮门店中心）；`qtstore` 的 `examples/site` 迁入四页门店中心 HTML（自 quanttide-founder context 仓 `default/laboratory/`，先写后删）；领域数 47 → 48，领域清单表补登门店管理（store-management，`store`），TODO 勾选
- 云计算领域资产随领域规范改名并入 `domains/quanttide-infra`：`quanttide-{profile,tutorial,handbook,specification}-of-cloud-computing` → `*-of-infrastructure`，`quanttide-usercase-of-cloud-computing` → `quanttide-gallery-of-infrastructure`，`quanttide-industry-report-of-cloud-computing` → `quanttide-essay-of-infrastructure`；六仓入库 infra 领域仓（data/profile + docs/tutorial、handbook、specification、gallery、essay），各仓标题与 GitHub 描述同步，教程/档案/标准三个聚合仓的子模块引用同步改名
- 招聘考核课题立项评审章程归位联盟：《量潮招聘考核课题立项评审章程》自 `domains/quanttide-human` 的章程仓（`recuritment/proposal.md`）迁入 `defaults/quanttide-alliance` 章程仓 `qtrecurit/proposal.md`，与招聘审计章程同区；两主体指针同步
- CONTRIBUTING 新增「defaults 分拆 domains」一节：领域内容分拆的一般方法（盘点归属、先写后删、移交改写、收口复核），以 qtgame-war 分拆为范例
- qtgame-war 内容分拆至 `domains/quanttide-war`：quanttide-founder 五资产仓的 `qtgame-war/` 分区迁出为 `quanttide-{类型}-of-war-gaming` 五个新仓（roadmap、profile、insight、brochure、 intention），`docs/tutorial` 的 `war/` 三部曲迁入 `quanttide-tutorial-of-war-gaming` 的 `intro/`；quanttide-war 注册 `data/` 五个子模块，README 改为数据/文档/应用三表；领域清单表补登兵旗推演（war-gaming，`war`）
- 新增领域仓库 `domains/quanttide-war`（量潮兵旗推演）：初始化领域仓，注册教程子模块 `docs/tutorial` → `quanttide-tutorial-of-war-gaming`；领域数 46 → 47
- 教程仓新增子模块 `advanced/war-gaming`（量潮兵旗推演教程）：教程由 73 增至 74（高级层 10 → 11，军事学分组）

- defaults/ 四件套配全：README 补「主体分离原则」（归属判定与已确认口径），新增 AGENTS.md（归属判断与迁移纪律）、CONTRIBUTING.md（接入与维护约定）、STATUS.md（主体形态快照）
- defaults/ 归属判定补边界：服务看付费属性（免费/付费为主要边界，切分线由用户画）；口径不外推，已裁决口径只覆盖已裁决对象
- defaults/ 写入顶层依据：能开源的全部开源、由联盟托管；闭源部分商业化；商业产出不断回流开源升级体系

### 变更

- `apps/qtclass` 发布 lite/v0.1.4：任务书 12 → 19 篇（qtcrowd 六篇 + academy study 迁入，正文与档案字节一致），两把尺 tags 19/19 全量标注，Deploy Lite 已部署 OSS/CDN
- qtcrowd 任务书下线站点、集中入档并上线 qtclass lite：站点任务清单清空（0 任务，站点与 `data/profile` 解耦），`data/profile` 为事实源（六篇保留，集中 learn 十篇、academy 三篇），lite 任务书 12 → 19 篇
- `apps/qtrecurit` 发布 site/v0.3.0：招聘官网增加实训基地主体（教学实习），岗位档案按 2026-11 政策重排（公司 5 岗高级岗位、基地 14 岗细分全量；兼职删除改走渠道合作）；Deploy Site 工作流自动部署
- 招聘门户落地路线（portal.md）删除：多租户三期随商业模式暂缓、dmu 已下线；`docs/specification/recruitment` 用户裁决保留 human 侧
- 招聘手册两篇归档联盟：问卷调研手册与招聘手册（均描述已废弃流程）零改动归档至联盟归档站 `handbook/qtrecurit/`，human 侧删除；human 侧招聘痕迹清零
- 招聘解耦收尾：招聘评估操作手册与人事云 AI 初筛三件套归档至联盟归档仓（零改动）；`domains/quanttide-human` 摘除 `apps/qtrecurit` 挂载，招聘正本统一在联盟
- 招聘内容迁入联盟收尾：《报名方式与简历、求职信要求》《招聘即人才供应链》平移至联盟档案/洞察仓（零改动）；招聘意图新建联盟意图仓（quanttide-intention-of-innovation-alliance，`data/intention`）迁入；大连医科大学课题组招聘启事用户判过时，直接删除不留归档
- 考核方式档案迁入联盟：《考核方式》（「微型创业」式考核正本）自 quanttide-human 档案仓平移至联盟 `data/profile/qtrecurit/assessment.md`，问卷旧口径同步更新为「投递后直接进群」；源侧索引与两链指针同步
- qtrecurit 端定位裁决落地：Studio 重定位为企业/招聘者工作台（第一版只服务量潮，dogfooding）并移除候选人透明窗口整套实现；Lite 归求职者端（待建）；三篇商业文档与产品路线图阶段二至四标注暂缓（暂时不考虑商业模式）；qtcloud-human 与 qtrecurit 解耦，人事云侧重绩效
- 联盟侧文档对齐《量潮招聘考核课题立项评审章程》：`data/roadmap` 选题制考核条目挂章程指针（双轴独立评审），`data/profile`《人才孵化器》与产品路线图清除章程禁止措辞（降本增效、AI 辅助、无指标的「优化」）改为可核算/可检查表述，`apps/qtrecurit` CLI 补章程边界注记（批量与统计属采集管道工程目标，不构成课题立项方向依据）

- 实训基地管理职能从联盟主体分离：`defaults/quanttide-alliance` 四个子仓（`context`、`brochure`、`journal`、`profile`）的 `qtacademy/` 全部内容按资产类型移入 `defaults/quanttide-academy` 对应仓的 `default/`，联盟侧不保留副本；联盟 README 补边界声明，两仓 CHANGELOG 同步
- `defaults/quanttide-academy` 配齐 `data/`（11 个）与 `docs/`（6 个）子模块，按命名契约 `quanttide-{类型}-of-training-base` 新建；`apps/` 与 `examples/` 保持原样。`data/library` 与 `data/profile` 由仓库内直接组织改为子模块，原各一份文档迁入对应新仓
- 领域更名：`quanttide-language` 的领域名由「语言分析」（`language-analysis`）改为「语用工程」（`pragmatic-engineering`）。领域仓 README 概述重写为「语言在实际使用情境中的意义与效果」，语境仓更名为 `quanttide-context-of-pragmatic-engineering`，登记表与目录树同步；缩写与目录名仍为 `language`
- 登记表补登 `quanttide-devops`：英文名 `devops-engineering`，缩写 `devops`，中文名仍为「DevOps 工程」（原表缺该域一行）
- `quanttide-devops` 生命周期「开发」阶段名由 `code` 改为 `develop`，与 `quanttide-code`（软件工程）区分：手册 `stage/code.md` 更名 `stage/develop.md`，生命周期索引、站内链接、`myst.yml` 与意图仓阶段表同步。命令改名 `code` → `develop` 单独排期，已在 `qtcloud-devops` 的 `src/cli/ROADMAP.md` 立项，当前命令仍为 `code`
- 主体目录更名：`defaults/quanttide-innovation-alliance` → `defaults/quanttide-alliance`。GitHub 仓库 `quanttide/quanttide-innovation-alliance` 同步更名为 `quanttide/quanttide-alliance`，`.gitmodules` 段名、路径、URL 与 `defaults/README.md` 主体清单一并更新；子模块内容不变

### 移除

- `domains/quanttide-crowd` 移除子模块 `apps/qtcrowd`（量潮众包平台网站仓）：站点任务书下线、与 `data/profile` 解耦后不再挂载；qtcrowd 仓保留（另挂 defaults/quanttide-alliance、categories/quanttide-platform）

## [1.3.0] - 2026-10-15

### 变更

- 范畴轴目录更名：`assets/` → `categories/`，中文名由「资产」改为「范畴」。`.gitmodules` 十二条挂载路径与子模块段名同步；根级文档（README、CONTRIBUTING、范畴库 README）中该轴的路径与称谓一并更新；子模块内容与其指针不变
- `adapters/quanttide-feishu` 实验室 `quanttide-feishu-lab` 收为骨架：与平台仓 `apps/qtcloud-feishu`
  （`src/cli/`）功能重复的实现删除（基础单元、串联器、执行器、测试设施与设计文档），正本在平台仓；
  平台仓文档同步去除对实验室的同步拷贝依赖；元仓库 `categories/quanttide-laboratory` 的实验室指针同步

## [1.2.0] - 2026-10-13

### 新增

- 新增主体档案 `defaults/quanttide-founder` 子模块：创始人（自然人主体）创业档案，与 quanttide-tech（公司）、quanttide-academy（实训基地）、quanttide-innovation-alliance（联盟）并列；`defaults/README.md` 主体清单同步

- 新增领域实验室 `quanttide-search-lab`（搜索工程）：云端建仓，双登记为领域仓 `domains/quanttide-search/examples/quanttide-search-lab` 与元仓库 `assets/quanttide-laboratory/domains/quanttide-search-lab`，实验室清单计数 38 → 39
- 新增领域教程仓 `quanttide-tutorial-of-search-engineering`（`domains/quanttide-search/docs/tutorial`）：首篇《从零写一个搜索程序：让搜索变准的最小循环》在 `intro/loop.md`，写作规范（每一步代码亲手跑通）写进 CONTRIBUTING；语境草稿 `context/tutorial/search-loop` 出箱
- 新增领域意图仓 `quanttide-intention-of-search-engineering`（`domains/quanttide-search/data/intention`）：领域 `index.md` 的问题、与常见实现的差别、已知限制移入 `index.md`（缘起、目标与约束），商业模式入 `business-model.md`；领域页只留系统结构与去处
- 新增领域路线图仓 `quanttide-roadmap-of-search-engineering`（`domains/quanttide-search/data/roadmap`）：意图管远景、路线图管近景；近景规划入 `intro/index.md`
- 新增领域洞察仓 `quanttide-insight-of-search-engineering`（`domains/quanttide-search/data/insight`）：从实践中提炼的认知，空仓起步

- 新增领域第二大脑 `domains/quanttide-legal`（法务管理，英文全称 `legal-management`，缩写 `legal`）：领域仓库与语境子模块 `data/context`（`quanttide-context-of-legal-management`）；journal、archive、brochure 等其余数据资产暂未创建

- `adapters/quanttide-feishu` 挂载两个新子模块：`docs/gallery` 案例集（`quanttide-gallery-of-feishu-platform`）与 `data/insight` 洞察（`quanttide-insight-of-feishu-platform`），均空仓起步
- `adapters/quanttide-feishu` 标准库新增 `packages/python`：Python 包骨架（包名 `quanttide-feishu`，`uv run pytest` 两测通过）
- `adapters/quanttide-feishu` 应用新增 `src/cli`：Rust CLI 骨架（命令 `qtcloud-feishu`，fmt/clippy -D warnings 双绿）

### 移除

- 移除根目录 `ROADMAP.md`：内容停在「验证期 0.6.x 目标」，与现状（v1.2.0、founder 重新接入主体轴）矛盾；版本规划归 CHANGELOG 与各主体/领域仓的 ROADMAP，根仓不再维护独立路线图。AGENTS.md 中的四处引用一并删除

- 移除数字资产契约 `.quanttide/asset/contract.yaml`：只登记了 7 项资产，而 `.gitmodules` 已有 63 个子模块，长期与唯一事实源脱节。资产组成的唯一事实源回归 `.gitmodules` 与各轴 README；契约机制本身仍归 `domains/quanttide-asset`
- `ROADMAP.md` 同步移除 0.6.x 中依赖该契约的两项目标（契约完备、关联声明），`default/README.md` 接入约定与 `.quanttide/README.md` 契约清单中的引用一并删除

### 变更

- `domains/quanttide-meta`（元工程）长名正式定为 `meta-engineering`：语境、章程、规格、日志、图书馆、路线图、教程七个仓库的英文名改为 `-of-meta-engineering`；README 补「定位：哲学的实现」——哲学是理论，元工程把哲学命题落成可运行的体系
- 引用方同步更新：`assets/quanttide-journal`、`assets/quanttide-roadmap`、`assets/quanttide-bylaw`、`assets/quanttide-tutorial` 的子模块 URL，以及 `quanttide-bylaw-of-asset-management` 命名契约中的示例（`quanttide-library-of-meta-engineering`）

### 新增

- `domains/quanttide-meta` 补齐 `data/`：归档、宣传册、历史、洞察、档案、报告六个新仓库；`data/intention` 由普通目录改为独立子模块（`quanttide-intention-of-meta-engineering`）
- `domains/quanttide-meta` 补齐 `docs/`：札记、案例集、手册三个新仓库
- `domains/quanttide-meta` 的 `apps/` 挂载量潮云（`qtcloud`）与量潮咨询云（`qtconsult`）


### 新增

- 适配轴新增 `adapters/quanttide-github`（量潮 GitHub 适配，英文全称 `github-platform`）：适配仓库，含语境子模块 `data/context`（`quanttide-context-of-github-platform`）
- 适配轴新增 `adapters/quanttide-hermes`（量潮 Hermes 智能体，英文全称 `hermes-agent`）：适配仓库，含语境子模块 `data/context`（`quanttide-context-of-hermes-agent`）


### 新增

- 适配轴新增 `adapters/quanttide-pi`（量潮 Pi 智能体）：适配仓库，含语境子模块 `data/context`（`quanttide-context-of-pi-agent`）
- 新增标准库 `quanttide-pi-toolkit`（量潮 Pi 智能体标准库）：登记为 `adapters/quanttide-pi/packages/quanttide-pi-toolkit`（适配轴）与 `assets/quanttide-toolkit/adapters/quanttide-pi-toolkit`（标准库元仓库新增 `adapters/` 分区）
- 初始化 `quanttide-pi-toolkit` 的 Rust 库 `packages/rust`（`quanttide-pi` 0.1.0）：领域常量、版本导出与集成测试
- `quanttide-pi-toolkit` 新增 Rust 发布流水线 `.github/workflows/release-rust.yml`（`rust/*` 标签触发：质量门 → crates.io → GitHub Release）
- `adapters/quanttide-pi` 新增案例集子模块 `docs/gallery`（`quanttide-gallery-of-pi-agent`）：案例的公开展示层，脱敏后入库
- `adapters/quanttide-pi` 新增手册子模块 `docs/handbook`（`quanttide-handbook-of-pi-agent`）：Pi 智能体操作规范与做法
- `adapters/quanttide-pi` 新增档案子模块 `data/profile`（`quanttide-profile-of-pi-agent`）：Pi 智能体适配的资产档案


### 新增

- 新增领域第二大脑 `domains/quanttide-algorithm`（算法工程，英文全称 `algorithm-engineering`，缩写 `algorithm`）：领域仓库与语境子模块 `data/context`（`quanttide-context-of-algorithm-engineering`），语境仓库的 `laboratory/` 收录首个实验（内容归属分类）；journal、archive、brochure 等其余数据资产暂未创建
- `domains/quanttide-algorithm` 新增意图子模块 `data/intention`（`quanttide-intention-of-algorithm-engineering`），收录首个意图：算法自动孵化机制
- `domains/quanttide-algorithm` 新增洞察子模块 `data/insight`（`quanttide-insight-of-algorithm-engineering`），收录首条洞察：算法候选的入口
- `domains/quanttide-algorithm` 新增档案子模块 `data/profile`（`quanttide-profile-of-algorithm-engineering`），收录首个资产档案：资产分类器
- 新增领域第二大脑 `domains/quanttide-language`（语言分析，英文全称 `language-analysis`，缩写 `language`）：领域仓库与语境子模块 `data/context`（`quanttide-context-of-language-analysis`）；journal、archive、brochure 等其余数据资产暂未创建
- 新增领域第二大脑 `domains/quanttide-credit`（信用管理，英文全称 `credit-management`，缩写 `credit`）：领域仓库与语境子模块 `data/context`（`quanttide-context-of-credit-management`）、章程子模块 `docs/bylaw`（`quanttide-bylaw-of-credit-management`）、规格子模块 `docs/specification`（`quanttide-specification-of-credit-management`）；journal、archive、brochure 等其余数据资产暂未创建
- 新增领域第二大脑 `domains/quanttide-infra`（基础设施，英文全称 `infrastructure`，缩写 `infra`）：领域仓库与语境子模块 `data/context`（`quanttide-context-of-infrastructure`）；journal、archive、brochure 等其余数据资产暂未创建。登记表中原「云计算工程」一行随领域命名改为「基础设施」
- 新增领域第二大脑 `domains/quanttide-search`（搜索工程，英文全称 `search-engineering`，缩写 `search`）：领域仓库与语境子模块 `data/context`（`quanttide-context-of-search-engineering`）；journal、archive、brochure 等其余数据资产暂未创建


### 变更

- `quanttide-tutorial-of-business-entity`（量潮科技工作教程）发布 v0.7.0：领域内容全部迁出，收敛为主体层；新增 v0.7.0 发布记录
- `assets/quanttide-tutorial`（教程聚合容器）发布 v0.2.0：分层重整、按学科聚合 73 个教程子仓库
- `default/quanttide-tech` 更新 `docs/tutorial` 子模块指针至 v0.7.0


### 变更

- `assets/quanttide-tutorial` 按分层+学科重整：`data/` 扁平结构改为三层，层序即学习顺序 `general`（通识）→ `disciplines`（学科）→ `default`（主体）；不设领域层，33 个量潮领域教程按学科并入 `disciplines/`（学科 6 → 10）；70 个教程子仓库全量登记，目录名取长名；补 README 分层清单、AGENTS、CONTRIBUTING、ROADMAP、LICENSE
- `assets/quanttide-tutorial/default/company`（量潮科技工作教程）ROADMAP 重写为「内容迁出：公司教程 → 领域教程」：32 篇领域内容迁往对应 `quanttide-tutorial-of-*`，23 篇主体性内容（入门、定义、业务线、公司代表职务说明书）留库并逐条说明理由
- 新增教程仓库 `quanttide-tutorial-of-market-management`（量潮营销管理教程），登记为 `assets/quanttide-tutorial` 的 `disciplines/management/market-management`（教程 70 → 71）；量潮科技工作教程的市场营销章节迁入该仓库
- 量潮科技工作教程的标准化章节迁入元工程教程 `quanttide-tutorial-of-philosophy`，落为 `standardization.md`、`bylaw.md`；ROADMAP 迁出清单 34 篇 / 留在 20 篇
- 量潮科技工作教程删除 `org/company-representative.md`（公司代表制度）
- 量潮科技工作教程领域内容全部迁出，收敛为主体层（只讲量潮科技自己怎么做）：28 篇迁入 12 个领域教程仓库，1 篇占位删除；`myst.yml` 目录收敛为入口、绪论、六条业务线、附录
- 新增教程仓库 `quanttide-tutorial-of-business-development`（量潮商务拓展教程）、`quanttide-tutorial-of-deliberation-management`（量潮议事管理教程），登记为 `disciplines/management/` 下子模块（教程 71 → 73，学科 69）

## [1.1.1] - 2026-09-29

### 变更

- 实验室仓库统一改名：`quanttide-laboratory-of-{英文}` → `quanttide-{域短名}-lab`（37 个云端仓改名，如 knowledge-work → `quanttide-work-lab`；各域仓子模块路径 `examples/default` → `examples/{域短名}-lab`，`assets/quanttide-laboratory` 登记表同步）
- `assets/quanttide-laboratory` 按元仓库范式重整：分区 `defaults/`（主体 1）+ `domains/`（领域 35）+ `independent/`（无领域 2），38 个实验室登记为子模块（gitlink），README 增「层」分类清单，补 ROADMAP 与 AGENTS

## [1.1.0] - 2026-09-29

### 变更

- 领域仓库改名：`domains/quanttide-academics` → `domains/quanttide-research`（缩写由 `academics` 改为 `research`，英文全称 `academic-research` 不变）

### 新增

- 新增第四条正交轴——适配轴（`adapters/`）：领域→应用的转换层，不承载事实源（README、AGENTS.md 同步）
- 新增 `adapters/quanttide-feishu` 子模块：飞书适配（CC BY 4.0 许可证，适配轴首个适配仓库）
- 新增 `default/quanttide-academy` 子模块：实训基地（CC BY 4.0 许可证），不设下级子仓库
- 新增 `domains/quanttide-relation` 子模块：公共关系（CC BY 4.0 许可证）
   - 注册子模块：`data/context`、`data/journal`、`data/archive`、`data/brochure`

## [1.0.0] - 2026-09-09

### 新增

- 新增 `domains/quanttide-work` 子模块：知识工作（CC BY 4.0 许可证）
   - 注册子模块：`apps/qtcloud-work`、`packages/quanttide-work-toolkit`、`examples/default`
   - 注册子模块：`data/context`、`data/journal`、`data/profile`、`data/intention`、`data/roadmap`、`data/insight`、`data/brochure`、`data/report`、`data/library`、`data/history`、`data/archive`
   - 注册子模块：`docs/bylaw`、`docs/handbook`、`docs/specification`、`docs/tutorial`、`docs/essay`、`docs/gallery`
- 新增 `domains/quanttide-design` 子模块：交互设计（CC BY 4.0 许可证）
   - 注册子模块：`apps/qtcloud-design`、`packages/quanttide-design-toolkit`、`examples/default`
   - 注册子模块：`data/context`、`data/journal`、`data/intention`
- 新增 `domains/quanttide-entrep` 子模块：创业管理（CC BY 4.0 许可证）
   - 注册子模块：`apps/qtcloud-entrep`、`packages/quanttide-entrep-toolkit`、`examples/default`
   - 注册子模块：`data/context`、`data/journal`、`data/intention`
- 新增 `domains/quanttide-alliance` 子模块：联盟管理（CC BY 4.0 许可证）
   - 注册子模块：`apps/qtcloud-alliance`、`packages/quanttide-alliance-toolkit`、`examples/default`
   - 注册子模块：`data/context`、`data/journal`、`data/intention`
- 新增 `domains/quanttide-crowd` 子模块：众包管理（CC BY 4.0 许可证）
   - 注册子模块：`apps/qtcloud-crowd`、`packages/quanttide-crowd-toolkit`、`examples/default`
   - 注册子模块：`data/context`、`data/journal`、`data/intention`
- 新增 `domains/quanttide-docs` 子模块：文档工程（CC BY 4.0 许可证）
   - 注册子模块：`apps/qtcloud-docs`、`packages/quanttide-docs-toolkit`、`examples/default`
   - 注册子模块：`data/context`、`data/journal`、`data/intention`
- 新增 `domains/quanttide-learn` 子模块：学习管理（CC BY 4.0 许可证）
   - 注册子模块：`apps/qtcloud-learn`、`packages/quanttide-learn-toolkit`、`examples/default`
   - 注册子模块：`data/context`、`data/journal`、`data/intention`
- 新增 `domains/quanttide-growth` 子模块：增长管理（CC BY 4.0 许可证）
   - 注册子模块：`data/journal`、`data/profile`、`data/brochure`
   - 注册子模块：`apps/qtgrowth`、`packages/quanttide-growth-toolkit`、`examples/default`
- 新增 `assets/quanttide-bylaw` 子模块：章程聚合容器（`default/company` → quanttide-bylaw-of-business-entity；`domains/` 下 5 个领域章程）
- 新增 `assets/quanttide-insight` 子模块：洞察聚合容器（`default/company` → quanttide-insight-of-business-entity；`domains/` 下 17 个领域洞察）
- 新增 `domains/quanttide-academics` 子模块：学术研究（CC BY 4.0 许可证）
   - 注册子模块：`apps/qtacademics`（学术黄页）、`docs/specification`、`docs/tutorial`
- 新增 `domains/quanttide-persona` 子模块：数字分身（CC BY 4.0 许可证）
   - 注册子模块：`data/profile`（数字分身档案，quanttide-profile-of-digital-persona）
- 移除 `domains/quanttide-persona` 及 `quanttide-profile-of-digital-persona`：取消「数字分身」领域概念（清除挂载与仓库）

### 变更

- 取消「联盟管理」概念：删除 `default/quanttide-alliance` 挂载及全部联盟相关仓库（quanttide-alliance、qtalliance、qtcloud-alliance、quanttide-alliance-toolkit、quanttide-{context,intention,journal,laboratory}-of-alliance-management、quanttide-{profile,ledger,handbook}-of-alliance），同步清理聚合容器（platform/profile/journal）与文档
- `domains/quanttide-alliance` 迁移至 `default/quanttide-alliance`：联盟管理领域仓库转为联盟法人主体档案（移除 `apps/qtcloud-alliance`、`packages/quanttide-alliance-toolkit`、`examples/default`、`data/context`、`data/journal`、`data/intention` 全部子模块）

- `assets/quanttide-profile`：重新初始化工作档案聚合容器（清理过期文件后重建），注册 36 个档案子模块（`default/company` + `domains/` 下 35 个领域档案，全量对齐）
- `assets/quanttide-roadmap`：补充注册 10 个蓝图子模块（`default/company` + `domains/` 下 12 个领域蓝图，全量对齐 13 个）
- 文档格式章程迁移：公司章程 `docs/format.md` → `quanttide-bylaw-of-document-engineering/format/index.md`（经 `domains/quanttide-docs/docs/bylaw` 挂载，标题升级为《量潮文档格式章程》，公司层级约定升级为社区约定）
- `domains/README.md`：领域清单英文命名按实际仓库对齐——课程研发 `course-development`、写作管理 `narrative-engineering`、众包管理 `crowd-sourcing`、客户关系 `customer-relations`
- 沟通管理英文命名采用 `communication-management`（面向管理者视角）；10 个 `quanttide-*-of-communication` 仓库更名 `of-communication-management`，引用与子模块指针同步更新

## [0.5.1] - 2026-08-16

### 新增

- 新增 `default/README.md`：法人主体档案说明（公司已接入，预留实训基地、联盟等主体）
- 新增 `domains/quanttide-secret` 子模块：密码管理（CC BY 4.0 许可证）
   - 注册子模块：`apps/qtcloud-secret`、`packages/quanttide-secret-toolkit`、`examples/default`
- 新增 `domains/quanttide-security` 子模块：安全工程（CC BY 4.0 许可证）
   - 注册子模块：`apps/qtcloud-security`、`packages/quanttide-security-toolkit`、`examples/default`
   - 注册子模块：`data/context`、`data/journal`
   - 注册子模块：`data/intention`（意图仓库，含统一规范三原则产品思路）
- 新增 `domains/quanttide-health` 子模块：健康管理（CC BY 4.0 许可证）
   - 注册子模块：`apps/qtcloud-health`、`packages/quanttide-health-toolkit`、`examples/default`
   - 注册子模块：`data/context`、`data/journal`
   - 注册子模块：`data/intention`（意图仓库，含个人/家庭/企业 + 数据安全产品思路）

### 变更

- README：架构补充主体轴（default/ 法人主体档案），领域数量修正为 27
- CONTRIBUTING：构建与子模块示例路径改为现有仓库（quanttide-handbook）
- ROADMAP：推进至 0.5.0 已达成，新增 0.6.x 目标
- AGENTS：三轴架构、default 路径约定更新为法人主体档案
- 移除 `assets/quanttide-index-toolkit`、`assets/quanttide-meta-toolkit` 子模块，收纳至 `assets/quanttide-toolkit/packages/`（标准库元仓库）
- 网络安全领域更名「安全工程」：中文名定为安全工程，英文命名定为 `security-engineering`（实验室仓库同步更名：quanttide-laboratory-of-software-security → quanttide-laboratory-of-security-engineering）
- README/ROADMAP/AGENTS：新增「统一规范」元原则（统一结构/信息集中/关联分析），0.6.x 目标补充关联声明与统一云模式

## [0.5.0] - 2026-08-10

### 移除

- 移除 `default/quanttide-founder` 子模块引用：创始人档案不再纳入根仓库体系（远端仓库保留，独立演进）

### 变更

- 更新子模块引用：`assets/quanttide-platform`、`default/quanttide-tech`、`domains/quanttide-business`、`domains/quanttide-course`、`domains/quanttide-execute`

## [0.4.11] - 2026-08-10

### 新增

- 新增 `domains/quanttide-project` 子模块：项目管理（CC BY 4.0 许可证）
   - 注册子模块：`apps/qtcloud-project`、`docs/handbook`、`docs/tutorial`、`docs/specification`、`packages/quanttide-project-toolkit`

## [0.4.10] - 2026-07-12

### 新增

- 新增 `domains/quanttide-execute` 子模块：执行管理（CC BY 4.0 许可证）
   - 新增 `apps/qtcloud-execute` 子模块：执行云服务

### 变更

- 更新子模块引用：`domains/quanttide-execute`

## [0.4.9] - 2026-07-12

### 新增

- 新增 `domains/quanttide-org` 子模块：组织管理（CC BY 4.0 许可证）

### 变更

- 更新子模块引用：`domains/quanttide-business`、`domains/quanttide-strategy`

### 移除

- 删除 `scripts/quanttide-sync.sh`：自动同步脚本（改用 qtcloud-devops 替代）

## [0.4.8] - 2026-07-12

### 新增

- 新增 `domains/quanttide-business` 子模块：商务拓展（CC BY 4.0 许可证）

### 变更

- 更新子模块引用：`assets/quanttide-handbook`、`default/quanttide-tech`、`domains/quanttide-data`
- 移除废弃子模块引用：`qtcloud-auth`

## [0.4.7] - 2026-07-11

### 新增

- 新增 `domains/quanttide-auth` 子模块：身份认证（CC BY 4.0 许可证）
- 新增 `domains/quanttide-pay` 子模块：支付工程（CC BY 4.0 许可证）

## [0.4.6] - 2026-07-08

### 新增

- 新增 `domains/quanttide-connect` 子模块：沟通管理（CC BY 4.0 许可证）

### 变更

- 更新子模块引用：`default/quanttide-tech`、`domains/quanttide-agent`、`domains/quanttide-data`、`domains/quanttide-strategy`

## [0.4.5] - 2026-07-08

### 新增

- 新增 `domains/quanttide-product` 子模块：产品研发
- 新增 `domains/quanttide-strategy` 子模块：战略管理（CC BY 4.0 许可证）
- 新增 `domains/quanttide-course` 子模块：课程研发

### 变更

- 更新子模块引用：`default/quanttide-founder`、`default/quanttide-tech`、`domains/quanttide-agent`、`domains/quanttide-think` 等

## [0.4.4] - 2026-06-04

### 变更

- `domains/quanttide-human` 初始化为 v0.1.0（含 apps/、docs/、examples/、packages/ 子模块）
- 更新子模块引用：`default/quanttide-tech`、`domains/quanttide-write`

## [0.4.3] - 2026-05-30

### 新增

- 新增 `domains/quanttide-hr` 子模块：人力资源

### 变更

- 更新子模块引用：`assets/quanttide-platform`、`default/quanttide-founder`、`default/quanttide-tech`、`domains/quanttide-innov`

## [0.4.2] - 2026-05-30

### 新增

- 新增 `domains/quanttide-finance` 子模块：财务管理
- 新增 `domains/quanttide-innov` 子模块：创新管理

## [0.4.1] - 2026-05-27

### 新增

- 新增 `domains/quanttide-meta` 子模块：元工程
- 新增 `domains/quanttide-econ` 子模块：经济建模

### 变更

- 更新 domains/README.md：补充新增领域到目录清单

## [0.4.0] - 2026-05-25

### 变更

- 更新子模块引用：
  - `assets/quanttide-platform`
  - `default/quanttide-founder`
  - `default/quanttide-tech`
  - `domains/quanttide-code`
  - `domains/quanttide-devops`
  - `domains/quanttide-knowl`
  - `domains/quanttide-think`

## [0.3.3] - 2026-05-23

### 变更

- 更新子模块引用：
  - `assets/quanttide-roadmap`（新增 default/company）
  - `assets/quanttide-tutorial`（重命名 qtdata/ 为 data/）

## [0.3.2] - 2026-05-23

### 新增

- 新增 `assets/quanttide-roadmap` 子模块：量潮工作蓝图
- 新增 `assets/quanttide-roadmap/default/founder` 子模块（quanttide-memory-of-founder）
- 新增 `assets/quanttide-roadmap/domains/agent` 子模块（quanttide-roadmap-of-agent-engineering）
- 新增 `assets/quanttide-roadmap/domains/devops` 子模块（quanttide-roadmap-of-devops）

### 变更

- 更新子模块引用：
  - `default/quanttide-founder`（更新 docs/memory 子模块引用）
  - `domains/quanttide-agent`（新增 docs/roadmap 子模块）
  - `assets/quanttide-roadmap`（初始化并添加 3 个子模块）

## [0.3.1] - 2026-05-22

### 新增

- 新增 `domains/quanttide-code` 子模块：软件工程领域
- 新增 `domains/quanttide-code/apps/qtcloud-code` 子模块
- 新增 `domains/quanttide-code/examples/default` 子模块

### 变更

- 更新子模块引用：
  - `default/quanttide-founder`
  - `domains/quanttide-knowl`

## [0.3.0] - 2026-05-22

### 新增

- 新增 `domains/quanttide-knowl` 子模块：知识工程领域
- 新增 `domains/quanttide-devops` 子模块：DevOps 工程领域
- 新增 `domains/quanttide-agent` 子模块：智能体工程领域

### 变更

- AGENTS.md：从 assets/quanttide-platform 同步 CLI 工具、SKILL 索引、AI 执行指引
- 更新子模块引用：`domains/quanttide-knowl` → v0.1.0（含 packages/toolkit）

## [0.2.4] - 2026-05-22

### 变更

- 更新子模块引用：
  - `assets/quanttide-platform`
  - `default/quanttide-founder`
  - `default/quanttide-tech`

## [0.2.3] - 2026-05-18

### 变更

- 更新子模块引用：
  - `assets/quanttide-platform`
  - `default/quanttide-founder`
  - `default/quanttide-tech`
  - `domains/quanttide-asset`

## [0.2.2] - 2026-05-08

### 变更

- 更新子模块引用：
  - `default/quanttide-founder` → v0.6.2
  - `default/quanttide-tech` → v0.5.1-1
  - `assets/quanttide-platform` → v0.4.2-2

## [0.2.1] - 2026-05-01

### 变更

- 更新子模块引用：
  - `assets/quanttide-platform`
  - `assets/quanttide-tutorial`
  - `default/quanttide-founder`
  - `default/quanttide-tech`
  - `domains/quanttide-asset`
  - `domains/quanttide-data`

## [0.2.0] - 2026-04-30

### 新增

- 新增 `assets/quanttide-tutorial` 子模块：教程指南
- 新增 `domains/quanttide-media` 子模块：媒体资产领域

### 变更

- 更新子模块引用：
  - `assets/quanttide-handbook` → v0.0.1-2
  - `assets/quanttide-journal` → heads/master
  - `assets/quanttide-platform` → v0.1.2-118
  - `assets/quanttide-profile` → v0.0.5-1
  - `assets/quanttide-specification` → 0.0.1-2
  - `default/quanttide-founder` → v0.2.1-376
  - `default/quanttide-tech` → v0.1.2-60
  - `domains/quanttide-asset` → v0.1.1-14
  - `domains/quanttide-data` → 0.0.1-5

## [0.1.3] - 2026-04-26

### 变更

- 更新 11 个子模块引用

## [0.1.2] - 2026-04-25

### 新增

- 新增 `domains/quanttide-think` 子模块：认知工程领域

### 变更

- 重构 `domains/README.md`：补充领域定义、命名规则和完整清单

## [0.1.1] - 2026-04-25

### 新增

- 新增 `domains/quanttide-asset` 子模块：资产管理领域

### 变更

- 更新子模块引用：
  - `default/quanttide-founder` → v0.2.1-378
  - `default/quanttide-tech` → v0.1.2-82
  - `domains/quanttide-data` → 0.0.1-22
  - `assets/quanttide-profile` → v0.0.5-2
  - `assets/quanttide-specification` → 0.0.1-2
  - `assets/quanttide-handbook` → v0.0.1-2
  - `assets/quanttide-journal`

## [0.1.0] - 2026-04-16

### 验证期

从探索期进入验证期，架构重构为双轴模型。

#### 新增

- 新增 `default/` 目录：默认模板仓库
- 新增 `default/quanttide-founder` 子模块：创始人档案
- 新增 `default/quanttide-tech` 子模块：科技档案
- 新增 `assets/quanttide-platform` 子模块：量潮平台
- 新增 `assets/quanttide-journal` 子模块：工作日志
- 新增 `.agents/` 目录：Agent 技能
- 新增 `.quanttide/` 目录：配置契约文件
- 新增 GitHub releases：v0.0.2, v0.0.3, v0.0.4

#### 变更

- 架构重构：`asset/` → `assets/`、`domain/` → `domains/`
- 子模块命名：使用仓库名作为目录名
- 简化文档：删除 index.md、meta/ 目录
- 合并文档：meta/self.md 内容合并到 README.md

## [0.0.4] - 2026-03-05

### 变更

- 更新子模块引用：
  - asset/handbook v0.0.1-1：新增 AGENTS.md
  - asset/profile v0.0.5：更新子模块和元数据
  - asset/specification 0.0.1-1：新增工程规范
  - domain/quanttide-data：新增数据领域

## [0.0.3] - 2026-03-05

### 新增

- 新增 asset/handbook 子模块：量潮工作手册
- 新增 asset/specification 子模块：量潮工程规范
- 新增 domain/quanttide-data 子模块：量潮数据领域

### 变更

- 重构元数据管理架构：各子模块独立维护 meta/ 目录
- 精简主仓库 metadata.md，指向子模块元数据避免重复维护
- 更新子模块引用：
  - asset/profile：新增 meta 目录
  - asset/handbook：新增 meta 目录

## [0.0.2] - 2026-03-05

### 变更

- 新增 meta/ 目录：元数据统一管理
- 更新子模块引用：
  - asset/profile v0.0.4
  - asset/profile/domain/asset v0.0.3
- 元数据迁移至主仓库统一管理

## [0.0.1] - 2026-03-04

### 探索期

初始化项目结构，建立知识管理体系基础框架。

- 初始化项目结构
- 添加 `asset/` 目录 - 量潮资产（工程标准、工作档案）
- 添加 `domain/` 目录 - 量潮领域（数据工程等）
- 新增 `asset/README.md` - 量潮资产说明文档
- 新增 `domain/README.md` - 量潮领域说明文档
- 新增 `CHANGELOG.md` - 更新日志
- 新增 `ROADMAP.md` - 路线图
- 新增 `CONTRIBUTING.md` - 贡献指南
- 新增 `AGENTS.md` - Agent 工作指南
- 添加 `index.md` - 项目概述和架构说明
- 添加 `README.md` - 快速开始指南
