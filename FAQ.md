# ❓ 常见问题（FAQ）

> 报错不慌，先翻这页。

## 🚀 启动类

**Q：双击 exe 提示 "Windows App Runtime 缺失" 然后闪退？**
A：说明你用的是「框架依赖版」，需要安装 Windows App SDK 1.8 运行时。请改用 **Releases 里的自包含版 zip**（带 Windows App SDK，免安装），或点弹窗「是」自动下载运行时。

**Q：exe 打开就报 `-1073741189`？**
A：这是 Windows App SDK 运行时的已知兼容问题。用自包含版或其对应版本的运行时即可。

## 📱 ADB / Android

**Q：看不到我的手机设备？**
A：① 手机开 USB 调试；② 数据线连好；③ 确认系统里有 `adb`（没有就装 [Platform Tools](https://developer.android.com/tools/releases/platform-tools) 并配 PATH）；④ 点刷新。

**Q：传大文件夹很慢？**
A：我们已经对文件夹用 tar 流式打包加速。若仍有问题，确认是最新版。

## 💾 MTP / U盘

**Q：U盘识别不到？**
A：检查「设置」里 **MTP(WPD) 开关**是否打开（默认可能关闭以避免系统级崩溃）。打开后重新插拔设备。

## 🔍 搜索

**Q：搜索没结果？**
A：先「创建索引」，只搜已索引的路径。

**Q：索引很慢？**
A：对超大目录正常。可在设置里缩小索引根目录范围。

## 🤔 其他

**Q：日志在哪看？**
A：`%LOCALAPPDATA%\FastTransfer2\logs\`。报 Bug 时请附上相关日志。

**Q：这项目谁维护？**
A：https://github.com/Yichenlemon/FastTransfer ，欢迎提 Issue / PR。

---

*没找到答案？去 [Discussions](https://github.com/Yichenlemon/FastTransfer/discussions) 或提 [Issue](https://github.com/Yichenlemon/FastTransfer/issues)。*