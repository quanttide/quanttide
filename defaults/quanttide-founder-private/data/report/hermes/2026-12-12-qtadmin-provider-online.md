# qtadmin provider 上线记录（照 qtclass 惯例补链路 + 两次 tag）

时间：2026-12-12 14:20-14:40 +08。
落点：`defaults/quanttide-tech/apps/qtadmin`（仓 `quanttide/qtadmin`）。三层已推：qtadmin `2464aef` → quanttide-tech `fb1bf90` → 根仓 `2bad241`。

---

# 一、起点：这条链路原本不存在

实测三处证据：

- `.github/workflows/` 只有 `deploy-docs.yml`、`deploy-studio.yml`；文件名全史里有 `provider.yml`，但那是 pre-commit 检查（`caa67a9` 加、`0fcf823` 并进 hook 后删除），不是部署流水线
- `manifests/terraform/` 只有 `studio.tf` 与通用骨架，没有 `fc.tf`，也没有 `locals.tf`
- 阿里云 FC `cn-hangzhou` 共 20 个函数，**没有 qtadmin 的**（同族有 `qtclass-prod`、`qtcloud-*-prod`）

所以「遵循惯例」是照 qtclass 从零补一条，不是改现成的。

# 二、照 qtclass 补的文件（5 个）

| 文件 | 内容 |
|---|---|
| `src/provider/Dockerfile` | 多阶段构建（golang:1.26-alpine → alpine:3.20），GOPRIVATE + goproxy.cn，CGO 关、-trimpath |
| `manifests/terraform/locals.tf` | `app_name_prefix = "${var.project}-${var.environment}"` → `qtadmin-prod` |
| `manifests/terraform/variables.tf` | 由只有 `region` 扩到 7 个（project/environment/image/api_base_url/fc_memory/fc_timeout），与 qtclass 同名同默认 |
| `manifests/terraform/fc.tf` | `alicloud_ram_role` + VPC 策略附件 + `alicloud_fcv3_function`（custom-container，port 8080）+ HTTP 触发器（anonymous） |
| `.github/workflows/deploy-provider.yml` | tag `provider/**` → quality-gate（vet/test）→ build-image（ACR 双 tag，provenance/sbom 关）→ terraform plan/apply（OSS 后端 `qtadmin/terraform.tfstate`） |
| `manifests/terraform/outputs.tf` | 补 `fc_function_name`、`fc_http_url`（照 qtclass 的 `try(...url_internet, "尚未创建")`） |

关键字面：函数 `qtadmin-prod`、镜像 `quanttide/qtadmin-provider`、state key `qtadmin/terraform.tfstate`、concurrency group `deploy-qtadmin-provider`。

# 三、两次 tag，第一次失败在容器，不在网络

## `provider/v0.1.0`（`cec22b4`）——建成资源但实例起不来

FC 函数与触发器都建成了（镜像 `…/qtadmin-provider:v0.1.0`、port 8080、环境变量正确），但接口返回 **412 `CAExited`**，FC 回传的容器日志是：

```text
msg="config loaded" addr=:8080 store="{Driver:file Path:data}" auth=https://api.quanttide.com/qtcloud-auth
level=ERROR msg="failed to initialize store" error="store: create dir: mkdir /data: permission denied"
```

根因两条，都在镜像层：① 服务以非 root 的 `app` 用户运行，而 store 默认路径是相对 cwd 的 `data`，cwd 是 `/` → 无权建 `/data`；② alpine 基础镜像不自带根证书，服务要出网访问 https 身份云，缺 `ca-certificates` 会在运行时才暴露 x509 错误（这次被第①条抢先，没走到那一步）。

## `provider/v0.1.1`（`ec0821e`）——修复后通过

Dockerfile 改 `WORKDIR /app` + 预建 `/app/data` 并 chown 给 app 用户，基础层加 `apk add ca-certificates`。`0.1.0` 不撤回，CHANGELOG 里留作首次上线记录。

# 四、线上验收（阿里云侧直查，不依赖 GitHub Actions）

`gh` 的 token 已失效、`gh run list` 用不了，所以验收改走阿里云 CLI + 直连 HTTP，反而更硬：

