# 贡献指南

欢迎贡献量潮第二大脑项目！本文档提供贡献相关指南。


## 贡献方式

- 报告问题：通过 GitHub Issues 反馈
- 提交修改：通过 Pull Request 贡献代码或文档

## 开发环境

### 子模块管理

```bash
# 克隆包含子模块的仓库
git clone --recurse-submodules https://github.com/quanttide/quanttide.git

# 或先克隆再初始化子模块
git clone https://github.com/quanttide/quanttide.git
git submodule update --init --recursive

# 更新所有子模块
git submodule update --remote

# 更新特定子模块
git submodule update --init --remote categories/quanttide-profile
```

### 构建命令

对于 Jupyter Book 文档项目（如 categories/quanttide-handbook）：

```bash
# 进入子模块目录
cd categories/quanttide-handbook

# 构建 HTML（单文件方式，避免 EISDIR 错误）
jupyter-book build index.md --site

# 构建并预览
jupyter-book start .

# 清理构建文件
jupyter-book clean .
```

对于 Python 项目（如 domains/quanttide-data）：

```bash
cd domains/quanttide-data

# 显示所有可用命令
make help

# 运行所有测试
make test

# 运行特定测试
make test-fixtures
```

### 验证清单

- [ ] 所有内部链接指向已存在的文件
- [ ] `_toc.yml` 中引用的文件均已创建
- [ ] YAML 文件语法正确
- [ ] 新增文件已添加到 `_toc.yml`
- [ ] 构建无错误

## 提交规范

### 文件命名

- 使用小写字母
- 单词间用下划线 `_` 分隔
- 示例：`agent.md`、`product_roadmap.md`

### Markdown 风格

- 标题使用中文或英文，保持一致性
- 列表使用 `-` 或 `1.`，保持统一
- 代码块标注语言：` ```python `、` ```bash ` 等
- 链接使用相对路径，内部引用用 `[文字](目录/文件.md)`

### 目录结构

```
板块名/
├── index.md        # 板块入口，内容摘要
├── README.md       # 板块说明（可选）
├── 子1.md
└── 子目录主题/
    ├── index.md
    └── 内容.md
```

### 提交信息规范

- 使用中文或英文，保持一致性
- 提交应包含完整且独立的变更

格式：
```
<type>: <subject>

<body>
```

类型说明：
- `feat`: 新功能
- `fix`: 修复问题
- `docs`: 文档修改
- `style`: 格式调整（不影响内容）
- `refactor`: 重构
- `chore`: 其他修改

示例：
```
docs: 更新数据工程教程

- 添加数据建模章节
- 修正链接错误
```

## 提交流程

1. **Fork 仓库**
2. **创建分支**：`git checkout -b feature/xxx` 或 `git checkout -b fix/xxx`
3. **进行修改**
4. **验证构建**：`jupyter-book build index.md --site`
5. **提交更改**
6. **推送分支**：`git push origin branch-name`
7. **创建 Pull Request**

## 稿件工作流：草稿箱与正式仓

文章、分析、报告这类**稿件类产出**，走「草稿箱 → 审核 → 正式仓」三步。未经审核的稿子不进正式仓。

### 三步

1. **草稿箱**：稿件先落到对应的语境仓（`domains/{name}/data/context/`），并**就地把原稿编辑成稿**——文件名与位置不动，草稿箱里放的就该是可直接读的成稿，不是待加工的素材堆。
2. **审核**：由创始人（iGuo）在手机端逐篇过，逐篇说「通过」或指出要改哪里。
3. **移入正式仓**：**全部通过之后**，才把稿件移到正式仓的对应位置（如论文入 `docs/essay/`，并按主题归位到 `intro/`、`metaphysics/`、`ethics/` 等目录），**草稿箱侧移走、不留副本**。

### 为什么这么走

- 草稿箱是「读到即可判」的地方：稿件在里面就是成稿形态
- 正式仓只收录**已通过**的内容，读者看到的就是终态
- 移动、不留副本，保证同一篇稿子在任何时刻只有一个真源

### 纪律

- **不抢跑**：整理好 ≠ 通过。没有明确「通过」之前，不往正式仓移
- **移完要收拾**：正文里的相对链接（如 `../ethics/index.md`）在新位置逐条校对；草稿箱侧的文件删除
- **跨仓移动**：草稿箱仓与正式仓各提交一次（移出 / 收录），再按子模块分层流程更新父仓指针

