背景：随着Chrome&Webview 139不再支持Android 8/9，两者不再提供单体apk形式，仅提供本体（其中Webview是apk，Chrome是apks）+Trichrome apk形式，为手动更新带来了极大不便。且根据[Chromium Dash](https://chromiumdash.appspot.com/schedule)的推送百分比，Webview与Chrome通常不是同步更新的，这导致Trichrome经常不能节省任何存储空间。我的观点是支持Trichrome Library废弃

Webview
- Canary：146.0.7666.0(2026/2/3)彻底废弃
- Dev：143.0.7457.3(2025/10/10)出现独立包，146.0.7647.8(2026/1/23)彻底废弃
- Beta：142.0.7444.48(2025/10/23)出现独立包，145.0.7632.26(2026/1/29)彻底废弃
- Stable：144.0.7559.132(2026/2/10)彻底废弃

Chrome
- Canary：148.0.7729.0(2026/3/12)彻底废弃
- Dev：148.0.7766.0(2026/4/3)出现arm指令集独立包，149.0.7779.2(2026/4/10)出现x86指令集独立包，152.0.7940.2(2026/7/10)彻底废弃
- Beta：149.0.7827.13(2026/5/14)出现独立包，151.0.7922.18(2026/7/10)彻底废弃
- Stable：151.0.7922.47(2026/7/24)出现独立包，151.0.7922.173(2026/8/30)彻底废弃

解释
- 彻底废弃：仅存在不依赖Trichrome的包
- 出现独立包：既存在不依赖Trichrome的包，也存在依赖Trichrome的包

---

GitHub仓库推荐：

[entr0pia/trichromelibrary-squoosh | 移除过时的 TrichromeLibrary](https://github.com/entr0pia/trichromelibrary-squoosh)
