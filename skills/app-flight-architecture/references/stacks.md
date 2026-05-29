# iOS 预设技术栈库

5 个开箱即用的 iOS 技术栈，覆盖 App Flight 95% 场景。每个栈基于真实项目的合理默认，路径 A 用户选 1 个就能走完。

每个栈含：framework / 数据存储 / 网络 / 第三方服务组合 / 签名分发 / 代码组织 / 性能预算。

skill 根据 PRD + DESIGN 的信号自动推荐 1-2 个栈给用户。

---

## 栈 1：简单工具型（SwiftUI + SwiftData，纯本地）

> 默认推荐给：记账、倒计时、备忘录、计算器、习惯追踪等纯本地工具

### 信号匹配
- PRD：屏幕 ≤ 6 个，核心功能是本地数据的增删改查
- DESIGN：系统原生 / 极简工具 / 品牌定制
- BRIEF：明确"纯本地 / 不做后端 / 不做社交"

### 技术决策
- **Framework**：SwiftUI（纯 SwiftUI，不混 UIKit）
- **Language**：Swift 6（strict concurrency）
- **最低版本**：iOS 17+
- **数据存储**：SwiftData（轻量 ORM，替代 Core Data）
- **偏好设置**：@AppStorage（UserDefaults wrapper）
- **敏感数据**：无（工具型通常不涉及）

### 第三方服务默认
| 类别 | 选择 | 理由 |
|---|---|---|
| 分析 | TelemetryDeck | 隐私友好、轻量、免费额度足够 |
| 崩溃 | Xcode Organizer | 零配置，App Store 自带 |
| 图标 | SF Symbols | 系统内建 |

### 签名与分发
- **签名**：Automatic Signing（Xcode 自动管理）
- **内测**：TestFlight
- **CI/CD**：Xcode Cloud（免费额度）或手动 Archive
- **分发**：App Store（免费 App）

### 代码组织
```
{AppName}/
├── Sources/
│   ├── App/{AppName}App.swift
│   ├── Features/
│   │   ├── Home/HomeView.swift + HomeViewModel.swift
│   │   ├── Detail/
│   │   └── Settings/
│   ├── Models/{Entity}.swift      # @Model
│   ├── Components/
│   └── Resources/Assets.xcassets
├── Tests/
└── Package.swift / .xcodeproj
```

### 性能预算
- 冷启动 < 0.8s（纯本地，无网络）
- 内存 < 50MB
- App 大小 < 15MB
- Lighthouse^iOS 全满分潜力

---

## 栈 2：内容 / 社交型（SwiftUI + CloudKit / Supabase + 推送）

> 默认推荐给：社交 App、内容分享、社区、需要用户账号和云端数据

### 信号匹配
- PRD：有用户系统 / 登录 / 发布内容 / 消息通知
- DESIGN：品牌定制 / 温暖友好
- BRIEF：需要后端数据 / 多用户交互

### 技术决策
- **Framework**：SwiftUI
- **Language**：Swift 6
- **最低版本**：iOS 17+
- **数据存储**：
  - 本地缓存：SwiftData
  - 云端：CloudKit（Apple 生态闭环）或 Supabase（开源 + PostgreSQL）
- **认证**：Sign in with Apple（必选）+ 可选邮箱登录
- **推送**：APNs（原生）
- **网络**：URLSession + async/await

### 第三方服务默认
| 类别 | 选择 | 理由 |
|---|---|---|
| 后端 | CloudKit（默认）/ Supabase | CloudKit 零运维；Supabase 灵活 |
| 推送 | APNs | 原生，免费 |
| 分析 | Firebase Analytics 或 TelemetryDeck | 社交型需要事件追踪 |
| 崩溃 | Firebase Crashlytics | 社交型用户多，需要详细崩溃报告 |
| 图片 | Kingfisher | 异步加载 + 缓存 |
| 认证 | Sign in with Apple + AuthenticationServices | Apple 审核要求 |

### 签名与分发
- **签名**：需要推送证书（Push Notification capability）
- **Capabilities**：Push Notifications, Sign in with Apple, CloudKit（如用）
- **CI/CD**：Xcode Cloud 或 GitHub Actions + fastlane

### 代码组织
```
{AppName}/
├── Sources/
│   ├── App/
│   ├── Features/
│   │   ├── Auth/
│   │   ├── Feed/
│   │   ├── Profile/
│   │   ├── Detail/
│   │   └── Settings/
│   ├── Models/
│   ├── Services/
│   │   ├── AuthService.swift
│   │   ├── NetworkService.swift
│   │   └── PushService.swift
│   ├── Components/
│   └── Resources/
└── Tests/
```

### 性能预算
- 冷启动 < 1.5s（含网络请求）
- 内存 < 100MB
- 列表滚动 60fps
- App 大小 < 30MB

---

## 栈 3：效率 / 生产力型（SwiftUI + Core Data + Widgets + Shortcuts）

> 默认推荐给：任务管理、笔记、日程、习惯追踪（高级版）

### 信号匹配
- PRD：有 Widget / Shortcuts / 快捷操作
- DESIGN：极简工具 / 系统原生
- BRIEF：效率工具定位

### 技术决策
- **Framework**：SwiftUI + WidgetKit + App Intents
- **Language**：Swift 6
- **最低版本**：iOS 17+
- **数据存储**：
  - Core Data（成熟稳定，Widget 共享数据用 App Group）
  - 或 SwiftData + App Group container
- **Widget**：WidgetKit（小/中/大尺寸）
- **Shortcuts**：App Intents framework
- **iCloud 同步**：NSPersistentCloudKitContainer（Core Data + CloudKit）

