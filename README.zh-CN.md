<p align="center">
  <img src="assets/app-icon.png" alt="HIFI X Player 应用图标" width="112" height="112">
</p>

<h1 align="center">HIFI X Player</h1>

<p align="center">
  <strong>专为 macOS 打造的可验证位完美（Bit-Perfect）本地 Hi-Fi 音乐播放器</strong><br>
  Core Audio 独占（Hog Mode）· 原生采样率自动切换 · PCM / FLAC / APE / DSD（DoP v1.1）· 批量 16K FFT 真假无损体检
</p>

<p align="center">
  <a href="https://www.hifixplayer.com/"><img src="https://img.shields.io/badge/官网-hifixplayer.com-d4a259?style=for-the-badge" alt="官网"></a>
  <a href="https://github.com/kewellxing/hifi-x-player/releases/latest"><img src="https://img.shields.io/badge/下载-v1.2.3_通用版_DMG-35c48c?style=for-the-badge" alt="下载最新版"></a>
  <img src="https://img.shields.io/badge/macOS-13.0%2B_(Apple_Silicon_%26_Intel)-1f2428?style=for-the-badge&logo=apple&logoColor=white" alt="macOS 13+ 通用版">
  <a href="https://www.hifixplayer.com/buy.html"><img src="https://img.shields.io/badge/授权-60分钟免费试听_%7C_买断_¥77-2b3137?style=for-the-badge" alt="价格与试听"></a>
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong> · <a href="https://www.hifixplayer.com/dac-compatibility.html">DAC 兼容表</a> · <a href="https://www.hifixplayer.com/macos-bit-perfect-guide.html">macOS 位完美指南</a> · <a href="CHANGELOG.md">更新日志</a>
</p>

---

<p align="center">
  <img src="assets/app-preview-zh.jpg" alt="HIFI X Player macOS 黑胶唱盘主界面" width="100%">
</p>

> **仓库说明：** HIFI X Player 是一款商业闭源 macOS 软件。本官方公开仓库用于发布经校验的 **GitHub Releases 正式版安装包（Universal DMG + SHA-256）**、**公开更新日志**、**USB DAC 实测兼容报告** 以及 **社区 Issue 反馈**。

---

## 为什么选择 HIFI X Player？

大多数 macOS 播放器要么把音频送进系统混音器被静默重采样，要么只挂一个“Bit-Perfect”静态图标却无从验证。

**HIFI X Player** 坚持可验证的工程透明度：通过 **Core Audio 独占（Hog Mode）** 直连你的外接 USB DAC，按曲目自动切换硬件采样率，并在界面上实时公开**完整数字信号链路证据**——包含 **12 组 PCM CRC 校验**、**Underrun 实时计数** 与 **16K FFT 无损来源体检**。支持 **一次买断、完全离线激活、无订阅制**。

## 核心特性

### 1. 可验证位完美音频引擎
- **Core Audio 独占（Hog Mode）：** 直接接管 USB Audio Class 2.0 外接 DAC，绕过 macOS 系统混音器与数字音量衰减。
- **原生采样率自动切换：** 在 **44.1 / 48 / 88.2 / 96 / 176.4 / 192 kHz** 等硬件原生采样率间自动切换，**严禁静默重采样**。
- **诚实的信号链路诊断：** 实时展示音源规格、输出方案、物理/虚拟 Core Audio 格式、Hog 独占状态、数字音量、缓冲区 Underrun（只要 > 0 即取消样本精确标识）、12 组 PCM CRC 校验与可选回环验证。
- **内置输出兼容模式：** 无外接 DAC 时，自动兼容 Mac 内置扬声器、3.5 mm 耳机口、蓝牙或 AirPlay，并明确标注为**非位完美**，绝不误导。

