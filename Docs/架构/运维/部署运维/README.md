# 部署运维架构

> 域名、CDN、证书、容器部署及当前生产状态。具体构建、发布、验证与回退见[部署操作](部署操作.md)，完整新库准备见[数据库初始化](数据库初始化.md)。

## 目录

| 文档 | 内容 |
| --- | --- |
| [部署操作.md](部署操作.md) | 统一 Compose 与环境参数切换、构建发布步骤、证书更新、Git 与已部署基线核对、回退 |
| [数据库初始化.md](数据库初始化.md) | 完整新库准备、首次启动流程、重复执行保护与回归结果 |

## 模块职责

记录 LiuTech 的部署与运维事实：域名/CDN/证书拓扑、容器编排与发布纪律、数据库初始化与版本迁移入口、传输优化、备份策略与当前生产版本。不负责业务功能实现（见各业务模块），也不替代[部署操作](部署操作.md)中的逐步命令。

## 文件地图

| 文件 | 职责 |
| --- | --- |
| [docker-compose.yml](../../../../docker-compose.yml) | 本地与云端统一的 6 服务编排，仅 Nginx 发布宿主机端口 |
| [nginx/nginx.conf](../../../../nginx/nginx.conf) | gzip、HTTP/2 等全局传输配置（烤进镜像） |
| [nginx/conf.d/default.conf](../../../../nginx/conf.d/default.conf) | 主站/后台 server 块、SSL 端口与代理 |
| [Docs/SQL/sql.sql](../../../SQL/sql.sql) | 两库唯一完整初始化快照 |
| [Docs/SQL/migrations/README.md](../../../SQL/migrations/README.md) | 已有库增量升级入口与版本台账 |

## 域名与流量拓扑

```
访客
 ├─ https://liuxin.chat          ──CNAME──▶ 腾讯云 CDN  ──HTTPS回源──▶ 源站 nginx(443)
 ├─ https://www.liuxin.chat      ──CNAME──▶ 腾讯云 CDN（见下方"www 现状"）
 ├─ https://admin.liuxin.chat    ──A记录──▶ 源站 132.232.149.184(443，直连，不走CDN)
 ├─ https://liuxin.chat:81       ──A记录──▶ 源站 nginx(81，admin 备用入口)
 └─ https://static.liuxin.chat   ──CNAME──▶ COS 桶 liutech-1341692466（重庆，图片/文件直出，不过源站）
```

