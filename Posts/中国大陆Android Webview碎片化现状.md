### 1. Google Webview

1. 各大国产厂商（小米、vivo、OPPO、荣耀）的新机（荣耀低端机除外）都预装了谷歌官方的Android System Webview。
2. 厂商的 OEM 应用商店都不提供 Android System Webview 的更新。（例外：三星能相对及时的更新系统Webview）
3. 由于“CN-Flag GMS”的限制，即使用户自己折腾并安装了 Google Play 商店，系统仍然不会自动更新Android System Webview。
4. 由于Google的Android系统变动，Google Play 商店现在已经搜索不到 Android System Webview 的应用界面，转移到“Google 设置>系统服务”。
5. 系统设置中的“Google 设置（Activity名称：com.google.android.gms.app.settings.GoogleSettingsIALink）”在这些定制 OEM 系统中可能被故意隐藏（特别点名 HyperOS 隐藏了它），而“Google 设置>系统服务”正是现在手动检查Android System Webview更新的主要入口。

“碎片化现状”结论：对90%以上的用户来说，Webview更新被锁死到不及时（估计每年低于4次）的OTA更新中。这导致新版Google Webview（最新版本，主要是Google Play用户）、次新版Google Webview（落后5-15个版本，主要是依靠OTA升级Webview的新手机）、老版本Webview（落后20个版本以上，存在于老机型、低端机型）同时存在。

### 2. Huawei Webview
EMUI、HarmonyOS 2/3/4 使用Huawei Webview，最高Chromium版本为M132（2026-11仅少量推送），大多数仍在M114。

### 3. Honor Webview
MagicOS初期的荣耀手机、现在的低端荣耀手机（Play、畅玩系列）使用Hihonor Webview，最高Chromium版本为M116 [^1]

### 4. vivo system Webview
搭载OriginOS的vivo手机可能安装了vivo system Webview，与默认的Google Webview并存（vivo system Webview非默认）

---

### 结论

①**对于预装Google WebView的中国大陆Android设备，其WebView版本与Android版本存在强烈的时间正相关性**。[^2]

②虽然新发布的小米/vivo/OPPO/荣耀（荣耀低端机除外）手机均内置Google Webview，但仍有许多存量华为HarmonyOS 4-、荣耀初期手机残存有老Chromium的Huawei Webview、Hihonor Webview，更有无数已停更OTA的手机的Google Webview没有及时更新。

---

### 参见

Magisk 模块推荐：[Unlock CN GMS](https://github.com/fei-ke/unlock-cn-gms)

---

#### Canva 中国版与国际版文档区别，也可以侧面验证这一现象

“Canva可画目前支持的最低WebView版本为99。如果你的设备运行的是Android 12以下版本，升级系统时可能会遇到问题。”

“目前，你无法直接更新安卓WebView版本，只能通过升级安卓系统来更新。“

——[中国版](https://www.canva.cn/help/update-android-webview-version)

"[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview) version 99 or higher."

——[国际版](https://www.canva.com/help/technical-requirements)

<details>
   <summary>
      隐藏内容
   </summary>

但是，**你**作为GitHub访客/用户，真的无法直接更新安卓WebView版本吗？可以试试[这个教程](./%E4%B8%AD%E5%9B%BD%E5%A4%A7%E9%99%86Android%E7%94%A8%E6%88%B7%E5%A6%82%E4%BD%95%E6%9B%B4%E6%96%B0%E6%B5%8F%E8%A7%88%E5%99%A8%E5%86%85%E6%A0%B8.md)！

</details>

[^1]: [用荣耀手机，告别轻量级浏览器 #android webview #hihonor webview](https://club.honor.com/cn/thread-29317614-1-1.html)
[^2]: [Android版本-浏览器内核版本兼容性表.md](../Table/Android版本-浏览器内核版本兼容性表.md)
