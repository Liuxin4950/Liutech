# 阅读与发现架构

> 前台文章列表、搜索、系列导航、首页公告、公开站点资料及页面 SEO 的入口。

## 目录

暂无。读者个人数据见[读者成长](../../后端/读者成长/README.md)。

## 模块职责

页面负责分类/标签资料和 Banner；公共列表 composable 负责分页、排序与请求代次。搜索、本文目录、系列清单、系列导航和公告详情由各自组件持有布局与交互。公开 SEO 使用现有 `@vueuse/head`，不直接维护多份 `document.title`。

## 文件地图

| 文件 | 职责 |
| --- | --- |
| [usePostListing.ts](../../../../Web/src/composables/usePostListing.ts) | 分类/标签列表；URL query 是排序/分页状态来源 |
| [PostSortSelect.vue](../../../../Web/src/components/PostSortSelect.vue) | 两种排序的原生 select、主题和键盘支持 |
| [Categories.vue](../../../../Web/src/views/Categories.vue)、[Tags.vue](../../../../Web/src/views/Tags.vue)、[_taxonomy.scss](../../../../Web/src/assets/styles/_taxonomy.scss) | 分类/标签索引的热门、全部、搜索与共用样式 |
| [ProfileCard.vue](../../../../Web/src/components/ProfileCard.vue)、[Home.vue](../../../../Web/src/views/Home.vue) | 首页作者资料与文章、评论、访问三项统计 |
| [CategoryDetail.vue](../../../../Web/src/views/CategoryDetail.vue)、[TagDetail.vue](../../../../Web/src/views/TagDetail.vue) | 加载所属分类/标签资料，组合公共列表 |
| [GlobalSearchModal.vue](../../../../Web/src/components/GlobalSearchModal.vue) | 本地搜索历史、真实热门标签、异步搜索、焦点约束 |
| [TableOfContents.vue](../../../../Web/src/components/TableOfContents.vue) | 标题提取、高亮、折叠、series 插槽及小屏面板切换 |
| [SeriesCatalog.vue](../../../../Web/src/components/SeriesCatalog.vue) | 系列标题、篇目及当前文章高亮 |
| [SeriesNavigation.vue](../../../../Web/src/components/SeriesNavigation.vue) | 正文前后共用的系列进度、上下篇链接与首尾状态 |
| [PostDetail.vue](../../../../Web/src/views/PostDetail.vue) | 文章/系列数据、详情请求代次、文章 SEO 与系列组件组合 |
| [AnnouncementCard.vue](../../../../Web/src/components/AnnouncementCard.vue)、[announcement.ts](../../../../Web/src/stores/announcement.ts) | 首页最新公告缓存、刷新与详情弹窗 |
| [Archive.vue](../../../../Web/src/views/Archive.vue)、[post.ts](../../../../Web/src/services/post.ts) | 归档按每页 200 条逐页读取公开文章，完整成功后展示年月分组 |
| [site.ts](../../../../Web/src/config/site.ts)、[TheFooter.vue](../../../../Web/src/components/TheFooter.vue) | 主域名与可选真实登记资料 |
| [usePageSeo.ts](../../../../Web/src/composables/usePageSeo.ts) | App 默认 title/description/OG/canonical/robots |
| [SitemapController.java](../../../../LiuTech/src/main/java/chat/liuxin/liutech/controller/web/SitemapController.java) | 公开页面、文章、分类、标签和非空系列 sitemap |

## 数据流概览

```text
排序 / 翻页 → router.query(sort, page) → usePostListing
  → PostService（popular 转为 hot）→ PostsController → PostsService
  → postList 缓存键包含 sort → PostsMapper 按白名单排序并分页

搜索弹窗打开 → tag store 热门标签 + 本地最多 8 条历史
  → 输入防抖 / Enter → 文章搜索 → 只提交最新请求结果
  → 点击真实标签 → /tags/{id}

文章详情 → 本文目录 + seriesCatalog
  → 宽屏同面板上下排列；1680px 以下折叠且可切换本文/系列
  → 文章信息区使用轻量 SeriesNavigation，仅显示系列与上下篇操作；正文后显示完整导航
  → 两处复用同一组件，按当前文章 ID 定位上下篇
  → 系列切换链接保留 from=series 和 seriesId；路由变化重新加载详情

首页公告 → 最新公告缓存 / 刷新
  → 点击列表项先展示已有内容，再请求该公告详情
  → DOMPurify 清理正文后渲染；只接受当前弹窗请求的结果
```

