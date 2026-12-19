## Context

当前博客已经有比较完整的视觉基础：Banner 横幅、卡片化文章列表、双侧栏、响应式布局、明暗主题、代码块折叠，以及刚完成的文章目录默认收起功能。现在主要问题集中在信息层级和首屏密度：文章标题与元信息在 Banner 和正文卡片中重复显示，正文文字区域过宽，技术代码块缺少语言提示，首页横幅和侧栏同时承担较多视觉元素。

目标是保留现有 Firefly 风格和目录折叠功能，先改善文章阅读体验，再整理首页首屏和导航的视觉层级。整个方案复用现有组件、配置和样式，不引入新依赖。

## 建议优先级

### 第一批：文章阅读体验

1. **减少文章首屏标题重复**

   文章页保留正文卡片中的标题、发布时间、分类和标签，把 Banner 主要作为视觉封面使用。当前 Banner 还会显示文章标题、日期、字数和阅读时长，正文卡片也会显示同类信息，容易让首屏显得拥挤。

   - 调整 `src/layouts/MainGridLayout.astro` 中 `showBannerPostMeta` 对应的 Banner 信息层。
   - 保留 `src/pages/posts/[...slug].astro` 中的正文标题和 `PostMetadata`，让正文卡片成为文章信息的唯一主区域。
   - 可以保留 Banner 的暗色渐变和分类提示，避免图片上的文字对比度不足。

2. **限制普通正文宽度，保留技术内容的展示空间**

   当前文章正文使用接近全宽的布局。建议把普通段落、列表和引用限制在约 `44–48rem`，行高调整到约 `1.8–1.85`。代码块、图片、表格、数学公式和横向滚动容器继续使用可扩展宽度，方便阅读技术截图和长代码。

   - 主要修改 `src/pages/posts/[...slug].astro` 的文章容器类名。
   - 在 `src/styles/markdown.css` 中为普通正文元素增加文章页专用宽度和行高规则。
   - 复用现有 `.expressive-code`、`.image-grid`、`.horizontal-scroll-container` 和 KaTeX 的宽度处理，避免代码和图片被错误压缩。

3. **开启代码语言徽章**

   代码块已经有亮色/暗色主题、行号、复制和长代码折叠，语言徽章配置目前关闭。开启后，读者可以直接识别代码语言，技术博客的视觉辨识度也会更强。

   - 将 `src/config/expressiveCodeConfig.ts` 中 `pluginLanguageBadge.enable` 调整为 `true`。
   - 检查 `astro.config.mjs` 已有语言徽章插件注册，沿用 `src/styles/expressive-code.css` 的现有样式。

### 第二批：首页首屏和布局

4. **缩短首页 Banner，降低首屏动效密度**

   当前首页 Banner 高度由 `35vh + 30vh` 组成，实际约占 `65vh`，同时有打字机副标题和水波纹。建议把首页 Banner 控制在约 `52–55vh`，保留壁纸、主标题和副标题；移动端关闭水波纹或减少其高度，让文章列表更早进入视线。

   - 使用 `src/constants/constants.ts` 中的 `BANNER_HEIGHT` 和 `BANNER_HEIGHT_EXTEND`。
   - 在 `src/config/backgroundWallpaper.ts` 中调整移动端波纹和打字机的显示策略。
   - 暂时保留现有文案，后续如果确定博客定位，再把副标题替换成更直接的技术方向描述。

5. **首页使用单侧栏，文章页继续使用双侧栏**

   首页顶部已经有分类快捷栏，左侧栏又显示分类组件，页面右侧还有统计和日历，重复信息会分散文章列表的注意力。建议首页使用左侧单栏，保留资料、标签等高价值内容；文章页继续显示双侧栏，让右侧目录和阅读辅助组件保留。

   - 在 `src/config/sidebarConfig.ts` 中使用单侧栏布局。
   - 保留 `showBothSidebarsOnPostPage: true`，让文章详情页继续使用双侧栏。
   - 调整分类组件的 `showOnPostPage` 和 `showOnNonPostPage`，避免首页分类栏与侧栏重复展示。
   - 保留现有 `src/components/layout/CategoryBar.astro`，让首页分类入口集中在顶部。

### 第三批：细节统一

6. **强化目录当前章节提示**

   目录折叠功能已经完成。可以继续把当前章节的状态改成窄的主色竖条、稍粗的标题文字和很浅的背景色，减少整行大面积高亮，让目录更接近阅读辅助工具的视觉效果。

   - 主要修改 `src/styles/toc.css` 中 `.toc-active-indicator` 和 `.toc-item.visible`。
   - 保留当前箭头、层级缩进、键盘操作和默认收起行为。

7. **统一导航栏的品牌强调色**

   当前主题色由访客调色和明暗模式共同控制，建议开启导航品牌元素跟随主题色，卡片背景继续保持中性。导航中的“我的”和“关于”如果实际只剩一个子项，可以直接展平为一级链接，减少无意义的下拉箭头；如果仍有多个子项，则继续保留下拉结构。

   - 检查 `src/config/navBarConfig.ts` 的导航结构。
   - 调整 `src/config/siteConfig.ts` 中导航主题色跟随设置。
   - 需要根据实际启用的页面开关决定是否展平菜单，避免隐藏页面后留下空菜单。

8. **整理壁纸与卡片封面风格**

   建议把 Banner 壁纸控制在一组色调统一、主体位置稳定的图片中，并保证文字区域有足够暗色遮罩。文章卡片的封面图也应保持统一的裁剪比例，避免首页卡片高度跳动。

   - 壁纸相关配置位于 `src/config/backgroundWallpaper.ts` 和 `src/styles/layout-styles.css`。
   - 卡片封面和摘要布局位于 `src/components/layout/PostCard.astro`。
   - 先统一比例和遮罩，再考虑补充更多图片，视觉会更稳定。

## 推荐实施顺序

先实施第一批的 3 项：文章首屏去重、正文阅读宽度、代码语言徽章。这三项对阅读体验的收益最大，改动范围集中，也不会改变首页内容结构。完成后再预览首页和文章页，决定是否继续实施第二批的 Banner 与侧栏调整。

## 验证方式

- 使用本地预览分别检查首页、普通文章页和包含长代码/图片/表格的文章页。
- 在桌面宽度 `1440px`、中等宽度 `1024px` 和手机宽度 `390px` 下检查布局。
- 分别检查明亮主题和暗色主题。
- 确认文章首屏只保留一个主要标题区域，正文段落行长舒适，代码块和图片仍可正常横向展示。
- 确认代码语言徽章、代码折叠、目录默认收起和目录跳转仍然正常。
- 实施后运行 `pnpm check`、`pnpm exec biome check` 和 `git diff --check`。

关键文件：

- `src/layouts/MainGridLayout.astro`
- `src/pages/posts/[...slug].astro`
- `src/styles/markdown.css`
- `src/config/expressiveCodeConfig.ts`
- `src/config/sidebarConfig.ts`
- `src/config/backgroundWallpaper.ts`
- `src/components/layout/PostCard.astro`
- `src/styles/toc.css`