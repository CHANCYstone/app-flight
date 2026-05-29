---
name: app-flight-architecture
description: App Flight 系列的第 4 步——通过结构化对话帮用户产出 iOS App 项目的 ARCHITECTURE.md，把"长什么样"落实成"用什么技术怎么搭"——框架选型（SwiftUI / UIKit）、数据存储（SwiftData / CoreData / CloudKit）、第三方服务、签名与分发、代码组织、性能与安全预算。**对小白用户提供整套推荐栈，让他们零决策也能往下走；对有经验用户保留选择权**。当用户已经有 DESIGN.md 准备进入技术决策、或者用户说"帮我选技术栈 / 框架 / 存储方案"、"create architecture spec for my app"、"我有 DESIGN 了下一步"时，请务必使用这个 skill。这是 App Flight 流程的第 4 步（BRIEF → PRD → DESIGN → **ARCHITECTURE** → CONTENT → AGENTS），输出会成为 AI 真正开始写代码的技术基础。
---

# App Flight · ARCHITECTURE

帮用户产出 `ARCHITECTURE.md`——把前面 3 份文档（BRIEF / PRD / DESIGN）落实成具体的技术决策：用什么 UI 框架、怎么存数据、怎么签名分发、代码怎么组织。

**核心设计原则**：
- **路径 A（小白）**：skill 推荐一个完整的栈（基于 5 个预设栈），用户只需选 1 个。零决策。
- **路径 B（有经验）**：保留所有选择权，但 skill 仍然给推荐作为锚点。

## 与其他文档的分界

- **PRD.md** 定义了屏幕 / 信息架构 / 功能行为。ARCHITECTURE 决定"用什么技术实现这些功能"。
- **DESIGN.md** 的 UI 组件风格和动效方案是 ARCHITECTURE 的关键输入——里面有诉求 + 候选方案，ARCHITECTURE 会在此基础上确定最终选择。
- **ARCHITECTURE.md**（这个 skill 的输出）：框架 / 语言 / UI / 数据存储 / 第三方服务 / 签名分发 / 代码组织 / 性能 / 安全与隐私 / 风险
- **ARCHITECTURE 不写**：具体的屏幕代码、组件视觉细节（DESIGN）、内容文案（CONTENT）

## 整体流程

```
Step 0   读 BRIEF.md + PRD.md + DESIGN.md
   ↓
Step 1   识别经验度 → 路径 A / B
   ↓
Step 2   基于 PRD 的屏幕 + DESIGN 的气质 → skill 自动**推荐预设栈**
   ↓
Step 3   分批问问题（路径 A 主要是"确认 / 调整推荐"，路径 B 是"挑或自定义"）：
         1. Framework + Language + UI 组件 + 样式方案
         2. 数据与存储（SwiftData / Core Data / CloudKit / Keychain）
         3. 第三方服务（推送 / 分析 / 崩溃 / 后端 / IAP / 网络）
         4. 签名与分发（证书 / Provisioning / TestFlight / App Store）
         5. 性能预算 + 安全与隐私 + 代码组织
   ↓
Step 4   生成 ARCHITECTURE.md → 预览 → 写文件
   ↓
Step 5   自动衔接 CONTENT
```

## Step 0：读 BRIEF + PRD + DESIGN

三个文档都要读。关键信息：
- **BRIEF**：长期纲领 + 本质边界（"永远不做后端 / 只做单机 App"这类约束会决定技术栈走简栈而不是复杂栈）
- **PRD**：屏幕清单 + 信息架构 + 是否有网络请求 / 内购 / Widget / Shortcuts
- **DESIGN**：UI 组件风格 + 动效方案（影响是否需要 Lottie 等三方动效库）+ 色彩与排版方案

## Step 1：识别经验度

`AskUserQuestion` 4 选项分到路径 A（小白）或路径 B（有经验）。

## Step 2：推荐预设栈

基于 PRD + DESIGN 的信号，从 5 个预设栈中选 1-2 个最匹配的推荐给用户。

**信号 → 预设栈映射**：
- 功能简单 + 本地数据 + 无网络 → **简单工具栈**（SwiftUI + SwiftData）
- 社交 / 内容分享 + 需要同步 + 推送通知 → **内容社交栈**（SwiftUI + CloudKit/Supabase）
- 效率工具 + 多场景入口 + 系统集成 → **效率工具栈**（SwiftUI + Core Data + Widgets + Shortcuts）
- 电商 / 订阅 + 内购 + 后端 API → **电商订阅栈**（SwiftUI + StoreKit 2 + 后端）
- 数据可视化 + 传感器 / 健康 / 地图 → **数据密集栈**（SwiftUI + Charts + HealthKit/CoreLocation）

