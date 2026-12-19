# Abacus Android发布仓库

Abacus是一款本地记账应用，可以记录日常收支、查看分类统计和近6个月的支出趋势，也可以设置月度预算、分享本月摘要和导出CSV账单。

本仓库只保存Abacus的APK安装包和发布说明，不保存课程源代码。

## 下载与更新

当前最新版本为[Abacus 1.5](https://github.com/OYJY1221/abacus-android-releases/releases/latest)（`versionCode 6`），适用于Android 8.0及以上系统。

[下载Abacus.apk](https://github.com/OYJY1221/abacus-android-releases/releases/latest/download/Abacus.apk) · [查看历史版本](https://github.com/OYJY1221/abacus-android-releases/releases)

已安装1.4的用户可在“我的”中点“检查新版本”，按提示覆盖安装。账本保存在手机本地，请勿先卸载旧版。

1.5新增“导出本月账单”。打开“我的”，选择保存位置即可生成包含备注的CSV文件。明细和统计页共用所选月份，点统计页的支出分类可以查看每笔记录。

## 发布新版本

1. 同时提高`versionCode`和`versionName`。例如，下一版可在源码工程中运行以下命令。

   ```powershell
   .\gradlew.bat -PABACUS_VERSION_CODE=7 -PABACUS_VERSION_NAME=1.6 :app:assembleDebug
   ```

2. 沿用原签名密钥，将生成的`app-debug.apk`重命名为`Abacus.apk`。
3. 创建新的GitHub Release，标签与版本名对应（如`v1.6`），填写更新说明并上传`Abacus.apk`。
4. 发布后核对最新Release的版本号、文件名和安装包校验值。应用通过本仓库的最新Release检查更新。
