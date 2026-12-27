# Abacus Android

Abacus是一款本地记账应用，支持记录收支、分类统计、近6个月的支出趋势、预算日历和CSV账单导出。

**当前版本为2.0（versionCode 9），适用于Android 8.0及以上系统。**

[手机直接下载Abacus.apk](https://oyjy1221.github.io/abacus-android-releases/Abacus.apk) · [手机安装说明](https://oyjy1221.github.io/abacus-android-releases/) · [GitHub正式版](https://github.com/OYJY1221/abacus-android-releases/releases/latest/download/Abacus.apk) · [历史版本](https://github.com/OYJY1221/abacus-android-releases/releases)

## 如何升级

打开“我的”→“检查新版本”→“获取新版本”，按系统提示完成安装。账本保存在手机本地，**请勿卸载原应用或清除数据**。

1.5用户如果下载超时，可以用手机浏览器打开上面的下载页，或使用开发者提供的原版APK覆盖安装。已安装早期2.0（内部版本8）的用户需要手动覆盖一次。安装本次2.0（内部版本9）后，后续检查和下载会在连接失败时自动换线路。不同网络的可用性可能不同。

## 2.0的变化

- 底部新增“预算”，可按剩余天数动态分配或使用固定日均，点日历查看当天账单。
- 收入可选转账、红包和其他，历史账单保留原分类。
- 导出可选本月、上月或自选日期，支持微信、保存到本地和系统分享。CSV包含备注，分享前请确认接收人。
- 明细与统计最多翻到当月，金额为空时隐藏光标。移除分享本月摘要。
- 更新优先使用官方附件接口，连接失败时自动切换，下载后校验大小、SHA-256、包名、版本和签名。

## 发布约定

此仓库仅用于发布应用安装包、版本信息和下载说明。新版本需递增versionName和versionCode，沿用原签名。最新正式Release中的Abacus.apk与docs/Abacus.apk应完全相同。同步维护docs/update.json、下载页与本说明，检查版本、大小、SHA-256和实际覆盖升级结果。
