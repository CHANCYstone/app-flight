---
name: app-flight-design
description: App Flight 系列的第 3 步——通过结构化对话帮用户产出 iOS App 项目的 DESIGN.md，定义视觉与 UX 风格（气质、色彩、字体、布局、材质、形状、组件、Do's and Don'ts），并扩展 App Flight 独有内容（App Icon & Launch Screen、动效 & 触觉反馈、设备适配、无障碍、参考）。遵循 Apple Human Interface Guidelines (HIG) 为主要标准，采用 SwiftUI-first 思路。当用户已经有 PRD.md 准备进入"App 长什么样"层面、或者用户说"帮我定 App 的风格 / 视觉 / 设计语言"、"create a design spec for my app"、"我有 PRD 了下一步是设计"时，请务必使用这个 skill。**只服务于第一次设计定义**，不处理重构。这是 App Flight 流程的第 3 步（BRIEF → PRD → **DESIGN** → ARCHITECTURE → CONTENT → AGENTS），输出会成为 ARCHITECTURE.md（SwiftUI 架构选型）的输入。
---

# App Flight · DESIGN

帮用户产出 iOS App 项目的 DESIGN.md，遵循 **Apple Human Interface Guidelines (HIG)** 为视觉基准，采用 SwiftUI-first 技术路线。

生成的文件使用 YAML front matter + Markdown body 双层结构（兼容 Google DESIGN.md 机器可读格式），供 Claude 或 Codex 精确消费。

## 与其他文档的分界

- **PRD.md** 已经定义了：页面结构 + 信息架构 + 每个区块的内容槽。DESIGN **不重复**这些，DESIGN 只管"每个界面**长什么样**"。
- **DESIGN.md**（这个 skill 的输出）：YAML token（colors / typography / spacing / cornerRadius / components）+ markdown 说明（Overview / Colors / Typography / Layout / Elevation & Depth / Shapes / Components / Do's and Don'ts）+ App Flight 扩展（App Icon & Launch Screen / Motion & Haptics / Device Adaptation / Accessibility / References）
- **ARCHITECTURE.md**（下一步）：SwiftUI 架构模式、代码组织、第三方库选型——会参考 DESIGN 定义精确落地
- **CONTENT.md**（后续）：每个内容槽的具体文案 / 数据来源

## 文件格式

DESIGN.md 有两层结构：

1. **YAML front matter**（机器可读 tokens）—— 由 `---` 包围
2. **Markdown body**（人类可读的 design rationale）—— 用 `##` 分 section

### YAML Token Schema

```yaml
---
name: <项目名>
description: <一句话设计气质描述>

colors:
  primary: "#hex"          # 主品牌色；或系统色名如 .blue
  secondary: "#hex"
  accent: "#hex"           # 强调色
  background: "#hex"       # 主背景（Light Mode）
  surface: "#hex"          # 卡片 / grouped 背景
  on-primary: "#hex"       # primary 上的文字色（确保对比度）
  on-background: "#hex"    # 背景上的文字色
  success: "#hex"
  warning: "#hex"
  error: "#hex"
  darkMode:                # Dark Mode 对应值
    background: "#hex"
    surface: "#hex"
    on-background: "#hex"

typography:
  largeTitle:
    fontFamily: "SF Pro"   # 或自定义字体
    textStyle: ".largeTitle"
    fontWeight: 700
  title:
    textStyle: ".title"
    fontWeight: 600
  headline:
    textStyle: ".headline"
    fontWeight: 600
  body:
    textStyle: ".body"
    fontWeight: 400
  caption:
    textStyle: ".caption"
    fontWeight: 400

spacing:                   # 基于 8pt 网格
  xs: 4
  sm: 8
  md: 16
  lg: 24
  xl: 32

cornerRadius:
  sm: 8
  md: 12
  lg: 16
  xl: 22
  continuous: true         # iOS squircle（连续曲率圆角）

components:
  button-primary:
    style: ".borderedProminent"
    tint: "{colors.primary}"
    cornerRadius: "{cornerRadius.md}"
    typography: "{typography.body}"
  navigation-bar:
    style: "inline"        # inline / large
    background: "{colors.background}"
  tab-bar:
    tint: "{colors.primary}"
    items: 3-5
  list-row:
    style: "insetGrouped"  # insetGrouped / grouped / plain
    minHeight: 44
    padding: "{spacing.md}"
  card:
    background: "{colors.surface}"
    cornerRadius: "{cornerRadius.lg}"
    shadow: "sm"
  text-field:
    style: "roundedBorder" # roundedBorder / plain
    cornerRadius: "{cornerRadius.sm}"
---
```

