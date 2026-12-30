# AI头条 · iOS IPA 交付路径（无苹果电脑）



## 现状与边界

- 本机为 Windows，无 macOS / Xcode / codesign，**不能直接产出 .ipa**。

- Xcode/codesign 只能在 macOS 运行；所有「无 Mac」方案本质都是借用云端 macOS。

- 因此交付物是：`.github/workflows/build-unsigned-ipa.yml`（云端编译出**未签名 IPA**）

  + `../AI头条-iOS安装说明书.html`（客户拿到 IPA 后的安装步骤）。



## 出包步骤（供给方，一次性）

1. 新建 GitHub **公开仓库**，推成下面这个结构（公开仓库 macOS runner 免费，私有仓库按分钟计费）：



```

仓库根/

├── .github/workflows/build-unsigned-ipa.yml   ← 本目录 .github 原样放到仓库根

├── android-app/                              ← Capacitor 8 工程整目录

│   ├── package.json / package-lock.json

│   ├── capacitor.config.json

│   └── www/index.html                        ← 已由本地 build_apk_web.py 生成，随仓库提交

├── ios-assets/

│   ├── AppIcon.appiconset/Contents.json      ← Xcode 图标清单（18 个尺寸）

│   └── icons.b64.1 ~ icons.b64.4            ← 18 个 PNG 的 zip 文本分卷（CI 解码注入）

└── README.md

```



**不要**把 `.github/` 放在 `ios-build/` 子目录里，GitHub Actions 只认仓库根的 `.github/workflows/`。



2. Actions → 「构建未签名 IPA」→ Run workflow，填版本号（与 `ai-toutiao-app/version.json` 一致，默认 `1.0.4`）。

3. 约 10–20 分钟后在 Artifacts 下载 `AI头条-未签名-1.0.4.ipa`，记录 shasum -a 256 值。

4. 把 IPA + 安装说明书 + 校验值发给客户。**不代购、不内置任何第三方证书/描述文件。**



### 2026-12-30 可执行性修正

原 workflow 在**仓库根**跑 `npm ci`（根无 package.json，必失败），且用 `cd .. && python build_apk_web.py 2>/dev/null || true` 重建前端（会跳出仓库、错误被 `|| true` 吞掉）。现改为：

- `defaults.run.working-directory: android-app`，所有命令行步骤都在 Capacitor 工程内执行；

- 删掉 runner 上重建前端的步骤，直接校验并使用**随仓库提交的 `android-app/www/index.html`**（`npx cap sync ios` 会把 www 同步进 iOS 工程）；

- 编译步骤显式 `working-directory: android-app/ios/App`，上传路径改为 `android-app/ios/App/AI头条-未签名-*.ipa`；

- 版本号表达式统一为 `${{ inputs.version }}`。



改版前文件已备份在 `.workbuddy/tmp-pre-ipa-workflow-fix/`。



### 2026-12-30 16:30 首次实跑纠偏

`run #52708425238` 失败原因不是 workflow 逻辑：Annotations 明确写「The job was not acquired by Runner of type hosted even after multiple attempts」与「Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times」。故 `runs-on` 由 `macos-15`（arm64）改为 `macos-15-intel`；同时 `android-app/www/index.html` 已按 **v1.12 设计稿第 ② 节三端方案**重建（8 频道主标签栏 / cslide 今日热点轮播 / 玻璃侧栏 / fcard 流），版本号同步 `1.0.3`。改版前备份 `.workbuddy/tmp-pre-v12-ipa/`。



## 三条客户安装路径（详见安装说明书）

| 路径 | 需开发者账号 | 成本 | 有效期 | 合规性 |

|---|---|---|---|---|

| A. 自有免费 Apple ID + Sideloadly / AltStore / SideStore | 否 | ¥0 | 7 天重签 | 官方允许，推荐 |

| B. 自备 P12 全能签证书（客户自行购买） | 否 | 客户自付 | 证书到期/被吊销 | 违反 Apple 协议 2.1/2.6/7.3/7.6，风险自担 |

| C. TestFlight（供给方自有 Apple Developer Program） | 是 | ¥688/年 | 90 天/构建 | 官方合规，需 Beta 审核 |



### 2026-12-30 17:15 品牌图标统一（v1.0.4）

用户要求「安装到手机的所有 APP 显示的 ICON 都必须是品牌 LOGO」。口径取 v1.12 设计稿最终定稿：

品牌红 `#E82127` 圆角方 `rx=6` + 白色斜体「AI」（1:1）。由 `build_brand_icons.py` 幂等生成

`ios-assets/AppIcon.appiconset/`（18 个 iPhone/iPad 尺寸，无 alpha，iOS 由系统裁圆角）与

Android 全密度 mipmap / adaptive icon / splash。

