# 数据库版本迁移

> `../sql.sql` 是两个数据库唯一的完整初始化快照。本目录保留发布过的增量迁移，由独立 Flyway Maven 工程显式执行；应用启动不执行 DDL。

## 当前版本

| 数据库 | 迁移目录 | 最新版本 | 内容 |
| --- | --- | --- | --- |
| liutech | main | 4 | V1 持久化清理任务；V2 社区表与机器人作者约束；V3 验证码查找索引；V4 社区 AI 自动接力开关 |
| liutech_ai | ai | 3 | V1 永久清理状态；V2 会话内序号唯一索引；V3 社区任务、租约与公共记忆 |

`baseline/main-v0.sql` 与 `ai-v0.sql` 是 4c3578d 冻结的结构测试夹具，无业务数据或建库语句；不是当前初始化入口，不由发布工具扫描执行。MigrationMysqlTest 从该旧结构升级后，与当前快照比较字段类型/默认值、索引、外键，防止只改新库快照而遗漏旧库升级。

工具版本通过根 POM 的 Spring Boot BOM 统一管理。`pom.xml` 不在业务 Maven 模块列表中，也不绑定任何默认生命周期；普通构建不连接生产数据库。

## 规则

- 新库先执行 [sql.sql](../sql.sql)，再接入迁移台账。旧库只执行相应目录的增量，不能重放完整初始化脚本。
- 每个库拥有独立 flyway_schema_history，记录版本、校验和、执行结果。两个目录不能指向同一个数据库。
- 发布过的 V*.sql 永久保留且不可修改；后续改动新增版本，同时更新初始化快照。未发布的本地草稿可以调整。
- baselineVersion 固定为 0，显式 baseline 后仍会执行 V1 及以后版本。baselineOnMigrate=false，禁止把任意非空库自动当作已核验旧库；cleanDisabled=true。
- MySQL DDL 可能隐式提交，不能依靠外围事务回滚迁移。先备份、核验，失败后检查实际结构，不自动 repair 或清库。
- 应用账号只保留各自库的 SELECT/INSERT/UPDATE/DELETE；发布使用独立迁移账号。凭据通过环境变量注入，不写 SQL、POM、仓库或命令行。

