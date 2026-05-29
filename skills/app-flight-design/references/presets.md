# iOS App 预设套件库

8 个开箱即用的设计套件，面向 iOS 原生 App 开发。每个预设遵循 Apple HIG 基础规范。

每个预设含：色板方向 + 字体方向 + 圆角 / 材质 / 形状 + 组件形态 + 动效尺度 + Haptics 策略 + Typical Do's & Don'ts + 推荐第三方 UI 库。

用法：用户选 1 个作为起点，可叠加调整（"系统原生 + 一点品牌色"）。

---

## 1. 系统原生（System Native）

> 最大程度跟随 iOS 系统风格，几乎不自定义。工具型 App 首选。

- **灵感 App**：Apple 天气、提醒事项、备忘录、计算器
- **气质关键词**：克制、熟悉、系统感、零学习成本
- **色板方向**：
  - 主色：系统蓝 `.blue`（#007AFF）
  - 背景：`.systemBackground`（自动适配 Light/Dark）
  - 强调色：从系统色盘选（`.orange` / `.green` / `.purple`）
  - 不自定义色板——全部用系统语义色
- **字体方向**：
  - 全部用 SF Pro + Dynamic Type text styles
  - 不引入自定义字体
  - 标题 `.largeTitle`，正文 `.body`，辅助 `.caption`
- **圆角**：系统默认（Continuous corner，约 10-12pt）
- **材质**：`.regularMaterial`（NavigationBar / TabBar 系统默认）
- **动效**：系统默认（不添加自定义动画）
- **Haptics**：系统默认（按钮 `.light`，成功 `.success`）
- **组件形态**：
  - 按钮：`.borderedProminent` / `.bordered` 标准样式
  - 列表：`.insetGrouped`
  - 导航：标准 `NavigationStack`
  - 表单：标准 `Form`
- **Typical Do's**：
  - ✅ 全面使用系统语义色
  - ✅ NavigationBar / TabBar 保持系统默认
  - ✅ 使用 SF Symbols 作为所有图标
- **Typical Don'ts**：
  - ❌ 不要自定义 NavigationBar 样式
  - ❌ 不要隐藏系统返回按钮
  - ❌ 不要引入自定义字体
  - ❌ 不要自定义 Tab Bar 图标（用 SF Symbols）
- **推荐 UI 库**：无需第三方——纯系统组件

---

## 2. 品牌定制（Branded）

> 有自己的品牌色和字体，但整体结构遵循 HIG。大多数商业 App 的选择。

- **灵感 App**：Airbnb、Notion、Spotify（iOS 版）、Slack
- **气质关键词**：品牌识别度、专业、一致、可信
- **色板方向**：
  - 主色：品牌色（用户给 hex）
  - 背景：接近系统白/黑但可偏暖/偏冷
  - 强调色：品牌辅助色
  - 必须定义 Light + Dark 两套
- **字体方向**：
  - 标题可用品牌字体（如 Poppins / Nunito / 思源黑体）
  - 正文建议仍用 SF Pro（阅读体验最佳）
  - 必须支持 Dynamic Type
- **圆角**：中等偏大（12-16pt continuous）
- **材质**：轻度使用（Sheet 背景可用 `.thinMaterial`）
- **动效**：微到适度（页面转场系统默认 + 自定义 hover/tap 反馈）
- **Haptics**：适度（核心操作 `.medium`，成功 `.success`）
- **组件形态**：
  - 按钮：品牌色填充 + 自定义圆角
  - 列表：可自定义行样式但保持分组结构
  - 卡片：品牌圆角 + 轻阴影或色差
- **Typical Do's**：
  - ✅ 品牌色贯穿但不过度
  - ✅ 标题用品牌字体，正文用系统字体
  - ✅ Dark Mode 里品牌色适当调亮
- **Typical Don'ts**：
  - ❌ 不要品牌色做大面积背景（眼睛累）
  - ❌ 不要完全隐藏系统 NavigationBar
  - ❌ 不要用超过 2 个自定义字体
- **推荐 UI 库**：系统组件 + 自定义样式

---

## 3. 暗黑极客（Dark Geek）

> 暗色优先、信息密度高、面向开发者或技术用户。

- **灵感 App**：GitHub Mobile、Termius、Working Copy、Prompt
- **气质关键词**：暗黑、精准、信息密度、终端感
- **色板方向**：
  - 背景：纯黑或深灰（#000000 / #0A0A0A / #1C1C1E）
  - 主色：neon 强调（青 #00FFD1 / 紫 #BF5AF2 / 绿 #30D158）
  - 中性色：冷灰阶
  - Light Mode 可选提供，但 Dark 为默认