**Token Reference 规则**：用 `{path.to.token}` 引用其他 token，让 AI 知道这些值是关联的（改 primary 时所有引用它的地方都跟着变）。

### Markdown Body Section 顺序

必须按这个顺序（缺哪个可以省略，但出现的必须按序）：

1. **Overview** —— 整体气质 / 设计语言 / 一句话定位
2. **Colors** —— 每个 color token 的用途和理由，含 Dark Mode 策略
3. **Typography** —— Dynamic Type 文字样式层级 + 字体选择理由
4. **Layout** —— 8pt 网格间距 + Safe Area 规则 + 布局模式
5. **Elevation & Depth** —— iOS 材质（Materials）/ 模糊 / 层级策略
6. **Shapes** —— 连续曲率圆角（squircle）+ 形状语言
7. **Components** —— iOS 原生组件形态描述
8. **Do's and Don'ts** —— 基于 HIG 的明文规则

### App Flight 扩展 sections（在 Do's and Don'ts 之后）

9. **App Icon & Launch Screen** —— 图标设计方向 + 启动画面策略
10. **Motion & Haptics** —— 转场动画 + 手势反馈 + 触觉反馈 + 弹簧动画
11. **Device Adaptation** —— iPhone SE → Pro Max、iPad、横屏适配
12. **Accessibility** —— VoiceOver / Dynamic Type / Reduce Motion
13. **References & Inspiration** —— 参考 App + 用户灵感来源

## 整体流程

```
Step 0   读 BRIEF.md + PRD.md
   ↓
Step 1   识别经验度 → 路径 A / B
   ↓
Step 2   分批问问题（5 批）：
         1. 整体气质 + 参考 App（含 8 个预设套件可选）
         2. 色彩 + 字体（基于气质给候选 / 接受具体值 / 从截图提取）
         3. 形状语言 + 材质层级 + 组件形态
         4. 动效 & 触觉 + 设备适配 + 无障碍
         5. Do's and Don'ts + App Icon 方向
   ↓
Step 3   生成 DESIGN.md（YAML front matter + 8 核心 sections + 5 扩展 sections）
   ↓
Step 4   预览 → 写文件
   ↓
Step 5   自动衔接 ARCHITECTURE
```

## Step 0：读 BRIEF.md + PRD.md

两个文档都要读。BRIEF 提供长期气质方向，PRD 提供页面结构（决定组件需求范围——比如有列表的项目需要 `list-row` 组件，有设置页的项目需要 `Form` 组件，有详情展示的需要 `card`）。

## Step 1：识别经验度

`AskUserQuestion` 4 选项分流到路径 A（小白，大量预设 + 选项）或路径 B（有经验，可直接给 hex / 字体名 / 自定义 token）。

## Step 2：5 批问题

### 批 1：整体气质 + 参考 App

要拿到：
1. **预设选择**——8 个 iOS App 风格预设（`references/presets.md`），让用户选 1 个或叠加 2 个：
   - **系统原生 (System Native)** —— 紧跟 iOS 系统外观，最少定制，SF Pro + 系统色
   - **品牌定制 (Branded)** —— 自定义品牌色 / 字体，但尊重 HIG 结构
   - **暗黑极客 (Dark Geek)** —— 暗色优先，等宽字体点缀，开发工具 / 终端质感
   - **温暖友好 (Warm Friendly)** —— 大圆角、暖色系、亲和力强
   - **极简工具 (Minimal Tool)** —— 极度干净，功能至上，零装饰
   - **内容阅读 (Content Reader)** —— 衬线标题、阅读优化、杂志质感
   - **游戏风格 (Game Style)** —— 大胆、鲜艳、高度自定义
   - **奢侈品牌 (Luxury Brand)** —— 精致、衬线、高对比、质感高级
2. **参考 App**——从参考库（`references/reference-apps.md`）挑 1-3 个 + 用户自带截图 / App 名 / 文字描述
3. **一句话气质概括**——后续写进 YAML front matter 的 `description` 字段

### 批 2：色彩 + 字体（输出为 YAML tokens）

**规则：用户精度优先**——给精确 hex 用精确 hex；给参考方向给候选；给截图从截图提取色板。

#### 色彩 token 必填项

- `primary` —— 主品牌色（可以是系统色如 `.blue`，也可以是自定义 hex）
- `background` —— 主背景色（Light Mode）
- `surface` —— 卡片 / grouped 区域背景
- `on-primary` —— 主色上文字色（确保对比 >= 4.5:1）
- `on-background` —— 背景上文字色
- `darkMode` —— 至少包含 `background`、`surface`、`on-background` 的 Dark Mode 值

