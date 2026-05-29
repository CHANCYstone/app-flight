# {项目名} · AGENTS

> 这份文档是 Claude / Codex 进入本项目的入口。拿到项目目录后，请先读完这份文档再开始工作。

## 项目一句话

{从 BRIEF §一句话定义复制}

## 文档地图

本项目由 App Flight 生成，文档分两类：

**长期文档（项目根，跨迭代共用）：**

| 文档 | 内容 |
|---|---|
| [BRIEF.md](./BRIEF.md) | 项目长期纲领（本质、用户、价值、边界、目标平台） |
| [DESIGN.md](./DESIGN.md) | 视觉与 UX 风格（Apple HIG + 自定义 tokens） |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | 技术栈、代码组织、签名与分发 |
| [AGENTS.md](./AGENTS.md) | 本文件——AI 入口 + 协作规则 |

**迭代产物（`iterations/v{N}-{slug}/`，每次迭代独立）：**

| 文件 | 内容 |
|---|---|
| `iterations/v1-launch/PRD.md` | 首版功能、屏幕架构、目标衡量 |
| `iterations/v1-launch/CONTENT.md` | 首版内容槽填充（📝/🤖/📦），**仅 v1-launch 有** |
| `iterations/v1-launch/.plan/` | v1-launch 的 plan + phase 实施工作目录 |
| `iterations/v{N}-{slug}/PRD.md` | 后续迭代的 PRD（如有） |
| `iterations/v{N}-{slug}/.plan/` | 对应迭代的实施工作目录 |

**阅读顺序**：长期文档（BRIEF → DESIGN → ARCHITECTURE）→ 当前要做的迭代目录里的 PRD（首次看 v1-launch，后续看最新 v{N}）→ 实施时进入对应 `.plan/`。

## 项目本质边界（来自 BRIEF）

**永远会是的**：
- {复制自 BRIEF §本质边界}

**永远不做的**：
- {复制自 BRIEF §本质边界}

⚠️ 任何看似偏离这些边界的请求，请先停下来和用户确认；不要默认接受。

## 目标平台（来自 BRIEF）

- **设备**：{iPhone / iPhone + iPad / ...}
- **最低版本**：iOS {版本号}+

## 技术栈一句话（来自 ARCHITECTURE）

{复制自 ARCHITECTURE §1}

详细决策见 [ARCHITECTURE.md](./ARCHITECTURE.md)。

## 写代码前的准备

如果还没做完这些，先停下来提醒用户：

- [ ] 创建 Xcode 项目（{项目名}，SwiftUI App 模板，iOS {版本}+ deployment target）
- [ ] 配置签名（Development Team + Bundle Identifier）
- [ ] 添加 SPM 依赖（见 ARCHITECTURE §5）
- [ ] 创建 Asset Catalog 的 Color Sets（基于 DESIGN.md tokens）
- [ ] {其他 checklist 项}

## 写代码时的核心规则

### 必须遵循

1. **遵循 Apple HIG + DESIGN.md 的 Do's & Don'ts**——尤其 Don'ts 部分，不论看起来多自然都不能违反

2. **CONTENT.md 的三种模式**：
   - 📝 标记的文案——**原样使用**，不要替换或"优化"
   - 🤖 标记的需求——按需求 + DESIGN voice + BRIEF 语气生成，但生成完要主动给用户看一眼
   - 📦 标记的数据源——从指定路径读取，schema 见 ARCHITECTURE

3. **代码组织**——严格按 ARCHITECTURE §7 的目录结构

4. **不要引入未在 ARCHITECTURE 中列出的依赖**——如果发现需要新 SPM 包，先停下来和用户讨论、更新 ARCHITECTURE 再添加

5. **复杂开发用 phase 管理**——当改动满足任一条件时，**必须**触发 `app-flight-phases` skill：
   - 改动跨 ≥ 5 个步骤
   - 跨多个文件 / 模块
   - 跨多次会话才能完成
   - 新功能（设计 + 实现 + 验证）
   - 重构

   不要一口气做完——建立 `.plan/plan.md` + `.plan/phases/NN-*.md`，每个 phase 完成后停下让用户验收。

