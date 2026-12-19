<p align="center">
  <img src="assets/app-icon.png" alt="HIFI X Player 应用图标" width="112" height="112">
</p>

<h1 align="center">HIFI X Player</h1>

<p align="center">
  <strong>专为 macOS 打造的可验证位完美（Bit-Perfect）本地 Hi-Fi 音乐播放器</strong><br>
  Core Audio 独占（Hog Mode）· Industrial Studio 3.0 工业控制台 · PCM / FLAC / APE / DSD / SACD ISO · 可选 64 位 DSP · 真假无损 FFT 体检
</p>

<p align="center">
  <a href="https://www.hifixplayer.com/?lang=zh"><img src="https://img.shields.io/badge/官网-hifixplayer.com-d4a259?style=for-the-badge" alt="官网"></a>
  <a href="https://www.hifixplayer.com/studio?lang=zh"><img src="https://img.shields.io/badge/在线实验室-浏览器体验_3.0_控制台-68d4e8?style=for-the-badge" alt="在线体验 Web Lab"></a>
  <a href="https://github.com/kewellxing/hifi-x-player/releases/latest"><img src="https://img.shields.io/badge/下载-v3.1.0_通用版_DMG-35c48c?style=for-the-badge" alt="下载最新版"></a>
  <img src="https://img.shields.io/badge/macOS-13.0%2B_(Apple_Silicon_%26_Intel)-1f2428?style=for-the-badge&logo=apple&logoColor=white" alt="macOS 13+ 通用版">
  <a href="https://www.hifixplayer.com/buy?lang=zh"><img src="https://img.shields.io/badge/授权-60分钟免费试听_%7C_早鸟买断_¥88-2b3137?style=for-the-badge" alt="价格与试听"></a>
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong> · <a href="https://www.hifixplayer.com/studio?lang=zh">在线体验 (Web Lab)</a> · <a href="https://www.hifixplayer.com/dac-compatibility">DAC 兼容说明</a> · <a href="https://www.hifixplayer.com/macos-bit-perfect-guide">macOS 位完美指南</a> · <a href="CHANGELOG.md">更新日志</a>
</p>

---

<p align="center">
  <img src="assets/app-preview-3.1.0.jpg" alt="HIFI X Player 3.1 Industrial Studio 工业控制台主界面" width="100%">
</p>

