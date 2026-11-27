---
name: deploy
description: 本地打包 Docker 镜像 -> 上传服务器 -> 重新部署业务服务的完整流程。用户要求部署/更新镜像到生产服务器（132.232.149.184）时使用。
when_to_use: 用户说"部署/打包上传镜像/更新到服务器"等，需要把 web/backend/ai/admin/nginx 重新发布时
---

# 部署业务镜像到生产服务器

当前端口与维护方式以 [部署操作](../../../Docs/架构/运维/部署运维/部署操作.md#统一-compose-与环境参数切换) 和 [迁移说明](../../../Docs/SQL/migrations/README.md) 为准。仓库编排仅发布 Nginx 的 80/443/81；其它服务通过 Docker 内网通信。本文带日期的镜像、配置、证书与权限值是历史线索，执行前核对实际状态。加载本技能或只读调研不自动授权修改生产；按用户已经授权的部署范围执行。

## 服务器凭据（本文件已 gitignore，仅本地保存，勿提交勿外传）

- 主机：`132.232.149.184`（腾讯云 Lighthouse）
- 端口：`22`
- 用户：`ubuntu`
- 密码：`@ljx2020`

> 本文件已通过仓库根 `../../../.gitignore`（「本地配置」区块）排除版本控制，仅本地保存。
> 若误被提交，立即执行 `git rm --cached .claude/skills/deploy.md` 脱钩并轮换密码。

## 适用场景

代码变更后，把 web / backend / ai / admin / nginx 中的一个或多个服务重新打包部署到生产服务器 `/opt/liutech`。国内服务器无法从 DockerHub 拉取镜像，采用**本地离线打包**方式。

## 前置条件

1. **SSH 凭据**：见上方「服务器凭据」区块（已记录在本文件，本文件已 `../../../.gitignore` 排除，仅本地保存）
2. **本地 JDK 21**：`D:\Environment\java21`（系统默认 java8 会让含文本块 `"""` 的 `EmailService.java` 编译失败）
3. Docker Desktop 运行中 —— **若本机没有 Docker，走下方「本机无 Docker：服务器端构建」**
4. 确认部署范围：只部署有改动的服务，未改动的跳过（避免无效上传）

## 本机无 Docker：服务器端构建（2026-10-08 实测走通）

本机 Docker Desktop 未安装时（`docker` 不在 PATH、`C:\Program Files\Docker` 不存在、`com.docker.service` 报 1060），
不必等本地环境修好——服务器有 Docker 27.5.1，且**所需基础镜像均已缓存**：
`eclipse-temurin:21-jre-alpine`(208MB) / `node:20-alpine`(136MB) / `nginx:alpine`(62MB)。
先 `docker images | grep -E 'temurin|node|nginx'` 确认，缺哪个就不能走这条路（国内拉不动 DockerHub）。

服务器**没有** java/maven/node/npm（只有 git），所以构建分工是「本地出产物、服务器出镜像」：

- **backend**：`../../../LiuTech/Dockerfile` **不是多阶段**，只 `COPY target/liutech-*.jar`，必须本地先打 jar：
  `export JAVA_HOME='D:\Environment\java21' && mvn -o -f LiuTech/pom.xml clean package -DskipTests`
  （`-o` 离线可用，本地仓库已全）。上传 `target/liutech-*.jar` + `Dockerfile` + `.dockerignore`
  （`.dockerignore` 里 `target/` 被排除但有 `!target/*.jar` 放行，必须一起传）。jar 约 74MB。
- **admin / web**：本地 `npm run build` 出 `dist/`，只传 `dist/` + `nginx.conf` + 一个精简 Dockerfile，
  **跳过容器内 `npm ci`**（既避开 npmmirror `EIDLETIMEOUT`，也比传源码快）：
  ```dockerfile
  FROM nginx:alpine
  COPY dist /usr/share/nginx/html
  COPY nginx.conf /etc/nginx/nginx.conf
  EXPOSE 80
  CMD ["nginx", "-g", "daemon off;"]
  ```
  与多阶段 Dockerfile 的第二阶段完全等价，原 `Dockerfile` 不用改。

- **dist 不必本地 `npm run build`**：本机有 Docker 时，先用仓库原多阶段 `Dockerfile` 构建镜像，再从镜像里取出 dist——产物与已验证镜像完全一致，还跳过本地 node 版本差异：
  ```bash
  cid=$(docker create liutech-web:<sha>); docker cp "$cid:/usr/share/nginx/html" <staging>/web/dist; docker rm -f "$cid"
  ```
  2026-10-11 用此法发布 `0f6df31a`：web 365 / admin 307 个文件，服务器构建后 `nginx.conf` 与 jar 的 md5 与本地逐一相同。整包（两 jar + 两 dist + compose）约 203MB，远小于上传四个镜像 tar（backend 433MB + ai 525MB + web 138MB + admin 119MB）。
  打包后必须比对本地与远端 size/md5，构建完清理 `/tmp` 下的包与解包目录。

打包上传（jar + dist 合成一个 tar.gz，比传镜像 tar 小得多；74MB jar + 20MB dist → 71.6MB 包）：

```bash
tar czf /tmp/pkg.tar.gz -C <staging> .
scp ... /tmp/pkg.tar.gz ubuntu@<IP>:/tmp/
# 上传后必须比对 md5：本地与远端 md5sum 一致才继续
```

服务器端构建（tag 用本次提交的短 SHA，与 `.env` 的 `*_IMAGE_TAG` 约定一致）：

```bash
cd <解包目录>/backend && docker build --provenance=false --sbom=false -t liutech-backend:<sha> -f Dockerfile .
cd <解包目录>/admin   && docker build --provenance=false --sbom=false -t liutech-admin:<sha>   -f Dockerfile.local .
docker images --format '{{.Repository}}:{{.Tag}} {{.Size}} {{.CreatedAt}}' | grep <sha>   # 确认 CreatedAt 是刚刚
```

之后从下方步骤 5 的「改 `.env` tag」继续（**注意 compose 必须带 sudo**），跳过 `docker save`/`scp tar`/`docker load`。
构建完清理 `/tmp` 下的包与解包目录。

## 完整流程

### 1. 确认部署范围

服务清单：backend / ai / web / admin / nginx。**mysql 不随业务部署**。后端镜像 135MB，未改动的服务跳过避免无效上传。

**先看本次改动是否含数据库变更**：`git diff <已部署commit>..HEAD --stat -- Docs/SQL/sql.sql`。`../../../Docs/SQL/sql.sql` 是新环境唯一初始化脚本，不能整份重放到已有生产库；若结构有变化，需按「数据库迁移」节生成并审核本次发布的最小增量 SQL，迁移完成后再启动新版 backend。

**不要只凭用户口述，实际查服务器镜像构建时间 vs 本地提交时间确定范围**：

```bash
# 服务器各镜像构建时间
ssh ... 'docker images --format "{{.Repository}}:{{.Tag}} {{.CreatedAt}}" | grep liutech'
# 本地各服务最近提交时间（按目录查）
git log -1 --format='%ci %s' -- LiuTech/        # backend
git log -1 --format='%ci %s' -- LiuTech-AI/     # ai
git log -1 --format='%ci %s' -- Web/            # web
git log -1 --format='%ci %s' -- Admin/          # admin
git log -1 --format='%ci %s' -- nginx/          # nginx
```

对比规则：**镜像构建时间 < 该服务最近提交时间 → 需部署**。实例：admin 镜像构建于其最近提交后 8 分钟（已含），跳过；其余服务镜像早于 refactor 提交，需部署。

### 2. 本地构建镜像

**每条 Bash 命令开头先 `cd /e/我的项目/Liutech` 回项目根**：Bash 工作目录跨调用持久化，同一批并行的 Bash 调用共享工作目录，`cd Web` 会污染并行的 nginx 构建（曾导致 `path nginx not found`）。

后端和 AI 必须设 JAVA_HOME（前端不需要）：

```bash
export JAVA_HOME='D:\Environment\java21'
```

按需执行（分组并行加速：Java 组 backend+ai 串联共享 JAVA_HOME；前端组 web+nginx 并行）：

- **backend**: `mvn -f LiuTech/pom.xml -q clean package -DskipTests && docker build --provenance=false --sbom=false -t liutech-backend:latest -f LiuTech/Dockerfile LiuTech`
- **ai**: `mvn -f LiuTech-AI/pom.xml -q clean package -DskipTests && docker build --provenance=false --sbom=false -t liutech-ai:latest -f LiuTech-AI/Dockerfile LiuTech-AI`
- **web**: `cd Web && npm install && npm run build && docker build --provenance=false --sbom=false -t liutech-web:latest -f Dockerfile . && cd ..`
- **admin**: `cd Admin && npm install && npm run build && docker build --provenance=false --sbom=false -t liutech-admin:latest -f Dockerfile . && cd ..`
- **nginx**: `docker build --provenance=false --sbom=false -t liutech-nginx:latest nginx`

**校验真实退出码**：`mvn ... | tail` / `npm run build | tail` 返回的是 tail 的 exit code（恒 0），会掩盖构建失败。用 `${PIPESTATUS[0]}` 取真实值：

```bash
mvn -f LiuTech/pom.xml -q clean package -DskipTests 2>&1 | tail -20
echo "mvn exit: ${PIPESTATUS[0]}"   # 非 0 则停下排查，别进 docker build
```

前端 TS 错误（如 `vue-tsc` 报 TS2322/TS2345）会让 `npm run build` 失败，先在本地修完再 build 镜像，别等 Docker 内才报（Docker 里报错定位更慢）。

**所有 `docker build` 必须加 `--provenance=false --sbom=false`**：buildx 默认开启 attestation（provenance + SBOM），`docker save` 产出的 tar 里 manifest list 会引用 attestation blob，但该 blob 常未被打进 tar，服务器 `docker load` 报 `open .../blobs/sha256/<hash>: no such file or directory` 并失败——镜像加载不进去，容器却仍 `force-recreate` 成功，**静默用旧镜像运行**（只看 `docker compose ps` 发现不了，必须看 `docker images` 的 CreatedAt）。禁用后 tar 只含单 manifest，load 稳定。曾踩：backend tar 反复 load 失败，ai/web/admin 碰巧 attestation blob 在 tar 内才没暴露。校验方法：`tar xf <img>.tar -O index.json`，若 manifests 数组里出现 `vnd.docker.reference.type: attestation-manifest` 就是没禁用干净。

**web/admin Docker 内 `npm ci` 网络超时备选方案**：`../../../Web/package-lock.json`（admin 同）的 348 个依赖 resolved 全指向 `registry.npmmirror.com`，Docker 容器内 `npm ci` 严格按 lock 的 resolved 下载 tarball，国内 CDN 常返回 `EIDLETIMEOUT`（idle timeout），导致 `docker build` 卡死或失败。Docker Desktop 系统代理对 build 容器不自动生效，配 Proxies 也未必稳。备选：本地 `npm run build` 产物 `dist/` 内容与 Docker 内构建一致，用临时 Dockerfile 直接打 nginx 镜像跳过 Docker 内 npm ci/build（原 `Dockerfile` 不改，仅本地临时文件用完即删）：

```bash
cd Web && npm install && npm run build   # 本地构建出 dist/
cat > Dockerfile.local <<'EOF'
FROM nginx:alpine
COPY dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
EOF
docker build --provenance=false --sbom=false -t liutech-web:latest -f Dockerfile.local .
rm Dockerfile.local
```

admin 同理（`cd Admin`，Dockerfile.local 内容相同，admin 的 `nginx.conf` 路径与 web 一致）。仅在网络不通时用，网络正常仍走原 Dockerfile 多阶段构建。

### 3. 导出 tar

```bash
mkdir -p docker-images
docker save liutech-<svc>:latest -o docker-images/liutech-<svc>.tar
```

每个服务一个 tar。mysql 不导出。

### 4. 上传到服务器

无 sshpass 时用 OpenSSH 的 `SSH_ASKPASS` 方案传密码。先准备 askpass 脚本（每次会话创建一次）：

```bash
printf '#!/bin/bash\necho "$LIUTECH_SSH_PASS"\n' > /tmp/liutech_askpass.sh
chmod +x /tmp/liutech_askpass.sh
```

scp 上传（可一次传多个 tar）：

```bash
LIUTECH_SSH_PASS='<密码>' SSH_ASKPASS=/tmp/liutech_askpass.sh SSH_ASKPASS_REQUIRE=force DISPLAY=:0 \
scp -o ConnectTimeout=15 -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
-o PreferredAuthentications=password -o PubkeyAuthentication=no -o NumberOfPasswordPrompts=1 \
docker-images/liutech-*.tar ubuntu@<IP>:/opt/liutech/images/
```

上传后校验远程文件大小与本地一致。

### 5. 服务器加载镜像 + 重建容器

> **⚠️ tag 坑（2026-09-18 实测踩过）**：`/opt/liutech/.env` 把所有 `*_IMAGE_TAG` 钉死为 `dfbdb90`，
> compose 用的**不是** `latest`。`docker load` 导入的 `:latest` 镜像会被无视，`force-recreate` 静默续用旧镜像
> （`compose ps` 看不出来）。正确流程：`sudo docker tag <新镜像ID> liutech-nginx:dfbdb90` 先 retag 成 .env 里的 tag，
> 再 force-recreate；事后用 `docker inspect <容器> --format '{{.Image}}'` 与 `docker images` 的 ID 比对确认。

```bash
LIUTECH_SSH_PASS='<密码>' SSH_ASKPASS=... ssh ... ubuntu@<IP> 'bash -s' <<'REMOTE'
cd /opt/liutech
docker load -i images/liutech-<svc>.tar
sudo docker compose up -d --no-deps --force-recreate <svc1> <svc2> ...
sleep 20
sudo docker compose ps
REMOTE
```

> **⚠️ 所有 compose 子命令必须带 `sudo`（2026-10-08 实测踩过）**：生产 `.env` 是 `root:root` 权限 `600`，
> ubuntu 读不到。`docker compose config` 会直接失败（还算显眼），但 `up` 会把 `${*_IMAGE_TAG:-latest}`
> **静默回退到 `latest`**——而服务器上的 `latest` 可能停留在数月前的构建，等于发错版本，`compose ps` 还看不出来。
> 改 tag 前先 `sudo cp -a .env .env.bak-$(date +%Y%m%d%H%M%S)`，改完用
> `sudo docker compose config | grep 'image: liutech'` 逐个确认解析到的标签，再 recreate。
> 事后必须比对 `docker inspect <容器> --format '{{.Image}}'` 与 `docker images` 的新镜像 ID，
> 只看 `compose ps` 无法确认镜像真的换了。

- **nginx 镜像若也重建了，直接放进 force-recreate 列表**，一次搞定 upstream 刷新，无需步骤 6 的额外 `restart nginx`（nginx 自身重建即重载配置）。
- **ai 的 healthcheck 启动较慢**，`sleep 20` 后可能仍显示 `health: starting`，进步骤 7 再等 15s 复查即可，非故障。

### 6. 重启 nginx（关键，不可省）

`force-recreate` 后端服务后，nginx upstream 缓存的容器 IP 失效--旧 IP 可能被 Docker 重新分配给其他容器，曾导致 `/` 路由到 admin 的问题。

```bash
ssh ... 'sudo docker compose restart nginx'
```

**只要 force-recreate 了 web/admin/backend/ai 中任意一个，就必须 restart nginx。** nginx 自身重建则不需要额外 restart。

### 7. 验证

仅 Nginx 发布宿主机 80/443/81。backend/ai/MySQL/Web/Admin 不发布宿主机端口；健康检查用容器内 exec，业务验收走 Nginx。不要为调试恢复常驻 3000/3001/8080/8081/3306 映射。移除映射时保留业务镜像和持久卷，只重建有配置变化的服务；MySQL 若本来没有映射就保留原容器。重建业务服务后刷新 Nginx，并核对 AI_TRUSTED_PROXIES 是否匹配 Nginx 实际 IP。

**分两次 SSH 调用，避免单次 heredoc 带 sleep 超时被 kill（曾遇 exit 137）**：

第一次--容器状态 + 健康检查（ai 刚 recreate 可能仍 starting，先等 15s）：

```bash
ssh ... 'bash -s' <<'REMOTE'
cd /opt/liutech
sudo docker compose ps --format 'table {{.Service}}\t{{.Status}}'
docker exec liutech-backend wget -qO- localhost:8080/actuator/health  # {"status":"UP"}
docker exec liutech-ai wget -qO- localhost:8081/actuator/health       # {"status":"UP"}
REMOTE
```

第二次--nginx 路由（443 web、81 admin HTTPS、/api/ 后端）：

```bash
ssh ... 'bash -s' <<'REMOTE'
curl -sk https://localhost/ | grep -ioE '<title>[^<]*</title>'    # web: 「个人技术博客」
curl -sk https://localhost:81/ | grep -ioE '<title>[^<]*</title>' # admin: 「LiuTech」
curl -sk "https://localhost/api/posts?page=1&size=1" | head -c 80 # API: {"code":200
REMOTE
```

确认：
- 各服务 `Up`（有 healthcheck 的显示 `healthy`）
- backend/ai 容器内 `/actuator/health` 返回 `{"status":"UP"}`
- `https://localhost/` 返回 web（title 含「个人技术博客」），`https://localhost:81/` 返回 admin（title 「LiuTech」），两者不同

## 禁止事项

- 不执行 `docker compose down -v`（会清空 `mysql_data` 卷）
- 不删除 `mysql:8.0` 镜像
- 不把 `../../../Docs/SQL/sql.sql` 整份重放到已有生产库（会覆盖初始化数据，且不能可靠补齐旧表新增列）
- 不给非 SSE 路径加 `Accept: text/event-stream` 头（会破坏 JSON 响应，406）
- SSH 密码仅记录在本文件「服务器凭据」区块；本文件已 `../../../.gitignore` 排除版本控制，不得提交仓库、不得外传；若误提交须立即脱钩并轮换密码

## 跨服务约束（部署后如异常，优先排查）

- `JWT_SECRET`：只注入 backend；AI 通过主服务身份内省认证
- `LIUTECH_INTERNAL_TOKEN`：backend 和 ai 必须一致，保护身份内省与用户数据清理
- TTS 配置、供应商密钥和 `/app/tts-cache` 只属于 AI 服务
- backend/ai 分别使用 `liutech_app`/`liutech_ai_app`，不得使用 root 运行
- JDBC URL 必须含 `allowPublicKeyRetrieval=true`
- `AI_TRUSTED_PROXIES`：云端 `.env` 写的是 Nginx 容器的**硬编码 IP**（2026-10-11 实测 `172.18.0.7`）。`force-recreate` 后 Docker 可能重新分配 IP，AI 服务会因此忽略 `X-Real-IP`/XFF、按容器 IP 限流。重建 nginx 或 backend 后用
  `docker inspect liutech-nginx --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'` 复核，变了就同步该键并重启 ai。
- nginx 配置是 `COPY conf.d/*.conf` 烤进镜像的，改 nginx 配置必须重新 build nginx 镜像（改宿主机 `/opt/liutech/nginx/conf.d/` 不生效）

## 数据库迁移（含 SQL 变更的部署才需要）

数据库升级以 `../../../Docs/SQL/migrations/README.md` 为唯一执行说明。`Docs/SQL/sql.sql` 保留为完整新库快照；已有环境不重放它，已发布 V*.sql 长期保留且不可修改。

发布前备份并核验两库，再使用独立 DDL 账号按迁移说明运行 `mvn -f Docs/SQL/migrations/pom.xml -Dmigration.database=main flyway:migrate flyway:validate flyway:info`，AI 库使用 `-Dmigration.database=ai`。原 `scripts/migrate.ps1` 已移除，不再调用。首次接入经核验后才显式执行 `flyway:baseline`（版本0）。无宿主机数据库端口时使用同网络维护容器，或转发到数据库当前私网 IP 的 SSH 隧道；离线发布需提前准备维护镜像和依赖。迁移或升级后 validate 失败必须停止发布，不自动 repair 或清库。

应用账号保持 CRUD 权限，应用启动不自动执行 DDL。新版有启动结构检查，缺迁移会明确失败。本轮建议先升级两库，再发布 AI、backend；AI 与主库清理任务的协议兼容和回退要求见上述 README。

## compose 变更部署（独立于镜像部署）

`../../../docker-compose.yml` 变更时（环境变量、端口、卷挂载调整），不需重新打包镜像，只需同步 compose 文件 + 重建受影响服务：

> **2026-10-11 云端实测基线（同步 compose 前先对照，全部只读核对）**
> - `/opt/liutech/docker-compose.yml` 与当时仓库提交版本**字节级一致**（去 CR 后 md5 相同），无漂移。
> - `/opt/liutech` 只有 `Docs nginx images mysql sql scripts releases agent backups`，**没有** `LiuTech/LiuTech-AI/Web/Admin` 源码目录，所以主 Compose 里的 `build:` 在服务器上不可用。`sudo docker compose config -q` 仍能通过（不校验上下文是否存在）；镜像标签存在时不会触发构建，标签缺失时会去 pull 并**报错失败**，不会静默用旧镜像。
> - 核对云端实际项目名、Nginx 入口、挂载和镜像标签；保持既有 `liutech_mysql_data` 和 `/liuxin/uploads`。新的 Compose 不再消费 `INTERNAL_BIND_IP` 或五个内部 `*_PORT` 键，遗留键不会发布端口。
> - 2026-10-18 已按 `b41c7fe5` 应用端口收敛：五个内部服务均无宿主机映射，MySQL 原容器和业务镜像保留。备份与回退入口见当前生产记录；以后仍核对运行容器，不能仅看配置文件。
> - 云端 `.env` 其它现行值：`SERVER_BASE_URL=https://www.liuxin.chat`（带 www）、`UPLOADS_PATH=/liuxin/uploads`、`LOGS_PATH=/liuxin/logs`、`NGINX_SSL_PATH=/opt/liutech/nginx`、`COS_ENABLED=true`、`COS_BASE_URL=https://static.liuxin.chat`、`AI_TRUSTED_PROXIES=172.18.0.7`；镜像 tag：backend/web/admin=`cb6857b4`、ai=`ccce9379`、nginx=`a53f9f8d`。

1. 本地改 `../../../docker-compose.yml`，使用同一份文件完成部署预演，差异只保留在 `.env` 的 Nginx 绑定、路径和镜像标签。仅 Nginx 发布宿主机端口。
2. scp 上传到 `/tmp/` 再 `sudo mv`（`/opt/liutech/docker-compose.yml` 是 lighthouse 所有，ubuntu 无写权限）：
   ```bash
   scp docker-compose.yml ubuntu@<IP>:/tmp/
   ssh ubuntu@<IP> 'cd /opt/liutech && sudo cp docker-compose.yml docker-compose.yml.bak-$(date +%Y%m%d%H%M%S) && sudo mv /tmp/docker-compose.yml docker-compose.yml && sudo docker compose config -q && echo ok'
   ```
   > **⚠️ 同步后必须核对权限（2026-10-11 实测踩过）**：从 `/tmp` 覆盖后 `/opt/liutech/docker-compose.yml` 会变成 `666`（世界可写），本机任何用户都能改生产编排。历史正常值是 `644 ubuntu:ubuntu`，同步后执行
   > `sudo chmod 644 /opt/liutech/docker-compose.yml && stat -c '%A %U:%G %n' /opt/liutech/docker-compose.yml` 复核。
   > `.env` 用 `sudo sed -i` 改标签不会破坏 `root:root 600`（已实测），但同样要 `stat` 复核一次。

3. 核对解析后的镜像、挂载和端口，使用 `sudo docker compose up -d --no-deps --no-build --pull never <受影响服务>` 应用配置；配置有变化会自动重建，无需顺带升级业务镜像。
4. force-recreate 后端服务后 restart nginx（见步骤 6）
5. 验证（见步骤 7）

> **mysql 不轻易 force-recreate**：重建 mysql 会短暂断开数据库连接，影响 backend/ai。compose 改了 mysql 配置但当前运行正常时，不重建 mysql（配置变化在下次重建时生效）。

## SSL 证书部署（独立于镜像部署）

**证书不进镜像**：私钥进镜像会随镜像分发泄露；证书续期进镜像要重建，挂载只需换文件。当前架构用 compose 挂载 `/opt/liutech/nginx:/etc/nginx/ssl:ro`，证书在宿主机。

**本地证书位置**：`nginx/certs/`（已被 `../../../.gitignore` 忽略，不入仓库）。nginx Dockerfile 不 COPY certs。

**证书部署流程**（续期/首次部署）：

1. 证书文件放本地 `nginx/certs/`（文件名 `liuxin.chat_bundle.crt` + `liuxin.chat.key`，与 nginx 配置一致）
2. scp 上传到服务器（`/opt/liutech/nginx/` 是 root 所有，ubuntu 无写权限，走 `/tmp/` 中转）：
   ```bash
   scp nginx/certs/liuxin.chat_bundle.crt nginx/certs/liuxin.chat.key ubuntu@<IP>:/tmp/
   ssh ubuntu@<IP> 'sudo mv /tmp/liuxin.chat_bundle.crt /tmp/liuxin.chat.key /opt/liutech/nginx/ && cd /opt/liutech && sudo docker compose restart nginx'
   ```
3. 验证有效期：
   ```bash
   ssh ubuntu@<IP> 'echo | openssl s_client -connect localhost:443 -servername liuxin.chat 2>/dev/null | openssl x509 -noout -dates -subject'
   ```
4. 注意：`nginx -s reload` 对「路径没变、只内容变」的证书可能不生效（nginx 缓存），用 `docker compose restart nginx` 强制重载

**镜像和证书解耦**：
- 镜像部署（改代码）：打包 -> 上传 tar -> load + recreate，**不碰证书**
- 证书部署（续期）：scp 证书 -> restart nginx，**不碰镜像**
- 两条独立流程，互不影响

**当前证书来源**：腾讯 90 天免费证书，notAfter=Oct 10 2026，到期前手动续期。长期方案配 acme.sh + DNS API 自动续期（待 DNS API 审核通过）。