- **字体方向**：
  - 标题：SF Pro 或 SF Mono
  - 代码/数据：SF Mono / JetBrains Mono
  - 正文：SF Pro
- **圆角**：小（8pt）
- **材质**：`.ultraThinMaterial`（轻度毛玻璃，暗色下效果好）
- **动效**：精准即时（无 spring，用 `.easeOut` 200ms）
- **Haptics**：精准（操作反馈 `.rigid`，状态切换 `.light`）
- **组件形态**：
  - 按钮：紧凑 + 描边或半透明填充
  - 列表：紧凑行高 + 1px 分隔线
  - 代码块：大面积、清晰、带语法高亮
- **Typical Do's**：
  - ✅ Dark Mode 默认且为主
  - ✅ 信息密度可以高于普通 App
  - ✅ Monospace 字体用于数据/代码展示
  - ✅ neon 强调色用于状态指示
- **Typical Don'ts**：
  - ❌ 不要 pastel 配色
  - ❌ 不要大圆角
  - ❌ 不要装饰性插画
- **推荐 UI 库**：系统组件 + 自定义暗色主题

---

## 4. 温暖友好（Warm Friendly）

> 圆润、暖色、对新手友好。消费类 App、教育类常用。

- **灵感 App**：Duolingo、Headspace、Bear、Day One
- **气质关键词**：友好、温暖、轻松、邀请感
- **色板方向**：
  - 主色：明亮饱和暖色（橙 #FF9500 / 粉 #FF6B6B / 绿 #34C759）
  - 背景：暖白 #FAF9F6 / 奶油色
  - 强调色：多色组合可行
  - Dark Mode 保持温暖感（深棕/深蓝而非纯黑）
- **字体方向**：
  - 标题：圆润 sans（SF Pro Rounded / Nunito / DM Sans）
  - 正文：SF Pro Rounded 或标准 SF Pro
- **圆角**：大（16-22pt continuous）
- **材质**：轻度（Sheet 用 `.thinMaterial`）
- **动效**：适度到丰富（spring 弹性动画 / 入场 slide-up）
- **Haptics**：温和（`.soft` / `.light`，不用 `.rigid`）
- **组件形态**：
  - 按钮：大圆角 + 实色填充 + 适度内边距
  - 列表：圆角分组 + 柔和分隔
  - 卡片：大圆角 + 柔和阴影
- **Typical Do's**：
  - ✅ spring 动画增加活力
  - ✅ 空状态用友好插画/emoji
  - ✅ 圆角统一偏大
  - ✅ 留白充足
- **Typical Don'ts**：
  - ❌ 不要方角
  - ❌ 不要硬边/高对比分隔线
  - ❌ 不要冷色调背景
  - ❌ 不要信息密度太高
- **推荐 UI 库**：系统组件 + SF Pro Rounded

---

## 5. 极简工具（Minimal Tool）

> 功能第一、零装饰、信息层次靠排版。

- **灵感 App**：Things 3、iA Writer、Flighty、Carrot Weather
- **气质关键词**：克制、精确、功能至上、清晰
- **色板方向**：
  - 主色：单色调（黑 / 深灰 / 一个品牌色做 accent）
  - 背景：纯白或极浅灰
  - 强调色：极克制（一个颜色用于 CTA）
- **字体方向**：
  - 标题：SF Pro Medium/Semibold（不用 Bold）
  - 正文：SF Pro Regular
  - 字号层次明确但不夸张
- **圆角**：小到中（8-12pt）
- **材质**：无（flat 设计，不用毛玻璃）
- **动效**：微（仅必要的状态转换）
- **Haptics**：极少（仅关键操作）
- **组件形态**：
  - 按钮：文字按钮 / 细线描边
  - 列表：紧凑、无装饰
  - 排版：大量留白代替装饰
- **Typical Do's**：
  - ✅ 留白即设计
  - ✅ 排版层次分明
  - ✅ 一个 accent color 贯穿
  - ✅ 动画快速直接
- **Typical Don'ts**：
  - ❌ 不要装饰性元素
  - ❌ 不要渐变
  - ❌ 不要多色
  - ❌ 不要弹性动画
- **推荐 UI 库**：纯系统组件 + 自定义排版

---

## 6. 内容阅读（Content Reader）

> 长文为主，serif 标题，阅读体验优先。

- **灵感 App**：Apple News、Reeder、Medium（iOS 版）、Instapaper
- **气质关键词**：阅读、深度、editorial、有重量
- **色板方向**：
  - 背景：白色 / 米白 / 暖灰
  - 主色：黑/深棕 + 一个 accent（红/蓝）
  - Dark Mode：深灰（非纯黑，保护眼睛）