## 新仓初始化：照样本抄骨架

新建子模块仓库（领域仓、教程仓等）按此初始化。惯例的事实源是仓里现成的同类样本，不是历史会话记录，也不凭记忆自创。

### 样本

| 仓库类型 | 样本 | 骨架 |
|------|------|------|
| 领域仓 | `domains/quanttide-legal` | README、AGENTS、CHANGELOG、LICENSE（CC BY 4.0）；首批子模块（如 `docs/tutorial`）随初始化注册 |
| 教程仓 | 任一 `quanttide-tutorial-of-*` | README、CHANGELOG、index.md、myst.yml、LICENSE（CC BY 4.0） |

### 流程

1. 在临时工作目录建仓，照样本抄骨架文件，只换仓名与一句定位
2. 推 GitHub：`gh repo create quanttide/<仓名> --public --description "<定位>" --source . --push`
3. 父仓注册：`git submodule add https://github.com/quanttide/<仓名>.git <路径>`，同步更新父仓 README 清单（目录树、计数）与 CHANGELOG

### 注册位置：领域轴与范畴轴

通常每个标准化单元都是一个领域轴和一个范畴轴：单元同时注册进所属领域仓与所属范畴仓。例如 `qtcloud-consult` 属于 consult 领域和 platform 范畴——分别挂 `domains/quanttide-consult` 的 `apps/` 与 `categories/quanttide-platform` 的 `apps/`（产品清单同步登记）。两处各自提交推送，父仓逐层 bump。

### 子模块挂载规则

**挂载位置**：子模块挂在它所属的轴根路径下，域仓内部固定五目录——`data/`（陈述性记忆资产）、`docs/`（程序性记忆资产）、`apps/`（可部署应用）、`packages/`（共享库）、`examples/`（实验室）。defaults / categories 仓同构。域仓自身只存骨架直录文件（README、AGENTS、CHANGELOG、LICENSE、.gitmodules），凡有独立仓、要独立演进的内容一律子模块。

**仓名规律**：资产仓 `quanttide-<资产>-of-<域英文名>`（域英文名取 domains/ 清单第二列，如 `fiction-production`）；域仓名用短名（`quanttide-comic`，清单英文名列才是全称）；实验室 `quanttide-<域短名>-lab`；共享库 `quanttide-<域>-toolkit`；应用 `qtcloud-<域>` 或 `qt<域>`。同一仓的 submodule key、path、url 三者一致。

**有内容才挂**：冷启动不预建空资产仓——先有内容，建仓随内容走；域的 data/、docs/ 下空目录不是待办清单。

**一仓多挂**：同一仓可挂多处，路径名表语义。例：`quanttide-fiction-of-founder` 同时挂 founder 的 `assets/fiction`（创作土壤在创始人第二大脑）与 fiction 领域的 `assets/founder`（表所有者）。两处各自提交推送。

**挂载流程**：① `git submodule add`（暂存与提交连成一条命令）② 父仓 README 目录表加行 + CHANGELOG 记 ③ 子模块推送后父仓 bump 指针并推送 ④ 根仓逐层 bump 至 0 ahead。跨仓移动先写后删（新仓推完才删源），见「移动纪律」。

### 禁止

- **禁止自创骨架文件**：样本里没有的文件不加，样本里有的逐个抄全
- **禁止初始化夹带迁移**：初始化提交只含骨架；内容迁移是另一个任务、另一次提交
- **禁止暂存后离开**：`git submodule add` 会自动暂存，暂存与提交连成一条命令，中间不插入其他编辑——本仓是多会话共享工作区，游离的暂存会被并行会话的提交卷走
- **禁止自造命名**：仓名、目录名、清单分组名归用户；现行标准里查不到分组时，拟一个并报告

## defaults 分拆 domains：领域内容分拆

主体仓（`defaults/{name}`）里长出的领域内容成熟后，分拆进领域仓（`domains/{name}`）。以 qtgame-war 分拆为范例（2026-10-30，5 仓 31 文件 + 教程 3 篇）。

### 盘点：先找全，再动手