可选：`secondary`、`accent`、`success`、`warning`、`error`。

**iOS 色彩特别提示**：鼓励使用 iOS System Colors（`.blue`、`.red`、`.green` 等）作为语义色，它们自动适配 Light/Dark Mode。品牌色用自定义 Color Set，需要同时定义 Light 和 Dark 两组值。

#### Typography token 必填项

- `largeTitle` + `body`（最少）
- 推荐：`largeTitle` / `title` / `headline` / `body` / `caption`
- 每个 entry 至少包含 `textStyle`（Dynamic Type 样式），可选 `fontFamily` / `fontWeight`
- 默认字体为 **SF Pro**（系统字体），若用自定义字体需注明

**自动 a11y 检查**：写完 colors 后，skill 应**主动检查 primary/on-primary 的对比度**，提示用户如果 < 4.5:1。

### 批 3：形状语言 + 材质层级 + 组件形态

#### Shapes（形状语言）

要拿到：
- **连续曲率**：是否启用 iOS squircle（`.continuous`）—— 默认启用
- **整体角度**：sm (8pt) / md (12pt) / lg (16pt) / xl (22pt) / capsule
- **边框风格**：无边框 / 细线（0.5pt，iOS 标准分割线）/ 粗线
- **视觉密度**：紧凑 / 标准（HIG 推荐 44pt 最小触摸目标）/ 宽松

路径 A 用预设默认值。路径 B 可直接给 token。

#### Elevation & Depth（材质与层级）

iOS 不使用传统阴影体系，而是 **Materials（材质）** 和 **模糊层级**。4 级让用户选：
- **flat**（纯色分层，无模糊无阴影）—— 极简工具 / 系统原生常用
- **subtle**（轻微阴影 + 系统分组背景区分层级）—— 大多数 App 的默认做法
- **material**（使用 iOS Materials：`.ultraThinMaterial`、`.thinMaterial`、`.regularMaterial`，半透明模糊效果）—— 品牌定制 / 内容阅读常用
- **layered**（多层叠加 + 自定义阴影 + 浮起卡片）—— 游戏风格 / 奢侈品牌常用

#### 组件 token

至少要定义这 6 个组件（YAML 输出）：
- `button-primary` —— 按钮样式（`.borderedProminent` / `.bordered` / `.plain` / `.borderless`）
- `navigation-bar` —— 导航栏样式（inline / large title）
- `tab-bar` —— 标签栏配色与项数
- `list-row` —— 列表行样式（`.insetGrouped` / `.grouped` / `.plain`）
- `card` —— 卡片组件（如 PRD 里有列表 / 详情展示）
- `text-field` —— 文本输入框样式

如果 PRD 里页面更复杂，按需追加（如 `sheet` / `alert` / `menu` / `toolbar`）。

每个组件用 token reference 引用 colors / cornerRadius / typography 而不是写死值。

### 批 4：动效 & 触觉 + 设备适配 + 无障碍

- **动效**：4 级（无 / 微 / 适度 / 丰富）+ 典型场景（转场 / 手势反馈 / 列表插入删除 / hero 动画）
- **弹簧动画**：是否使用 SwiftUI `.spring()` 动画（推荐），还是线性 / easeInOut
- **触觉反馈 (Haptics)**：使用策略——按钮点击（`.light`）、成功操作（`.success`）、错误（`.error`）、重要节点（`.medium` / `.heavy`）
- **设备适配**：
  - iPhone SE (375pt) → iPhone 16 Pro Max (430pt) 的布局策略
  - 是否支持 iPad（Multitasking / 分屏 / 列+详情布局）
  - 是否支持横屏
- **无障碍**：
  - Dynamic Type 支持范围（默认全支持 xSmall → xxxLarge）
  - VoiceOver 标注要求
  - Reduce Motion 替代方案
  - 最小触摸目标 44x44pt

### 批 5：Do's and Don'ts + App Icon 方向

#### Do's and Don'ts（**重要**）

要让用户明确说出他**绝对不想要**的设计倾向。

路径 A 提示：列一些常见 iOS anti-patterns 让用户认领：
- 不要用自定义返回按钮替换系统导航
- 不要把 Tab Bar 藏起来
- 不要用 Android 风格的 FAB（浮动操作按钮）
- 不要用非标准的手势操作
- 不要在每个操作后都弹 Alert
- 不要用渐变背景铺满全屏
- 不要用超过 5 个 Tab
- 不要禁用 Dynamic Type
- 不要用全大写中文标题

让用户挑 3-5 条作为 Don'ts，再追问"还有什么是你看到就反感的？"

路径 B 直接问"你的设计黑名单是什么"。