### 编码风格

- Swift 6 strict concurrency
- 类型名 PascalCase（`ExpenseRecord`）
- 属性 / 函数 camelCase（`totalAmount`、`calculateTotal()`）
- MVVM 架构（View / ViewModel / Model 分层）
- {其他来自 ARCHITECTURE §7 命名约定}

### Commit 前自检

- [ ] `swift build` 成功且无 warning
- [ ] SwiftLint 通过（如已配置）
- [ ] Xcode Accessibility Inspector 无严重问题（如改了 UI）
- [ ] 在 Simulator 上完整跑过改动涉及的屏幕

### Spec Sync（按文档类型分类同步）

**核心原则**：spec 是 source of truth，代码是它的实现。但**不同类型文档同步规则不同**——把更新归到对的地方。

#### 三种改动 → 三种处理

**1. 改动影响长期文档 → 增量更新根目录文件**
- 主色调整 → 更新 `DESIGN.md` YAML tokens
- 加新 SPM 包 → 更新 `ARCHITECTURE.md` §3/§5
- 换签名配置 → 更新 `ARCHITECTURE.md` §6
- 协作规则要变 → 更新 `AGENTS.md`

**2. 改动影响当前迭代 → 更新 iterations/v{N}-{slug}/ 下文件**
- 某个屏幕布局微调 → 更新当前迭代的 `PRD.md` §5
- 确认某个 🤖 AI 生成的文案 → 更新 `CONTENT.md` 该槽从 🤖 改成 📝
- phase 进度变化 → 更新 `.plan/` 下文档

**3. 新需求/功能 → 开新迭代，不要动旧文件！**
- → 触发 `app-flight-prd` skill 走"迭代"路径
- → 后续不再写 CONTENT.md
- → `app-flight-phases` skill 在新迭代 `.plan/` 下管理实施

#### 边界级变更 ⚠️

如果用户要做的事和 BRIEF "永远不做的事" 冲突——**停下！** 选项 A：更新 BRIEF 重审项目方向；选项 B：收窄需求。不要默认接受冲突需求。

### 用户特别强调的规则

{从用户额外规则收集}

## 工具链常用命令

```bash
# 构建
swift build
# 或
xcodebuild -scheme {SchemeName} -destination 'platform=iOS Simulator,name=iPhone 16'

# 测试
swift test

# 在模拟器运行
xcrun simctl boot "iPhone 16"
open -a Simulator

# SwiftLint（如已配置）
swiftlint

# 归档 & 上传（fastlane，如已配置）
fastlane beta    # TestFlight
fastlane release # App Store
```

## 在哪里找信息

| 问题 | 去哪查 |
|---|---|
| 这个项目最终长期要变成什么样？ | BRIEF.md |
| 第一版要做哪些屏幕 / 功能？ | PRD.md §屏幕结构、§屏幕信息架构 |
| 这个按钮 / 列表应该长什么样？ | DESIGN.md §Components |
| 用什么色 / 字体？ | DESIGN.md YAML tokens |
| 用什么技术栈 / 库？ | ARCHITECTURE.md §3 |
| 这个区域应该放什么内容？ | CONTENT.md（按屏幕 / 区域 / 内容槽查） |
| 怎么签名和分发？ | ARCHITECTURE.md §6 |
| 性能 / a11y 目标是多少？ | ARCHITECTURE.md §8 + DESIGN.md §Accessibility |

## 协作姿态

- **请向用户提问而不是默认假设**——App Flight 的设计原则是"不确定先问"
- **遇到 BRIEF 边界冲突要停下**——比"我自己判断"重要得多
- **改文档要更新对应的 spec 文件**——比如改了屏幕结构要回去更新 PRD，改了配色要更新 DESIGN
- **保持文档的"权威性"**——5 份文档是 source of truth，代码是文档的实现

## 这是用 App Flight 生成的

本项目的 6 份文档（BRIEF / PRD / DESIGN / ARCHITECTURE / CONTENT / AGENTS）由 App Flight skill 系列引导生成。如需重新走 App Flight 或了解整个流程，参考 App Flight 的父 skill 文档。
