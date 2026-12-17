### 关于 Android 的系统 Webview

1. 对于预装 Google Webview 的手机，**务必**实现通过应用商店高频更新（至少1个月更新2次）。
2. HONOR（荣耀终端股份有限公司）需要停止在低端手机（尤其是 Play 系列、畅玩系列）预装 Hihonor Webview，将 Google Webview 预装在**所有**新款手机上（包括不预装 GMS 的手机）。
3. Huawei（华为终端有限公司）需要做到废除 Huawei Trichrome Library，将 Huawei Webview 恢复为单一`.apk`结构。
4. Huawei（华为终端有限公司）需要保证对所有**底层基于 Android 8.0及以上** 的 **EMUI、HarmonyOS 2-4** 华为设备推送基于 Chromium 132 的 Huawei Webview；对所有**底层基于 Android 10 及以上**的 **EMUI、HarmonyOS 2-4** 华为设备推送基于 Chromium 144 的 Huawei Webview。
5. Huawei（华为终端有限公司）需要保证 **HarmonyOS 5 及以上**的华为设备的卓易通（Android 兼容层）的 Huawei Webview 的 Chromium 版本严格对齐（基于 OpenHarmony 的）宿主机的 ArkWeb 的 Chromium 版本。

### 关于“动态加载内核”

1. 对于腾讯X5内核，应保证：QQ浏览器、QQ、搜狗极速浏览器 及使用X5内核的其它app的内核更新节奏应当**相同**（QQ浏览器 的**测试版**可以豁免）
2. 对于微信XWeb内核，应保证：微信、企业微信 及使用XWeb内核的其它app的内核更新节奏应当**相同**（微信 的**开发版 XWeb** 可以豁免）
3. 对于阿里U4内核，应保证：夸克、UC浏览器 及使用U4内核的其它app的内核更新节奏应当**相同**（夸克 的**测试版**可以豁免）
4. 对于抖音TTWebview内核，应保证：抖音、抖音极速版 及使用TTWebview内核的其它app的内核更新节奏应当**相同**（抖音 的**测试版**可以豁免）

### 关于“apk 内置浏览器内核”

1. 360极速浏览器、360浏览器的内核更新节奏应当**相同**
