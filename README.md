# BlueBack

**Windows 11 x64 · 0.5.0 Beta · 简体中文 / English**

戴着耳机走远后，BlueBack 可以在你回来时尝试重新连接。也可以用快捷键在几副耳机间切换。

BlueBack retries the connection when your Bluetooth headphones go out of range. You can also switch between selected devices with a keyboard shortcut.

**[下载便携版 · Download BlueBack 0.5.0 (ZIP)](https://raw.githubusercontent.com/Yukaisland/BlueBack/main/BlueBack-0.5.0-win-x64.zip)**  
[中文使用说明](#中文使用说明) · [English guide](#english-guide)

## 中文使用说明

1. 完整解压上方 ZIP 到可写的本地文件夹，运行 `BlueBack.exe`。从旧版升级时，先从托盘退出旧版，保留原文件夹。
2. 先在 Windows 中配对耳机并确认能播放。按 **F5** 刷新，打开目标设备右侧开关，点 **开始回连**。建议先用 30 秒间隔。
3. 选择 **立即收至托盘** 让程序在后台运行。默认点 × 会退出，可改为收至托盘。完全退出后需重新选择设备并开启回连。便携版不会添加登录启动项。

| 操作 | 效果 |
| --- | --- |
| 点击设备旁的 **切换** | 将已连接设备设为 Windows 默认播放输出。设备离线时只提示无法切换。 |
| **Ctrl + Alt + S** | 轮换已选设备，可能尝试连接离线设备。暂停回连时仍可使用。 |
| **Ctrl + Alt + B** | 呼出主窗口。两组快捷键都能在窗口底部修改或停用。 |

### 接收后续更新

打开 **关于与更新 → 版本与更新**，在 **更新源** 粘贴下方整行地址并点 **保存**。

```text
https://raw.githubusercontent.com/Yukaisland/BlueBack/main/latest.json
```

默认没有预填地址。保存后，可点 **检查更新** 或保留 **每天自动检查**。看到新版提示后，点 **下载新版** 才会下载、校验并解压到独立文件夹。点 **打开文件夹**，从托盘退出旧版，再运行新的 `BlueBack.exe`。语言、快捷键和关闭偏好会随新版保留。

### 测试注意事项

- 本版面向经典蓝牙播放设备。回连效果取决于耳机和驱动。已有蓝牙播放设备在线时，自动重试会等待。纯 LE Audio 设备和专用 USB 接收器暂不在测试范围内。
- 断开或切换时声音可能转到外放，请先暂停播放并调低音量。使用手机或开会前可暂停回连。
- 此测试版未签名。如安全策略阻止运行，请保留防护并停止操作。
- **关于与更新 → 意见反馈** 可以复制或导出反馈。建议记录耳机型号、回来后等待的时间及实际出声设备。程序不会自动提交反馈。分享前请移除个人信息及设备地址。

## English guide

1. Extract the ZIP to a writable local folder and run `BlueBack.exe`. Choose **EN** in the title bar. If upgrading, quit the old app from the tray and keep its folder.
2. Pair your headphones in Windows and check playback. Press **F5**, select your headphones and choose **Start reconnect**. Try the 30-second interval first.
3. Choose **Hide to tray** to keep BlueBack running. The close button quits by default. You can change this in the main window. After a full exit, select your devices and start reconnect again. This portable build does not add a login item.

| Action | Result |
| --- | --- |
| **Switch** beside a device | Sets a connected device as the Windows default output. An offline device shows a warning without a connection attempt. |
| **Ctrl + Alt + S** | Cycles through selected devices and may try to connect an offline one, even while automatic reconnect is paused. |
| **Ctrl + Alt + B** | Shows the app. Both shortcuts can be changed or disabled in the main window. |

### Get future updates

Open **About & updates**, paste the following line into **Update source** and choose **Save**.

```text
https://raw.githubusercontent.com/Yukaisland/BlueBack/main/latest.json
```

The source starts blank. Once configured, you can check manually or leave **Check daily** on. Choose **Download** to verify and extract a new build into a separate folder. Choose **Open folder**, quit the old app from the tray and run the new `BlueBack.exe`. Your language, shortcuts and close preference carry over.

### Testing notes

- This beta targets Bluetooth Classic audio. Reconnection depends on your headset and driver. Retries wait while a Bluetooth playback device is online. LE Audio-only devices and dedicated USB receivers are outside this test.
- Pause playback and lower the volume before testing. Sound may move to the speakers. Pause reconnect before calls or when using your phone.
- This beta is unsigned. If Windows or your organization blocks it, stop and leave security protections on.
- In **About & updates → Feedback**, copy or export your notes. Include the headset model, time to reconnect and where audio played. Feedback is shared manually. Remove personal details and hardware addresses before sharing.

### ZIP 校验值 · SHA-256

```text
D5C7AFEC668E6577A7F8C27640CAB1C9C78FC2C72720950E475425D905FC8549
```
