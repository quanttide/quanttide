# 产品云 lite / studio 内容核验（2026-12-10）

核验对象：`domains/quanttide-product/apps/qtcloud-product`（本地仓 src/lite、src/studio、src/site + 两个线上站）。

## 结论

「产品云 Lite 放的信息都是厨房的，不是餐厅的」成立，且比说法更重一层：**lite 与 studio 不是「都偏内部」，而是同一份 `release.json` 的两个壳**，lite 把 studio 的发布轨道平铺成页面的一段；餐厅侧内容全仓零命中。

## 线上实测

- `lite.product.cloud.quanttide.com` 首页只有「产品」清单两项：量潮产品云、量潮课堂；每项结论句是「已发 2 站，还差 2 站」「已发 2 站」。
- `/products/qtcloud-product` 详情页五段：结构（官网/工作台/服务端/命令行/小程序 的版本与阶段）、需求（用户故事地图，仅 qtclass 有）、原型（内嵌 `qtclass/prototype-lite.html`）、计划（qtclass 九阶段 P0/P1）、发布情况（GitHub Release / 官网 / FlatPark / Snap）。页面级信息全是版本、图纸、排期、出货站。
- `studio.product.cloud.quanttide.com` 线上：顶部「量潮产品云 v0.1.0-beta.7 · 工作台」，叶签「发布 / 未到位 / 下一步」，首屏「2 / 4 站已发 · 未发：FlatPark、Snap」，更新于 2026-12-05——与 lite 的发布情况同数据同日期。

## 代码侧

- `src/lite/src/data/products.json` 只有 `qtcloud-product`、`qtclass` 两项；`versions.json` 把 lite 的 scope 记为「小程序」，线上却是 Web。
- lite 的数据源：`versions.json`（组件阶段）、`requirement.json`（故事地图）、`prototype.json`（原型页）、`plan.json`（迭代阶段）、`release.json`（发布轨道）。`App.tsx` 两处硬编码 `const SELF = 'qtcloud-product'`，说明当前设计意图就是「产品云自身的研发看板」。
- `src/studio/lib/screens/`：workbench / release / plan（署名审批）/ gaps 四屏，读服务端 `/releases/current`，不可达时退回 `assets/data/release.json`。
- 全仓 `grep 配方|菜谱|商品|餐厅|厨房` 在 src 与 docs 内零命中；`src/site/src/App.tsx` 只有「产品架构 / 产品状态 / 产品发布」三段。

## 越位与附带问题

1. lite 里混进了量潮课堂（qtclass）的需求、原型、九阶段计划——课堂属另一朵云/另一域，跨域内容进了产品云 lite。
2. lite 与 studio 数据同构，没有各自的读者与内容边界：lite 没有「能领走什么」，studio 缺少配方加工（方案指定、配方沉淀）的动作。
3. 「小程序」这个 scope 名与实际交付形态（Web）不一致。

## 待定

lite 改成什么由用户定；建议方向：只留配方货架——每份配方的用途、适用场景、取用入口（AI 抄一遍可验证），版本/阶段/排期/发布轨道全部退回 studio。
