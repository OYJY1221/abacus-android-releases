# Abacus Android发布仓库

Abacus是一款本地记账应用，支持记录收支、查看分类统计和近6个月的支出趋势、管理月度预算，以及导出CSV账单。

本仓库只保存Abacus的APK安装包和发布说明。账本保存在手机本地。

## 下载与更新

当前最新版本为[Abacus 2.0](https://github.com/OYJY1221/abacus-android-releases/releases/tag/v2.0)（versionCode 8），适用于Android 8.0及以上系统。

[下载Abacus.apk](https://github.com/OYJY1221/abacus-android-releases/releases/latest/download/Abacus.apk) · [查看历史版本](https://github.com/OYJY1221/abacus-android-releases/releases)

已安装1.5的用户可以打开“我的”→“检查新版本”→“获取新版本”，按系统提示覆盖安装。请勿先卸载旧版，以免丢失本地账本。如果无法访问GitHub，请在网络恢复后重试。

## 2.0的变化

- 底部新增“预算”。默认按剩余预算和剩余天数动态分配，也可选择固定日均。点日历查看当天账单。
- 新增收入可选转账、红包和其他，历史账单保留原分类。
- 在“我的”中选择“导出账单”，按本月、上月或自选日期导出。可发送到微信、保存到本地或通过系统分享。CSV包含备注，分享前请确认接收人。
- 明细与统计最多翻到当月。金额为空时隐藏光标。移除分享本月摘要。

## 发布约定

新版本沿用原包名和签名，递增versionCode和versionName。创建对应版本标签，上传名为Abacus.apk的安装包并设为最新正式版。发布后核对安装包校验值，使用旧版进行覆盖升级测试。
