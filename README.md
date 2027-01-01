# 移动端浏览器碎片化记录（排除iOS）

> [!NOTE]
> 一个主要平台如果有能顺利运行Web的主流性能区间与主流系统版本，这个平台就必须要有统一的Web内核治理。

[English](./README_en.md) | [Mission](./MISSION.md) | [Suggestions](./SUGGESTIONS.md)

### [如果你想更新浏览器内核（仅限Android）](./Posts/%E4%B8%AD%E5%9B%BD%E5%A4%A7%E9%99%86Android%E7%94%A8%E6%88%B7%E5%A6%82%E4%BD%95%E6%9B%B4%E6%96%B0%E6%B5%8F%E8%A7%88%E5%99%A8%E5%86%85%E6%A0%B8.md)

### 关于本记录

国际统计机构（如StatCounter）对中国大陆Android浏览器市场的统计存在明显偏差，经常[显示Chrome占据多数份额](https://gs.statcounter.com/browser-market-share/mobile/china)，这与中国大陆用户的实际情况完全不符。

更重要的是，这些统计几乎完全不关注浏览器内核版本的碎片化问题。本仓库聚焦Android&HarmonyOS生态，记录各OEM浏览器、中国大陆第三方浏览器、国际第三方浏览器、常用app内嵌内核的实际Chromium/Firefox版本情况。

<p align="center">
   <img src="./Media/SamsungBrowser.png" width="50" alt="Samsung">
   <img src="./Media/LenovoBrowser.png" width="50" alt="Lenovo">
   <img src="./Media/VivoBrowser-System-Round.png" width="50" alt="vivo">
   <br>
   <img src="./Media/OPPOBrowser.png" width="50" alt="OPPO">
   <img src="./Media/XiaomiBrowser.png" width="50" alt="Xiaomi">
   <img src="./Media/HonorBrowser.png" width="50" alt="HONOR">
</p>
<p align="center"><sup>
   Android • 主要的OEM浏览器图标（除了<a href="https://play.google.com/store/apps/details?id=com.android.chrome">Chrome</a>）
</sup></p>

### 📂 目录结构与设计说明

```
main/
├── 20##/
│    ├── 20##.##.##.md
│    └── data_20##.json
├── Archive/
│    └── ***.mht
├── Table/
├── Posts/
│    └── 20##_Annual_Summary.md
├── TL;DR/
└── Media/
　    ├── ***.svg
　    └── ***.png
```

*   **`20##/`**：
    *   包含这一年的浏览器内核版本数据（在“较新Android系统、新版浏览器”条件下）。
*   **`20##/data_20##.json`**：
    *   浏览器内核版本数据的机器可读文档。
*   **[Media/](./Media/)**：
    *   用于存储图片内容。
*   **[Archive/](./Archive/)**：
    *   存档及备份`“特别感谢”`章节中的内容。
*   **[Table/](./Table/)**：
    *   整理关于浏览器的结构化数据。
*   **[Posts/](./Posts/)**：
    *   主要讲述中国大陆Android浏览器内核的更新机制。
*   **[TL;DR/](./TL;DR/)**：
    *   我懒得概括了。😅

### 目前中国大陆Android的浏览器兼容性基线（仅供参考）

注：“停止新增供给”指“内核版本已被更高版本取代”、“已停止新增预装”、“软件已下架/停止分发”中的至少其一；这不能代表 Google Webview 的兼容性基线。

1、Chromium 97（不再“新增供给”）

- [x] 百度app（停止新增供给时间：2026年9月；可更新）
- [x] 荣耀套壳浏览器（停止新增供给时间：2026年1月；对旧荣耀手机来说近乎“没有更新能力”，不是不能装com.honor.browser，而是大多数用户不会专门装额外的浏览器）

2、Chromium 114

- [x] 鸿蒙2/3/4 华为浏览器（停止新增供给时间：2026年3月畅享90系列发布；可更新）
- [x] 鸿蒙2/3/4 Huawei Webview（停止新增供给时间：2026年3月畅享90系列发布；部分可更新）
- [ ] OPPO浏览器（Chromium 115）（未停止新增供给；可更新）
- [x] 荣耀浏览器（Chromium 116）（停止新增供给时间：2026年10月；可更新）
- [ ] Hihonor Webview（Chromium 116）（未停止新增供给，仍在新的荣耀低端机型存在；没有更新能力）

### 特别感谢（以下网页已备份至 `Archive` 文件夹）

1. [🗂 前端版本兼容问题的探索 - 卤代烃实验室](https://supercodepower.com/fontend-target/)
2. [💖【投票+测评】你平时用的浏览器内核版本 - 夜雨聆风](https://www.yeyulingfeng.com/83723.html)
3. [关于手机webview内核、默认浏览器、各家小程序的渲染层浏览器的区别和兼容性 - DCloud社区](https://ask.dcloud.net.cn/m/article/1318)
4. [2021年国产Chrome套壳浏览器的版本号 - liu-zhi-qiang-36-54 - 知乎](https://zhuanlan.zhihu.com/p/405207457)
5. [【安全报告】2017年第一季度 安卓系统安全性生态环境研究 - 安全KER](https://www.anquanke.com/post/id/86161)
6. [安卓电视盒子WebView更新升级完整教程 - 哔哩哔哩](https://www.bilibili.com/opus/1141451214686257177)
7. [【折腾】魔百盒 CM311-1A 折腾记，成功运行“WebView 电视”，流畅看直播 - 网页电视 - 微信公众号](https://mp.weixin.qq.com/s?__biz=MzkyNTg3NTIyNw==&mid=2247484014&idx=1&sn=8e876c72ca36c4e028405d9ccd7fa221)
8. [经过研究，安卓翻身论破产 - 酷安](https://www.coolapk.com/feed/67764470)
9. [用荣耀手机，告别轻量级浏览器 #android webview #hihonor webview - 荣耀俱乐部](https://club.honor.com/cn/thread-29317614-1-1.html)
10. [浏览器内核版本碎片化才是信创的真难题 - Community - Deepin Technology](https://bbs.deepin.org.cn/phone/en/post/302048)
11. [测试匠谈 | 微信 H5 兼容性测试理论和实践经验 - 优测](https://utest.21kunpeng.com/home/topic/wxchatH5?hl=zh-CN)
12. [为何外壳浏览器内核多止步在Chromium32 | ZOL无线资讯](https://appnews.zol.com.cn/453/4535875.html)
13. [百度 APP 内置浏览器不支持 AVIF 图片格式 - 站长帮](https://www.zhanzhangb.cn/blog/baidu-app-not-avif.html)
14. [浏览内核 M142 升级的 AI 提效实践导读 浏览内核从 M97 升到 M142，跨 45 个大版本，官方代码改动数千 - 掘金](https://juejin.cn/post/7717174690699051018)

### GitHub仓库推荐

1. [JonaNorman/WebViewUpgrade | Android免安装升级WebView内核](https://github.com/JonaNorman/WebViewUpgrade)
2. [JonaNorman/WebViewPackage | 收集和归档各厂商 Android WebView APK](https://github.com/JonaNorman/WebViewPackage)
3. [zoulin3/force_system_webview | 强制 Android 应用使用系统 WebView](https://github.com/zoulin3/force_system_webview)
4. [entr0pia/trichromelibrary-squoosh | 移除过时的 TrichromeLibrary](https://github.com/entr0pia/trichromelibrary-squoosh)
5. [dust-yu/sample_webview_android](https://github.com/dust-yu/sample_webview_android)
6. [daybreak1929/ViaBrowserCollection | Via浏览器收藏合集](https://github.com/daybreak1929/ViaBrowserCollection)
7. [tuyafeng/Via | Via浏览器](https://github.com/tuyafeng/Via)
8. [dlgt7/TVbox-interface](https://github.com/dlgt7/TVbox-interface)

### Gitee仓库推荐

1. [半梦半醒/Via浏览器收藏合集](https://gitee.com/daybreak166/ViaBrowserCollection)
2. [Ken/Android-WebView](https://gitee.com/akenclub/android-web-view)

### 公开数据来源（但不是本项目数据唯一来源）

1. [Chromium Dash - Schedule](https://chromiumdash.appspot.com/schedule)
2. [Microsoft Edge release notes for Stable Channel | Microsoft Learn](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnote-stable-channel)
3. [Firefox Release Calendar](https://whattrainisitnow.com/calendar/)
4. [Supported browsers | Baseline](https://web-platform-dx.github.io/supported-browsers/?target=widelyAvailable)
5. [ArkWeb简介-指南与API参考-指南-应用框架-ArkWeb（方舟Web）-ArkWeb简介 - 华为HarmonyOS开发者](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/web-component-overview)
6. [小程序交流专区 | 微信开放社区](https://developers.weixin.qq.com/community/develop/mixflow)
7. [运行环境 - 微信开放文档 / 小程序-开发-指南 / 小程序运行时](https://developers.weixin.qq.com/miniprogram/dev/framework/runtime/env.html)
8. [关于腾讯浏览服务-官网文档中心 - 腾讯浏览服务](https://x5.tencent.com/docs.html#AboutTBS)
9. [U4 Platform Status](https://developers.uc.cn/features/features.html)
10. [DCloud - 数字天堂官网](https://www.dcloud.io/)