### 2. 全主流无损与 DSD 格式原生支持
- **无损 PCM：** 支持 `FLAC`、`WAV`、`AIFF`、`ALAC` 以及原生 **Monkey's Audio（`.ape`）** 8/16/24-bit 位精确解码，完整支持 APEv2 标签、内嵌封面与 `.cue` 整轨分轨。
- **DSD 高解析（`.dsf` / `.dff`）：**
  - **DoP v1.1 原生直通（按 DAC 手动启用）：** 支持 DSD64 / DSD128 / DSD256 以 `0x05` / `0xFA` 标记逐位封装进 24-bit PCM 载体直通 DAC，内置独占/采样率/音量安全门禁与防爆音静音帧。
  - **多级 64-bit 线性相位 DSD → PCM：** 自动适配 DAC 最高 44.1k 系采样率（支持 DSD64 / 128 / 256 / 512），支持 `0 / +3 / +6 dB` 增益、`-0.3 dBFS` 软限幅保护，以及可选 **50 kHz（SACD 标准）/ 30 kHz（强降噪）/ 关闭** 线性相位 Kaiser 超声低通滤波。
- **无缝播放：** 同采样率曲目无缝衔接，支持 `Repeat All` 整张专辑首尾无缝循环。

### 3. 批量 16K FFT 专辑体检 & 一键信号链路分享卡片
- **单曲与批量专辑体检（`⌘⇧B`）：** 扫描当前歌单或递归拖入专辑文件夹（支持 PCM、APE 及未压缩 DSD），采用 16K Blackman-Harris 窗重复 FFT 识别疑似有损转无损（假无损）曲目与可选 Hi-Res 23–40 kHz 延伸指标；后台低优先级限速运行，绝不干扰正在播放的音频；支持导出 **2× Retina PNG 专辑体检卡**、**CSV 报表**，并可一键「**仅播正常无损**」。
- **信号链路验证卡片（`⌘⇧S`）：** 一键生成 2× 高清 PNG 分享图（暗黑拉丝金属 / 透明磨砂两种风格），仅展示真实核验过的 DAC 链路、12 组 CRC、16K FFT 频谱与已建立的数字参考分（`REF 95/100`），绝不伪造未执行的检测项。

### 4. 发烧级多套皮肤 & 顶部菜单栏迷你播放器
- **六套界面皮肤：** 经典黑胶唱盘（`Disc`：动态金属唱臂 + 120 段对数频谱环 + 立体声场相位/宽度/声像仪）、复古便携 Hi-Fi（`Pocket`），以及四套程序绘制氛围皮肤（**晨光钛金 / 极速冰晶 / 月夜星轨 / 雨夜霓虹**）。
- **菜单栏迷你播放器：** 在 macOS 顶部状态栏实时显示采样率 / DSD 状态，支持点击/拖动进度条 Seek、切歌及快捷打开分享卡片。
- **中英双语 & 隐私优先：** 一键切换 `中 / EN`；联网歌词默认关闭，需手动开启；本地 `.lrc` / `.txt` 歌词完全离线运行。

<details open>
<summary><strong>更多界面预览（信号链路验证卡片 &amp; Pocket 便携频谱模式）</strong></summary>
<br>
<table>
  <tr>
    <td width="66%" align="center">
      <img src="assets/signal-path-card.jpg" alt="信号链路验证分享卡片"><br>
      <sub><strong>一键信号链路分享卡片（<code>⌘⇧S</code>）</strong> — 2× 高清 PNG，真实呈现 DAC 独占链路、12/12 CRC、16K FFT 与 REF 95/100</sub>
    </td>
    <td width="34%" align="center">
      <img src="assets/skin-pocket-en.jpg" alt="Pocket 便携频谱皮肤"><br>
      <sub><strong>Pocket 便携模式</strong> — 复古 Hi-Fi 播放器布局 + 实时对数频谱与动态范围监测</sub>
    </td>
  </tr>
</table>
</details>

---

## 下载与安装