也要收集 **Do's**：
- 始终遵循 iOS 系统导航模式（push / present）
- 所有可交互元素保持 44pt 最小触摸目标
- 整体大量留白，呼吸感强
- 列表统一使用系统分割线样式
- Dark Mode 全面支持
- ...

#### App Icon 方向

收集 App Icon 设计方向：
- **图标风格**：扁平 / 拟物 / 渐变 / 线条 / 字母标识
- **主色调**：跟随品牌 primary 色 / 独立色
- **形态描述**：简短描述图标应该传达的感觉
- **Launch Screen**：使用系统默认（品牌色背景 + 居中 logo）还是自定义

## Step 3：生成 DESIGN.md

按下列结构组装。**字数预期 2000-4000 字**（YAML + 13 sections）。

```markdown
---
{完整 YAML front matter}
---

## Overview
{2-3 段。整体气质 / 选定预设 / 一句话定位 / 核心 vibe 关键词}

## Colors
{每个 color token 的用途 + Dark Mode 策略}

## Typography
{Dynamic Type 样式层级 + 字体选择理由}

## Layout
{8pt 网格间距 + Safe Area 规则 + 布局模式}

## Elevation & Depth
{flat / subtle / material / layered 哪一档 + Materials 使用规则}

## Shapes
{连续曲率圆角 + 角度尺度 + 分割线 + 触摸目标}

## Components
{每个 YAML 组件配一段用法说明：button-primary / navigation-bar / tab-bar / list-row / card / text-field}

## Do's and Don'ts
### Do's
- ...
### Don'ts
- ...

---

## App Icon & Launch Screen
{图标风格 / 主色调 / 形态描述 / Launch Screen 策略}

## Motion & Haptics
{动效等级 + 动画类型 + 典型场景（转场/列表/手势/hero）+ 触觉反馈策略（.light/.success/.error/.medium）}

## Device Adaptation
{iPhone SE→Pro Max + iPad 支持 + 横屏 + 布局策略}

## Accessibility
{Dynamic Type 范围 + VoiceOver + Reduce Motion + 对比度 + 44pt 触摸目标}

## References & Inspiration
{参考 App + 用户灵感}
```

## Step 4：预览 + 写文件

预览给用户看，问"哪里要调？"。改完写到 `./DESIGN.md`（项目根，长期文档）。

写完后告诉用户：

> DESIGN.md 已经写好。这份文档定义了你的 iOS App 视觉风格——色彩体系（含 Dark Mode）、Dynamic Type 字体层级、8pt 间距网格、iOS 原生组件样式、触觉反馈策略，以及 App Icon 方向。后续 SwiftUI 开发将严格基于这些 token 实现。

## Step 5：自动衔接 ARCHITECTURE

```
> DESIGN.md 已写完。下一步是 ARCHITECTURE.md——根据 DESIGN 里的组件需求、动效复杂度、设备适配范围，定 SwiftUI 架构模式（MVVM / TCA）、数据层方案（SwiftData / Core Data / 纯网络）、第三方库选型、代码组织、CI/CD 策略。
>
> 我直接帮你启动 ARCHITECTURE。如果你想先停一下，告诉我一声。
```

立即切换到 `app-flight-architecture` skill。

> App Flight 完整流程还剩：ARCHITECTURE.md（技术选型）→ CONTENT.md（内容填充）→ AGENTS.md（AI 入口文档）。

## 写作风格守则

- **YAML 是 normative**——token 值是权威的，markdown 文字只是解释
- **token reference 优先**——组件值能用 `{colors.primary}` 就别写死 `#007AFF`
- **变体用独立 entry**——`button-primary` 和 `button-secondary` 是两个 entry，不要在一个 entry 里写嵌套
- **不写代码**——DESIGN 里没有 SwiftUI 代码 / View 定义 / modifier 链（那是 ARCHITECTURE）
- **不写具体文案**——slogan 是什么字归 CONTENT，DESIGN 只管"slogan 用 largeTitle typography"
- **Do's 和 Don'ts 要明文且具体**——"不要用自定义返回按钮" OK，"避免不好的导航" 太模糊
- **HIG 优先**——任何与 Apple Human Interface Guidelines 冲突的用户要求，skill 应提醒用户并建议 HIG 方案
- **SF Symbols 优先**——图标系统默认使用 SF Symbols，不推荐第三方图标库，除非用户明确要求

## 参考

- `references/presets.md`——8 个 iOS App 风格预设套件（每个含 colors / typography / cornerRadius / elevation / shapes / typical do's & don'ts）
- `references/reference-apps.md`——20+ 参考 App 库
- `assets/design-template.md`——纯净模板（YAML front matter + 13 sections）
