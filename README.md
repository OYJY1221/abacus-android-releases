# Abacus Android发布仓库

本仓库只保存Abacus的APK安装包和发布说明，不保存课程源代码。

当前最新版本：Abacus 1.4，versionCode 5。

## 发布新版本

1. 在源码工程中同时提高版本号，例如：

   ```powershell
   .\gradlew.bat -PABACUS_VERSION_CODE=6 -PABACUS_VERSION_NAME=1.5 :app:assembleDebug
   ```

2. 将生成的`app-debug.apk`重命名为`Abacus.apk`。
3. 在GitHub创建新的Release，标签使用`v1.5`这样的版本号，并上传`Abacus.apk`。
4. 发布Release。已经安装旧版本的用户点击“检查新版本”后，会读取这个仓库的最新Release并下载安装包。

每次发布必须同时提高`versionCode`，并使用相同的签名密钥。更新下载地址由Abacus内部固定读取本仓库的最新Release，不需要修改APP。