- **主域名 `liuxin.chat`** 走腾讯云 CDN，CDN 上绑定覆盖 `liuxin.chat` 的证书，HTTPS 回源到 `132.232.149.184:443`，回源 HOST 为 `liuxin.chat`。
- **后台 `admin.liuxin.chat`** 直接 A 记录到源站，绕开 CDN。nginx 以独立 server 块（`server_name admin.liuxin.chat`，443）托管，指向 admin 容器。后台使用覆盖 `admin.liuxin.chat` 的独立证书，严格 TLS 校验已通过；该站点不发 HSTS。81 端口的 admin 块保留作为备用。
- **源站公网 IP**：`132.232.149.184`（腾讯云 Lighthouse）。当前线上安全组仅放行 80/443/81；线上实际容器配置见本文“容器部署”，本地源码的统一参数流程见[部署操作](部署操作.md#统一-compose-与环境参数切换)。
- **图片/文件域名 `static.liuxin.chat`**：CNAME 到 COS 默认域名，浏览器直连 COS（重庆桶 `liutech-1341692466`），图片流量不经过源站。桶为公有读私有写；证书在 COS 控制台绑定（独立免费证书，SAN 含 `static.liuxin.chat`，2026-11-03 到期）。URL 形态由后端 `CosStorageProperties.getBaseUrl()` 决定（[存储抽象](../../后端/图片管理/存储抽象.md)）。

### CDN 缓存策略

CDN 控制台对 `liuxin.chat` 的节点缓存规则（列表底部优先级高于顶部）：

1. 全部文件 → 不缓存（兜底）
2. 目录 `/uploads/` → 缓存30天
3. 目录 `/assets/` → 缓存30天

即 HTML、`/api/`、`/ai/`（SSE）、`/tts/`、`sitemap.xml` 全部实时回源；只缓存 Vite 打包产物（`/assets/`，文件名带哈希，内容变文件名也变）与上传图片（`/uploads/`）。缓存键对静态文件后缀忽略查询参数。

**陷阱**：CDN 对非浏览器 UA（如 curl 无正常 UA）可能返回 418 反爬，这不影响真实访客，但会让服务器端脚本抓取本站内容失败——脚本应直连源站或带浏览器 UA。

### www 现状

`www.liuxin.chat` 的 DNS 虽 CNAME 到 CDN，但**未在 CDN 控制台作为加速域名添加、未绑定证书**，CDN 对其返回 `*.cdn.myqcloud.com` 默认证书，浏览器直接拦截。因此：

- 站内**不使用** `www.liuxin.chat`——图片/文件 URL 已全部迁移到 `static.liuxin.chat`（完整 URL，不依赖当前页面域名），无 www 混入问题。
- 若要让 `www.liuxin.chat` 可直接访问，二选一：
  1. CDN 控制台添加 `www.liuxin.chat` 加速域名，绑定同一张 TrustAsia 证书（推荐，保持走 CDN）；
  2. www 改 A 记录直连源站，在 nginx 加 443 server 块 301 跳转到 `liuxin.chat`（证书 SAN 含 www，握手不报错）。

## 证书

- 主站与后台分别使用独立证书，覆盖 `liuxin.chat` 与 `admin.liuxin.chat`。2026-10-10 源站及 CDN 证书已更新，两域名严格 TLS 校验通过，有效期均至 2027-01-08 17:59:59（北京时间）。
- 主站证书位于源站 `/opt/liutech/nginx/liuxin.chat_bundle.crt` 和 `liuxin.chat.key`，后台为同目录下的 `admin.liuxin.chat_bundle.crt` 和 `admin.liuxin.chat.key`。通过 Compose 只读挂载，私钥不进 Git 或镜像。
- 主站新证书已由管理员更新到腾讯云 CDN；后台直连源站，使用自己的独立证书。
- **`static.liuxin.chat` 独立免费证书**（腾讯云 SSL 证书控制台签发，2026-11-03 到期）：在 **COS 控制台**绑定（不是源站），SAN 含 `static.liuxin.chat`。注意主站证书 SAN 不含该子域名，不能复用。
- 续期流程见[部署操作的证书更新](部署操作.md#证书更新)（上传新证书 → `docker compose restart nginx`）。长期方案 acme.sh + DNS API 自动续期待办。

## 容器部署

- 6 服务为 mysql / backend / ai / web / admin / nginx；仓库编排只发布 Nginx 的 `80/443/81`，其它服务通过 Docker 内网通信，不发布宿主机端口。实际运行版本、尚未重建的服务与端口生效情况以[当前生产版本](#当前生产版本)记录为准，通用流程见[统一 Compose 与环境参数切换](部署操作.md#统一-compose-与环境参数切换)。本地 Docker 用于部署预演，不另设开发编排。
- nginx 配置是 `COPY conf.d/*.conf` 烤进镜像的，改 nginx 配置**必须重新 build nginx 镜像并部署**，改宿主机文件不生效。
- 国内服务器无法从 DockerHub 拉镜像，采用本地离线打包：`docker build` → `docker save` tar → scp → `docker load` → `docker compose up -d --force-recreate`。所有 `docker build` 必须加 `--provenance=false --sbom=false`，否则 `docker load` 会因 attestation blob 缺失失败并静默沿用旧镜像。
- force-recreate backend/ai/web/admin 任意一个后，**必须 restart nginx**（upstream 缓存的容器 IP 会失效）。nginx 自身重建则不需要额外 restart。
- backend 与 ai 使用独立镜像标签变量和最小权限数据库账户；root 仅用于备份、结构迁移和显式配置应用账号。
- `JWT_SECRET` 只给 backend，`LIUTECH_INTERNAL_TOKEN` 同时注入 backend/ai；SiliconFlow 与 TTS 密钥只给 ai。
- 完整步骤与排错入口见[部署操作](部署操作.md)。

## 数据库初始化与升级

新环境的完整结构、基础配置与首次启动流程见 [数据库初始化](数据库初始化.md)。当前唯一脚本是 [Docs/SQL/sql.sql](../../../SQL/sql.sql)，默认模型与云端 DeepSeek-V3.2 配置一致。

已有环境先备份两库，再通过[数据库版本迁移](../../../SQL/migrations/README.md)执行所需增量并校验，不重放初始化种子。TTS 配置已归 AI 库，主库不再使用旧 `tts.*` 设置；已发布迁移长期保留。

## 传输优化

- **gzip**：[`nginx/nginx.conf`](../../../../nginx/nginx.conf) 已开启（`gzip on`，压缩 html/css/js/json/svg，阈值 1KB）。实测首页 HTML 2043B → 529B（省 ~74%）。
- **HTTP/2**：三个 SSL 端口（443 主站 / 443 admin / 81 备用）均 `http2 on`（nginx 1.25.1+ 指令），2026-08-05 启用，见 [`nginx/conf.d/default.conf`](../../../../nginx/conf.d/default.conf)。验证：浏览器 F12 → Protocol 列显示 `h2`，或服务器 `curl --http2 -w "%{http_version}"` 返回 2。
- **验证陷阱**：gzip 生效前提是客户端带 `Accept-Encoding: gzip` 头——浏览器自动带，但 curl 默认不带，直接 curl 看不到压缩内容、会误判"gzip 没开"。测试须加 `-H "Accept-Encoding: gzip"`。

## 备份

- `backup.sh`（每日 cron）只 `mysqldump` 两个库到 `/liuxin/backups/`，保留 7 天。
- **uploads 目录已由 COS 兜底**：2026-08-05 起图片/文件存 COS（重庆桶），本地 `/liuxin/uploads` 仅保留 5 个在用文件的副本（nginx `/uploads/` 代理兜底）。COS 自带多副本冗余，不再依赖本地磁盘。历史上 7 月曾丢失上传文件（DB 有引用、磁盘无文件）的问题不会再发生在图片上。

## 陷阱与约束

- **COS 自定义域名边缘节点分批生效**：绑定域名/证书后约 30 分钟内，不同边缘节点新旧配置并存——同一时刻部分节点返回新证书（200）、部分还是 COS 默认证书（TLS 不匹配 / 400）。2026-08-05 实测绑定后 14 分钟全量生效。判断标准：连续访问（可 `--resolve` 指定不同 IP）都 200。
- **桶权限没设公有读 → 403**：桶默认私有读写，图片 URL 返回 403（对象存在但无读权限）。需在控制台设「公有读私有写」并**确认保存**。
- **证书 SAN 不含子域名**：主站证书 SAN 只有 `liuxin.chat`/`www.liuxin.chat`。`static.liuxin.chat`（COS 自定义域名）与 `admin.liuxin.chat`（源站）都各自踩过——子域名必须单独申请证书，不能复用主站证书。
- **CDN 证书只对已登记域名生效**：给主域名 `liuxin.chat` 绑了证书，不等于 `www.liuxin.chat` 也能用——每个走 CDN 的域名都要单独添加并绑证书。否则 CDN 返回 `*.cdn.myqcloud.com` 默认证书，浏览器在 TLS 层直接拦截，连 HTTP 请求都发不出，CDN 缓存里有图也没用（TLS 在 HTTP 下层）。
- **绝对 URL 历史数据**：早期 `SERVER_BASE_URL=https://www.liuxin.chat` 被当时的 URL 生成方法 `generateFileUrl`（现已重构为 `FileStorage.generateUrl`）拼进绝对 URL 存库，导致这些链接绑死在 www 上，而 www 证书不匹配 → 图裂。2026-08-03 已把 `images.file_url`、`carousels.image_url`、`posts.cover_image` 中的 `https://www.liuxin.chat/uploads/` 全部替换为相对路径 `/uploads/`，全库零残留。备份在服务器 `/tmp/images_backup_20260803231037.sql`。
- **缺失文件返回 500 而非 404**：后端读取不存在的上传文件抛异常返回 500，CDN 可能缓存错误响应。`ResourceDownloadService` 已改走 `FileStorage.open`（返回空流 → 业务异常"文件不存在"），该问题在资源下载上已解决。
- **compose 命令漏 `sudo` 会发错版本**：生产 `.env` 是 `root:root` 权限 `600`，普通用户读不到。`docker compose config` 会直接失败（还算显眼），但 `up` 一类命令会把 `${*_IMAGE_TAG:-latest}` **静默回退到 `latest`**——而服务器上的 `latest` 标签可能停留在数月前的构建（2026-10-08 核验时为 2026-09-06），等于把旧版本发上线，且 `compose ps` 看不出异常。所有 compose 子命令一律带 `sudo`，发布前用 `sudo docker compose config | grep 'image: liutech'` 逐个确认解析到的标签。
- **只看 `compose ps` 无法确认镜像真的换了**：`docker load` 失败或标签没对上时，`force-recreate` 仍会"成功"并沿用旧镜像。必须比对 `docker inspect <容器> --format '{{.Image}}'` 与 `docker images` 里新镜像的 ID。

## 版本迁移与基础设施发布

[数据库版本迁移](../../../SQL/migrations/README.md) 是增量升级的执行入口；独立 Flyway Maven 工程 不绑定应用构建或启动。先备份与核验，再分别迁移两库，validate 通过后发布 AI/backend。不要重放完整初始化脚本，不删除已发布迁移，不把应用账号提升为 DDL 账号。

当前主库为 V4、AI 库为 V3：主库在既有持久化清理任务、社区作者约束与验证码索引基础上新增接力开关；AI 库结构保留永久用户状态、序号唯一索引、社区任务和公共记忆。首次接入必须显式 baseline 0；新版启动检查缺迁移时直接失败。发布后检查任务积压/attempts，不能只看主库用户已删除就认定 AI 已清理完。

## 当前生产版本

2026-11-16 已发布已同步 `main` 的 `0f61f7e1`：更新 ai/web/admin 并同步 Compose（无效键 `AI_MAX_CONCURRENT_STREAMS` 替换为 `AI_MAX_CONCURRENT_REQUESTS/AI_MAX_QUEUED_REQUESTS`，默认 16/32 与现行实际闸门一致）。backend 保持 `159cea02`，nginx 保持 `a53f9f8d`（仅 restart 刷新上游），MySQL 未重建，未执行数据库迁移。业务改动：Markdown 流式块级增量渲染与光标/补全修正、中文 token 预算校准（CJK 1 token/字）、写作助手两端显式"修改范围"、SSE 45s 空闲看门狗、AI 镜像显式 `MaxRAMPercentage=65`、死配置与死代码清理。

本机无 Docker，按"本机构建产物 + 服务器 cached 基础镜像构建"路径：AI JAR（335 项单测通过）与 Web/Admin dist 本地构建，对旧镜像提取的产物做 rsync 增量传输（JAR 实传 566KB/124MB），发布包全部产物 SHA256 逐项校验通过；三个镜像标签 `0f61f7e1` 并写入完整 revision。环境文件只改 `AI_IMAGE_TAG/WEB_IMAGE_TAG/ADMIN_IMAGE_TAG`，其余参数逐项对照备份保持。

本轮验证：backend/ai 健康 UP、`nginx -t` 通过、主站/后台标题正确、公开文章 API 200、`/api/internal/**` 与 `/ai/internal/**` 404、`/ai/status` 200；游客身份真实 SSE 冒烟 start→24 data→avatar-cue→complete（DeepSeek-V3.2 真实流式输出），发布后 10 分钟 ai/backend 无 ERROR 日志；重建后 `AI_TRUSTED_PROXIES=172.18.0.7` 仍与 Nginx 实际 IP 一致；部署产物中确认含 `STREAM_IDLE_TIMEOUT` 与"修改范围"。未重做 TTS 音频、写作端到端、邮件、COS 写入与浏览器视觉验收。

备份与回退位于 `/opt/liutech/releases/deploy-20261116-0f61f7e1/`：两库一致性备份通过 `gzip -t`，保留 `env.before`、`compose.before.yml`、前后容器与镜像记录、`result.txt` 与 `sse-smoke.txt`；`rollback.sh` 仅切回 ai/web/admin 原标签（21ec45bf/21ec45bf/159cea02）并重启 Nginx，不覆盖数据库、不重建 MySQL。

2026-10-25 已发布已同步 `main` 的 `159cea02`：只更新 backend/admin，修复资源计费口径、公开评论计数与 `limit` 边界。未执行数据库迁移，Web/AI/MySQL 与 Nginx 镜像保持原版本；Nginx 仅重启刷新上游。环境文件只改变 `BACKEND_IMAGE_TAG` 与 `ADMIN_IMAGE_TAG`，其余参数、Compose、两域证书、挂载与端口均逐项对照备份保持一致，CDN/COS 配置及下载地址策略未改。

发布前后端 `package` 覆盖715项（24项条件跳过），定向81项通过，包含6个独立临时库的真实MySQL场景；Admin 118项测试及构建通过。服务器复用旧JAR相同片段完成增量传输，重建后完整JAR SHA256 为 `48ad5b2331f5601e7a07bd0e5e723a9b58f0580464391ac96b5dd28984409e7a`，与本机已验证镜像完全一致；307个后台静态文件逐项校验通过。线上严格HTTPS验证主站/后台200、公开列表/热门/最新评论200、非法limit返回400、内部身份接口404；10篇公开文章的评论数字与数据库可见树一致，现有COS图片HEAD返回200。购买、余额回滚和评论删除/恢复在本机隔离MySQL验收，未向生产写测试购买或评论；未重做浏览器视觉、模型生成、TTS、邮件或COS写入验收。

本次备份与回退位于 `/opt/liutech/releases/blog-fixes-20261025-221805/rollback/`：两库一致性备份通过 `gzip -t`，保留原环境、Compose、SQL快照、容器及镜像记录。`rollback.sh` 仅切回原backend/admin标签并重启Nginx，不覆盖数据库或重建MySQL；发布目录的 `acceptance.json` 保留线上验收结果。

2026-10-24 已完成 `21ec45bf` 业务发布：本地 `main` 快进到该提交后，按服务变更重建 backend、ai、web、admin，四个镜像统一使用标签 `21ec45bf` 并写入 `org.opencontainers.image.revision`；Nginx 配置未变，沿用 `a53f9f8d`，MySQL 未重建，未执行数据库迁移。四个镜像在服务器端使用已缓存基础镜像构建，jar SHA256 与前端产物逐项核对，发布包 SHA256 为 `7c950c1a6b9f384a44d45324647446bc4f7758c9e8438293b826448289539daa`。备份与回退入口为 `/opt/liutech/releases/deploy-20261024-21ec45bf/`：两库一致性备份通过 gzip 校验，保留变更前 `.env`、Compose、前后容器与镜像记录、`result.txt` 和 `SHA256SUMS`。本轮验证：backend/ai 健康、Nginx 配置校验通过、主站与后台标题正确、公开文章 API 返回 200、`/api/internal/**` 与 `/ai/internal/**` 返回 404、`AI_TRUSTED_PROXIES` 仍为 `172.18.0.7` 且与 Nginx 实际 IP 一致，发布后 5 分钟无 ERROR 日志。未重做模型生成、TTS、邮件、COS 写入和浏览器截图验收。

2026-10-18 已完成本机预演及云端端口收敛，配置源为已同步 `main` 的 `b41c7fe5`：统一只发布 Nginx 的 `80/443/81`，Web/Admin/backend/ai/MySQL 均无宿主机映射，旧内部端口参数已从两边 `.env` 移除。仅重建四个业务容器并重启 Nginx，当时未升级业务镜像；原 MySQL 容器 `15196e04c1f2`、`liutech_mysql_data`、上传/日志挂载、Nginx 容器和同机 CampusFlow 均保留。Compose 为644、`.env` 为600。

发布备份与回退入口为 `/opt/liutech/releases/ports-20261018-154659-b41c7fe5/`：两库一致性备份已通过 gzip 校验，保留变更前 Compose/环境文件及前后容器记录；`result.json` 记录源提交、Compose SHA256、镜像与挂载核对结果，`rollback.sh` 只恢复配置和四个业务服务，不重建 MySQL或覆盖数据库数据。通用操作见[部署操作](部署操作.md#统一-compose-与环境参数切换)。

本轮已验证：本机与云端的容器端口绑定符合新编排；backend/ai/MySQL 健康；主站、后台、81备用入口、公开文章/分类API与AI运行状态严格HTTPS校验返回200；内部路径仍404；Nginx可信代理仍匹配 `172.18.0.7`。本机两库通过同网络一次性维护容器完成 Flyway validate/info，证明维护不依赖常驻数据库端口；文档与配置检查通过。本轮不升级业务镜像，不重做模型生成、TTS、邮件与COS写入调用验收。

同日初始化入口已按 `9846082a` 同步到 `/opt/liutech/Docs/SQL/sql.sql` 及原 MySQL 仍挂载的 `/opt/liutech/sql/sql.sql`，两处和容器内文件的 SHA256 均为 `30f5133b85c89b0d3e1806284b76f1a630ccca22846f7d5eb2e7e66792a53735`。后者只是既有挂载兼容副本，不作为仓库第二份维护入口；新容器仍按 Compose 加载 Docs 下的唯一权威文件。旧文件备份、源提交和校验结果位于 `/opt/liutech/releases/init-sql-20261018-160017-9846082a/`。本次只更新文件，没有向已有库执行SQL、重建容器或修改迁移历史；47张表DDL和主库V4/AI库V3保持不变。完整新库初始化、重复执行保护与1036项回归结果见[数据库初始化](数据库初始化.md#已有环境与验证)。

业务镜像核验日期：2026-10-25。本次发布源为 `159cea02`，仅backend/admin重建；AI/Web/Nginx/MySQL沿用原镜像。

| 服务 | 镜像标签 | 镜像 ID | 核验 |
| --- | --- | --- | --- |
| backend | 159cea02 | `2f3d6b1f0c6a` | 资源计费兼容与后台校验、公开评论计数统一、limit上限 |
| ai | 21ec45bf | `90f205088da4` | 模型排序 NPE 修复、TTS 分段阈值对齐、Live2D 口型与免提交互时序 |
| admin | 159cea02 | `d66090851fc0` | 免费切换清零、积分正价校验与小数输入 |
| web | 21ec45bf | `ae4084d06f56` | 阅读导航提示、系列卡片对齐、分页协议与 Live2D 交互同步 |
| nginx | a53f9f8d | `9c595766a249` | 配置未变，沿用原镜像，仅重启刷新上游地址 |
| mysql | 8.0 | `6cd09145362d` | 原容器、镜像与持久化挂载保留，未重建 |

backend/admin 的 `org.opencontainers.image.revision` 为 `159cea027a2b02cf9ebb2ee1d9eb09fa0bf9b5b3`，AI/Web仍为 `21ec45bfc5efe00480fb0b1b79e6d27657ac6d3b`；各自与运行容器镜像ID一致。

主库 `liutech V4`、AI 库 `liutech_ai V3`。先按当前 V3 校验已发布历史，再通过独立、临时 DDL 账号只执行主库 V4；升级后两库严格 Flyway validate/info 通过。主库新增 `bot_relay_enabled`，默认 TRUE 保留原行为；原有开关、额度和版本号逐项相同。已发布 V1–V3 未改，完整初始化快照与 V4 源文件同步到云端，没有向已有库重放快照。

2026-10-12业务发布时同步Compose并修改云端 `.env` 的 backend/ai/admin 镜像标签，保留数据库密码、JWT、内部令牌、供应商、SMTP、COS、路径和项目名；当时MySQL、Web和Nginx容器未重建。后续端口调整的实际容器变化以上方2026-10-18记录为准，最近一次业务发布见上方2026-10-25记录。

### 2026-10-12业务发布验证

- 主后端698项、AI服务325项、Admin110项测试通过；包含真实MySQL迁移、Mapper/事务和完整上下文回归，无跳过。AI追加真实MethodValidation代理测试覆盖非法UUID/负数查询400，以及合法但不存在记录404。
- 使用同一Compose及原Dockerfile做本地部署预演，已验证Nginx HTTPS→前端/API→主服务和AI链路、接力设置落库、旧客户端缺省字段保留、匿名及内部接口防护。Web/Nginx预演镜像从云端现有镜像导出，三个新服务的已验证镜像用于生产。
- 业务镜像包SHA-256 `776454bd981a8924168c677c0050f2a831f3ada2061d2540d3ecfa25010f520c` 逐端相同。AI热修只传新配置和更新层、复用已验证旧层恢复完整镜像；配置摘要、镜像revision和运行实例逐项核对，不以容器Up代替版本验证。
- 登录后的真实管理员读取仪表盘、评论关系、资源文章引用、音乐和审计成功；V4设置与原配置匹配，AI执行器调度心跳正常，历史运行详情及UUID校验正常。公网主站、后台、公开文章API严格HTTPS校验并返回200。
- COS以本次唯一测试图片验证实际上传和HTTPS读取，确认没有用户引用后清理本次记录与文件；没有创建生产测试管理员。
- 真实社区预演使用现有管理员身份及已公开的真人回复，模型为 `deepseek-ai/DeepSeek-V3.2`，结果 `REPLY`；直接回复目标约束、已保存输入快照和请求已发起标记核验通过。预演不发表评论、不写角色互动记忆；供应商用量记录为输入 6275、输出 78 Token。

### 备份与回退

发布目录 `/opt/liutech/releases/community-relay-20261012-134445-add31e92` 权限700，保留两库一致性备份 `databases-before.sql.gz`（gzip完整性校验通过）、原环境、原Compose、原容器/镜像及挂载记录、原SQL快照、应用镜像包、AI热修包和非凭据验收清单。`rollback.sh` 恢复原环境并切回旧业务镜像；旧backend `de4123f1`、AI/Admin `0f6df31a`仍保留。回退应用保留V4字段和迁移台账，不清卷、不恢复全库覆盖新数据。AI热修前的环境另存为 `env.before-ai-hotfix`。

临时DDL账号已移除，应用账号继续保持各自库CRUD；短期验收签名材料已从本机清理。上传中转文件已迁入受限发布目录，备份与回退产物保留。上一轮记录见Git历史及 `compose-unify-20261011-0f6df31a` 发布目录。

### 验证边界

本轮未重做浏览器截图验收，完整视觉与交互仍需维护者检查；没有生成新的TTS音频、上传供应商音色或发送实际邮件。功能和模型预演成功不构成性能或长期稳定性验收。`www.liuxin.chat`未在CDN绑定证书的现状不变，系统基址保留 `https://liuxin.chat`。
