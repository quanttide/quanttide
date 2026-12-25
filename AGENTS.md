# AGENTS.md - Agent 工作指南

本文档为 Agent（包括 CodeBuddy、Claude Code、Cursor、GitHub Copilot 等）在本仓库中工作提供指南。

## 核心记忆

### 项目定位

量潮第二大脑 (quanttide) 是量潮知识管理体系的根仓库，采用 Git 子模块架构管理多个独立的文档和代码模块。

### 核心架构思想

1. **正交分解**：分离"范畴轴"（How it runs，categories/）、"领域轴"（What it expresses，domains/）、"主体轴"（Who it is，defaults/ 法人主体档案）与"适配轴"（How it connects，adapters/ 领域→应用的转换层，不承载事实源）
2. **单一事实源**：子模块独立演进，父仓库只追踪引用；共享服务（如 qtcloud-data）既是可部署服务也是开发依赖
3. **知识即代码**：文档、标准、工具、示例统一版本控制
4. **统一规范**：正交分解管结构（怎么分），统一规范管一致性（怎么统一）——领域第二大脑遵循统一结构（data/ + docs/ + apps/ + packages/ + examples/）、信息集中回流、跨领域关联可分析

### 子模块管理
- 子模块独立维护，父仓库只追踪引用
- **禁止**：直接在父仓库修改子模块文件
- **必须**：在子模块仓库独立提交推送，父仓库只更新引用
- **新增子模块仓库**：初始化规则（样本、流程、禁止）以 [CONTRIBUTING.md](CONTRIBUTING.md) 的「新仓初始化」节为准，本文件不重复

### 关键文档索引

| 文档 | 用途 |
|------|------|
| [README.md](README.md) | 快速开始、目录结构、架构思想 |
| [CONTRIBUTING.md](CONTRIBUTING.md) | 贡献指南、开发环境、提交流程、常见任务 |
| [CHANGELOG.md](CHANGELOG.md) | 版本变更记录 |
| [.quanttide/README.md](.quanttide/README.md) | 元数据与契约文件说明 |

### 人机协作范式

1. **最小干预**：仅在用户明确请求时操作
2. **信息复用**：优先使用已有文档内容
3. **查询契约**：维护前先读取 .quanttide/ 获取资产契约与上下文
4. **维护记录**：修改后同步更新 CHANGELOG.md
5. **验证优先**：完成后运行构建命令验证
6. **原子提交**：每次提交包含完整独立变更

## 必查文档清单

### 第 0 步：查子模块先定位领域仓

任何「查看/修改某个目录、某个仓」的请求，先按 cwd 定位当前领域仓，读它自己的 `.gitmodules`，再去看那个子模块。

- 资产正本在 `domains/<域>/` 下：`docs/`、`data/`、`apps/`、`packages/`、`examples/`
- `categories/` 是跨领域聚合层，不在里面承载事实源；`categories/quanttide-handbook` 与 `domains/<域>/docs/handbook` 是两层，同名不代同位置
- 用户说「本领域的 X 仓库」「这个 X 仓」指的是域内 `-of-<域>` 子模块（如 `quanttide-specification-of-data-engineering`），不是 `categories/quanttide-specification`

### 首次进入项目时必读

| 顺序 | 文档 | 查阅内容 |
|------|------|----------|
| 1 | [README.md](README.md) | 项目结构、快速开始命令、目录结构 |
| 3 | 本文件 (AGENTS.md) | 人机协作范式、工作流程 |

### 执行具体任务时必查

