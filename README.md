# BlueBack

**Windows 11 x64 · 0.5.1 Beta · 简体中文 / English**

戴着耳机走远后，BlueBack 可以在你回来时尝试重新连接。也可以用快捷键在几副耳机间切换。

BlueBack retries the connection when your Bluetooth headphones go out of range. You can also switch between selected devices with a keyboard shortcut.

**[下载便携版 · Download BlueBack 0.5.1 (ZIP)](https://raw.githubusercontent.com/Yukaisland/BlueBack/main/BlueBack-0.5.1-win-x64.zip)**  
[中文使用说明](#中文使用说明) · [English guide](#english-guide)

## 中文使用说明

1. 完整解压上方 ZIP 到可写的本地文件夹，运行 `BlueBack.exe`。从旧版升级时，先从托盘退出旧版，保留原文件夹。
2. 先在 Windows 中配对耳机并确认能播放。按 **F5** 刷新，打开目标设备右侧开关，点 **开始回连**。建议先用 30 秒间隔。
3. 打开主窗口时，耳机图标会留在系统托盘。左键点击图标可呼出窗口，右键可完全退出。选 **立即收至托盘** 可以隐藏主窗口。默认点 × 会退出，可改为收至托盘。完全退出后需重新选择设备并开启回连。便携版不会添加登录启动项。

| 操作 | 效果 |
| --- | --- |
| 点击设备旁的 **切换** | 将已连接设备设为 Windows 默认播放输出。设备离线时只提示无法切换。 |
| **Ctrl + Alt + S** | 轮换已选设备，可能尝试连接离线设备。暂停回连时仍可使用。 |
| **Ctrl + Alt + B** | 呼出主窗口。两组快捷键都能在窗口底部修改或停用。 |

### 接收后续更新

**0.5.1 全新解压后默认每天从 GitHub 检查更新，无需填写地址。** 在 **关于与更新 → 版本与更新** 可关闭 **每天自动检查**，也可以点 **恢复默认 → 保存** 重新使用 GitHub。升级时会保留已保存的自定义地址和关闭选项。

**从 0.5.0 升级**　已配置下方地址的用户可直接点 **检查更新**。如果更新源为空，请先在 **更新源** 粘贴下方地址并保存，或直接下载上方 ZIP。

```text
https://raw.githubusercontent.com/Yukaisland/BlueBack/main/latest.json
```

看到新版提示后，点 **下载新版** 才会下载、校验并解压到独立文件夹。点 **打开文件夹**，从托盘退出旧版，再运行新的 `BlueBack.exe`。语言、快捷键和关闭偏好会随新版保留。

### 测试注意事项

- 本版面向经典蓝牙播放设备。回连效果取决于耳机和驱动。已有蓝牙播放设备在线时，自动重试会等待。纯 LE Audio 设备和专用 USB 接收器暂不在测试范围内。
- 断开或切换时声音可能转到外放，请先暂停播放并调低音量。使用手机或开会前可暂停回连。
- 此测试版未签名。如安全策略阻止运行，请保留防护并停止操作。
- **关于与更新 → 意见反馈** 可以复制或导出反馈。建议记录耳机型号、回来后等待的时间及实际出声设备。程序不会自动提交反馈。分享前请移除个人信息及设备地址。

## English guide

1. Extract the ZIP to a writable local folder and run `BlueBack.exe`. Choose **EN** in the title bar. If upgrading, quit the old app from the tray and keep its folder.
2. Pair your headphones in Windows and check playback. Press **F5**, select your headphones and choose **Start reconnect**. Try the 30-second interval first.
3. The tray icon stays available while the window is open. Click it to show the window or right-click to quit. Choose **Hide to tray** to hide the window. The close button quits by default. You can change this in the main window. After a full exit, select your devices and start reconnect again. This portable build does not add a login item.

| Action | Result |
| --- | --- |
| **Switch** beside a device | Sets a connected device as the Windows default output. An offline device shows a warning without a connection attempt. |
| **Ctrl + Alt + S** | Cycles through selected devices and may try to connect an offline one, even while automatic reconnect is paused. |
| **Ctrl + Alt + B** | Shows the app. Both shortcuts can be changed or disabled in the main window. |

### Get future updates

**Fresh copies of 0.5.1 check GitHub daily by default.** Open **About & updates** to turn off **Check daily**. To return from a custom or blank source, choose **Restore default** and **Save**. The updater preserves your saved source and daily check preference.

**Upgrading from 0.5.0** — Choose **Check now** if you already use the address below. Otherwise, paste it into **Update source** and choose **Save**, or download the ZIP above.

```text
https://raw.githubusercontent.com/Yukaisland/BlueBack/main/latest.json
```

Choose **Download** to verify and extract a new build into a separate folder. Choose **Open folder**, quit the old app from the tray and run the new `BlueBack.exe`. Your language, shortcuts and close preference carry over.

### Testing notes

- This beta targets Bluetooth Classic audio. Reconnection depends on your headset and driver. Retries wait while a Bluetooth playback device is online. LE Audio-only devices and dedicated USB receivers are outside this test.
- Pause playback and lower the volume before testing. Sound may move to the speakers. Pause reconnect before calls or when using your phone.
- This beta is unsigned. If Windows or your organization blocks it, stop and leave security protections on.
- In **About & updates → Feedback**, copy or export your notes. Include the headset model, time to reconnect and where audio played. Feedback is shared manually. Remove personal details and hardware addresses before sharing.

### ZIP 校验值 · SHA-256

```text
447E86174F8DD72CEB33A6FD3A01534B5416320616EF49186FD47884B70D0A97
```

[上一版 · Previous build 0.5.0 (ZIP)](https://raw.githubusercontent.com/Yukaisland/BlueBack/main/BlueBack-0.5.0-win-x64.zip)
