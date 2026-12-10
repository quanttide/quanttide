# 产品档案从 lite 迁到 studio（2026-12-10）

落点：`domains/quanttide-product/apps/qtcloud-product`，提交 `44fe68e`（未推送）。

## 改了什么

- **数据**：六份真实业务数据从 `src/lite/src/data/` 迁到 `src/studio/assets/data/product/`（清单、结构、需求、原型、计划、发布轨道），原型页迁到 `src/studio/assets/prototype/qtclass/prototype-lite.html`。用 `git mv`，历史跟着走。
- **工作台**：侧栏新增「产品」屏（`products_screen.dart`），点一行进 `product_detail_screen.dart`，五段铺开——结构（组件版本 + 四点阵阶段）、需求（画像 + 活动/任务/故事）、原型（页清单可点开原型页）、计划（P0/P1 + 待外部依赖）、发布情况（站状态、日期或线上地址）。新增 `product_models.dart`、`product_loader.dart`，依赖加 `url_launcher`。
- **生成器**：`src/scripts/gen-versions.mjs` 的发布轨道输入改为 studio 的产品档案，`versions.json` 输出 site 与 studio 两处；`lite` scope 名从「小程序」改为「餐厅端」；deploy-studio.yml 构建前补跑生成器。
- **lite**：整站换成一张架构说明页，六段内容是常量（四个端位、两层关系、配方四个位置、四朵云各治一种混乱、客户与验收、去工作台的出口），不再打包任何数据与原型；测试改为验内容与两条边界（无清单、无版本号）。
- **文档**：仓根 `docs/intro`（五面表与边界）、lite 四分区、studio 四分区（intro/user-guide/api-references/dev-guide）、AGENTS.md、CONTRIBUTING.md、两份 CHANGELOG、VERSION→0.1.0-beta.8。

## 怎么验的

- `npm test`（lite）8 项通过，`npm run lint` 干净，`npm run build` 产物里已无 `qtclass/` 目录。
- `flutter analyze` 无告警；`flutter test` 13 项通过（新增产品档案 5 项：清单、产品云详情、课堂详情、未载入兜底、模型派生）。
- `flutter build web --release` 起本地静态服务逐屏看过：产品清单、产品云结构段（五组件带阶段）、课堂详情（需求/原型/计划/发布四段）、原型资源 `assets/assets/prototype/...` 返回 200。
- 线上仍为旧版：`lite.product.cloud.quanttide.com` 是产品清单，`studio.product.cloud.quanttide.com` 只有三屏。要上线需推送并打 `lite/*`、`studio/*` tag。

## 没做的

- 提交只在子模块里，父仓 `quanttide-product` 指针与根仓未动、未推送（按三层推的规矩留给下一轮）。
- 线上部署未触发；lite 新首页与你今天那段口述的措辞，我按我的理解落成六段，措辞要改直接说哪一段。
- 工作台产品屏读的是打包数据，不走 provider 接口（provider 目前只服务 `assets/data/` 的跨 scope 档案）。

## 上线记录（2026-12-10）

- 三层指针推到远端：apps/qtcloud-product → domains/quanttide-product → 根仓，三层 HEAD 与 origin/main 一致。
- 两个 tag：`lite/v0.1.0-rc.5`、`studio/v0.1.0-beta.8`（均指向 44fe68e）；Deploy Lite 与 Deploy Studio 两条流水线 success，逐 job 无 skipped 步骤。
- 线上回读：
  - `lite.product.cloud.quanttide.com` 标题「量潮产品云 · 产品架构」，bundle `assets/index-C_OlqF0A.js` 命中「四个端位」「门店与中央厨房」，旧文案「已发 2 站，还差 2 站」已消失。
  - `studio.product.cloud.quanttide.com` 顶部 v0.1.0-beta.8，侧栏出现「产品」屏，`assets/assets/data/release.json` 的 product 为 0.1.0-beta.8，`assets/assets/data/product/products.json` 可读，原型页 `assets/assets/prototype/qtclass/prototype-lite.html` 返回 200；浏览器点开产品屏与课堂详情，需求四层与发布轨道都渲染正常。
- 顺带发现：`lite/v0.1.0-rc.4` 那次 Deploy Lite 是 failure（2026-12-08），线上此前停在更早的版本；本次 rc.5 成功已覆盖。

## 追加：lite 改成两幅关系图（0.1.0-rc.6）

- 依据：创始人指出 lite 违反「展示而非告知」——卡片多、次要信息多；框架不变的是两级关系（产品之间＝门店与中央厨房，产品之内＝餐厅与后厨），其余是暂定表述。
- 实现：`App.tsx` 只剩两幅内联 SVG（352×210、340×196）；门店节点 `role="button"` + `aria-pressed`，点/回车切换第二幅图注；文字只剩标签（门店、中央厨房、site 店招、lite 餐厅、studio 后厨、cli 给 AI、provider · 事实只存一份）与图注。
- 删除：四端位卡片、配方四步、四朵云各治什么混乱、客户与验收、去工作台出口段；页面已无 `<p>`。
- 测试：6 项，守图形结构、交互与两条边界（无段落、无卡片类名、无版本号/发布字样）。
- 上线：`lite/v0.1.0-rc.6`，Deploy Lite success，线上 bundle `assets/index-Bl9ezcF2.js` 命中「门店与中央厨房」、旧串「四个端位」消失；三层指针推到 cd70e5b / 739171c。
- 未定：第二幅图目前对所有门店画同一套内部组成（图注标门店名）；每家门店内部是否真的一样，未确认，也没画「哪朵云供哪家门店」的对应。
