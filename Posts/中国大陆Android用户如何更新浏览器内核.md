# 浏览器选择

<img src="../Media/Microsoft-Edge.svg" alt="Microsoft Edge" width="100">

推荐使用 Microsoft Edge，在中国大陆 Android 应用商店、[Google Play](https://play.google.com/store/apps/details?id=com.microsoft.emmx) 均可下载

备用下载链接：

- [微软中国 Azure 直链](https://edgemobiledownload.chinacloudsites.cn/EdgeDownloader)
- [小米应用商店](https://m.app.mi.com/details?id=com.microsoft.emmx)
- [联想应用商店](https://3g.lenovomm.com/redsea/com.microsoft.emmx)
- [应用宝](https://a.app.qq.com/o/simple.jsp?pkgname=com.microsoft.emmx)
- [豌豆荚](https://m.wandoujia.com/apps/7672441)

# 系统Webview更新

<table>
  <tr>
    <td align="center"><img src="../Media/Android%20System%20WebView.png" width="50" alt="Android System Webview"></td>
    <td align="center"><img src="../Media/HuaweiWebview.png" width="50" alt="Huawei Webview"></td>
  </tr>
  <tr>
    <td align="center"><sup>Google Webview</sup></td>
    <td align="center"><sup>Huawei Webview</sup></td>
  </tr>
</table>

以下建议有一定动手能力的用户采用。

## 如何确定你的手机是哪种 Webview？

配置开发者选项教程：[全球站](https://developer.android.com/studio/debug/dev-options?hl=zh-cn) [CN站](https://developer.android.google.cn/studio/debug/dev-options?hl=zh-cn)

现在的大多数中国大陆 Android 手机支持 Google Webview；华为（非鸿蒙5+）手机可能只有“Huawei Webview”；如果是部分荣耀低端机型，只有“Hihonor Webview”，我的教程也救不了你😅

1. 在“开发者选项”中点击“WebView 实现”。
2. 安装 <img src="https://github.com/LibChecker/tgbot/blob/37ec2548775dc7c4ae4545fea44b8b4e9e21ec48/packages/apk-webui/src/assets/icon_round.svg" alt="LibChecker" width="16" /> [LibChecker](https://github.com/LibChecker/LibChecker)，确保打开“显示系统应用”，搜索“Webview”。在搜索到的 app 中对照以下的 app 包名。
3. 使用 adb，输入以下命令，获取当前系统 Webview 信息（Android 7.0 及以上）：
```
adb shell dumpsys webviewupdate
```

<sub>系统 Webview - 包名对照表</sub>

| 包名 | 对应 Webview |
| --- | --- |
| `com.google.android.webview` | Google&nbsp;Webview |
| `com.huawei.webview` | Huawei&nbsp;Webview |
| `com.amazon.webview.chromium` | Amazon&nbsp;Webview |
| `com.android.webview` | AOSP&nbsp;Webview |
| `com.hihonor.webview` | Hihonor&nbsp;Webview |

## Google Webview（Android 10+）

> [!NOTE]
> 
> 在 2026 年，Google Webview 及 Android Chrome [陆续放弃了 Trichrome Library 架构](./Trichrome%20Library废弃历史概况.md)。因此，本教程的 Google Webview 部分不会再涉及 Trichrome Library。

### 优先级流程图

![Google Webview](../Media/google-webview.svg)

### Google Play

> [!IMPORTANT]
>
> 大约在 2025 年 7 月开始，较新版本的 Android 手机的 Android System Webview 更新入口被归类进“Google 设置 > 系统服务”，且在 Google Play 的搜索框搜索“Android System Webview”不再能找到对应结果。如果你是国行小米、荣耀手机的用户（“Google 设置”入口被隐藏），可以参考 [CN-Android-GMS.md](https://github.com/n7n8/n7n8/blob/main/CN-Android-GMS.md)。

Play 商店链接↓

[<img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" width="323" height="125" />](https://play.google.com/store/apps/details?id=com.google.android.webview)

### apk 直接安装

对于 **支持 Google Webview 的** vivo（含 iQOO）、OPPO（含 一加、Realme）、荣耀、三星、联想（含 摩托罗拉）、中兴（含 红魔、努比亚）手机用户，直接安装下载好的 Android System Webview apk 即可

新版 Google Webview 的 apk 下载链接：

- [APKMirror](https://www.apkmirror.com/apk/google-inc/android-system-webview)
- [Uptodown](https://android-system-webview.en.uptodown.com/android)
- [APKPure](https://apkpure.com/android-system-webview-app/com.google.android.webview/amp)
- [当快软件园](https://www.downkuai.com/android/167450.html)

### MIUI/HyperOS 特殊处理

> [!IMPORTANT]
> 
> 需要在“开发者设置”中打开 `USB 调试`，并且打开 `USB调试（安全设置）`、`USB安装`

如果你是 **不方便使用 Google Play** 的小米手机用户，建议使用 PC adb 安装或 Shizuku + InstallerX Revived 的组合。因为在 HyperOS 上更新或安装系统应用时，系统[要求“安装者”必须也是系统应用](https://wxxsfxyzm.github.io/InstallerX-Revived-Website/zh/guide/quick-start.html)，导致应用包管理组件（`com.miui.packageinstaller`）不能直接更新系统应用

#### PC adb 安装

Android SDK Platform-Tools 下载链接：
   
- [Windows](https://dl.google.com/android/repository/platform-tools-latest-windows.zip)
- [Linux](https://dl.google.com/android/repository/platform-tools-latest-linux.zip)
- [Mac](https://dl.google.com/android/repository/platform-tools-latest-darwin.zip)

adb安装命令（如果使用 PowerShell，或 Linux、Mac 的终端，所有 `adb` 都要替换成 `./adb`）：
   
```
adb install <APK文件路径>
```
   
#### Shizuku-Next + InstallerX Revived 组合

> [!IMPORTANT]
>
> 🛑 [RikkaApps/Shizuku](https://github.com/RikkaApps/Shizuku)已经停更，且[在Android 17+出现兼容问题](https://github.com/bugragungoz/shizuqu/blob/main/docs/ANDROID17.md)，需要及时切换至 Fork 版！！！参见 [Shizuku-Configuration](https://github.com/n7n8/n7n8/blob/main/Shizuku-fork.md)

<img src="https://github.com/rushiranpise/Shizuku-Next/blob/master/docs/logo.png" alt="Shizuku-Next" width="16" /> rushiranpise/Shizuku-Next 下载链接：

- [GitHub](https://github.com/rushiranpise/Shizuku-Next)
- [中国移动云盘（需登录且开启“电脑模式”）](https://yun.139.com/shareweb/#/w/i/2zZhqC8zo4Tdz)
   - 版本号：14.0.47-next (2329)

<img src="https://wxxsfxyzm.github.io/InstallerX-Revived-Website/ic_launcher.svg" alt="InstallerX Revived" width="16" /> InstallerX Revived 下载链接：

- [GitHub](https://github.com/wxxsfxyzm/InstallerX-Revived)
- [Telegram](https://t.me/installerx_revived)
   - Username: installerx_revived
- [中国移动云盘（需登录且开启“电脑模式”）](https://yun.139.com/shareweb/#/w/i/2zZhqC8zo9Scm)
   - 版本号：26.09 (1553)

对于小米手机用户，InstallerX Revived的Shizuku权限设置好后，建议在文件管理app中，长按apk文件，点击“分享-InstallerX Revived”进行安装

## Google Webview（Android 5-9）

浏览器内核版本：

| Android | API | Webview | APKMirror |
| --- | --- | --- | --- |
| 5.0-5.1 | 21-22 | 95 | [链接](https://www.apkmirror.com/apk/google-inc/android-system-webview/android-system-webview-95-0-4638-74-release/android-system-webview-95-0-4638-74-8-android-apk-download/) |
| 6.0 | 23 | 106 | [链接](https://www.apkmirror.com/apk/google-inc/android-system-webview/android-system-webview-106-0-5249-126-release/android-system-webview-106-0-5249-126-2-android-apk-download/) |
| 7.0-7.1 | 24-25 | 119 | [链接](https://www.apkmirror.com/apk/google-inc/android-system-webview/android-system-webview-119-0-6045-194-release/android-system-webview-119-0-6045-194-7-android-apk-download/) |
| 8.0-9 | 26-28 | 138 | [链接](https://www.apkmirror.com/apk/google-inc/android-system-webview/android-system-webview-138-0-7204-181-release/android-system-webview-138-0-7204-181-5-android-apk-download/) |

备用下载链接（中国移动云盘需登录且开启“电脑模式”）：

- [GitHub](https://github.com/n7n8/ah-browser-fragmentation/releases/tag/Google)
- [中国移动云盘](https://yun.139.com/shareweb/#/w/i/2zZhr8aQ6nabm)

## Huawei Webview（Android 8+）

> [!NOTE]
> 
> 适用范围：不内置 GMS 框架、搭载 EMUI 或 HarmonyOS 2/3/4 的华为手机
>
> HarmonyOS 5+ 的卓易通容器无法更新 Huawei Webview；HarmonyOS 2/3/4 的华为应用市场可能会自动更新 Huawei Webview 至 132 版本，如果安装的是 132 版本，则无需额外操作

apk 版本：`132.0.6.309 (25023)`

浏览器内核版本：Chromium 132

下载链接：
- [GitHub](https://github.com/n7n8/ah-browser-fragmentation/releases/tag/Huawei(EMUI))
- [Telegram](https://t.me/kkdx10/47)
   - Username: kkdx10
- [中国移动云盘（需登录且开启“电脑模式”）](https://yun.139.com/shareweb/#/w/i/2zZhqZa9bPn14)

### 排查 Huawei Trichrome Library 的步骤（历史遗留）

> [!WARNING]
> 
> versionCode 为 `25011`、`25023` 的 `com.huawei.triwebviewlib` 由于 **共享库版本号** 完全相同 (`170004310`)，导致多个 Chromium 132 内核的 Huawei Trichrome Library 无法共存
>
> 现在已经存在不依赖 Huawei Trichrome Library 的 132 版本 Huawei Webview，版本号为 `132.0.6.309 (25023)`

1. 获得 Huawei Webview 的版本

   ```
   adb shell pm dump com.huawei.webview | grep version
   ```

2. 获得 Trichrome Library 的版本

   ```
   adb shell dumpsys package | grep name:com
   ```

3. 卸载旧版 Huawei Trichrome Library

   以 `com.huawei.triwebviewlib_170004310` 为例：

   ```
   adb shell pm uninstall com.huawei.triwebviewlib_170004310
   ```

4. ~~在文件管理器安装新版 Huawei Trichrome Library~~

## Huawei Webview（Android 5-7）

浏览器内核版本（表格内 WebView 版本号可点击，且均为 APKMirror 链接）：

| Android | API | Webview | Chromium |
| --- | --- | --- | --- |
| 5.0-5.1 | 21-22 | [12](https://www.apkmirror.com/apk/huawei/huawei-webview-2/huawei-webview-2-12-1-2-322-release/huawei-webview-12-1-2-322-android-apk-download/) | 92 |
| 6.0 | 23 | [14](https://www.apkmirror.com/apk/huawei/huawei-webview-2/huawei-webview-2-14-0-2-309-release/huawei-webview-14-0-2-309-android-apk-download/) | 99 |
| 7.0-7.1 | 24-25 | [15/114](https://www.apkmirror.com/apk/huawei/huawei-webview-2/huawei-webview-114-0-4-327-release/huawei-webview-114-0-4-327-android-apk-download/) | 114 |

Huawei Webview 114 备用下载链接：

- [APKMirror](https://www.apkmirror.com/apk/huawei/huawei-webview-2/huawei-webview-114-0-4-327-release/)
- [GitHub](https://github.com/JonaNorman/WebViewPackage#-huawei-webview)
   - 仓库：JonaNorman/WebViewPackage

## Hihonor Webview

> [!NOTE]
> 
> 适用范围：不内置 GMS 框架的（非华为子品牌）荣耀手机，如：畅玩、Play 系列

浏览器内核版本：Chromium 116

下载链接：[GitHub](https://github.com/n7n8/ah-browser-fragmentation/releases/tag/Honor)

## Amazon Webview

> [!NOTE]
> 
> 适用范围：使用 Fire OS 的 Amazon 设备

下载链接：

- [APKMirror](https://www.apkmirror.com/apk/amazon-mobile-llc/amazon-system-webview/)
- [Uptodown](https://amazon-system-webview.en.uptodown.com/android)
- [GitHub](https://github.com/JonaNorman/WebViewPackage#-amazon-webview)
   - 仓库：JonaNorman/WebViewPackage

## AOSP Webview（部分）

### LineageOS Webview 下载链接

- [APKMirror](https://www.apkmirror.com/apk/lineageos/android-system-webview-2/)
- [Huang1111网盘（版本较旧，适合旧系统）](https://pan.huang1111.cn/s/O7VyHL?path=%2Fcom.android.webview)

### Root权限升级方式（适用于部分电视盒子）

> [!WARNING]
> 
> 若设备未 Root，无法完成 `/product` 目录挂载和替换操作。
> 
> 建议优先使用 LineageOS 版 WebView，兼容性好，无需修改系统框架。

1. 连接设备

   ADB 命令打开
   ```
   adb connect 盒子IP
   ```
   
2. 查看当前 WebView 版本

   方法一：安装 [Via 浏览器](https://viayoo.com/zh-cn/docs/get-via.html) 打开 User-Agent 检测网址
   
   方法二：ADB 命令打开检测网页

   ```
   adb shell am start -a android.intent.action.VIEW -d https://ie.icoa.cn/
   ```

   方法三：ADB 命令检查 Webview 版本

   ```
   adb shell pm dump com.android.webview | grep version
   ```
   
3. 备份原 WebView

   ```
   adb shell pm path com.android.webview
   ```
   
   ```
   adb pull /product/app/webview/webview.apk C:\Users\你的用户名\Downloads
   ```
   
4. 获取写入权限

   ```
   adb shell
   ```
   
   ```
   su
   ```
   
   ```
   mount -o remount,rw,seclabel,relatime /dev/block/dm-1 /product
   ```
   
5. 删除旧版本

   ```
   adb shell rm -rf /product/app/webview/webview.apk
   ```
   
6. 安装新版本
    
   将新版 WebView（如 webview_106.0.5259.72.apk）放入 U 盘
   
   使用文件管理器或 ADB 安装：
   
   ```
   adb install webview_106.0.5259.72.apk
   ```
   
7. 重启设备

   ```
   adb reboot
   ```
   
- ✅ 验证是否成功
   
  重启后再次访问检测网址，确认 WebView 版本已更新。
  
  或使用以下 ADB 命令：

  ```
  adb shell pm dump com.android.webview | grep version
  ```

教程来源：[TVbox-interface/WebView 手动升级教程.md](https://github.com/dlgt7/TVbox-interface/blob/main/WebView%20%E6%89%8B%E5%8A%A8%E5%8D%87%E7%BA%A7%E6%95%99%E7%A8%8B.md) 

## 检测网站列表

- <https://httpbin.org/headers>
- <https://check.retiehe.com>
- <https://ie.icoa.cn>
- <https://liulanmi.com/labs/core.html>

## 💡后话

<details>
   <summary>
      详细展开
   </summary>
   
   （以下写于2026-11-11）
   
   假设某台手机只能升级到Android 13。
   
   如果只随OTA升级系统Webview：Chromium停在101~103左右；

   如果随应用商店（无论是不是Google Play）升级系统Webview：现在已经可以升级至Chromium 156左右。
   
   浏览器内核版本已经相差几年。

   因此，可以见到运行Android 11-13的旧手机，用骁龙865处理器，现在也够用，但是预装的Webview可能还是两位数的，有部分现代网页兼容不了，而更新系统Webview后就不会这样。这就是我做这个教程的意义。

</details>