阅读导航在正文标题提取完成后，若没有可跳转标题，显示「本文暂无可跳转目录」；即使文章不属于系列也保留该提示。系列清单在名称前显示「所属系列」，区分文章标题目录与跨文章链接。1680px 以下仍默认折叠，展开后显示相同提示和系列标识。

文末系列导航与互动操作栏共用文章卡片的 `--post-footer-outset`，桌面每侧外扩 18px、768px 以下每侧外扩 8px，保持左右边缘对齐；文章信息区的紧凑导航沿用正文宽度。

## 分类、标签与作者卡片

分类与标签索引统一为「热门 → 全部」两段，使用相同的分区标题、搜索框与 `taxonomy-chip` 规格；页面通过 scoped Sass 引入 `_taxonomy.scss`，不改变其它页面的全局卡片样式。分类保留名称、描述和文章数网格，标签保留标签云。两页入口使用 `router-link`，支持键盘和浏览器修饰键操作。

分类按已加载列表的名称与描述过滤；标签沿用 300ms 防抖 API 搜索。搜索、加载、错误和空状态仍由各页及现有 store 维护，共用样式不负责请求或数据。

首页作者卡片只接收 `Home` 传入的资料与 `stats.posts/comments/views`，不另起统计请求。身份区域横排，简介左对齐；统计使用 `dl` 三列布局、数字优先、标签次级，移除重复分隔线。窄屏侧栏的位置沿用首页布局，数值展示不改变统计口径。

## 首页公告

公告卡片通过 Pinia 公告 store 读取最新 5 条，沿用 5 分钟缓存；刷新按钮强制更新列表。列表项使用按钮打开详情，显示标题、日期、置顶及类型信息。

详情通过 `Teleport` 挂到 `body`，正文使用 `useNestedLenis` 在弹窗内滚动。关闭按钮、遮罩空白处和 Escape 均可关闭；Tab 在可见交互项内循环，关闭后恢复触发元素焦点。详情请求失败时保留已展示的列表内容，关闭或切换公告后旧请求不得覆盖当前状态。

## SEO 与资源加载

`App` 调用 `usePageSeo`，文章 `useHead` 覆盖标题、纯文本摘要、Article JSON-LD 和分享信息。文章 canonical 使用稳定数字 ID，与 sitemap 一致；历史带 slug 地址仍由路由解析，但不再在 Vue Router 之外修改浏览器 URL。

列表标题提供真实链接，普通点击沿用页面跳转，修饰键点击保留浏览器行为。正文图片异步解码、延迟加载，列表封面使用既有 thumbnail；Banner 只给当前图片高加载优先级。Live2d/AiChat 由 MainLayout 按需加载。

首页在窄屏下让侧栏排在文章列表之后，并为异步列表预留至少一屏高度，避免请求返回前侧栏先进入首屏、文章卡片插入后再被整体推出视口造成布局偏移。

归档通过 `PostService.getArchivePosts` 依次读取全部页，不使用超出服务端上限的单次大请求。总数/页数改变、跨页重复、缺失记录或任一请求失败均进入重试状态，不将部分文章显示成完整归档；这不是数据库快照查询，翻页期间列表变动可能需要用户重载。分页回归见 [archive.test.ts](../../../../Web/src/__tests__/archive.test.ts)。

[Web/nginx.conf](../../../../Web/nginx.conf) 对 `/assets/` 构建产物长期缓存，对同名公开资源短缓存并重新验证，HTML 入口 `no-cache`。实际 CDN 规则和部署边界见[部署运维](../../运维/部署运维/README.md)。客户端 head 更新不能证明所有抓取器能获取正文；线上抓取/预渲染结论以 PRD 验收记录为准。

## 陷阱与约束

- 排序必须进入 SQL 和缓存键，仅改变 select 或当前页数组不会改变全量排序。
- 页面切换、清空输入、关闭弹窗和组件销毁必须使旧请求失效。
- 搜索热门标签按公开文章数据提供，不代表搜索次数；损坏的本地历史会被过滤。
- 目录和系列共享高度预算，不能在高度为 0 的悬浮宿主内无限伸长；内部样式由子组件持有。
- 正文前后系列入口共用同一组件；目录缺少当前文章时不生成上下篇链接，无系列的文章不显示系列入口。
- 备案资料来自 `VITE_ICP_NUMBER`、`VITE_POLICE_NUMBER`、`VITE_POLICE_CODE`，未配置则不显示，不填写假编号。
