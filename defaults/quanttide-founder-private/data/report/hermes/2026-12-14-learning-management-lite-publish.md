# 学习管理四个阶段方案上架咨询云数据面

日期：2026-12-14
动作：用 `qtcloud-consult` CLI 把学习管理的四个阶段方案上架到生产数据面。

## 上架前的事实

- 数据面（`https://api.quanttide.com/qtcloud-consult`）原有 5 条，全是方向级：consulting-management、learning-management、software-engineering、vibe-coding、vibe-working，**子方案一条都没有**。
- `learning-management` 父记录与档案 `index.md` 对拍逐字节一致（description、title、content 全同），无需 update。
- 因此本次改动（engage 的加分、offboard 的班委周会）此前在数据面上无处可去——它们长在子方案文件里。

## 做了什么

按 `docs/user-guide/solution.md` 的口径把四个档案文件各摘成一条 JSON（`name` = `learning-management-<阶段>`，`parent` = `learning-management`，`title`/`description` 取 frontmatter，`content` 去掉 frontmatter、H1 与 description 行——与父记录当时的摘法一致），逐条 `solution create`：

| name | 结果 | id |
|---|---|---|
| learning-management-enroll | 新建 | c32c9b66-e729-42ac-9a43-752d6b16129b |
| learning-management-onboard | 新建 | c19814f5-b8af-4796-a43e-0db827d6102d |
| learning-management-engage | 新建 | 5fc9f96e-4e11-4860-9d18-8122dd2d9f21 |
| learning-management-offboard | 新建 | e81e06e8-3009-4d26-92c6-55bdb8c5cb31 |

JSON 留底：`~/.hermes/cache/scratch/qtcloud-consult-solutions/*.json`（按文档「方案文件是一次性载体，不必入库」；档案是正本，随时可重新摘）。

**中途故障**：前两次 `create` 返回 `502 auth_upstream_unavailable`（身份云上游不可用），第三次起恢复，重试后两条均建成。不是凭据问题——凭据文件 `~/.config/quanttide/credentials.json` 在，同一令牌后续写操作全部成功。

## 验收

- `solution list` 从 5 条变 9 条，四条子方案都带「（子方案，父：learning-management）」。
- 四条 `content`/`title`/`description` 与档案逐字节一致（Python difflib 对拍，0 差异），`parent` 字段正确。
- 关键词落位：`第二个人经手` 只在 `learning-management-engage`，`成文规则没预料到的新情况` 只在 `learning-management-offboard`。
- lite（`lite.consult.cloud.quanttide.com`）刷新即见，未发版：清单出现 9 张卡；点进「在班」能看到加分段与硬约束，点进「出班」能看到班委周会五条判据与修正后的举例；反馈段照常渲染成判定列表。

## 发现的缺陷（未处理）

`qtcloud-consult solution list --parent <X>` 过滤不生效：传 `learning-management`、`software-engineering` 或任何值，都返回全量（先 5 条后 9 条，内容不变）。文档 `src/cli/README.md` 与 `docs/api-references/cli.md` 都把它写成「只看某个父方案下的子方案」。未开 issue，等用户拍。

## 遗留

其它方向的子方案同样一条未上架：`software-engineering-{clarify,summarize,verify}`、`consulting-management-{clarify,summarize,verify}` 在数据面上均查无此条（`solution get` 报「数据面上没有方案」）。本次只动了用户点名的学习管理。

## 下架（同日，用户指令）

用户随后要求「子方案下架」，四条全部 `solution delete` 删除（前两条同样先撞 502、重试后成功）。回读验收：`solution list` 退回 5 条、`GET /solutions` 返回 5 条、四条 `solution get` 均报「数据面上没有方案」、父记录 `learning-management` 仍在且内容未动、lite 刷新后只剩 5 张卡。JSON 留底仍在 scratch，要再上架重新 `create` 即可。

**由此暴露的一处既有文案问题（未改）**：父记录的处方写着「各阶段的完整方案见同目录同名文件」，这是档案内部的说法——数据面上从来没有过这四个文件，lite 读者照着这句话无处可点。子方案上架期间它成立，下架后再次落空。要不要改这句，等用户拍。

