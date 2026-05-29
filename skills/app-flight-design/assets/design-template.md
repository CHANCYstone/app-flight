---
name: "{项目名}"
description: "{一句话设计气质描述}"

colors:
  primary: "#hex"
  secondary: "#hex"
  accent: "#hex"
  background: "#hex"
  surface: "#hex"
  on-primary: "#hex"
  on-background: "#hex"
  success: "#hex"
  warning: "#hex"
  error: "#hex"

colors-dark:
  primary: "#hex"
  secondary: "#hex"
  accent: "#hex"
  background: "#hex"
  surface: "#hex"
  on-primary: "#hex"
  on-background: "#hex"

typography:
  largeTitle:
    fontFamily: "SF Pro"
    textStyle: ".largeTitle"
    fontWeight: 700
  title:
    fontFamily: "SF Pro"
    textStyle: ".title"
    fontWeight: 600
  title2:
    fontFamily: "SF Pro"
    textStyle: ".title2"
    fontWeight: 600
  headline:
    fontFamily: "SF Pro"
    textStyle: ".headline"
    fontWeight: 600
  body:
    fontFamily: "SF Pro"
    textStyle: ".body"
    fontWeight: 400
  callout:
    fontFamily: "SF Pro"
    textStyle: ".callout"
    fontWeight: 400
  caption:
    fontFamily: "SF Pro"
    textStyle: ".caption"
    fontWeight: 400

spacing:
  xs: 4
  sm: 8
  md: 16
  lg: 24
  xl: 32
  2xl: 48

cornerRadius:
  sm: 8
  md: 12
  lg: 16
  xl: 22
  continuous: true

materials:
  none: "none"
  thin: ".ultraThinMaterial"
  regular: ".regularMaterial"
  thick: ".thickMaterial"

components:
  button-primary:
    style: ".borderedProminent"
    tint: "{colors.primary}"
    cornerRadius: "{cornerRadius.md}"
    typography: "{typography.body}"
  button-secondary:
    style: ".bordered"
    tint: "{colors.primary}"
  button-plain:
    style: ".plain"
    tint: "{colors.accent}"
  navigation-bar:
    style: ".automatic"
    tint: "{colors.primary}"
  tab-bar:
    style: ".automatic"
    tint: "{colors.accent}"
  list-row:
    style: ".insetGrouped"
    backgroundColor: "{colors.surface}"
    cornerRadius: "{cornerRadius.md}"
  card:
    backgroundColor: "{colors.surface}"
    cornerRadius: "{cornerRadius.lg}"
    padding: "{spacing.md}"
  text-field:
    style: ".roundedBorder"
    tint: "{colors.primary}"
---

## Overview

{2-3 段描述整体气质 / 选定预设 / 一句话定位 / 核心 vibe 关键词}

**预设：** {预设名}（可叠加）

**气质关键词：** {3-5 个形容词}

## Colors

**Dark Mode 策略**：{跟随系统自动切换 / 仅亮色 / 仅暗色}

**Light Mode：**
- **Primary `{hex}`** — {用途}
- **Secondary `{hex}`** — {用途}
- **Accent `{hex}`** — {用途}
- **Background `{hex}`** — {主背景}
- **Surface `{hex}`** — {卡片/分组背景}
- **On-primary `{hex}`** — {主色上的文字，确保对比度}
- **On-background `{hex}`** — {背景上的文字}
- **Success / Warning / Error** — {语义色}

**Dark Mode：**
- {对应暗色值}

## Typography

**Font family**：{SF Pro / 自定义字体名}

**Dynamic Type 支持**：必须。所有文字使用 `.font(.textStyle)` 而非硬编码尺寸。

**层级关系**：
- `.largeTitle` — {用途}
- `.title` — {用途}
- `.headline` — {用途}
- `.body` — {用途}
- `.caption` — {用途}

## Layout

**Grid**：8pt grid（所有间距为 8 的倍数）

**Safe Area**：始终尊重。不要在 Safe Area 之外放置交互元素。

**常见布局模式**：
- 主屏幕：{...}
- 列表屏幕：{...}
- 详情屏幕：{...}

## Elevation & Depth

**策略**：{flat / materials / layered}

{iOS 不使用传统阴影做层级分离，而是用 Materials（毛玻璃）和颜色差异。}

- 基础层：{colors.background}
- 浮起层：{colors.surface}（如卡片、分组列表）
- 覆盖层：{材质级别}（如 Sheet、弹窗背景）

## Shapes

**Corner style**：Continuous（iOS 特有的 squircle，用 `.clipShape(.rect(cornerRadius: X, style: .continuous))`）

**标准圆角值**：
- 小组件：{sm}
- 卡片/输入框：{md}
- Sheet/底部弹窗：{lg}
- 圆形头像：`full`

**边框**：{无 / 细线 / 标准}

## Components

{每个 YAML 里定义的组件，配一段用法说明}

### button-primary
{什么场景用 / 一个屏幕最多几个 / SwiftUI 写法示例}

### button-secondary
{...}

### navigation-bar
{...}

### tab-bar
{...}

### list-row
{...}

### card
{...}

### text-field
{...}

## Do's and Don'ts

### Do's
- ✅ {Apple HIG 相关的具体规则}
- ✅ ...

### Don'ts
- ❌ {绝对不做的具体规则}
- ❌ ...

---

## App Icon & Launch Screen

**App Icon 方向**：
- 风格：{与 App 整体气质一致的描述}
- 主色：{colors.primary}
- 是否含文字：{是 / 否}
- 参考：{类似 App 的图标风格}

**Launch Screen**：
- 方案：{纯色背景 + 居中 logo / 系统默认 / 自定义}
- 背景色：{hex}

## Motion & Haptics

**动效级别**：{无 / 微 / 适度 / 丰富}

**典型场景**：
- **页面转场**：{系统默认 push/modal / 自定义}
- **按钮反馈**：{scale 缩放 / 无}
- **列表操作**：{spring 动画 / 线性}
- **数据变化**：{withAnimation(.spring) / .default}

**Haptics 策略**：
- **轻触反馈**（`.light`）：{场景}
- **成功反馈**（`.success`）：{场景}
- **警告反馈**（`.warning`）：{场景}
- **不使用 haptics**：{场景}

**约束**：支持 `accessibilityReduceMotion`，开启时关闭所有自定义动画。

## Device Adaptation

**目标设备**：{iPhone / iPhone + iPad}

**iPhone 适配范围**：iPhone SE (3rd) → iPhone 16 Pro Max

**iPad 适配**（如支持）：
- 布局：{Regular width 用多栏 / 放大版 iPhone}
- 分屏：{支持 / 不支持}

**横屏**：{支持 / 不支持}

## Accessibility

**VoiceOver**：所有交互元素必须有 `accessibilityLabel`

**Dynamic Type**：必须支持。所有文字使用系统 text style。

**Reduce Motion**：自定义动画在 `accessibilityReduceMotion` 开启时降级

**色彩对比**：正文 ≥ 4.5:1，标题 ≥ 3:1

**Increase Contrast**：支持高对比度模式

## References & Inspiration

**参考 App**：
- [{App 1}] — {捕捉到的视觉特征}
- [{App 2}] — {...}

**用户提供的灵感**：{截图描述 / 文字 vibe / 用户提到的具体细节}
