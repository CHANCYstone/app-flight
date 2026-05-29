---
name: app-flight-content
description: App Flight 系列的第 5 步——帮用户产出 iOS App 项目的 CONTENT.md，把 PRD 信息架构里的每个内容槽填上具体文案/数据。仅用于首次开发（v1-launch），不用于迭代。当用户已经有 ARCHITECTURE.md 准备进入内容填充、或者说"帮我写 App 文案 / 内容 / onboarding 文案 / App Store 描述"、"create content spec for my app"、"我有 ARCHITECTURE 了下一步是 CONTENT"，且项目还没有 iterations/v1-launch/CONTENT.md 时，请使用这个 skill。这是 App Flight 流程的第 5 步（BRIEF → PRD → DESIGN → ARCHITECTURE → **CONTENT** → AGENTS），输出位置是 `iterations/v1-launch/CONTENT.md`。
---

# App Flight · CONTENT

帮用户产出 `iterations/v1-launch/CONTENT.md`——把 PRD 信息架构里的每个**内容槽**（Onboarding 标题 / Tab Bar 标签 / 空状态文案 / 按钮文字 / App Store 描述 / 系统权限说明 / etc.）填上具体的东西，用三种模式之一标记。

**⚠️ 只服务于首次开发**——这个 skill 只在 `iterations/v1-launch/` 还没有 CONTENT.md 时触发。后续迭代时（v2+）**不再生成 CONTENT.md**——首版上线后，内容已经接到 Localizable.strings / String Catalog / JSON 等管理机制，再写 CONTENT.md 会变成"双写"负担。迭代触发时主动拒绝并指引：「CONTENT.md 已存在，本次是迭代——直接进 phases 实施即可」。

三种模式：

- **📝 COPY（直接文案）**：用户已写好的文字。**≤ 100 字内联；> 100 字拆到 `content/snippets/{slug}.md`，只留 reference**
- **🤖 PROMPT（AI 生成需求）**：用户描述想要什么样的（语气 / 长度 / 关键词），AI 写代码时生成
- **📦 DATA（数据源）**：内容来自结构化文件（`Resources/SampleData/*.json` 或 API），附 schema 或样例

## 与其他文档的分界

- **PRD** 定义屏幕 → 区块 → 内容槽结构。CONTENT 不重复结构，只标记每个槽的模式 + 内容。
- **DESIGN** 提供品牌气质 / Do's & Don'ts——文案必须遵循。
- **ARCHITECTURE** 决定数据存储方式——📦 数据源要对齐其 schema。
- **CONTENT 不写**：视觉细节、技术实现、信息架构本身。

## iOS 特有内容类型

| 内容类型 | 说明 |
|---|---|
| Onboarding 流程 | 3-5 屏：标题 + 副标题 + 插画描述（每屏） |
| App Store 元数据 | 名称（30 字符）/ 副标题（30 字符）/ 描述（4000 字符）/ 关键词（100 字符）/ 新功能 / 推广文本 |
| 系统权限描述 | Info.plist 的 NSxxxUsageDescription——系统弹窗时用户看到的说明文字 |
| 推送通知模板 | 各场景的 title + body |
| 空状态文案 | 列表无数据、搜索无结果 |
| 错误状态文案 | 网络错误 / 权限被拒 / 服务器错误 |
| Widget 文案 | 显示名、描述、占位内容（如有） |
| Tab Bar / 导航标题 | Tab 标签、各屏 NavigationTitle |

**本地化**：即使 v1 单语言，也从一开始用 String Catalog（`.xcstrings`）组织文案，为多语言做好准备。

## 整体流程

```
Step 0  读 BRIEF + PRD + DESIGN + ARCHITECTURE
Step 1  识别经验度 → 路径 A（小白）/ B（有经验）
Step 2  处理全局内容资源（App 元信息 / App Store / 法务 / 状态文案）
Step 3  按 PRD 屏幕顺序逐个处理内容槽
Step 4  处理 Onboarding / 推送通知 / 系统权限等专项
Step 5  生成 CONTENT.md → 预览 → 写文件
Step 6  自动衔接 app-flight-agents
```

