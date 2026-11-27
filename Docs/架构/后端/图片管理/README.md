# 图片管理架构

> 图片的上传、去重、压缩、存储、引用计数与清理。读完本文能看懂一张图从「粘贴进编辑器」到「被 N 篇文章引用」再到「无人引用被清理」的完整生命周期。

## 目录

| 文档 | 内容 |
| --- | --- |
| [上传与去重](上传与去重.md) | 上传链路、哈希去重、压缩与格式处理（含 RGBA/CMYK 两个坑） |
| [引用计数与对账](引用计数与对账.md) | usage_count 机制、触发点、每日对账、管理端清理与溯源 |
| [存储抽象](存储抽象.md) | FileStorage 接口、本地 + COS 双实现、URL 形态、切换与迁移流程 |

## 模块职责

图片是博客最重的资源类型：TinyMCE 粘贴上传、跨文章复用、管理端统计与清理。本模块解决三件事：

1. **存得下**：上传 → 校验 → 压缩 → 存入存储层（`FileStorage` 双实现：本地磁盘默认 / 腾讯云 COS 按 `cos.enabled` 切换，详见[存储抽象](存储抽象.md)）
2. **不重复**：按文件内容哈希（SHA-256）去重，相同图片全局只存一份，跨用户共享
3. **数得清**：每张图维护引用计数 `usage_count`（多少篇文章/封面/头像在用它），每日定时全量对账纠偏，管理端可凭计数安全清理

## 文件地图

| 文件 | 职责 |
| --- | --- |
| [\`storage/FileStorage.java\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/storage/FileStorage.java) | 存储抽象接口：save/delete/exists/generateUrl/open，业务只认逻辑路径 |
| [\`storage/LocalFileStorage.java\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/storage/LocalFileStorage.java) | 本地磁盘实现（cos.enabled=false 默认） |
| [\`storage/CosFileStorage.java\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/storage/CosFileStorage.java) | 腾讯云 COS 实现（cos.enabled=true 生效），URL 直出 |
| [\`storage/StoragePathUtil.java\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/storage/StoragePathUtil.java) | 逻辑路径生成（两实现共用，切换零迁移的关键） |
| [\`storage/CosMigrateRunner.java\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/storage/CosMigrateRunner.java) | 一次性迁移：本地 uploads → COS（COS_MIGRATE=true 触发） |
| [\`config/CosStorageProperties.java\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/config/CosStorageProperties.java) | COS 配置（环境变量绑定，含自定义域名 COS_BASE_URL） |
| [\`controller/web/FileUploadController.java:240\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/controller/web/FileUploadController.java) | TinyMCE 图片上传入口（返回 TinyMCE 格式） |
| [\`service/FileUploadService.java:63\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/FileUploadService.java) | 图片/文档/资源上传编排（校验 + 调存储层） |
| [\`service/ImagesService.java:48\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/ImagesService.java) | 图片域核心：哈希去重、压缩入库、按 URL 增减计数 |
| [\`service/ImageCompressService.java:45\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/ImageCompressService.java) | 纯像素处理：缩放、PNG/BMP→JPEG、解码失败降级 |
| [\`service/ImageReferenceService.java\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/ImageReferenceService.java) | 引用计数统一入口（add/remove/sync/countByPath） |
| [CommunityService.java](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/CommunityService.java)、[CommunityMapper.java](../../../../LiuTech/src/main/java/chat/liuxin/liutech/mapper/CommunityMapper.java) | 角色头像保存时同步引用；对账与溯源包含软删除角色的历史身份 |
| [CommunityAvatarImageReferenceTest.java](../../../../LiuTech/src/test/java/chat/liuxin/liutech/service/CommunityAvatarImageReferenceTest.java) | 活跃/已删除头像对账、路径归一及引用明细回归 |
| [\`service/ImageUsageReconcileService.java:49\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/ImageUsageReconcileService.java) | 每日对账：重置后按全库引用重算计数 |
| [\`service/ImagesAdminService.java\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/ImagesAdminService.java) | 管理端：软删（有引用警告）、物理删、孤立清理、引用溯源 |
| [\`mapper/ImagesMapper.java\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/mapper/ImagesMapper.java) | SQL：selectByHash / incrementUsageCount / resetUsageCount |
| [\`utils/FileUtil.java:175\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/utils/FileUtil.java) | 纯工具：路径归一化（兼容 COS URL）、HTML 图片 URL 提取、格式探测、哈希 |

## 数据流概览

```
TinyMCE 粘贴/选择图片
  └→ FileUploadController.uploadImageForTinyMCE（ADMIN 校验）
      └→ FileUploadService.uploadImage（用户/类型/大小校验）
          └→ ImagesService.uploadImage【去重 + 压缩 + 入库】
              ├─ 哈希命中已有图片 → 直接返回旧记录（不存新文件）
              └─ 未命中 → 压缩 → FileStorage.save → DB 插入（usage_count=0）

文章与社区角色保存
  └→ PostsService / CommunityService → ImageReferenceService【引用计数唯一入口】
      └→ images.usage_count ±N

每日 02:55
  └→ ImageUsageReconcileService.reconcileUsageCount【对账：全量重数一遍】

管理端
  └→ ImagesAdminService（软删/物理删/孤立清理/引用溯源，都看 usage_count）
```

## 陷阱与约束

- 数据库 `file_path` 存**逻辑路径**（`images/2026/08/05/xxx.jpg`），`file_url` 存 `generateUrl` 输出（本地=`/uploads/...` 相对路径，COS=完整 URL），两种形态 `FileUtil` 归一化后等价
- `usage_count` 是**软计数**：日常增量维护，每日 02:55 全量对账兜底——不要依赖它在两次对账之间绝对精确
- 软删除文章/图片**不**减 usage_count（对账会修正），物理删除才需要计数为 0
- 图片去重按文件内容哈希，跨用户共享同一文件；删除时影响所有引用者（管理端有引用警告）
- 孤立清理排除最近 24 小时上传的图片，避免误删"粘贴了还没保存"的图
- 跨服务约束（上传路径绑定、URL 策略）见 [Docs/架构/README.md](../../README.md)，不在此重复
