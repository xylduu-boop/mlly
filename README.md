# 角色督学 · Android 打包壳（网站外壳 v0.25 → APK）

把网站分层源码整个塞进 `app/src/main/assets/www/`，用一个原生 `WebView` 装起来。
**源码即产物**：没有 Capacitor、没有 Cordova、没有 androidx、没有三方依赖，
一个 Activity + 一个 WebView，改网页只要重新拷贝 `www/`，不用动原生代码。

## 三条打包路，挑一条

### A. Android Studio（最省事）
1. 解压本工程，Android Studio → `Open` 选这个目录
2. 等 Gradle Sync 完成（首次会下载 Gradle 7.5 + AGP 7.4.2）
3. `Build → Build Bundle(s) / APK(s) → Build APK(s)`
4. 产物在 `app/build/outputs/apk/debug/app-debug.apk`，传到主机直接装

### B. 命令行（装了 Android SDK 的机器）
```bash
export ANDROID_HOME=/path/to/Android/Sdk   # 或 ANDROID_SDK_ROOT
./gradlew assembleDebug                    # 没 wrapper.jar 就先 gradle wrapper
```
产物同样是 `app/build/outputs/apk/debug/app-debug.apk`。
要求 JDK 11（本工程用 AGP 7.4.2，不强制 Java 17）、Android SDK Platform 33 + Build-Tools。

### C. GitHub Actions（不用本地装 SDK，手机上也能操作）
把工程推到 GitHub 仓库，`.github/workflows/build-apk.yml` 会自动构建，
在 Actions 运行页下载 `app-debug` artifact 就是 APK。

## 打包前检查清单

- [x] `assets/www/index.html` 里 46 个 `src`/`href` 引用全部存在（已校验）
- [x] `styles/ORDER.json` 的 44 个样式/脚本文件全部存在（已校验）
- [x] `chat/petrichor.html` 字节级副本在内，作为 `DecompressionStream` 不支持时的降级路径
- [x] `MainActivity` 开了 `setDomStorageEnabled` + `setDatabaseEnabled`
      （状态层用 IndexedDB + localStorage，不开刷新后配置会丢）
- [x] 开了 `setAllowUniversalAccessFromFileURLs`，让 chat 的 iframe srcdoc 与外壳共享
      `localStorage`，否则会露出原应用的仿手机桌面
- [x] 没申请 `INTERNET`，且 `shouldInterceptRequest` 拦掉所有 http/https（网页期不联网）
- [x] `AccessibilityService` 只做声明 + 配置白名单，用户亲手在系统设置开；`SafetyGate.java` 是唯一红线判定点（启动时读 `capability-contract.json` 建三元组规则表），执行动作默认全关
- [x] `POST_NOTIFICATIONS` 只声明不主动弹授权卡；**不申请 `SYSTEM_ALERT_WINDOW`**，悬浮球是应用内 DOM
- [x] 未声明 `NotificationListenerService` / 未申请 `PACKAGE_USAGE_STATS`（这两项目前不需要）
- [x] 竖屏、白底状态栏、无 ActionBar、禁用缩放与系统字体缩放

## 装到手机上会看到什么

跟站内预览一样：主页面拼贴 / 我的 / 学习模式三屏、悬浮胶囊底栏、侧滑黑条 15 个入口、
世界书与正则、设置、美化中心、日历、时长与记忆、角色语料库、公共打字板、浏览记录、
应用绑定、角色资料、画师小管家、活动日志、今天留了几个链接、安全底线、原生 chat，
加上 v0.22 的「抢手机」（状态机 / 对抗模式打字板 / 共用号 / 叠甲）与「MCP 能力」（要接的 6 项清单），
以及 v0.23 的「角色接管」、v0.24 的三元组权限清单、v0.25 的「账号中心」与会话配额 / 悬浮球。

**这些是网页期全本地演示 + 配置，装上就能点**：
可换的皮、语料库造句机（本地组合新句、不调 API）、多人抢话打字板、选择人自动带出关键词、
浏览记录 30 天清理、应用绑定、角色资料本地整理与造句防 OOC、语言解析小卡与笔记、
抢手机状态机与对抗模式打字板（台词同样走本地造句机）、MCP 能力开关、角色接管授权状态灯与三元组权限清单、账号中心「放他出去 / 收回」与时长配额、急停悬浮球、「立刻全停」、配置存档。

**这些点了只出「正在开发中」，要等能力层**：
真跳系统备忘录、真读通知栏自动记账、真登共用小号去点赞收藏、真跳链接看视频、
真执行钱包锁 / 微信只读 / 黑白名单、紧急退出真全停、STT 语音回复；
抢手机的真抢控制 / 真在搜索框打字、6 个 MCP Server 的真接入也都在这一档。
**授权不等于功能全活**：装上后不会自动弹授权，要用户在应用内点「去系统设置开启」亲手开；
即便开了，这一版也不模拟点击、不注入文字，只把门和安全闸装好。
启用顺序与红线见 `app/src/main/capabilities/README.md` 和 `assets/www/capability-contract.json`。

## 常见问题

**Q：怎么「放他出去」、到点会怎样？**
左滑 →「账号中心」→ 放他出去（控手机 / 接管号）。单次 20 分、今日合计 60 分，
到点自动交还，想再开必须回这里亲手点「再给一次」或重新放一次，不会自己续。
接管进行中出现一颗「停止」悬浮球；音量上+下组合键、常驻通知、应用内「立刻全停」四路同口。

**Q：装好了怎么给它开无障碍授权？**
应用内左边缘右滑 → 锁形图标「角色接管」→「去系统设置开启」→ 已安装的应用 / 已安装的服务 →
「角色督学」→ 打开「使用此服务」→ 允许。开关是灰的先去
设置 → 应用 → 角色督学 → 右上角三个点 → 允许受限制的设置。
关掉回同一页面把开关拨掉；急停可点应用内「立刻全停」或按音量上+下组合键。
红线只在 `app/src/main/java/com/tencent/yuanbao/rolementor/SafetyGate.java` 一处判定；
规则只写在 `assets/www/capability-contract.json` 一份，网页 `core/permissions.js` 由脚本从它生成；
会话 / 配额 / 急停的唯一调度点是 `assets/www/core/quota.js`，原生不复制状态机。

**Q：chat 进去是桌面 / 图标网格？**
`universalAccessFromFileURLs` 没开，或 System WebView 太老导致 `localStorage` 不通。
先更新 Android System WebView；工程里已带降级路径 `src="chat/petrichor.html"`。

**Q：外链图片加载失败？**
原文件自带几个站外图片资源，网页期我们拦截所有 http/https 并给空响应，属正常，不影响 chat。

**Q：想直接用 6.5MB 单文件版当唯一 asset？**
把 `角色督学_站内预览.html` 拷成 `assets/www/index.html` 即可（覆盖分层版），
`MainActivity.ENTRY` 不用改。单文件版自带全部脚本与 chat 内联常量，更省事；
分层版更方便以后改。

**Q：以后要接备用机酒馆？**
`MainActivity.ALLOW_NETWORK = true` + 放开 `INTERNET` 权限 +
`usesCleartextTraffic="true"`（局域网是明文 HTTP），设置页填的 Base URL / Key / 模型才真生效。

## 版本对应

| 项 | 值 |
|---|---|
| 网站外壳 | v0.25 |
| versionName | 0.25 |
| versionCode | 25 |
| minSdk / targetSdk / compileSdk | 26 / 33 / 33 |
| Gradle / AGP / JDK | 7.5 / 7.4.2 / 11 |