| 任务类型 | 必查文档 | 查阅内容 |
|----------|----------|----------|
| **修改文档/添加内容** | 所在目录的 `index.md` | 内容结构、关联关系、分类边界 |
| **修改文档/添加内容** | 所在项目的 `_toc.yml` | 文件注册状态、目录结构 |
| **修改文档/添加内容** | [CONTRIBUTING.md](CONTRIBUTING.md) | 文件命名规范、Markdown风格、目录结构规范 |
| **提交代码** | [CONTRIBUTING.md](CONTRIBUTING.md) | 提交信息格式、提交流程 |
| **更新子模块** | [CONTRIBUTING.md](CONTRIBUTING.md) | 子模块更新流程、最佳实践 |
| **新增/初始化仓库** | [CONTRIBUTING.md](CONTRIBUTING.md) | 新仓初始化的样本、流程与禁止事项 |
| **挂载子模块** | [CONTRIBUTING.md](CONTRIBUTING.md) | 挂载位置、仓名规律、有内容才挂、一仓多挂、挂载流程 |
| **运行测试** | [README.md](README.md) | 构建命令、测试命令 |
| **发布版本** | [CHANGELOG.md](CHANGELOG.md) | 版本记录格式、最新版本 |
| **了解变更历史** | [CHANGELOG.md](CHANGELOG.md) | 历史变更记录 |

## CLI 工具快速索引

### qtcloud-devops

发布管理 CLI，将 GH Release 流程封装为一条命令。

```bash
# 安装
uv tool install qtcloud-devops-cli

# 预检查（不执行）
qtcloud-devops release --version v0.1.0 --changelog CHANGELOG.md --dry-run

# 执行发布
qtcloud-devops release --version v0.1.0 --changelog CHANGELOG.md -y
```

### qtcloud-knowl

知识抽取 CLI，从 Markdown 文档提取知识库，全程 LLM 驱动。

```bash
# 安装
uv tool install qtcloud-knowl-cli

# 从目录抽取知识
qtcloud-knowl extract --source /path/to/docs

# 审计知识库
qtcloud-knowl audit
```

需要 Vault 或 `QTCLOUD_KNOWL_LLM_API_KEY` 配置 LLM API key。

## SKILL 快速索引

> devops 系列已迁至 `domains/quanttide-devops/apps/qtcloud-devops/assets/skills/`，前缀 `qtcloud-devops`（与 CLI 关联的静态资源）；Git/GitHub 四条（提交、子模块、发布、审查）住 `qtcloud-github` 仓 `assets/skills/`，前缀 `qtcloud-github`，全体系唯一正本。

| Skill | 用途 | 约束 |
|-------|------|------|
| qtcloud-github-commit | 规范提交 | 先 `git status` 再 `git diff`，确认无误后提交 |
| qtcloud-github-release | 基于 `qtcloud-devops release` 发布 | 必须逐行执行，跳过预检查则禁止发布 |
| qtcloud-github-audit | 流程审查 | — |
| docs-deploy | MyST 文档站构建与 GitHub Pages 部署 | — |
| product-drd | 数据需求文档（DRD）编写 | 按 SKILL.md 风格规范编写 |
| meta-align | 用元工程的元认知骨架判断任意领域 | 类名可本地化，**范畴不许在领域侧增删**，须回元工程层决策 |

### 执行规则

调用 Skill 后，必须按 SKILL.md 中的工作流从头到尾逐条执行。标有"必须执行，不可跳过"的步骤不得省略。AI 视为在逐一执行命令，而非阅读参考。若无法完成某一步（如工具不可用），必须向用户说明并等待指示，不可自行跳过。

## AI 执行指引

开始工作前阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 的项目约定。

过往经验表明 AI 最容易在这些地方犯错，请特别注意：

- **替换 vs 并存**：修改内容前先确认旧内容怎么处理，不要默认替换
- **改内容 vs 改名字**：操作前明确目标是文件/目录的内容还是名称
- **子仓库 vs 主仓库**：不要在子仓库里做主仓库的事（如改其 ROADMAP），也不要反过来
- **禁止引用**：文档内容不写其他仓或其他文件的路径引用（如「见某仓某文件」）——每个文件只留自己的内容，事实只活在一处
- **减法优先**：删除无效内容的优先级高于新增，宁可空着不放不确定的东西
- **目录即语义**：目录名使用代码实际结构，不用抽象概念。有实体才建目录，但预留目录也是有效的架构声明——不要擅自移除用户放置的空目录和占位文件
- **移动后清场**：移动/搬迁文件后，源目录若已被移空，直接 `rmdir` 删除，不留空壳；此条只针对被移空的目录，不与「目录即语义」冲突（用户主动放置的空目录和占位文件仍不许擅自移除）
- **提交即推送**：修改完成后直接提交并推送到远端（主仓库和子模块都推），无需另行请示，除非用户明确说“只提交不推”
- **CI 对齐**：重构/移动文件后先跑格式检查再提交（如 `cargo fmt --check`），并保持本地检查从严与 CI 一致（如 clippy `-D warnings`）——本地双绿（fmt + 严格 lint）约等于 CI 绿，CI 失败后先查是 fmt 差异还是逻辑错误