- `aliyun fc get-function qtadmin-prod`：镜像 `…/qtadmin-provider:v0.1.1`，port 8080，环境变量 `QTADMIN_ADDR=:8080`、`QTADMIN_API_BASE_URL=https://api.quanttide.com`
- 触发器公网地址：`https://qtadmin-prod-cysxhjbjjf.cn-hangzhou.fcapp.run`
- `GET /healthz` → **200 `ok`**
- `GET /me` 无 Authorization → **401 `authorization_required`**
- `GET /me` 带无效 Bearer → **401 `authorization_required`**（请求真到达身份云并按其 401 映射，连打三次稳定）

# 五、两处已知缺口

1. **冷启动窗口里 `/me` 会给 502**：镜像刚拉起后的第一次 `/me` 返回 `auth_upstream_unavailable`，暖了之后稳定 401。原因是 `quanttide-auth-toolkit` 的默认 HTTP 客户端超时 5 秒，冷启动时首次 TLS 握手吃掉了它——identity 包的 `HTTPClient` 字段可注入，把超时调到 10-15 秒即可。未改，因为要改的是一行但会牵动测试口径。
2. **还没接统一域名**：现在只有 FC 直连域名能用，`api.quanttide.com/qtadmin/*` 未做网关映射。仓根 ROADMAP 第 26 行本来就记着同类遗留（`api.quanttide.com/qtclass/healthz` 404，网关映射待核），这次没有改变那个状态。

# 六、顺带做的事

- `STATUS.md`（四个 scope 的状态报告）回填：provider 版本 0.1.1、端点 `/healthz` + `/me`、线上地址、测试 15 项
- 仓根 `ROADMAP.md` 现状行由「空壳，仅 `GET /health`」改为已上线的实况
- provider 侧 `CHANGELOG` / `ROADMAP` 版本目标表同步（0.1.1、就绪条件标记已达成）

---

# 七、后续两件（用户同意后已做）

## 1. 冷启动 502 → `provider/v0.1.2`

`buildRouter` 里给 toolkit 客户端注入 15 秒超时的 `http.Client`（原来用包内默认 5 秒）。CHANGELOG 记 0.1.2，`version.go` 同步，已推 tag 并部署：线上镜像 `…/qtadmin-provider:v0.1.2`（`aliyun fc get-function` 实测 `2026-12-12T06:35:15Z`）。冷启动窗口本身无法在暖机状态复现，这条修复的验证只能等下一次真实冷启动。

## 2. 网关映射 → 统一域名可用

共享网关分组 `qtcloud`（`34c138c4bec1405d942a57d9bb5ede37`），照 `qtclass-healthz` 的定义建了两条：

| API | 路径 | ApiId |
|---|---|---|
| `qtadmin-healthz` | `GET /qtadmin/healthz` | `76f953dfc4cc47f899ad2b26c9a10318` |
| `qtadmin-me` | `GET /qtadmin/me` | `26fed12dde4740ff94154f5bb620cfb0` |

均 `RELEASE` 已发布，线上验收：`https://api.quanttide.com/qtadmin/healthz` → 200 `ok`；`/qtadmin/me` 无凭据 → 401 `authorization_required`；带无效 Bearer → 401（说明 `Authorization` 透传到后端了）。

**踩到一个必须记的坑**：`CreateApi` 只传 `--RequestParameters` 与 `--ServiceParameters` 会报 `InvalidServiceParametersMap: Parameters must be fully mapped`，必须同时传 `--ServiceParametersMap`；少这一层 `/me` 的 `Authorization` 不会透传，身份判定永远 401。这条已写进 `manifests/README.md`。

## 3. 顺带修正一处惯例误解

qtclass 的 `manifests/mcp/README.md` 写着「网关路由逐条定义在 `scripts/api-gateway/deploy.sh`，加路由要在该脚本补一行并重跑」。实际查证：**这个文件在 qtclass 里从未存在过**（`find` 无、`git log --all -- scripts/api-gateway/*` 无记录）。网关映射的真实惯例是控制台手工建 + 仓内文档记录（qtclass 的 `manifests/terraform/README.md` 自己写着「不含 API 网关，在控制台配置并记录于本文件」）。qtadmin 按后者办：`manifests/README.md` 记了分组、两条路由、ApiId 与参数坑。

## 4. 收尾提交

qtadmin `e4be761` → quanttide-tech `c003072` → 根仓 `b21c324`，三层已推。
