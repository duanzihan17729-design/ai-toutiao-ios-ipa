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

└── README.md

```



**不要**把 `.github/` 放在 `ios-build/` 子目录里，GitHub Actions 只认仓库根的 `.github/workflows/`。



2. Actions → 「构建未签名 IPA」→ Run workflow，填版本号（与 `ai-toutiao-app/version.json` 一致，默认 `1.0.3`）。

3. 约 10–20 分钟后在 Artifacts 下载 `AI头条-未签名-1.0.3.ipa`，记录 shasum -a 256 值。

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



## 版本契约

IPA 内前端由 `build_apk_web.py` 生成，版本号与 `ai-toutiao-app/version.json` 同源；

每次发版须 `npm run bump` → 重建 www → 重跑 workflow → 更新说明书版本号与校验值。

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

└── README.md

```



**不要**把 `.github/` 放在 `ios-build/` 子目录里，GitHub Actions 只认仓库根的 `.github/workflows/`。



2. Actions → 「构建未签名 IPA」→ Run workflow，填版本号（与 `ai-toutiao-app/version.json` 一致，默认 `1.0.2`）。

3. 约 10–20 分钟后在 Artifacts 下载 `AI头条-未签名-1.0.2.ipa`，记录 shasum -a 256 值。

4. 把 IPA + 安装说明书 + 校验值发给客户。**不代购、不内置任何第三方证书/描述文件。**



### 2026-12-30 可执行性修正

原 workflow 在**仓库根**跑 `npm ci`（根无 package.json，必失败），且用 `cd .. && python build_apk_web.py 2>/dev/null || true` 重建前端（会跳出仓库、错误被 `|| true` 吞掉）。现改为：

- `defaults.run.working-directory: android-app`，所有命令行步骤都在 Capacitor 工程内执行；

- 删掉 runner 上重建前端的步骤，直接校验并使用**随仓库提交的 `android-app/www/index.html`**（`npx cap sync ios` 会把 www 同步进 iOS 工程）；

- 编译步骤显式 `working-directory: android-app/ios/App`，上传路径改为 `android-app/ios/App/AI头条-未签名-*.ipa`；

- 版本号表达式统一为 `${{ inputs.version }}`。



改版前文件已备份在 `.workbuddy/tmp-pre-ipa-workflow-fix/`。



## 三条客户安装路径（详见安装说明书）

| 路径 | 需开发者账号 | 成本 | 有效期 | 合规性 |

|---|---|---|---|---|

| A. 自有免费 Apple ID + Sideloadly / AltStore / SideStore | 否 | ¥0 | 7 天重签 | 官方允许，推荐 |

| B. 自备 P12 全能签证书（客户自行购买） | 否 | 客户自付 | 证书到期/被吊销 | 违反 Apple 协议 2.1/2.6/7.3/7.6，风险自担 |

| C. TestFlight（供给方自有 Apple Developer Program） | 是 | ¥688/年 | 90 天/构建 | 官方合规，需 Beta 审核 |



## 版本契约

IPA 内前端由 `build_apk_web.py` 生成，版本号与 `ai-toutiao-app/version.json` 同源；

每次发版须 `npm run bump` → 重建 www → 重跑 workflow → 更新说明书版本号与校验值。