## Step 0-1：读文档 + 识别经验度

必读 4 份文档。用 `AskUserQuestion` 4 选项分路径：

**路径 A（小白）**：默认 🤖 模式，大白话引导，可以先骨架后迭代
**路径 B（有经验）**：默认 📝 模式，允许混合，可直接给 JSON schema

## Step 2-4：内容处理

### 槽名启发式（默认模式）

| 槽名特征 | 默认 | 原因 |
|---|---|---|
| Tab Bar 标签 | 📝 | 用户挑短词 |
| NavigationTitle / 屏幕标题 | 📝 | 用户自定 |
| Onboarding 标题 / 副标题 | 🤖 | AI 写更有感染力 |
| 按钮文字 / CTA | 📝 | 短且精确 |
| 空状态消息 | 🤖 | 需要温度 |
| 错误状态消息 | 📝 | 标准模式即可 |
| 列表 / 数据项 | 📦 | 结构化数据 |
| App Store 描述 / 关键词 | 🤖 | ASO 优化 |
| 系统权限描述 | 📝 | 用户决定措辞 |
| 推送通知模板 | 🤖 | 场景多、AI 扩展 |
| Widget 显示名 / 描述 | 📝 | 短且精确 |
| 搜索 placeholder / 设置项标签 | 📝 | 标准文案 |

### 逐屏幕批量收集

对每个屏幕用 1 个 `AskUserQuestion` 列出所有槽 + 推荐模式，路径 A 按推荐填后请用户检查，路径 B 逐条调整。

### 模式写法示例

**📝 短文案**内联：`- **Tab Bar 标签** 📝 > 首页`

**📝 长文案**拆文件：`- **App Store 描述** 📝 > 见 content/snippets/appstore-description.md`

**🤖 生成需求**内联，必须给长度 / 语气 / 关键词 / 反例：

```markdown
- **Onboarding 第 1 屏标题** 🤖
  - **生成需求**：1 句话，8-15 字，传达核心价值，温暖有力
  - **关键词**：{来自 BRIEF}
  - **反例**：❌ "全新体验，即刻开启"
```

**📦 数据源**写路径 + schema reference：

```markdown
- **数据卡片** 📦
  - **数据源**：`Resources/SampleData/items.json`
  - **schema**：见 ARCHITECTURE.md §数据模型
```

## CONTENT.md 模板

按 `assets/content-template.md` 组织。模板主干结构：

```markdown
# {项目名} · CONTENT · v1-launch

> 所有 📝 文案最终应进入 Xcode String Catalog 做本地化管理。

## 模式说明
（三种模式定义）

## 全局内容资源

### App 元信息
- **App 显示名（CFBundleDisplayName）** 📝
- **App Icon 描述**（给设计师 / AI 生图参考）📝 / 🤖

### App Store 元数据
- **名称**（≤ 30 字符）📝
- **副标题**（≤ 30 字符）📝 / 🤖
- **描述**（≤ 4000 字符）🤖 — 前 3 行折叠前可见，最关键
- **关键词**（≤ 100 字符，逗号分隔）🤖
- **新功能文本** 📝 / 🤖
- **推广文本**（≤ 170 字符）🤖

### 联系 / 支持 / 法务
- 支持邮箱 📝 / 支持 URL 📝
- 隐私政策 URL 📝 / 服务条款 URL 📝

### 错误 / 加载 / 空状态模板
- 网络错误（标题 + 副标题 + 重试按钮）📝
- 服务器错误 📝
- 权限被拒 📝
- 通用加载 / 空状态 📝 / 🤖

## 系统权限说明文案
（按 PRD 涉及的权限列出 NSxxxUsageDescription）
- NSCameraUsageDescription 📝
- NSPhotoLibraryUsageDescription 📝
- NSLocationWhenInUseUsageDescription 📝
- ...

## Onboarding 流程
### 第 1 屏
- 标题 🤖 / 副标题 🤖 / 插画描述 📝
### 第 2 屏 ...（3-5 屏）

## 屏幕 1：{屏幕名}
### {区块名}（呼应 PRD §x）
- **{内容槽}** 📝 / 🤖 / 📦

## 推送通知模板（如有）
| 场景 | title | body | 模式 |

## Widget 文案（如有）
- 显示名 📝 / 描述 📝 / 占位内容 📝

## 样例数据骨架（如有 📦 模式）

## 文案写作规范
```

