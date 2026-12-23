# 极简塔防 (Minimalist Idle TD) · Android APK 工程包

本压缩包已内置**100% 完全离线、零网络权限**的最新版《极简塔防》单文件网页游戏（无任何外部 CDN 或字体请求，飞行模式亦可流畅游玩）（`app/src/main/assets/index.html`），并配置好全屏沉浸式 WebView、`localStorage` 自动存档、硬件加速与双击返回退出。

## 打包为 APK 的三种方式

### 方式一：GitHub Actions 云端免费自动打包（推荐，无需安装 Android Studio）
1. 在 GitHub 新建一个仓库，将本压缩包解压后的所有文件上传到仓库根目录。
2. 打开仓库顶部的 **Actions** 页面，等待 **Build Android APK** 自动运行完成（约 2 分钟）。
3. 点击该次构建记录，在底部 **Artifacts** 下载 `MinimalistTD-debug-apk`，解压即可得到 `app-debug.apk` 安装到手机。

### 方式二：Android Studio 本地打包
1. 使用 Android Studio 打开解压后的 `MinimalistTD-Android` 文件夹。
2. 等待 Gradle Sync 完成。
3. 点击顶部菜单 **Build → Build Bundle(s) / APK(s) → Build APK(s)**，生成的 APK 位于 `app/build/outputs/apk/debug/app-debug.apk`。

### 方式三：使用 HBuilderX / 网页转应用工具打包
- 直接提取 `app/src/main/assets/index.html` 导入 HBuilderX（5+App）或在线 WebView 封装工具，即可直接生成安装包。