- **最新正式版：** [`HiFiXPlayer-1.2.3-universal.dmg`](https://github.com/kewellxing/hifi-x-player/releases/latest)（4.4 MB · Apple Silicon `arm64` + Intel `x86_64` 通用版）
- **系统要求：** macOS 13.0 Ventura 及以上
- **官网镜像：** [www.hifixplayer.com](https://www.hifixplayer.com/)

### 通过 Homebrew 安装

```bash
brew install --cask kewellxing/tap/hifi-x-player
```

### 校验安装包完整性（SHA-256）

每次正式发布均附带 `.sha256` 校验文件，安装前可在终端核对：

```bash
shasum -a 256 HiFiXPlayer-1.2.3-universal.dmg
```

**v1.2.3 (Build 51)** 官方预期 SHA-256：
```text
1036ba73f469b9d65942c394fa3b237b71a7ddd2655af384bd679e437c82ff27
```

### 首次打开指引（早鸟版暂未进行 Apple 公证）

> 当前早鸟直发版**暂未通过 Apple Developer ID 公证**，首次打开时 macOS Gatekeeper 会弹出常规安全提示。请先核对上方 SHA-256 校验值，再按以下 2 步打开：

1. 打开 `HiFiXPlayer-1.2.3-universal.dmg`，将 **HIFI X Player.app** 拖入 **应用程序（Applications）** 文件夹。
2. 双击打开 **HIFI X Player.app**（如弹出拦截提示，点击 **完成 / 好**）。
3. 打开 **系统设置 → 隐私与安全性**，向下滚动至“安全性”区域，点击 *"已阻止使用 HIFI X Player"* 旁的 **仍要打开** 即可正常运行。

---

## 免费试听与买断授权

- **60 分钟完整功能免费试听：** 下载即享 **60 分钟实际播放时长**（暂停与空闲不计时），全部位完美独占、DoP、16K FFT 专辑体检与分享卡片功能完整开放，无需注册账号或绑定信用卡。
- **一次买断（无订阅制）：** **¥77 / US$11.22**（单台 Mac 永久使用 + 1 年免费更新权益）。采用本地 Ed25519 离线验签并保存于 macOS Keychain，**不做联网心跳检查**，1 年后现有版本永久可用。
- **购买或兑换：** [前往官网购买](https://www.hifixplayer.com/buy.html) · [兑换激活码](https://www.hifixplayer.com/redeem.html)

---

## USB DAC 实测兼容清单

HIFI X Player 原生支持标准 macOS **USB Audio Class 2.0（UAC2）** 免驱外接 DAC。以下记录均来自真实 Core Audio 实测结果：

| 设备型号 | 连接方式 | 实测采样率 | 独占 Hog Mode | 观测链路结论 |
| --- | --- | --- | --- | --- |
| **Topping DX5 II** | USB-C / UAC2 | 44.1 – 192 kHz（16/24-bit） | **通过** | `位完美 · 24 位样本精确`（12/12 PCM 矩阵验证、32-bit 整数物理格式、0 underruns） |
| **标准 UAC2 USB DAC** *（拓品、双木三林、飞傲、Schiit、Chord、iFi、RME 等）* | USB 直连 / UAC2 | 硬件原生支持 PCM & DoP 采样率 | 支持 | 硬件暴露整数物理格式时自动进入独占严格链路 |
| **Mac 内置扬声器 / 3.5 mm 耳机口** | 本机 Core Audio | 硬件原生支持采样率 | 共享模式 | 兼容播放（界面明确标注“非位完美”） |
| **BlackHole 2ch** | 虚拟音频回环 | 44.1 – 192 kHz | 回环测试 | `回环已验证`（可选数字管线逐样本比对） |

**欢迎提交你的 DAC 实测报告！** 免费试听 60 分钟后，欢迎点击 [提交 USB DAC 兼容报告](../../issues/new?template=dac-compatibility.yml)，帮助更多 Mac 烧友参考！

---

## 社区、反馈与支持

- **提交 USB DAC 实测兼容报告：** [新建 DAC 兼容报告](../../issues/new?template=dac-compatibility.yml)
- **反馈 Bug：** [提交 Bug 报告](../../issues/new?template=bug-report.yml)
- **功能建议：** [提交功能建议](../../issues/new?template=feature-request.yml)
- **官方客服支持：** [support@hifixplayer.com](mailto:support@hifixplayer.com) · [支持中心](https://www.hifixplayer.com/support.html)
- **安全漏洞上报：** 请参阅 [SECURITY.md](SECURITY.md)

---

<p align="center">
  <sub>© 2026 HIFI X Player. 保留所有权利。Local music, clearly played.</sub>
</p>
