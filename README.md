# AMP ROOM

**S17AG · Windows x64 VST3 · 0.18.1 预览版**

**从干净 DI 到完整吉他音色。** AMP ROOM 把踏板、音箱、箱体和后置效果放在同一条可调的机架里。先把音箱和箱体定下来，再像搭一套真实器材那样决定哪些效果要放在前面、哪些留到后面。

[下载 Windows 插件](https://github.com/s17anilamgemini-ai/amp-room/releases/download/v0.18.1/AMP-ROOM-0.18.1-Windows-VST3.zip) · [下载对应源码](https://github.com/s17anilamgemini-ai/amp-room/releases/download/v0.18.1/AMP-ROOM-0.18.1-source.zip) · [版本说明](https://github.com/s17anilamgemini-ai/amp-room/releases/tag/v0.18.1)

![Green 606 A 箱体编辑页](ui-preview.png)

*Green 606 A 箱体编辑页*

## 主要功能

- **踏板与音箱**：从轻推、过载到高增益，按需要搭不同的输入级和音箱组合。
- **箱体与 IR**：由箱体和麦克风音色决定成品的低频、存在感和空气感。可在 IR 工作区管理自己的箱体响应。
- **场景、调制与空间**：保存不同的效果设置；试对比时不必手记整条链的参数。
- **版本状态**：0.18.1 是 Windows 开发预览，不代表在每种 DAW 或插件组合中完成兼容性验收。

## 安装

关闭 DAW，解压插件 ZIP，把完整的 `AMP ROOM.vst3` 文件夹复制到 `C:\Program Files\Common Files\VST3`。在宿主的插件管理器里重新扫描。不要单独复制文件夹里的二进制。当前发布只提供 Windows x64 VST3。

## 快速上手

1. 把 AMP ROOM 插在干净 DI 轨道，先关掉其它音箱和箱体模拟，避免叠两层箱体。
2. 先选 amp 和 cab，把基础音色做到位，再加驱动、调制或空间效果。
3. 调整输出后，与原音色在相近响度下比较。切换音箱或箱体时，先听手感和中频，不急着用 EQ 补。

## 源码与构建

Windows x64，Visual Studio 2022 C++、CMake 3.22+ 和 Python 3.8+。源码包附带已锁定的 JUCE 8.0.12 源码和构建补丁；按包内 `README.md` 运行 `scripts/build.ps1`。 请在 [Releases](https://github.com/s17anilamgemini-ai/amp-room/releases/tag/v0.18.1) 的 Assets 里选择 **`AMP-ROOM-0.18.1-source.zip`**；GitHub 自动生成的 `Source code (zip / tar.gz)` 不包含此版本的插件源码。

## 许可证

原创代码采用 [AGPL-3.0-only](LICENSE)。第三方组件保留各自的许可证和署名，详见源码包里的 `THIRD_PARTY_NOTICES.md`。

## English

A Windows x64 VST3 guitar rig with pedals, amps, cabinet/IR processing, modulation, and ambience. Version 0.18.1 is a development preview. Download the Windows build or the corresponding source archive using the links above.
