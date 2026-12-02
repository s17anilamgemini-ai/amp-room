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

## 信号链怎么搭

**干净 DI → 前置踏板 → 音箱 → 箱体 / IR → 后置调制与空间。** 这是常见起点。比较器材时尽量沿用同一段 DI，并把输出调到相近，才听得出手感和频谱变化。

| 位置 | 用来决定什么 | 试听时听哪里 |
| :--- | :--- | :--- |
| 前置踏板 | 送进音箱的增益与轮廓 | 轻弹与重拨的差别、闷音是否收紧。 |
| 音箱 | 基础增益、压缩感和破音质地 | 和弦里的各音是否分得开，单音长音是否自然。 |
| 箱体 / IR | 中频形状、低频体积与高频边缘 | 齿感、低频松紧、音色进入编曲后是否还站得住。 |
| 后置调制与空间 | 宽度、深度和尾音 | 主音有没有往后退，快速段落是否被尾音盖住。 |

## 三个音色起点

- **清音与轻破音**：先选一套在轻弹时还干净、重拨时才轻微破音的 amp/cab。先确认这个动态，再加调制或空间。
- **厚实节奏**：先找一个中频站得住的箱体。需要更紧时再用前置驱动，别先堆更多增益；双轨时回整首歌听低频，避免只在独奏状态调得很大。
- **延音主奏**：先让单音本身有足够延音和辨识度，再放少量后置空间。试听时保留伴奏，确认尾音没有挡住下一句。

**常见排查：** 音色又闷又远，先检查是否串了两层箱体；重拨变硬，先看 DI 或前级是否已经削波。比较 IR 时一次只换一个变量，别连音箱、输出一起改。0.18.1 是开发预览版，建议先在复制的工程里试用。

## 安装

关闭 DAW，解压插件 ZIP，把完整的 `AMP ROOM.vst3` 文件夹复制到 `C:\Program Files\Common Files\VST3`。在宿主的插件管理器里重新扫描。不要单独复制文件夹里的二进制。当前发布只提供 Windows x64 VST3。

## 快速上手

1. 把 AMP ROOM 插在干净 DI 轨道，先关掉其它音箱和箱体模拟，避免叠两层箱体。
2. 先选 amp 和 cab，把基础音色做到位，再加驱动、调制或空间效果。
3. 调整输出后，与原音色在相近响度下比较。切换音箱或箱体时，先听手感和中频，不急着用 EQ 补。

## 常见问题

- **可以接已经录好失真的轨吗？** 最好用未经过音箱和箱体的 DI。已经印进录音的失真、箱体音色或削波，后续没法完整撤回。
- **怎么用自己的箱体音色？** 从 IR 工作区管理自带或外部箱体响应。若用宿主里的另一套 IR，先关掉多余的箱体处理。
- **为什么 GitHub 显示 Pre-release？** 0.18.1 是开发预览，尚未覆盖所有宿主、采样率和其他插件组合。

## 源码与构建

Windows x64，Visual Studio 2022 C++、CMake 3.22+ 和 Python 3.8+。源码包附带已锁定的 JUCE 8.0.12 源码和构建补丁；按包内 `README.md` 运行 `scripts/build.ps1`。请在 [Releases](https://github.com/s17anilamgemini-ai/amp-room/releases/tag/v0.18.1) 的 Assets 里选择 **`AMP-ROOM-0.18.1-source.zip`**；GitHub 自动生成的 `Source code (zip / tar.gz)` 不包含此版本的插件源码。

## 许可证

原创代码采用 [AGPL-3.0-only](LICENSE)。第三方组件保留各自的许可证和署名，详见源码包里的 `THIRD_PARTY_NOTICES.md`。

## English

A Windows x64 VST3 guitar rig with pedals, amps, cabinet/IR processing, modulation, and ambience. Version 0.18.1 is a development preview. Download the Windows build or the corresponding source archive using the links above.

### Getting started

Start from clean DI. Pick an amp and cabinet first, then add a pedal for drive or tighten the input before the amp. Add modulation and ambience after the core tone is in place. Switch cabinets at comparable output levels, listen in the mix, and avoid stacking two cabinet stages unintentionally. Test the preview on a copy of a project before relying on it for a session.