1. `grep -r "{旧名}"` 扫主体仓全部子模块，列出内容落点清单（哪仓哪分区、几个文件）——牵连点常不止一处：qtgame-war 就横跨五个资产仓的 `qtgame-war/` 分区、`docs/tutorial` 的 `war/`、`assets/qtgame-war` 子模块、`data/journal/game/` 日志与 `data/context` 残留
2. 逐处判断归属：**资产按类型迁**——roadmap 归 roadmap、profile 归 profile，各迁成 `quanttide-{类型}-of-war-gaming` 独立仓；代码仓挂领域仓 `apps/`；教程迁教程仓
3. 列出**不迁的**并写明理由：日志是主体轴记录（创始人做过什么），不是领域资产，且一篇可能混多个主题（qtgame-war 研发对话里夹着另一个游戏的想法），硬迁要拆篇——领域日志从分拆后的新领域仓起记

### 执行顺序：先写后删，逐仓收口

1. 新仓收内容（照「新仓初始化」建骨架），**先写后删**：新仓推完才动源仓
2. 源仓删分区，同步清根 index / README / myst.yml 的指向条目（含空 TOC 块），记 CHANGELOG，提交推送
3. 领域仓注册 `data/` 子模块，README 改数据/文档/应用三表，记 CHANGELOG
4. 主体仓 bump 指针 + CHANGELOG；根仓 bump 主体/领域/教程聚合三指针，领域清单表补登，CHANGELOG 记；不相关的在途改动（并行会话的）不碰

### 移交时改写

- 旧路径互链随迁改指向（`assets/qtgame-war` → `quanttide-war` 的 `apps/qtgame-war`；「创始人档案仓分区」→ 新资产仓名）
- 分区头的定位句按独立仓体例改写（「`xxx/` 分区收…」→「本仓收…」）
- 篇间同级相对链接不用改（同目录平移，链接形态不变）

### 收口复核

- 全仓 `grep -r "{旧名}"`：残留只该是两类——正文历史叙述（提往事，不是路径）与历史 CHANGELOG 记录（历史条目不改）；指向新落点（如 `apps/qtgame-war`）的互链不算残留

## 移动纪律：移走不留副本

凡是从一处移到另一处的内容，**来源侧删除，不留副本**——稿件、日志、档案、素材一视同仁。同一份内容在任何时刻只保留一个真源，两处并存就是两个真源。

- 移动＝目标仓收录 + 来源仓删除，两个仓各提交一次，再按子模块分层流程更新父仓指针；
- 来源侧的目录留着（预留给后续内容落进来），只删已移走的文件；
- 移入后逐条校对正文里的相对链接，指向新位置。

## 常见任务

### 添加新文档

1. 在对应目录下创建 `.md` 文件
2. 更新该目录的 `index.md`
3. 在 `_toc.yml` 中注册文件
4. 运行 `jupyter-book build index.md --site` 验证

### 添加新板块

1. 创建目录（遵循命名规范：小写、复数）
2. 创建 `index.md` 介绍板块内容
3. 在根目录 `index.md` 板块边界部分添加说明
4. 在 `_toc.yml` 中注册
5. 运行构建验证

### 更新子模块

```bash
# 拉取子模块最新代码
git submodule update --init --recursive

# 进入子模块并切换到最新
cd categories/quanttide-handbook
git checkout origin/main

# 更新父仓库引用
cd ../..
git add quanttide-handbook
git commit -m "Update handbook submodule to latest"
```

### 子模块最佳实践

**1. 始终在父仓库操作**
- 子模块变更应在子模块仓库独立提交推送
- 父仓库仅更新子模块引用（commit hash）

**2. 更新子模块流程**
```bash
# 方式一：在父仓库中更新（推荐）
git submodule update --init --remote categories/quanttide-handbook

# 方式二：进入子模块手动更新
cd categories/quanttide-handbook
git fetch origin
git checkout origin/main
cd ..
git add quanttide-handbook
git commit -m "Update submodule"
```

**3. 查看子模块状态**
```bash
# 查看所有子模块状态
git submodule status

# 查看特定子模块是否有新提交
git submodule summary categories/quanttide-handbook
```

## 维护规则

- 没有人类指令，禁止增加引用

## 注意事项

- 本项目为文档和知识库项目，无需传统 lint/test 流程
- Jupyter Book 2.x 版本使用 `jupyter-book build .` 会报 EISDIR 错误，需使用单文件构建
- 更新目录结构后需同步更新 index.md、README.md、_toc.yml 三处
- 子模块更新后需要提交父仓库的子模块引用变更

## 联系方式

如有疑问，可通过 GitHub Issues 联系维护者。
