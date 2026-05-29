# {项目名} · ARCHITECTURE

> 文件位置：项目根 `ARCHITECTURE.md`（长期文档，跨迭代共用）
> 配合 BRIEF.md + DESIGN.md（同根目录）+ `iterations/v{N}-{slug}/PRD.md`（当前迭代）阅读。本文件定义技术决策；不写视觉细节（见 DESIGN.md）和具体文案（见 `iterations/v1-launch/CONTENT.md`，仅首版有）。

## 1. 技术栈一句话

**{项目名} 用 {SwiftUI / UIKit} + {SwiftData / Core Data} + {Swift 6}，部署到 iOS {版本}+，通过 {App Store / TestFlight} 分发。**

## 2. 决策原因

{为什么选这个组合——映射到 BRIEF / PRD / DESIGN 的具体诉求}

- BRIEF 要求 {长期定位} → 选 {decision}
- PRD 的屏幕规模 {规模} 和 {特定需求} → 选 {decision}
- DESIGN 的动效尺度 {级别} → {是否需要自定义动画库}
- BRIEF 的目标平台 {设备} → {是否需要 iPad 适配}

## 3. 核心技术栈

### Framework
- **名称**：{SwiftUI / UIKit / SwiftUI + UIKit 混合}
- **最低部署版本**：iOS {版本}
- **Xcode 版本**：{Xcode 版本}+

### Language
- **Swift 6**（strict concurrency）
- **Swift Package Manager** 管理依赖

### UI 方案
- **{系统原生 / 自定义组件库}**——{为什么（呼应 DESIGN 的诉求）}

### 数据存储
- **{SwiftData / Core Data / UserDefaults / Keychain}**——{为什么}
- 数据迁移策略：{lightweight migration / 手动 / 不需要}

## 4. 数据模型（如有持久化）

```swift
@Model
class {EntityName} {
    var id: UUID
    // ... 字段定义
}
```

## 5. 第三方服务与依赖

| 类别 | 选择 | 用途 | SPM 包名 | 备注 |
|---|---|---|---|---|
| {推送通知} | {APNs / Firebase} | {用途} | {包名} | {备注} |
| {分析} | {TelemetryDeck / Firebase} | {用途} | {包名} | {备注} |
| {崩溃报告} | {Xcode Organizer / Sentry} | {用途} | {包名} | {备注} |
| {网络} | {URLSession / Alamofire} | {用途} | {包名} | {备注} |
| {图片加载} | {AsyncImage / Kingfisher} | {用途} | {包名} | {备注} |
| ... | ... | ... | ... | ... |

## 6. 签名与分发

- **Team ID**：{Apple Developer Team ID}
- **Bundle Identifier**：`com.{company}.{appname}`
- **Provisioning**：
  - Development：Automatic Signing
  - Distribution：{App Store / Ad Hoc / Enterprise}
- **TestFlight**：{是 / 否}
- **CI/CD**：{Xcode Cloud / GitHub Actions + fastlane / 手动}

### 分发流程
```
本地开发 → swift build → Simulator 测试
    ↓
TestFlight 内测 → Archive → Upload → TestFlight
    ↓
App Store 上线 → Review → Release
```

## 7. 代码组织

```
{AppName}/
├── {AppName}.xcodeproj          # 或 Package.swift
├── Sources/
│   ├── App/
│   │   └── {AppName}App.swift   # @main 入口
│   ├── Features/                # 按功能模块分
│   │   ├── Home/
│   │   │   ├── HomeView.swift
│   │   │   └── HomeViewModel.swift
│   │   ├── Detail/
│   │   └── Settings/
│   ├── Models/                  # 数据模型
│   │   └── {Entity}.swift
│   ├── Services/                # 网络 / 数据服务
│   │   └── {Service}.swift
│   ├── Components/              # 可复用 UI 组件
│   │   └── {Component}.swift
│   ├── Extensions/              # Swift 扩展
│   └── Resources/               # Assets / Localizable
│       ├── Assets.xcassets
│       └── Localizable.xcstrings
├── Tests/
│   └── {AppName}Tests/
├── BRIEF.md
├── DESIGN.md
├── ARCHITECTURE.md
├── AGENTS.md
├── CLAUDE.md
└── iterations/
```

**命名约定**：
- View：PascalCase + `View` 后缀（`HomeView.swift`）
- ViewModel：PascalCase + `ViewModel` 后缀（`HomeViewModel.swift`）
- Model：PascalCase，无后缀（`Expense.swift`）
- Service：PascalCase + `Service` 后缀（`NetworkService.swift`）
- Extension：`{Type}+{Feature}.swift`（`Date+Formatting.swift`）

## 8. 性能预算

| 指标 | 目标 |
|---|---|
| 冷启动时间 | < {数字}s |
| 内存占用（正常使用） | < {数字}MB |
| 帧率 | 60fps（无掉帧） |
| App 安装包大小 | < {数字}MB |
| 首屏渲染 | < {数字}ms |

**图像优化策略**：{Asset Catalog 自动适配 @1x/@2x/@3x / SF Symbols 优先 / 压缩方案}

## 9. 安全与隐私

- **App Transport Security (ATS)**：强制 HTTPS（默认，不应关闭）
- **Keychain**：敏感数据（token / password）存 Keychain，不用 UserDefaults
- **Privacy Manifest**（`PrivacyInfo.xcprivacy`）：声明所有 API 使用原因
- **隐私标签**：App Store Connect 里声明数据收集类型
- **权限请求**：仅在用户操作触发时请求，不在启动时批量请求

## 10. 可观测性

- **崩溃监控**：{Xcode Organizer / Sentry / Firebase Crashlytics}
- **分析**：{TelemetryDeck / Firebase Analytics / 无}
- **日志**：{os.Logger / 第三方}

## 11. 风险与替代方案

- **{风险 1}**：{描述 + 替代方案}
- **{风险 2}**：{...}
- **Apple 审核风险**：{已知的审核敏感点 + 应对策略}
- **iOS 版本兼容**：{最低版本的 API 限制 + fallback 策略}

## 12. 开始写代码前的 checklist

- [ ] 安装 Xcode {版本}+
- [ ] 创建 Xcode 项目（SwiftUI App 模板，iOS {版本}+ deployment target）
- [ ] 配置 Bundle Identifier + 签名 Team
- [ ] 在 Asset Catalog 创建 Color Sets（基于 DESIGN.md tokens，含 Light/Dark）
- [ ] 添加 SPM 依赖（见 §5）
- [ ] 创建 `PrivacyInfo.xcprivacy`（见 §9）
- [ ] 注册 Apple Developer 账号（如未注册）
- [ ] （如需）在 App Store Connect 创建 App 记录