Flyway baseline 只标记已有结构，不校验整份历史业务结构；首次接入前必须核对旧库。[官方 baseline 说明](https://documentation.red-gate.com/flyway/reference/commands/baseline)。

## 执行

先将 JAVA_HOME 指向 JDK 21，通过会话环境设置 FLYWAY_URL、FLYWAY_USER、FLYWAY_PASSWORD。JDBC URL 必须包含项目要求的 allowPublicKeyRetrieval=true，指向本次要升级的一个库。

生产数据库不暴露公网端口。可在发布机运行工具，或使用经确认的 SSH 隧道：先查看 mysql 容器的当前私网 IP，再将本机端口转发到该 IP 的 3306；不要为迁移开放公网 3306，也不要假设容器 IP 永久固定。

仓库根目录执行：

```powershell
# 仅首次接入、已核验且没有台账的库执行 flyway:baseline
mvn -f Docs/SQL/migrations/pom.xml -Dmigration.database=main flyway:baseline flyway:migrate flyway:validate flyway:info
# 改会话中的 FLYWAY_URL，指向 liutech_ai
mvn -f Docs/SQL/migrations/pom.xml -Dmigration.database=ai flyway:baseline flyway:migrate flyway:validate flyway:info

# 已接入台账的后续发布，分别指定各库 URL，无需再次 baseline
mvn -f Docs/SQL/migrations/pom.xml -Dmigration.database=main flyway:migrate flyway:validate flyway:info
mvn -f Docs/SQL/migrations/pom.xml -Dmigration.database=ai flyway:migrate flyway:validate flyway:info
```

Flyway 从会话环境读取凭据；命令依次执行 migrate、validate、info；任一步失败就以错误退出，不能继续启动新版应用。窗口包含空格或 JDBC URL 含 `&` 时也不需要把 URL 拼入 Maven 命令参数。

### Docker 内网迁移

Compose 只发布 Nginx 入口，数据库不映射宿主机端口。可使用一次性 Maven/JDK 21 容器加入数据库所在网络，继续运行本目录同一套 Flyway 工程，不增加常驻服务或第二份 Compose。先用 `docker inspect liutech-mysql` 核实网络名，本机现有网络为 `liutech-local_default`，云端为 `liutech_default`，不能仅凭项目名猜测。

在仓库根目录的 PowerShell 中，通过会话安全注入 `FLYWAY_USER/FLYWAY_PASSWORD` 后执行下面的只读校验。密码只用 `-e FLYWAY_PASSWORD` 传递，不写参数值或日志；主库 URL 如下，AI 库改为 `liutech_ai` 并使用对应账号：

```powershell
$env:FLYWAY_URL = 'jdbc:mysql://mysql:3306/liutech?allowPublicKeyRetrieval=true&useSSL=false&serverTimezone=GMT%2B8'
$repoRoot = (Get-Location).Path
docker run --rm --network liutech-local_default `
  --mount "type=bind,source=$repoRoot/pom.xml,target=/workspace/pom.xml,readonly" `
  --mount "type=bind,source=$repoRoot/Docs/SQL/migrations,target=/workspace/Docs/SQL/migrations,readonly" `
  --workdir /workspace -e FLYWAY_URL -e FLYWAY_USER -e FLYWAY_PASSWORD `
  maven:3-eclipse-temurin-21 mvn -B -f Docs/SQL/migrations/pom.xml `
  '-Dmigration.database=main' flyway:validate flyway:info
# 对 AI 库使用 '-Dmigration.database=ai'，并检查每次命令退出码。
```

该路径需要预先准备 Maven 维护镜像及 Flyway/JDBC 依赖；离线云端需提前导入镜像和依赖，不能在发布过程中临时依赖外网下载。Linux 发布机也可直接通过当前数据库私网 IP 运行本机 Maven，或使用上文的 SSH 隧道。实际升级改用已审核的独立 DDL 账号并按前述顺序执行 `flyway:migrate flyway:validate flyway:info`；有待执行迁移时，升级前的普通严格 validate 会报告未应用迁移，不能用 repair 绕过。

## 本轮发布顺序

社区轻量优化增加主库 V4，AI 库仍为 V3。先备份并执行主库迁移、validate，通过后再更新应用。`bot_relay_enabled` 默认 TRUE，保留升级前接力行为；已有字段和值不覆盖，其它配置、历史事件、任务和回执不重置。旧客户端保存其它设置时缺省该字段会保留当前值。应用启动结构检查包含这个字段，不能只更新应用而遗漏迁移。

下述用户清理链路的双库 V3 升级顺序继续适用于尚未完成该基线升级的环境。

1. 备份两库，核验现有业务字段与初始化快照，保留已有备份表，不自动删除。
2. 核验 AI 序号无重复：按 conversation_id、seq_no 分组并筛选 COUNT(*)>1。V2 会在重复存在时失败，不能通过删除消息来绕过校验。
3. 两库均升级至 V3，validate 通过后再启动新版应用。初始化快照已包含同样结构；已部署评论区 AI 的库也可接入新版本台账，存在的表、列、索引和作者约束不重复创建，角色、配额、任务与记忆不重置。主库 V3 仅补缺失的验证码索引，保留线上原有的过期清理索引。
4. 优先发布 AI，再发布 backend。旧 `/data`、`/purge` 接口保留普通清空语义；新 backend 只调用 `/permanent-data` 并校验 `permanentlyPurged=true` 与 userId。新版 AI 未就绪时任务保留并重试。
5. 验证应用健康、单条/批量删除、user_purge_tasks 的待处理数量与失败次数，以及 AI 无法用旧身份重新建立已清理用户的数据。
6. 新分片目录按 userId 隔离，在途旧上传需要重新开始；旧 tmp/{uploadId} 不作为无属主兼容入口读取。

DatabaseSchemaVerifier 在启动时检查生命周期与社区关键表/字段、机器人评论作者字段的可空约束，AI 还检查序号唯一索引。缺迁移时明确失败，避免业务运行一段时间才发现底层 SQL 不兼容。

回退应用时保留新表、索引和任务台账；不能删除待处理清理任务。需要回退 backend 时，应先处理或保留能继续消费任务的兼容版本，不能把“接口返回成功”当作关联数据已经全部清完。

## 清理任务

主库删除与 user_purge_tasks 入队在同一个短事务中提交。主库失败时任务回滚，AI 尚未收到清理请求。成功时主库用户已删除，接口文案明确关联清理任务已提交。

UserPurgeTaskService 每批最多处理 20 个任务，使用独立调度线程。60 秒租约在 HTTP 之外的原子 SQL 中领取，成功按租约 token 确认；失败指数退避，最长一小时后重试。进程退出后租约到期可再次处理，不能用内存回调代替持久化任务。

AI 永久清理先锁定 ai_user_state，再删除该用户会话。createConversation 和消息保存争用相同用户状态锁；永久清理后保留 ID 状态，旧认证缓存与在途回复不能重新写入。用户主动“清空记忆”不标记永久清理。

运营核验可查询任务的 completed_at、attempts、next_attempt_at、last_error；last_error 只存错误类别，不存响应正文或凭据。已完成任务保留作为执行台账，ID 不得在两库之间手工复用。

## 验证基线

2026-10-07 在独立本地 MySQL 8.0.41 上执行完整初始化两次，并通过两服务的完整 Maven 测试和 MySQL 回归。迁移覆盖冻结 V0 升级至当前快照、重复执行，以及已有社区配置与工作租约保留。生产升级前已只读核验原有 V1/V2 校验和与 47 张当前业务表，线上额外备份表和历史索引保留。

同日生产两库已升级至 V3，migrate 与严格 validate 均通过。生产缺失的两个验证码索引已补齐，社区角色、配额和历史数据保留；后续服务与跨服务清理回归结果、备份及回退版本见[部署运维](../../架构/运维/部署运维/README.md)。

真实 Mapper/事务代理和完整 Spring 上下文的当前覆盖范围见[跨服务规范](../../架构/跨服务规范.md#104-数据库验证)。自动化工作流状态见[维护清单](../../维护清单.md)，不能将已暂停的工作流描述为正在运行的门禁。

2026-09-30 的历史核验确认应用账号权限为各自库的 CRUD，AI 重复序号组和消息归属不匹配数均为 0。当前生产版本与备份位置以[部署运维](../../架构/运维/部署运维/README.md)为准。

2026-10-12 主库 V3→V4 已完成，AI 库仍为 V3，两库严格 validate 通过。原有社区开关、额度和版本号保留；临时 DDL 账号已撤销，完整发布与回退证据见[当前生产版本](../../架构/运维/部署运维/README.md#当前生产版本)。