> **▶ 免下载在线体验：** 在浏览器中直接打开 **[Industrial Studio 3.0 在线实验室](https://www.hifixplayer.com/studio?lang=zh)**（100% 本地解码，绝不上传服务器）——体验 1:1 3D 黑胶唱盘、**16K Blackman-Harris FFT 真假无损检测**与一键导出 PNG 鉴定分享图。*（注：浏览器沙盒会强制经过系统混音；真正的 `0-ULP` Bit-Perfect 独占直通、DoP v1.1 DSD 与 64K 整专批量体检需下载 macOS 原生版 `v3.1.0`。）*

> **仓库说明：** HIFI X Player 是一款商业闭源 macOS 软件。本官方公开仓库用于发布经校验的 **GitHub Releases 正式版安装包（Universal DMG + SHA-256）**、**公开更新日志**、**USB DAC 兼容与设置说明** 以及 **社区 Issue 反馈**。

---

## 为什么选择 HIFI X Player？

大多数 macOS 播放器要么把音频送进系统混音器被静默重采样，要么只挂一个“Bit-Perfect”静态图标却无从验证。

**HIFI X Player** 坚持可验证的工程透明度：通过 **Core Audio 独占（Hog Mode）** 直连你的外接 USB DAC，按曲目自动切换硬件采样率，并在界面上实时公开**完整数字信号链路证据**——包含 **12 组 PCM CRC 校验**、**Underrun 实时计数** 与 **16K FFT 无损来源体检**。支持 **一次买断、完全离线激活、无订阅制**。

## 核心特性

### 1. 可验证位完美音频引擎
- **Core Audio 独占（Hog Mode）：** 直接接管 USB Audio Class 2.0 外接 DAC，绕过 macOS 系统混音器与数字音量衰减。
- **原生采样率自动切换：** 在 **44.1 / 48 / 88.2 / 96 / 176.4 / 192 kHz** 等硬件原生采样率间自动切换，**严禁静默重采样**。
- **诚实的信号链路诊断：** 实时展示音源规格、输出方案、物理/虚拟 Core Audio 格式、Hog 独占状态、数字音量、缓冲区 Underrun（只要 > 0 即取消样本精确标识）、12 组 PCM CRC 校验与可选回环验证。
- **兼容模式与 Mastering 级平滑重采样：** 无外接 DAC 时，自动兼容 Mac 内置扬声器、3.5 mm 耳机口、蓝牙或 AirPlay，并启用 Core Audio Mastering 级平滑重采样（明确标注为**非位完美**，严格独占模式仍保持 **100% 零重采样**）。

### 2. 全主流无损、DSD 与原生 SACD ISO 支持
- **无损 PCM：** 支持 `FLAC`（兼容带 ID3v2 前置头的 FLAC）、`WAV`、`AIFF`、`ALAC` 以及原生 **Monkey's Audio（`.ape`）** 8/16/24-bit 位精确解码，完整支持 APEv2 标签、内嵌封面与 `.cue` 整轨分轨。
- **原生 Scarlet Book SACD `.iso`（含 DST 压缩）：** 直接解析 2048/2064 字节扇区 SACD `.iso` 镜像，同时支持未压缩 DSD64 与**原生 ISO/IEC 14496-3 Subpart 10 DST 无损压缩解码**，完整支持 DoP v1.1 直通与 64-bit DSD→PCM 滤波。
- **DSD 高解析（`.dsf` / `.dff`）：**
  - **DoP v1.1 原生直通（按 DAC 手动启用）：** 支持 DSD64 / DSD128 / DSD256 以 `0x05` / `0xFA` 标记逐位封装进 24-bit PCM 载体直通 DAC，内置独占/采样率/音量安全门禁与防爆音静音帧。
  - **多级 64-bit 线性相位 DSD → PCM：** 自动适配 DAC 最高 44.1k 系采样率（支持 DSD64 / 128 / 256 / 512），支持 `0 / +3 / +6 dB` 增益、`-0.3 dBFS` 软限幅保护，以及可选 **50 kHz（SACD 标准）/ 30 kHz（强降噪）/ 关闭** 线性相位 Kaiser 超声低通滤波。
- **无缝播放：** 同采样率曲目无缝衔接，支持 `Repeat All` 整张专辑首尾无缝循环。

### 3. 批量 16K FFT 专辑体检 & 一键信号链路分享卡片
- **单曲与批量专辑体检（`⌘⇧B`）：** 扫描当前歌单或递归拖入专辑文件夹（支持 PCM、APE 及未压缩 DSD），采用 16K Blackman-Harris 窗重复 FFT 识别疑似有损转无损（假无损）曲目与可选 Hi-Res 23–40 kHz 延伸指标；后台低优先级限速运行，绝不干扰正在播放的音频；支持导出 **2× Retina PNG 专辑体检卡**、**CSV 报表**，并可一键「**仅播正常无损**」。
- **信号链路验证卡片（`⌘⇧S`）：** 一键生成 2× 高清 PNG 分享图（暗黑拉丝金属 / 透明磨砂两种风格），仅展示真实核验过的 DAC 链路、12 组 CRC、16K FFT 频谱与已建立的数字参考分（`REF 95/100`），绝不伪造未执行的检测项。

### 4. Industrial Studio 3.1 控制台、Navidrome NAS 无损直连、16× 64 位升频 & PCM→DSD256
- **OpenSubsonic / Navidrome 无损 NAS 直连客户端：** 免 Finder SMB 挂载，标准 `salt + md5` 安全鉴权（密码存入 **macOS 钥匙串 Keychain**），强制 `format=raw` 拉取未转码原始无损母带（FLAC / WAV / DSD），支持 `1 / 2 / 5 / 10 GB` LRU 本地磁盘缓存与外置盘/NAS 离线容错保护。
- **16× 2048-Tap 升频 & 实时 PCM → DSD256 DoP v1.1（`⌘E`）：** 可选 IEEE-754 64 位双精度 AudioDSP 调音台，提供 10 段 PEQ + AutoEQ、最高 **16×（768 kHz）2048 抽头 Kaiser-Bessel 多相升频**（Sinc-M / Apodizing / MinPhase / Closed-Form）与 **5/7 阶 Sigma-Delta PCM → DSD64/128/256 DoP v1.1 调制**，内置 HQPlayer 同款 `-3 dB` 软膝限幅余量与标准 `44.1 kHz` 家族 DoP 护栏（严格 `0-ULP` Bit-Perfect 模式自动零损耗旁路）。
- **Industrial Studio 3.1 控制台（`1240×800`）& True-RTA 真实频谱：** 拉丝钛金属 3D 实体唱盘 + Baerwald-A 校准唱臂（`<1.8°`），全新 **逐字流光歌词**（Enhanced LRC / YRC）、**Kaiser-Sinc 抗混叠 True-RTA 频谱仪**（修复 `s.deviceRate` 采样率对齐，DSD/高解析零超声混叠），后台静默播放 CPU 由 **`44.3%` 降至 `2.3%`**（前台满血保留 60 FPS）。
- **3D 黑胶唱片架、8 大动态智能歌单 & 封面检索引擎（`⌘⇧L`）：** 原生鼠标滚轮/触控板丝滑翻阅黑胶唱片架、SQLite v3 活动记录（红心收藏/尘封重温/金耳朵试音等 8 大智能歌单）、防错配多源封面搜索、`⌘K` 全局秒搜与 `.m3u8` 歌单导入导出。
- **菜单栏迷你播放器：** 在 macOS 顶部状态栏实时显示采样率 / DSD 状态，支持点击/拖动进度条 Seek、切歌及快捷打开分享卡片。
- **中英双语 & 隐私优先：** 一键切换 `中 / EN`；联网歌词默认关闭，需手动开启；本地 `.lrc` / `.txt` 歌词完全离线运行。

<details open>
<summary><strong>更多界面预览（信号链路验证分享卡片）</strong></summary>
<br>
<p align="center">
  <img src="assets/signal-path-card.jpg" alt="信号链路验证分享卡片" width="72%"><br>
  <sub><strong>一键信号链路分享卡片（<code>⌘⇧S</code>）</strong> — 2× 高清 PNG，真实呈现 DAC 独占链路、12/12 CRC、FFT 频谱与 REF 95/100</sub>
</p>
</details>

---

## 下载与安装

- **最新正式版：** [`HiFiXPlayer-3.1.0-universal.dmg`](https://github.com/kewellxing/hifi-x-player/releases/latest)（6.8 MB · Apple Silicon `arm64` + Intel `x86_64` 通用版）
- **系统要求：** macOS 13.0 Ventura 及以上
- **官网镜像：** [www.hifixplayer.com](https://www.hifixplayer.com/)

### 通过 Homebrew 安装

```bash
brew install --cask kewellxing/tap/hifi-x-player
```

### 校验安装包完整性（SHA-256）

每次正式发布均附带 `.sha256` 校验文件，安装前可在终端核对：

```bash
shasum -a 256 HiFiXPlayer-3.1.0-universal.dmg
```

**v3.1.0 (Build 310)** 官方预期 SHA-256：
```text
73e2acc92227a169f653b9abcecea8e66d90ba26d7cfd054262600887fbe35fc
```

### 首次打开指引（早鸟版暂未进行 Apple 公证）

> 当前早鸟直发版**暂未通过 Apple Developer ID 公证**，首次打开时 macOS Gatekeeper 会弹出常规安全提示。请先核对上方 SHA-256 校验值，再按以下 2 步打开：

1. 打开 `HiFiXPlayer-3.1.0-universal.dmg`，将 **HIFI X Player.app** 拖入 **应用程序（Applications）** 文件夹。
2. 双击打开 **HIFI X Player.app**（如弹出拦截提示，点击 **完成 / 好**）。
3. 打开 **系统设置 → 隐私与安全性**，向下滚动至“安全性”区域，点击 *"已阻止使用 HIFI X Player"* 旁的 **仍要打开** 即可正常运行。

---

## 免费试听与买断授权

- **60 分钟完整功能免费试听：** 下载即享 **60 分钟实际播放时长**（暂停与空闲不计时），全部位完美独占、DoP、16K FFT 专辑体检与分享卡片功能完整开放，无需注册账号或绑定信用卡。
- **一次买断（无订阅制）：** 早鸟价 **¥88 / US$11.99**（苹果公证完成后恢复原价 **¥148 / US$19.99**，早鸟用户 1 年更新期内免费升级至公证版；支持微信支付 / Apple Pay / 银行卡 / PayPal）。单台 Mac 永久使用 + 1 年免费更新权益，采用本地 Ed25519 离线验签并保存于 macOS Keychain，**不做联网心跳检查**，1 年后现有版本永久可用。
- **购买或兑换：** [前往官网购买](https://www.hifixplayer.com/buy) · [兑换激活码](https://www.hifixplayer.com/redeem)

---

## USB DAC 兼容说明

HIFI X Player 基于 macOS 原生 Core Audio 架构，**无需额外驱动即可支持市面上绝大多数标准 USB DAC（USB Audio Class 2.0 / UAC2）**，未接外置解码器时也支持 Mac 内置扬声器、3.5 mm 耳机口、AirPlay 与蓝牙：

| 设备类型 | 连接方式 | PCM 与 DSD (DoP) 支持 | 兼容状态 | 输出链路与设置建议 |
| --- | --- | --- | --- | --- |
| **绝大多数标准 USB DAC 与音频接口** | USB-C / USB-A（UAC2） | 支持硬件原生 PCM 采样率；若 DAC 支持，可按需开启 DSD DoP v1.1 | **支持 · 免驱即插即用** | Core Audio 独占（Hog Mode）与自动采样率切换；开启 DoP 时需保持系统音量 100% 并关闭 DAC 内置 PEQ |
| **纯 PCM USB DAC** | USB-C / USB-A（UAC2） | 支持硬件原生 PCM 采样率（DSD 自动转为纯净 24-bit PCM） | **支持 · PCM 模式** | 保持 DoP 关闭即可，HIFI X Player 会通过 64-bit SACD 超声波低通滤波输出纯净 24-bit PCM |
| **Mac 内置扬声器 / 3.5 mm 耳机口 / AirPlay / 蓝牙** | 本机 / 无线 Core Audio | 硬件原生支持采样率 | 共享模式 | 无需外接 DAC 也可流畅播放（界面标注为共享兼容模式） |

**免费试听 60 分钟，直连你的 USB DAC 即可体验** — 查看完整 [macOS USB DAC 兼容与 DoP 设置说明](https://www.hifixplayer.com/dac-compatibility)。

---

## 社区、反馈与支持

- **DAC 使用咨询：** [支持中心](https://www.hifixplayer.com/support) · [GitHub Issues](../../issues)
- **反馈 Bug：** [提交 Bug 报告](../../issues/new?template=bug-report.yml)
- **功能建议：** [提交功能建议](../../issues/new?template=feature-request.yml)
- **官方客服支持：** [support@hifixplayer.com](mailto:support@hifixplayer.com) · [支持中心](https://www.hifixplayer.com/support)
- **安全漏洞上报：** 请参阅 [SECURITY.md](SECURITY.md)

---

<p align="center">
  <sub>© 2026 HIFI X Player. 保留所有权利。Local music, clearly played.</sub>
</p>