路径 A 用户：skill 直接说"基于你的项目，我推荐 X 栈，因为 ..."，让用户确认。
路径 B 用户：skill 给 1-2 个候选，让用户挑或自定义。

## Step 3：分批问问题

### 批 1：Framework + Language + UI 组件 + 样式方案

要拿到：
1. **Framework**——具体选 SwiftUI / UIKit / SwiftUI + UIKit 混合
   - **App Flight 默认 SwiftUI**（声明式 UI，更适合 AI 协作开发，代码简洁可读性强）
   - 路径 A 不问，直接 SwiftUI；路径 B 可选混合或 UIKit
2. **Language**——Swift 6（strict concurrency）
   - **App Flight 默认 Swift 6**（严格并发安全，面向未来）
   - 路径 A 不问，直接 Swift 6；路径 B 可选 Swift 5.x 兼容模式
3. **UI 组件**——系统原生组件优先 + 按需第三方
   - 默认：系统原生（SF Symbols + NavigationStack + TabView + .sheet 等）
   - 可选三方：Swift Charts（数据可视化）/ Lottie（复杂动效）/ Kingfisher（图片加载）
   - 路径 A 用默认；路径 B 可调
4. **样式方案**——SwiftUI Modifiers + Asset Catalog + Color Sets
   - **App Flight 默认 SwiftUI 修饰符 + Asset Catalog**（原生方案，和 Xcode 工具链无缝配合）
   - 将 DESIGN.md 的色彩 / 字体 tokens 映射到 Asset Catalog Color Sets 和 Font Extension
   - 路径 A 用默认；路径 B 可换

**关键提示**：写完后强调"将 DESIGN.md 的色彩 tokens 导入 Asset Catalog 的 Color Sets，字体 tokens 封装到 `Theme.swift` 扩展文件中"——这是 App Flight 的独特工程价值。

### 批 2：数据与存储

要问到的事：

1. **本地数据存储**——基于 PRD 推断
   - 简单键值数据 → UserDefaults
   - 结构化模型数据 → SwiftData（默认）/ Core Data（复杂迁移需求时）
   - 敏感数据（token / 密码） → Keychain Services
   - 文件型数据（图片 / 文档） → FileManager + App Sandbox

2. **云端同步**
   - 不需要同步 → 纯本地（App Flight 默认，除非 BRIEF 明确需要）
   - 同设备 iCloud 同步 → CloudKit（NSUbiquitousKeyValueStore / CKContainer）
   - 多用户 / 社交数据 → 后端服务（CloudKit Public Database / Supabase / Firebase）

3. **网络层**
   - **默认 URLSession + async/await**（原生、零依赖）
   - 复杂 REST API → 可选 Alamofire
   - GraphQL → Apollo iOS

4. **数据模型示意**（如有结构化数据）
   - 给一个 Swift struct 示例，如：
     ```swift
     @Model
     final class Task {
         var title: String
         var isCompleted: Bool
         var dueDate: Date?
         var priority: Priority
         var createdAt: Date

         enum Priority: String, Codable {
             case low, medium, high
         }
     }
     ```

### 批 3：第三方服务

按 PRD 的需求挑选：

| 类别 | 默认推荐 | 备选 |
|---|---|---|
| **推送通知** | APNs（原生） | Firebase Cloud Messaging |
| **分析** | TelemetryDeck | Firebase Analytics / Mixpanel |
| **崩溃报告** | Xcode Organizer | Sentry / Firebase Crashlytics |
| **后端（如需）** | CloudKit | Supabase / Firebase |
| **内购** | StoreKit 2 | RevenueCat |
| **图片加载** | AsyncImage（原生） | Kingfisher / Nuke |
| **Keychain 封装** | 原生 Keychain Services | KeychainAccess |
| **网络** | URLSession | Alamofire |

路径 A：skill 按"项目类型 → 默认组合"给一套，用户确认或调整 1-2 项
路径 B：让用户挑，skill 给意见

### 批 4：签名与分发

1. **开发者账号**
   - Apple Developer Program（个人 / 组织 / 企业）
   - 路径 A：确认是否已注册，没有则指引注册

2. **签名与 Provisioning**
   - **默认 Automatic Signing**（Xcode 自动管理证书和 Provisioning Profile）
   - 路径 B 可选 Manual Signing（企业环境 / 多团队场景）

3. **分发渠道**
   - TestFlight（内测，默认）→ App Store（正式发布）
   - 可选：Ad Hoc（UDID 绑定测试）/ Enterprise（企业内部分发）