GitHub 仓库通过网页会话提交，二进制上传通道不稳定，故由 `build_icon_b64.py` 把 19 个图标文件

打成 zip 后编码为 4 个单行 base64 文本分卷 `icons.b64.1~4`；workflow 在 `npx cap sync ios` 后

用 `openssl base64 -d -A` + `unzip` 注入 Xcode 图标目录再编译，故 IPA 桌面图标与 Android APK

一致，均为品牌 LOGO。本地生成顺序：`build_brand_icons.py` → `build_icon_b64.py` → `build_ipa_delivery.py` → `build_ipa_repo_zip.py`。



### 2026-12-30 17:36 runner 容量排障（run #1~#3）

`run #52708425238`（macos-15 arm64）、`#52713042793`、`#52720131433`（macos-15-intel）连续三次

结论均为 Failure / 约 15 分钟 / **零执行步骤日志**，Annotations 为

「The job was not acquired by Runner of type hosted even after multiple attempts」+「Internal server error」；

GitHub Status 当日 Actions 为 Normal，官方文档确认 `macos-15-intel` 是公开仓库免费标准标签

（macOS 15 / Intel / 4 CPU / 14GB），免费计划 macOS 并发上限 5。故属托管 macOS 容量/额度，

**改脚本无效**，可行手段只有换镜像池、错峰重试或使用自备 macOS。

本版把 `runs-on` 改为 **`macos-26-intel`**（同为免费标准 Intel 标签，较新镜像池）触发 run #4。

若仍失败：等待数小时后手动重跑、或换 `macos-15`（arm64）错峰重试；连续重跑不会改善容量，请勿高频连点。



### 2026-12-30 17:43 首次拿到 runner 后的真实步骤失败（run #4）

`run #52722994795` 在 3 分 27 秒拿到 runner、job 执行 38s 后失败，说明换池有效。失败步骤是

「注入品牌 LOGO AppIcon」exit 1 且无报错文本（静默 `test`）。核查 `@capacitor/cli/assets/ios-spm-template.tar.gz`

发现模板自带 `App/App/Assets.xcassets/AppIcon.appiconset/AppIcon-512@2x.png`，

注入 18 个品牌 PNG 后目录里是 **19 个 PNG**，末条 `test "$(ls ... | wc -l)" = "18"` 静默失败；

前端 `www`、版本号、base64 分卷（`cat` + `openssl base64 -d -A` 本地实测得到 65,483 B / 19 文件 zip）均正常。

修正：改用 `find ios -type d -name 'AppIcon.appiconset'` 动态定位 + 打印目录树，注入前 `rm -f "$ICON_DIR"/*.png`

清掉模板自带图，并打印注入后 PNG 数量再校验 18。



### 2026-12-30 18:28 编译步骤 xcworkspace 假设修正（run #7）

`run #52730133038` 再次 4m16s 拿到 runner，注入图标步骤**已通过**，编译步骤 exit 66：

原始日志 `xcodebuild: error: 'App.xcworkspace' does not exist.`。核查模板确认 Capacitor 8 默认

`ios-spm-template.tar.gz` 只有 `App/App.xcodeproj` 与本地 `App/CapApp-SPM/Package.swift`（无远程拉包），

`-workspace App.xcworkspace` 是 CocoaPods 模板 `ios-pods-template.tar.gz` 的口径。

故编译命令改为 `xcodebuild -project App.xcodeproj -scheme App`，其余参数（Release / iphoneos /

derivedDataPath / 免签名 / Payload 打包）不变。



### 2026-12-30 18:34 自动签名残留导致 exit 65（run #8）

`run #52731300086` 立即拿到 runner、编译 2m26s，SPM 依赖解析成功（`capacitor-swift-pm` 8.7.2 已拉取），

但 `** BUILD FAILED **` + `Signing for "App" requires a development team`（exit 65）。

核查模板 `project.pbxproj` 为 `CODE_SIGN_STYLE = Automatic;` 且无 `DEVELOPMENT_TEAM`，

Xcode 在 `GatherProvisioningInputs` 阶段仍要团队，单靠 `CODE_SIGNING_ALLOWED=NO` 不够。

故命令行追加 `CODE_SIGN_STYLE=Manual CODE_SIGN_IDENTITY="" PROVISIONING_PROFILE_SPECIFIER=""`

（命令行 build setting 覆盖工程设置），保留 `CODE_SIGNING_ALLOWED=NO / CODE_SIGNING_REQUIRED=NO`。



## 版本契约

IPA 内前端由 `build_apk_web.py` 生成，版本号与 `ai-toutiao-app/version.json` 同源；

每次发版须 `npm run bump` → 重建 www → 重跑 workflow → 更新说明书版本号与校验值。