### 第三方服务默认
| 类别 | 选择 | 理由 |
|---|---|---|
| 分析 | TelemetryDeck | 隐私优先 |
| 崩溃 | Xcode Organizer | 够用 |
| iCloud | NSPersistentCloudKitContainer | 原生同步 |

### 特殊配置
- **App Group**：`group.com.{company}.{app}`（Widget 和主 App 共享数据）
- **Capabilities**：iCloud (CloudKit), App Groups, Background Modes (background fetch)

### 代码组织
```
{AppName}/
├── {AppName}/                    # 主 App target
│   ├── Sources/
│   └── Resources/
├── {AppName}Widget/              # Widget target
│   ├── {AppName}Widget.swift
│   └── WidgetViews/
├── Shared/                       # App Group 共享代码
│   ├── Models/
│   ├── DataStore/
│   └── AppIntents/
└── Tests/
```

### 性能预算
- 冷启动 < 1.0s
- Widget 刷新 < 200ms
- 内存 < 80MB
- App 大小 < 25MB

---

## 栈 4：电商 / 订阅型（SwiftUI + StoreKit 2 + 后端 API）

> 默认推荐给：有内购、订阅、付费解锁的 App

### 信号匹配
- PRD：有付费功能 / 订阅 / 商品购买
- DESIGN：品牌定制 / 奢侈品牌
- BRIEF：商业化 App

### 技术决策
- **Framework**：SwiftUI
- **Language**：Swift 6
- **最低版本**：iOS 17+
- **内购**：StoreKit 2（原生，推荐）或 RevenueCat（简化后端验证）
- **后端**：Supabase / 自建 API（验证订阅状态）
- **网络**：URLSession + Codable

### 第三方服务默认
| 类别 | 选择 | 理由 |
|---|---|---|
| 内购 | StoreKit 2（默认）/ RevenueCat | StoreKit 2 原生；RevenueCat 简化 |
| 后端 | Supabase | PostgreSQL + Auth + Edge Functions |
| 分析 | Mixpanel 或 Firebase | 需要转化漏斗分析 |
| 崩溃 | Sentry | 付费 App 需要详细错误追踪 |
| 推送 | APNs | 订阅到期提醒等 |

### 特殊配置
- **Capabilities**：In-App Purchase
- **App Store Connect**：配置订阅组 / 商品
- **服务端验证**：StoreKit 2 的 Transaction.currentEntitlements

### 性能预算
- 冷启动 < 1.5s
- 支付流程 < 3s（含网络验证）
- 内存 < 100MB
- App 大小 < 40MB

---

## 栈 5：数据密集型（SwiftUI + Charts + HealthKit / CoreLocation）

> 默认推荐给：健康追踪、运动、数据可视化、地图相关

### 信号匹配
- PRD：大量图表 / 数据展示 / 地图 / 健康数据
- DESIGN：系统原生 / 品牌定制
- BRIEF：数据驱动的工具

### 技术决策
- **Framework**：SwiftUI + Swift Charts
- **Language**：Swift 6
- **最低版本**：iOS 17+
- **数据框架**：
  - HealthKit（健康数据读写）
  - CoreLocation（位置追踪）
  - CoreMotion（运动传感器）
- **图表**：Swift Charts（系统内建，iOS 16+）
- **数据存储**：SwiftData（本地记录）+ HealthKit Store

### 第三方服务默认
| 类别 | 选择 | 理由 |
|---|---|---|
| 图表 | Swift Charts（内建） | 系统级优化 |
| 地图 | MapKit | 系统内建 |
| 分析 | TelemetryDeck | 健康类 App 隐私敏感 |
| 崩溃 | Xcode Organizer | 够用 |

### 特殊配置
- **Capabilities**：HealthKit, Location Updates（Background Modes）
- **Privacy Manifest**：必须声明健康数据 / 位置数据使用
- **权限请求**：精确到具体操作时机，不在启动时批量请求

### 代码组织
```
{AppName}/
├── Sources/
│   ├── Features/
│   │   ├── Dashboard/           # 数据概览 + 图表
│   │   ├── Tracking/            # 实时追踪
│   │   ├── History/             # 历史数据
│   │   └── Settings/
│   ├── Services/
│   │   ├── HealthService.swift
│   │   ├── LocationService.swift
│   │   └── ChartDataService.swift
│   ├── Models/
│   └── Components/
│       └── Charts/              # 自定义图表组件
└── Tests/
```

### 性能预算
- 冷启动 < 1.2s
- 图表渲染 < 100ms（1000 数据点）
- 后台位置追踪电量 < 5%/hr
- 内存 < 120MB
- App 大小 < 30MB

---

## 默认决策总结表（路径 A 用户的"零决策栈"）

| 项目类型 | 推荐栈 |
|---|---|
| 记账 / 计算器 / 倒计时 | 栈 1（简单工具） |
| 社交 / 内容分享 / 社区 | 栈 2（内容社交） |
| 任务管理 / 笔记 / 日程 | 栈 3（效率生产力） |
| 付费 App / 订阅服务 | 栈 4（电商订阅） |
| 健康 / 运动 / 数据图表 | 栈 5（数据密集） |
| 学习 / 教育 | 栈 1 或 栈 4 |
| 天气 / 地图工具 | 栈 5 |

skill 在 Step 2 应该自动从 PRD + DESIGN 推断项目类型，给出**一个**主推荐 + **一个**备选，路径 A 用户基本只需要点头同意。