4. **CI/CD**
   - **默认 Xcode Cloud**（Apple 原生，和 App Store Connect 无缝集成）
   - 备选：GitHub Actions + fastlane（更灵活、社区生态丰富）
   - 关键 pipeline：build → test → archive → upload to TestFlight

5. **最低部署目标与 Xcode 版本**
   - **默认 iOS 17+**（覆盖绝大多数活跃设备，可用最新 API）
   - Xcode 版本：与最低部署目标匹配的最新稳定版
   - 路径 B 可选 iOS 16+（更大覆盖范围，但受限于部分新 API）

### 批 5：性能预算 + 安全与隐私 + 代码组织

#### 性能预算
- 冷启动时间 < 1s
- 内存峰值 < 100MB
- 滚动帧率 ≥ 60fps
- App 包体积 < 50MB（含资源）
- 动画帧率 ≥ 60fps（复杂动画可降至 30fps 接受范围）

#### 安全与隐私
- **ATS（App Transport Security）**：启用，禁止明文 HTTP（除非有特殊例外域名）
- **Keychain**：所有敏感数据（token / 密码 / API key）存 Keychain，不用 UserDefaults
- **App Sandbox**：遵循最小权限原则
- **Privacy Manifest**（`PrivacyInfo.xcprivacy`）：声明所有 Required Reason API 用途（UserDefaults / fileTimestamp / systemBootTime / diskSpace 等）
- **权限请求**：列出 PRD 需要的权限（相机 / 位置 / 通知 / 健康数据等），写明 Info.plist Usage Description 文案策略

#### 代码组织
基于项目规模给标准目录结构。例：

```
MyApp/
├── MyApp/
│   ├── App/
│   │   ├── MyAppApp.swift           # @main 入口
│   │   └── AppDelegate.swift        # 如需（推送注册等）
│   ├── Features/                    # 按功能模块组织
│   │   ├── Home/
│   │   │   ├── HomeView.swift
│   │   │   └── HomeViewModel.swift
│   │   ├── Settings/
│   │   └── ...
│   ├── Models/                      # 数据模型
│   ├── Services/                    # 网络 / 数据 / 业务服务
│   ├── Views/                       # 共享 UI 组件
│   │   ├── Components/              # 可复用组件
│   │   └── Modifiers/               # 自定义 ViewModifier
│   ├── Extensions/                  # Swift 类型扩展
│   ├── Utilities/                   # 工具函数
│   ├── Resources/
│   │   ├── Assets.xcassets          # 色彩 / 图片资源
│   │   ├── Localizable.xcstrings    # 本地化字符串
│   │   └── PrivacyInfo.xcprivacy    # 隐私清单
│   └── Theme/
│       └── Theme.swift              # DESIGN.md tokens → 代码映射
├── MyAppTests/
├── MyAppUITests/
├── BRIEF.md
├── iterations/
│   └── v1-launch/
│       └── PRD.md
├── DESIGN.md
├── ARCHITECTURE.md
├── CONTENT.md
├── AGENTS.md
└── CLAUDE.md
```

**命名约定**：
- View 文件：PascalCase + `View` 后缀（`HomeView.swift`）
- ViewModel：PascalCase + `ViewModel` 后缀（`HomeViewModel.swift`）
- Model：PascalCase（`Task.swift`）
- 工具函数 / Extension：PascalCase 文件名（`Date+Formatting.swift`）
- 资源：kebab-case 或 camelCase（Asset Catalog 内部遵循 Xcode 约定）

## Step 4：生成 ARCHITECTURE.md 并预览

按模板写。**字数 2000-4000 字**。

模板结构：

```markdown
## 1. 技术栈一句话
## 2. 决策原因
## 3. 核心技术栈 (Framework / Language / UI / Styling)
## 4. 数据与存储 (SwiftData/CoreData/UserDefaults/Keychain/CloudKit)
## 5. 第三方服务 (table with category/choice/purpose/notes)
## 6. 签名与分发 (Signing, Provisioning, TestFlight, App Store)
## 7. 代码组织 (directory structure for Xcode project)
## 8. 性能预算 (launch time, memory, fps, app size)
## 9. 安全与隐私 (ATS, Keychain, Privacy Manifest)
## 10. 可观测性 (crash reporting, analytics)
## 11. 风险与替代方案
## 12. 开始写代码前的 checklist
```

**先预览**给用户："这份 ARCHITECTURE 看着对吗？尤其框架 / 存储 / 分发方案有没有要调？"

写完文件后告诉用户：

> ARCHITECTURE.md 已经写好。
>
> 实际开始写代码前，先做这几件事：
> 1. 将 DESIGN.md 的色彩 tokens 导入 Asset Catalog 的 Color Sets
> 2. 将字体 tokens 封装到 `Theme.swift`
> 3. 确认 Apple Developer 账号已注册并配置好 Signing
> 4. 准备好第三方服务的账号和 API key：{列出 keys}

