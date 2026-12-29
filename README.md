# BlueBack

**Windows 11 x64 · 0.6.1 Beta · 简体中文 / English**

戴耳机走远后，BlueBack 会按你设置的顺序尝试回连。也可以用快捷键切换耳机。

BlueBack retries connections to your Bluetooth headphones in your preferred order. Switch between devices with a shortcut.

**[下载便携版 · Download BlueBack 0.6.1 (ZIP)](https://raw.githubusercontent.com/Yukaisland/BlueBack/main/BlueBack-0.6.1-win-x64.zip)**

[中文使用说明](#中文使用说明) · [English guide](#english-guide)

## 中文使用说明

完整解压到可写的本地文件夹，运行 `BlueBack.exe`。先在 Windows 中配对耳机并确认能播放。首次使用时，按 **F5** 刷新并勾选耳机，点 **开始回连**。建议先用 30 秒间隔。之后重开会恢复所选设备、重试间隔、设备图标、回连开关和定时暂停状态。

### 0.6.1 的设置

- **关闭窗口时**　已移至「设置」，可选择「直接退出」或「收至托盘」。设备页移除了「立即收至托盘」按钮，给设备列表留出更多空间。

- **登录时自动启动**　按需开启。程序为当前 Windows 用户创建一个登录快捷方式，登录后在托盘运行。如发现可识别的旧版入口，会先备份再切换到当前版本。关闭时备份并移除本版入口。请保留程序文件夹。
- **回连优先级**　默认先试最近使用的设备。选择「按列表顺序」可从第一台开始。拖动名称或用上下箭头调整顺序。已有蓝牙播放设备在线时，自动重试会等待。
- **快捷键只切换已连接设备**　默认关闭，延续原有轮换方式。开启后快捷键和托盘轮换都会跳过离线设备。直接点击离线设备旁的「切换」始终只提示无法切换。
- **定时暂停回连**　在设置页或托盘菜单选择 15 分钟、30 分钟或 1 小时。可提前恢复。普通暂停会一直保持到手动开启。暂停期间仍能手动切换。

### 常用操作

- **Ctrl + Alt + S** 轮换已选设备。默认可能请求连接离线设备。**Ctrl + Alt + B** 打开窗口。两组快捷键均可在设备页更改或停用。
- 切换会改变 Windows 默认播放输出。断开或切换时声音可能转到外放。使用手机或开会前建议暂停回连。
- 左键点击托盘图标打开窗口。点 × 或按 Alt+F4 会执行「设置 → 关闭窗口时」中的选择。新用户默认直接退出。右键托盘菜单可完全退出。
- 每天自动检查 GitHub，也可以在「关于与更新」中手动检查或停用。发现新版后点「下载新版」才会下载、校验并解压到独立文件夹。打开文件夹，从托盘退出旧版，再运行新版。启用过登录启动的用户，请在新版设置中确认启动入口已指向新版。
- 0.5.1 的便携版没有保存设备勾选。第一次升级请重新选择。0.6.0 起，使用内置下载功能可将已保存的回连设置带到新版。若更新源为空，可在「关于与更新」中恢复默认并保存。
- 配置保存在程序旁，仅在本机使用。分享时只发原始 ZIP。重新配对后如果设备标识改变，请从设置移除失效项并重新勾选。可在「意见反馈」复制或导出说明，不会自动上传。

适用于 Windows 11 x64 的经典蓝牙播放设备。自动回连取决于耳机和驱动，不保证特定时间内恢复。纯 LE Audio 和专用 USB 接收器暂不在测试范围内。此测试版未签名，若安全策略阻止运行，请保留防护并停止操作。

## English guide

Extract the ZIP to a writable local folder and start `BlueBack.exe`. Choose **EN** in the title bar. Pair your headphones in Windows and confirm they can play audio. Press **F5**, select devices and choose **Start reconnect**. Try a 30-second interval. BlueBack remembers your selection, retry interval, icons, reconnect state and pause deadline.

### Settings in 0.6.1

- **When closing** has moved to Settings. Choose **Quit app** or **Hide to tray**. The Devices page now has more space for the device list.

- **Start at sign-in** creates a tray shortcut for this Windows account. Enabling it backs up and replaces a recognized older shortcut. Turning it off backs up and removes the current shortcut. Keep the app folder in place.
- **Reconnect priority** defaults to the last device used. Choose **In list order** to start at the top. Drag a name or use the arrows. Automatic retries wait while any Bluetooth playback device is online.
- **Switch only between connected devices** makes the shortcut and tray skip offline devices. It is off by default. Clicking **Switch** beside an offline device always shows a warning without requesting a connection.
- **Pause reconnect** for 15, 30 or 60 minutes in Settings or the tray. Resume early if needed. A regular pause lasts until you restart reconnect manually. Manual switching still works while paused.

### Everyday use

- **Ctrl + Alt + S** cycles through selected devices and may try to connect them by default. **Ctrl + Alt + B** opens the window. Edit or disable either shortcut on the Devices page.
- Switching changes the Windows default playback device. Sound may move to speakers. Pause reconnect before using your phone or joining a call.
- Click the tray icon to open the window. The × button and Alt+F4 follow **Settings → When closing**. New users start with **Quit app**. Right-click the tray icon to quit.
- Check GitHub automatically once a day or choose **Check now** under **About & updates**. You can turn off daily checks. Choose **Download** to verify and extract the update into a new folder. Open the folder, quit the old version, then start the new one. If you start at sign-in, check the switch in the new version.
- Select devices once after upgrading from the portable 0.5.1 build. Starting in 0.6.0, the in-app downloader copies saved reconnect preferences. If your update source is blank, restore the default and save.
- Preferences stay in your app folder. Share only the original ZIP. If re-pairing changes an identifier, remove the missing entry and select the device again. Feedback can be copied or exported and is never sent automatically.

Windows 11 x64 with Bluetooth Classic audio. Timing and compatibility depend on the headset and driver. LE Audio-only devices and dedicated USB receivers are outside the current test scope. This beta is unsigned. Keep your protections enabled and stop if a security policy blocks it.

## 更新地址与校验 · Update source and checksum

```text
https://raw.githubusercontent.com/Yukaisland/BlueBack/main/latest.json
```

ZIP SHA-256

```text
14F9B0A4B335316F8FE50DE7755BD21349151D64ECC5BD612BD3308E938288D7
```

[0.6.0 ZIP](https://raw.githubusercontent.com/Yukaisland/BlueBack/main/BlueBack-0.6.0-win-x64.zip) · [0.5.1 ZIP](https://raw.githubusercontent.com/Yukaisland/BlueBack/main/BlueBack-0.5.1-win-x64.zip) · [0.5.0 ZIP](https://raw.githubusercontent.com/Yukaisland/BlueBack/main/BlueBack-0.5.0-win-x64.zip)