- **字体方向**：
  - 标题：serif 字体（New York / Georgia / 自定义 serif）
  - 正文：SF Pro 或 serif（阅读场景 serif 更好）
  - 行距宽松（lineSpacing 6-8pt）
  - 正文字号偏大（Dynamic Type `.body` + 适当放大）
- **圆角**：小（8pt 或无）
- **材质**：无
- **动效**：极轻（仅滚动进度条 / 章节切换 fade）
- **Haptics**：极少
- **组件形态**：
  - 按钮：低调（文字链接化）
  - 列表：editorial 布局（大图 + 标题 + 摘要）
  - 文章视图：单栏居中、max-width 限制
- **Typical Do's**：
  - ✅ serif 标题建立 editorial 节奏
  - ✅ 大标题 + 正常正文的强对比
  - ✅ 阅读视图宽度限制（max ~600pt）
  - ✅ pull quote 作为视觉锚
- **Typical Don'ts**：
  - ❌ 不要卡片式列表（用 editorial 布局）
  - ❌ 不要荧光色
  - ❌ 不要复杂动画
- **推荐 UI 库**：系统组件 + New York 字体

---

## 7. 游戏风格（Game Style）

> 大胆、活力、完全自定义。游戏化 App 或休闲游戏。

- **灵感 App**：Duolingo（gamification 部分）、Habitica、Pokémon GO、Nike Run Club
- **气质关键词**：大胆、活力、自定义、沉浸
- **色板方向**：
  - 多色、高饱和
  - 背景可以是深色或鲜艳色
  - 大胆撞色
- **字体方向**：
  - 标题：粗体 sans 或自定义游戏字体
  - 数字/分数：特殊处理（大、粗、有装饰）
  - 正文：仍需可读
- **圆角**：大（16-24pt）
- **材质**：自定义（渐变、纹理都可以）
- **动效**：丰富（春弹、缩放、粒子效果、进度条动画）
- **Haptics**：丰富（成就 `.success` + 自定义 pattern）
- **组件形态**：
  - 按钮：大、有质感、可带图标
  - 卡片：有装饰（边框/光晕/角标）
  - 自定义一切
- **Typical Do's**：
  - ✅ 动画增强成就感
  - ✅ 丰富的 haptics 反馈
  - ✅ 视觉奖励（星星、徽章、进度）
  - ✅ 允许打破 HIG 常规
- **Typical Don'ts**：
  - ❌ 不要在核心操作路径上动画过度（影响效率）
  - ❌ 不要完全抛弃 Safe Area
  - ❌ 不要忽视 VoiceOver（即使是游戏）
- **推荐 UI 库**：系统组件 + Lottie + 自定义 Canvas

---

## 8. 奢侈品牌（Luxury Brand）

> 精致、高对比、留白多。奢侈品、高端服务类。

- **灵感 App**：Apple Store、Net-A-Porter、SSENSE、Porsche
- **气质关键词**：精致、高级、克制的奢华、留白
- **色板方向**：
  - 主色：黑 + 白 + 一个金属色（金 #C9A96E / 银 #C0C0C0）
  - 背景：纯白或纯黑
  - 极少色彩
- **字体方向**：
  - 标题：细体 serif 或高端 sans（SF Pro Light / 自定义）
  - 正文：SF Pro Light/Regular
  - 字号尺度：标题大、正文小、对比强
  - letter-spacing 微增
- **圆角**：小到无（0-8pt）
- **材质**：无（flat）
- **动效**：精确慢动作（400-600ms ease，幅度极小）
- **Haptics**：极少且精准（仅关键交互 `.light`）
- **组件形态**：
  - 按钮：细线描边 / 无背景
  - 列表：大图驱动 + 极简文字
  - 整体：大量留白、图片为核心
- **Typical Do's**：
  - ✅ 留白即设计
  - ✅ 大图、高质量摄影
  - ✅ 动画精确、不卡顿
  - ✅ 细体字营造高级感
- **Typical Don'ts**：
  - ❌ 不要圆角按钮
  - ❌ 不要高饱和色
  - ❌ 不要 emoji / 插画
  - ❌ 不要信息密度高
- **推荐 UI 库**：纯自定义 + 系统组件基底

---

## 预设组合使用

用户可以**叠加**两个预设，比如：
- "系统原生 + 一点品牌色"——结构完全系统化但有品牌 accent
- "暗黑极客 + 内容阅读"——暗色背景 + 长文优化
- "温暖友好 + 极简工具"——圆润温暖但功能至上

叠加时合并 token 取折中：
- 色板：以第一个预设为基础，融入第二个的色温倾向
- 圆角：取两者的中间值
- 动效：偏低那个（保守为先）
- 字体：以第一个的方向为主
- Do's & Don'ts：合并两者，冲突时以第一个预设为准

skill 应该理解叠加意图，把核心 token 调和一下。