## Step 5：自动衔接 CONTENT

> ARCHITECTURE.md 写完了。下一步是 CONTENT.md——根据 PRD 里的信息架构（每个屏幕的"内容槽"），把这些槽填上：直接文案 / AI 生成需求 / 数据源。CONTENT.md 完成后，AI 就有了写代码所需的所有上下文。
>
> 我直接帮你启动 CONTENT。如果你想先停一下，告诉我一声。

立即切换到 `app-flight-content` skill。

> App Flight 完整流程还剩：CONTENT.md（内容填充）→ AGENTS.md（AI 入口文档）。

## 5 个预设技术栈

所有栈共享基础：SwiftUI + Swift 6 + Automatic Signing + Xcode Cloud。差异在存储、网络、系统集成和三方服务。

### 栈 1：简单工具（本地优先，无后端）
> 计算器、备忘录、计时器、单机工具
- 信号：屏幕 ≤ 5、纯本地、BRIEF 明确不要后端
- 存储：SwiftData + UserDefaults | 网络：无
- 三方：TelemetryDeck（分析）、Xcode Organizer（崩溃）

### 栈 2：内容社交（云同步 + 推送）
> 社交分享、内容展示、多设备同步
- 信号：用户生成内容、推送通知、多设备同步
- 存储：SwiftData（缓存）+ CloudKit 或 Supabase（云端） | 网络：URLSession + async/await
- 三方：APNs（推送）、TelemetryDeck、Kingfisher（图片）

### 栈 3：效率工具（系统集成 + 多入口）
> 待办、习惯追踪、日程管理、笔记
- 信号：Widget / Shortcuts / Watch 扩展、"无处不在"的集成体验
- 存储：Core Data + CloudKit（NSPersistentCloudKitContainer）
- 系统集成：WidgetKit + AppIntents + ActivityKit | 三方：APNs、Sentry

### 栈 4：电商 / 订阅（内购 + 后端 API）
> 付费工具、订阅制、电商
- 信号：内购 / 订阅 / 付费墙 / 商品展示、有商业化目标
- 存储：SwiftData（本地）+ 后端 API | 内购：StoreKit 2 / RevenueCat
- 网络：URLSession + Codable | 三方：APNs、Firebase Analytics、Sentry

### 栈 5：数据密集（图表 + 传感器 / 健康 / 地图）
> 健康追踪、运动记录、数据仪表盘、地图导航
- 信号：图表 / HealthKit / CoreLocation / MapKit
- 存储：SwiftData + 系统数据源（HealthKit / CoreLocation）
- 可视化：Swift Charts | 地图：MapKit | 三方：TelemetryDeck

## 默认决策总结表（路径 A 用户的"零决策栈"）

| 项目类型 | 推荐栈 |
|---|---|
| 计算器 / 小工具 | 栈 1（简单工具） |
| 备忘录 / 本地笔记 | 栈 1（简单工具） |
| 社交 / 内容分享 | 栈 2（内容社交） |
| 待办 / 习惯 / 日程 | 栈 3（效率工具） |
| 付费工具 / 订阅制 | 栈 4（电商订阅） |
| 健康 / 运动追踪 | 栈 5（数据密集） |
| 地图 / 导航类 | 栈 5（数据密集） |
| 数据仪表盘 | 栈 5（数据密集） |

skill 在 Step 2 应该自动从 PRD + DESIGN 推断项目类型，给出**一个**主推荐 + **一个**备选，路径 A 用户基本只需要点头同意。

## 写作风格守则

- 每个技术决策都要有**一句话理由**（不是"用 X 因为我喜欢"，是"用 X 因为它和 DESIGN 的 Y 特性匹配 / 满足 PRD 的 Z 需求"）
- 给版本号或至少明确"主版本"（Swift 6 / iOS 17 / Xcode 16）——避免 AI 写代码时用过时 API
- 第三方服务给**具体 SDK / 库名**（"用 TelemetryDeck 的 `TelemetryDeck` Swift Package"），不是模糊"用某个分析服务"
- 不写代码——只描述决策和组织
- 不写文案（CONTENT 的事）
- 不写视觉（DESIGN 的事）
- 性能预算必须**可验证**——给具体数字 + 测量工具（Instruments / Xcode Organizer / MetricKit）

## 参考

- 5 个预设技术栈（简单工具 / 内容社交 / 效率工具 / 电商订阅 / 数据密集）——见上方"5 个预设技术栈"章节
- `assets/architecture-template.md`——ARCHITECTURE.md 模板（如有）
- `references/`——参考文件目录（如有）