### Vault 密钥命名风格

不要让 Vault key 名 = Python 字段名。它们是不同层的命名：

| 层级 | 命名原则 | 例子 |
|------|---------|------|
| Vault 路径 | 标识提供商/范围 | `secret/deepseek` |
| Vault key | 简短自描述，路径已做区隔 | `api_key`、`base_url` |
| Python 字段 | 遵循应用自有命名 | `llm_api_key` |

Vault key 只需在路径范围内自描述即可，不要跟应用字段名强行一致。

### 特殊文档提醒

完成重要变更后，检查是否需要同步更新以下文档：

| 文档 | 触发条件 |
|------|---------|
| [CHANGELOG.md](CHANGELOG.md) | 对用户可见的变更（新功能、重构、修复） |
| [CONTRIBUTING.md](CONTRIBUTING.md) | 目录结构、packages/apps 约定或工作流约定变化（如草稿箱与正式仓的稿件流程） |
| [README.md](README.md) | 产品功能或仓库结构变化 |
| [AGENTS.md](AGENTS.md) | AI 工作经验增加 |

AI 应在完成工作后主动提醒用户是否需要更新这些文档，而非等用户提出。

## 子模块业务规范

### 子模块路径约定

整个仓库的子模块按以下四级路径组织：

| 根路径 | 用途 | 例子 |
|--------|------|------|
| `domains/{name}` | 领域知识仓库，核心事实源，通常有独立的文档站 | `domains/quanttide-finance` |
| `defaults/{name}` | 法人主体档案（公司、实训基地、联盟等） | `defaults/quanttide-tech` |
| `categories/{name}` | 范畴聚合层，跨领域收拢同类资产（手册、规范、教程、档案的聚合容器），不承载事实源 | `categories/quanttide-handbook` |
| `adapters/{name}` | 适配仓库，领域→应用的转换层，不承载事实源 | `adapters/quanttide-feishu` |

### 元仓库（一分为三）

平台资源按职能拆分为三个独立仓库，各自演进：

| 元仓库 | 路径 | 职能 |
|--------|------|------|
| quanttide-platform | `categories/quanttide-platform` | 系统发布：apps/（可部署应用）+ manifests/（发布清单） |
| quanttide-toolkit | `categories/quanttide-toolkit` | 标准库聚合：packages/（语言无关 toolkit 包） |
| quanttide-laboratory | `categories/quanttide-laboratory` | 实验原型聚合 |

### 领域仓库内部结构

每个领域仓库 (`domains/{name}`) 内部统一按以下目录组织子模块：

```
domains/{name}/
├── apps/{app}/             # 面向用户的可部署应用
├── packages/toolkit        # 领域共享库/标准库（独立仓库 {name}-toolkit）
├── examples/{name}-lab     # 实验室——实验性/原型项目（独立仓库 quanttide-{name}-lab）
│   └── apps/{app}/         # 实验室内的应用原型
└── docs/                   # 领域文档（通常也是子模块）
```

### 业务规则

1. **独立维护**：每个子模块是独立仓库，父仓库只追踪引用指针
2. **禁止越级**：不在子仓库里做父仓库的事（如改父仓库的 ROADMAP），反之亦然
3. **分层提交**：修改子模块内容→在子模块提交推送→回到父仓库更新指针→提交推送
4. **`apps/` 放可部署应用**，`packages/toolkit` 放共享代码库，`examples/{name}-lab` 放实验原型，三者不混用
5. `examples/{name}-lab` 是实验室的入口，其内部结构自由，不受领域仓库约束