### 文案写作规范默认值

| 文案类型 | 字数限制 | 备注 |
|---|---|---|
| 按钮文字 | 2-4 字 | |
| Tab Bar 标签 | 2-4 字 | |
| 屏幕标题 | 2-8 字 | |
| Onboarding 标题 | 8-15 字 | |
| Onboarding 副标题 | 20-40 字 | |
| 空状态标题 | 6-15 字 | |
| 空状态副标题 | 15-40 字 | |
| 错误提示 | — | 简洁、不指责用户、给行动建议 |
| 系统权限说明 | ≤ 60 字 | 说清用途 + 好处，否则用户拒绝 |
| App Store 描述 | ≤ 4000 字符 | 前 3 行是黄金区（折叠前可见） |

## 拆分规则（体积控制）

CONTENT.md 是 AI 反复读的索引，**控制 ≤ 2000 字**。

| 条件 | 处理 |
|---|---|
| 📝 ≤ 100 字 | 内联 |
| 📝 > 100 字 | 拆到 `content/snippets/{slug}.md`，留 reference |
| 🤖 任意 | 内联（需求本身一般 ≤ 200 字） |
| 📦 任意 | 写路径 + schema reference |

**目录约定**：

```
project/
├── BRIEF.md
├── DESIGN.md
├── ARCHITECTURE.md
├── iterations/v1-launch/
│   ├── PRD.md
│   ├── CONTENT.md           ← 索引 ≤ 2000 字
│   └── content/snippets/    ← 长 📝 文案
├── AGENTS.md
└── CLAUDE.md
```

snippet 文件名 kebab-case，含所属屏幕 + 槽名（如 `appstore-description.md`），顶部加 `<!-- 用途 -->` 注释。极小项目（≤ 3 屏、总文案 < 500 字）可以全内联。

## Step 5：生成并写文件

1. **`./iterations/v1-launch/CONTENT.md`** —— 索引主文件
2. **`./iterations/v1-launch/content/snippets/*.md`** —— 拆出的长文案

预览给用户确认：文案对不对、📦 schema 对齐 ARCHITECTURE 没问题、系统权限描述够清楚。

## Step 6：自动衔接 AGENTS

> CONTENT.md 写完了。这是 App Flight 的倒数第二步。
> 最后一步是 AGENTS.md（+ CLAUDE.md）——把前 5 份文档串起来，告诉 AI 怎么开始写代码。
> 完成后把整个文件夹放到 Xcode 项目里，AI 就有完整上下文。
> 我直接帮你启动 AGENTS。想先停一下告诉我。

立即切换到 `app-flight-agents` skill。

## 写作风格守则

- **必须标记模式**——每条槽前有 📝 / 🤖 / 📦，AI 才能精确处理
- **🤖 需求必须可执行**——给长度 / 语气 / 关键词 / 反例，不能只说"温暖的感觉"
- **📦 必须给路径**——不能只说"来自 JSON"，要给 `Resources/SampleData/items.json`
- **不写 SwiftUI 代码**——文案是文案，不带 `Text()` 或 `.font(.title)`
- **品牌 voice 一致**——所有 🤖 需求呼应 DESIGN Do's & Don'ts + BRIEF 语气
- **权限描述要有说服力**——说清用途和好处，否则用户拒绝授权
- **App Store 前 3 行是黄金区**——折叠前可见的文字决定下载转化率

## 参考

- `assets/content-template.md`——CONTENT.md 完整模板
- `references/example-content.md`——iOS App 的完整 CONTENT 示例
