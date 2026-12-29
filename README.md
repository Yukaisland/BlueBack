# BlueBack

**Windows 11 x64 · 0.7.0 Beta · 简体中文 / English**

耳机回到蓝牙范围后，BlueBack 会按你设定的顺序尝试回连。按一个快捷键就能切换耳机。

BlueBack tries to reconnect your headphones when they come back into range. Use a shortcut to switch between devices.

**[下载便携版 · Download BlueBack 0.7.0 (ZIP)](https://raw.githubusercontent.com/Yukaisland/BlueBack/main/BlueBack-0.7.0-win-x64.zip)**

[中文使用说明](#中文使用说明) · [English guide](#english-guide)

## 中文使用说明

### 从 0.6.1 升级，只需首次操作

1. 点 **下载新版**，完成后点 **打开文件夹**。保留这个文件夹窗口。
2. 右键单击托盘图标，选择 **退出 BlueBack**。
3. 在刚才打开的文件夹中运行一次 `BlueBack.exe`。若出现替换提示，核对原程序位置并确认。以后继续用原来的快捷方式。

**没有提示、路径不对或有多个副本？** 退出所有 BlueBack 实例，通过常用快捷方式找到程序目录并备份。把新版 `BlueBack.exe` 复制进去，只替换同名程序，保留设置文件。更早的版本也可这样手动升级。请勿把 `Updates` 下的下载副本当作日常启动入口。

### 0.7.0 起，更新后直接使用新版

在 **关于与更新** 点 **检查更新**。发现新版后，点 **更新并重启**。BlueBack 会下载并校验新版，在原目录替换程序，然后重新打开。原有设置和快捷方式继续有效。如果更新失败，程序会尝试保留或恢复原版。以前下载的副本和 ZIP 不会自动删除。

**每天自动检查更新** 只检查版本。你可以关闭此选项，随时手动检查。下载和重启由你决定。

### 首次使用

完整解压到可写的本地文件夹，运行 `BlueBack.exe`。在 Windows 中配对耳机并确认能播放，按 **F5** 刷新设备，勾选耳机，点 **开始回连**。建议先试 30 秒间隔。

- **Ctrl + Alt + S** 轮换已选耳机，**Ctrl + Alt + B** 打开窗口。两组快捷键均可更改或停用。
- 在 **设置** 中可以调整回连顺序、定时暂停、登录启动和关闭窗口的行为。若要跳过离线耳机，开启 **快捷键只切换已连接设备**。
- 切换会改变 Windows 默认播放设备，声音可能转到外放。开会前可从托盘暂停回连。
- 配置保存在程序旁。分享时只发原始 ZIP。更多用法见压缩包内的 `使用说明.txt`。

适用于 Windows 11 x64 的经典蓝牙播放设备。回连取决于耳机和驱动。纯 LE Audio 设备和专用 USB 接收器暂未验证。测试版未签名，若安全策略阻止运行，请保留防护并停止操作。

## English guide

### One-time upgrade from 0.6.1

1. Choose **Download** and then **Open folder**. Leave the folder open.
2. Right-click the tray icon and choose **Quit BlueBack**.
3. Run `BlueBack.exe` once from the folder you opened. If prompted, check the original app location and confirm the replacement. Keep using your usual shortcut.

**No prompt, wrong path or multiple copies?** Quit all instances of BlueBack. Use your usual shortcut to locate the app folder and back it up. Copy the new `BlueBack.exe` there, replacing only the executable. Keep your settings files in place. This manual method also works for earlier versions. Avoid using the copy in `Updates` for everyday use.

### Updates from 0.7.0 onward

Open **About & updates** and choose **Check now**. When a new version is available, choose **Update & restart**. BlueBack downloads and verifies the update, replaces the app in its current folder and opens it again. Settings and shortcuts stay in place. If an update fails, BlueBack tries to keep or restore the previous version. Existing downloads and ZIP files stay where they are.

**Check for updates daily** only checks for a new version. You can turn it off and check manually at any time. You choose when to download and restart.

### Get started

Extract the entire ZIP to a writable local folder, launch `BlueBack.exe` and choose **EN**. Pair your headphones in Windows and check that they play audio. Press **F5**, select your headphones and choose **Start reconnect**. Try a 30-second interval.

- **Ctrl + Alt + S** cycles through selected devices. **Ctrl + Alt + B** opens the window. Edit or disable either shortcut on the Devices page.
- In **Settings**, choose the reconnect order, pause reconnect, start at sign-in or change what happens when you close the window. Turn on **Switch only between connected devices** to skip offline devices.
- Switching changes the default playback device in Windows. Sound may move to speakers. Pause reconnect from the tray before a meeting.
- Preferences stay in the app folder. Share only the original ZIP. See `Readme-English.txt` in the ZIP for more details.

BlueBack supports Bluetooth Classic audio on Windows 11 x64. Reconnection depends on your headphones and drivers. LE Audio-only devices and dedicated USB receivers have not been tested. This beta is unsigned. If security policies block it, leave your protections enabled and stop.

## ZIP SHA-256

```text
CAE6D897DD7040D6CACAE062F3341E3FAFDC8270A987615B06BF6638E5130FFE
```

[0.6.1 ZIP](https://raw.githubusercontent.com/Yukaisland/BlueBack/main/BlueBack-0.6.1-win-x64.zip) · [0.6.0 ZIP](https://raw.githubusercontent.com/Yukaisland/BlueBack/main/BlueBack-0.6.0-win-x64.zip) · [0.5.1 ZIP](https://raw.githubusercontent.com/Yukaisland/BlueBack/main/BlueBack-0.5.1-win-x64.zip) · [0.5.0 ZIP](https://raw.githubusercontent.com/Yukaisland/BlueBack/main/BlueBack-0.5.0-win-x64.zip)
