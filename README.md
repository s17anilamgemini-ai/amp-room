# AMP ROOM

## 最新稳定版 · 0.18.1 CPU Update 2

[下载 Windows x64 VST3](https://github.com/s17anilamgemini-ai/amp-room/releases/download/v0.18.1%2Bcpu.2/AMP-ROOM-0.18.1-CPU2-Windows-VST3.zip) · [对应源码](https://github.com/s17anilamgemini-ai/amp-room/releases/download/v0.18.1%2Bcpu.2/AMP-ROOM-0.18.1-CPU2-source.zip) · [更新须知与 SHA-256](https://github.com/s17anilamgemini-ai/amp-room/releases/tag/v0.18.1%2Bcpu.2)

这一版降低了 Silver Plate 和内置箱体卷积的 CPU 开销。保留完整箱体 IR、板式混响模态、过采样和原有预设格式。下面提到的 0.18.1 预览版属于旧发布。

**S17AG · Windows x64 VST3 · 0.18.1 预览版**

**从干净 DI 到完整吉他音色。** AMP ROOM 把踏板、音箱、箱体和后置效果放在同一条可调的机架里。先把音箱和箱体定下来，再像搭一套真实器材那样决定哪些效果要放在前面、哪些留到后面。

[下载 Windows 插件](https://github.com/s17anilamgemini-ai/amp-room/releases/download/v0.18.1/AMP-ROOM-0.18.1-Windows-VST3.zip) · [下载对应源码](https://github.com/s17anilamgemini-ai/amp-room/releases/download/v0.18.1/AMP-ROOM-0.18.1-source.zip) · [版本说明](https://github.com/s17anilamgemini-ai/amp-room/releases/tag/v0.18.1)

![Green 606 A 箱体编辑页](ui-preview.png)

*Green 606 A 箱体编辑页*

## 先把器材摆好

1. 把完整的 `AMP ROOM.vst3` 文件夹复制到 `C:\Program Files\Common Files\VST3`，再从宿主的插件管理器扫描。不要只复制内部二进制。这个预览包只提供 Windows x64 VST3。
2. 录一段干净 DI：轻弹、重拨、闷音和开放和弦各留一点。有乐器输入选 Hi‑Z；先确保声卡没有过载，再调插件输入。录进去的硬削波无法靠后面的旋钮撤回。
3. 先用串联，只开音箱和箱体，把基础音色弄对。再加前置驱动和后置效果；每次换器材，把输出调回相近响度再比较。

## 信号链与机架

```text
干净 DI → 输入增益／前置效果 → Amp：前级 → 功率级 → Cab / IR → 后置效果 → 输出

自定义分路：Pre → ┬─ A 路模块 ──┐
                  └─ B 路模块 ──┴→ 合并 → Post
```

第一行是推荐的串联摆法，不是固定接线。自定义机架支持串联、并联、分频、M/S、左右声道和 Wet/Dry。并联把同一输入分给 A/B；分频用互补的低段和高段分别处理；M/S 将中间和两侧分开后再解码；Wet/Dry 的 B 路保留未经过 A 路模块的信号。非串联路由可用分路增益和 Solo 找到造成混浊或空心的一路，响度相近后再合并。

并行失真时，不要默认两路都要响；混回干声后如果变薄，单独听 A、B，再切单声道，检查各路的频响、时间和极性。Wet/Dry 的“干”是进入分路的信号，共用的 Pre 和 Post 仍可能处理它。

## 电路里算了什么

以下是 **0.18.1 对应源码的功能等效图**。它们画的是模型中的信号路径，不是制造图；没有把原机供电、管子批次或整机测量写成已验证数据。可在发布源码包里对照 `src/dsp/PhysicalCircuit.cpp`、`PhysicalCircuit.h` 与 `CircuitModels.cpp`。

### Gold Centaur：干湿支路一起参与塑形

```text
                        ┌─ RC 增益网络／运放 → 二极管削波 ─┐
输入耦合／缓冲 ─────────┼─ 较净、经 RC 整形的支路 ──────────┼→ 有源求和 → 高频搁架 → 输出耦合
                        └─ 低频前馈支路 ───────────────────┘
```

在对应电路路径里，输入端有 RC 耦合，增益与混合网络分开求解；削波支路和较净支路并不是两个彼此无关的插件串接。Drive 会改变增益网络与混合支路的作用，Tone 对应主动高频搁架，并不是简单的低通。二极管用代表性参数，不声称对应一颗实测 1N34A。不同踏板不共用这张拓扑；例如 Blue Stage 的实现使用每方向两只串联硅二极管的等效模型。

**怎么听：**先把驱动退低，用 Level 轻推音箱，听闷音有没有更集中、和弦是否还能分清。想让踏板本身破音，再加 Drive。对比开关时先补齐响度，避免把单纯变大误听成音色更好。

### 音箱：前级、音调网络和功率段分开

```text
高阻输入／耦合 → [三极管增益级 ⇄ 级间 RC／亮度支路] → 音调网络 → Master → 输出级近似
                     ↑                                      │            │
                     └─ 部分音色的反馈路径 ──────────────────┴────────────┘
                                                           动态电源／偏置
```

Circuit 路径的三极管级考虑板极负载、阴极偏置、旁路和级间耦合，不只是最后套一个失真函数。音调网络的位置和前级路数因音色而异：US Glass 有较早的音调网络和反馈；UK Copper 将普通与明亮两条支路送入共用恢复级；Edge Bloom 用偏置随信号变化的单端输出近似。后级的动态供电（sag）影响连续重拨后的压缩与恢复，不等于把音量旋钮拖慢。Original 音色、Circuit 模式和旧工程兼容路径保留各自实现；这里不把所有预设都描述成同一电路。

**怎么听：**Gain 决定前级破音，Master 决定向输出段送多少，最后用输出电平做等响比较。想保留拨弦而减少肥厚，先退一级 Gain 或 Master，不要先加高频来补。

### 箱体与麦克风：IR 是响应，不是第二台音箱

```text
麦克风/箱体的响应 h(t) ───────────┐
Amp 的输出 x(t) ─────────────────┴→ 卷积 → 听到的箱体信号
IR 工作区：A + B + Room → 对齐／极性／修剪／长度 → 合成响应
```

内置响应可直接拿来比较：Green 57 A/B 是 Greenback G12M 25 的两款 SM57 响应；Green 606 A/B 换成 e606，标注的是不同麦克风采集位置。库中还列有 V30、DV‑77、Rockdriver 和混合响应。不同响应已包含各自的摆位特征；用 IR 不等于软件在连续模拟任何任意麦克风位置。

有自己的箱体 IR 时，先只加载 A。再加入 B 或 Room，检查开头直达峰、偏移和极性。自动对齐找前 100 ms 内的直达峰，不能替你判断远场混合听起来是否自然；如果混合后低频突然少了，先回单条确认，再调偏移，不要急着加 Bass。外部 Cab / IR 只留一个最终箱体处理，避免两层卷积。

## 三个可以直接试的起点

| 用途 | 先搭什么 | 最后检查什么 |
| :--- | :--- | :--- |
| 清音、数学摇滚与分解 | 用 US Glass 或 UK Copper 类起点；轻弹干净、重拨才轻微破音；选一个 Green 系列响应 | 让分解和弦的每根弦都听得见。调制或空间少量放在箱体之后。 |
| 紧实双轨节奏 | 试 Modern Iron 类增益，以低 Drive 的踏板先收紧前级，再试 V30 或 DV‑77 响应 | 切回整首歌听鼓和贝斯；双轨靠两次演奏，不靠同一份 DI 双复制。 |
| 有延音的主奏 | 先把干的单音延音调好；微调箱体中频，让音头穿出来；再加短延迟与少量混响 | 在伴奏里判断；尾巴盖住下一句就退空间，不要继续加失真。 |

## 性能、兼容与录音

- **FL Studio 卡顿或爆音：**先用单实例、串联、单一箱体做对照，再恢复并联和其他重插件。处理质量有 Original、Live、Studio 和 Host adaptive；Drive 与 Amp 可单独跟随策略或指定 1×/2×/4×/8×。较高倍率用于减少非线性混叠，运行开销也可能更高；录音优先试听 Live、提高缓冲适合混音，不把离线质量选择当低延迟保证。
- **音色对不上旧工程：**有 Legacy/Circuit 与不同修订的兼容路径。同名模型不保证不同模式听起来一致。先保留工程副本、原始 DI 与旧设置，再逐项替换。
- **发布边界：**0.18.1 是开发预览。未声称覆盖所有宿主、采样率或与第三方重插件同开时的实时性能；重要项目前另存验证。名称是音色方向，不是原厂授权或器材测量认证。

## 源码与构建

Windows x64，Visual Studio 2022 C++、CMake 3.22+ 和 Python 3.8+。源码包附带已锁定的 JUCE 8.0.12 源码和构建补丁；按包内 `README.md` 运行 `scripts/build.ps1`。请在 [Releases](https://github.com/s17anilamgemini-ai/amp-room/releases/tag/v0.18.1) 的 Assets 里选择 **`AMP-ROOM-0.18.1-source.zip`**；GitHub 自动生成的 `Source code (zip / tar.gz)` 不包含此版本的插件源码。

## 许可证

原创代码采用 [AGPL-3.0-only](LICENSE)。第三方组件保留各自的许可证和署名，详见源码包里的 `THIRD_PARTY_NOTICES.md`。

## English

A Windows x64 VST3 guitar rig with pedals, amps, cabinet/IR processing, modulation, and ambience. Version 0.18.1 is a development preview. Download the Windows build or the corresponding source archive using the links above.

### Getting started

Read the signal-flow and circuit-equivalent diagrams above, then start from clean DI. Pick an amp and cabinet first, then add a pedal for drive or tighten the input before the amp. Add modulation and ambience after the core tone is in place. Switch cabinets at comparable output levels, listen in the mix, and avoid stacking two cabinet stages unintentionally. Test the preview on a copy of a project before relying on it for a session.
