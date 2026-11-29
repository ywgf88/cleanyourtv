# 中兴 ZXV10 B863AV3.1-M2 本机记录

> 本 fork 主页展示这台盒子的本机实测记录；上游 CleanYourTV 英文项目介绍见[上游仓库](https://github.com/Gathin23/cleanyourtv)，被替换前的英文 README 仍在本仓库 git 历史中，可随时还原。
>
> 以下均为本机实测结果，只针对这台机器当前运行的第三方移植镜像，不能套用到其他 S905L3A 固件或机型。

## 机型与系统

- 型号：中兴 ZXV10 B863AV3.1-M2，湖北移动定制盒子。
- SoC：Amlogic S905L3A-B。
- 系统：Android 9（API 28），32 位 armeabi-v7a。
- 系统显示名被改为 HarmonyOS，但实际仍是 Android 9。
- 固件指纹为 MECOOL KM9PRO（S905X2 g12a 移植镜像），不是原生 S905L3A 包；这也是下文 VP9 解码节点残留的来源。
- Google 服务三件套已随镜像装好：Play 商店 35.2.19-23（TV 版入口）、GMS 20.50.16、GSF，均已启用；账号登录情况不在本文件记录。
- 官方 ATV 版 YouTube `com.google.android.youtube.tv` 7.12.300 已侧载安装（Google 官方签名，armeabi-v7a）。最初播放视频或首页预览会选中失效的 VP9 空壳解码器，崩溃后 Surface 重置、整屏黑屏；官方端无解码器/编码优先级开关。已在 `/vendor/etc/media_codecs.xml` 注释掉两个 `OMX.amlogic.vp9.decoder.awesome` 节点（含 `media_codecs_performance.xml` 对应条目），改动前已备份原始 xml；重启后系统不再上报 VP9 硬解，客户端回退 H.264 MP4（`avc1.64001F` 1280×720@30），AVC 硬解进入 Executing 并正常 Presenting，无 `0x80001009`、不再黑屏。VP9/AV1 轨道仍不可用；还原备份 xml 即可撤销本次改动。

## 界面预览

桌面首页（时钟、日期、有线网络与设置入口、底部快捷栏）：

![B863 桌面首页](docs/devices/zte-b863av31-m2/home.png)

应用网格（向下键进入更多应用）：

![B863 应用网格](docs/devices/zte-b863av31-m2/grid.png)

## CPU

- 核心：4× ARM Cortex-A53（ARMv7 32 位，rev 4）。
- 主频：最高 1.8 GHz（1800000 kHz）。
- 调度器：interactive。

## 内存与存储

- 内存：2 GB（MemTotal 2055160 kB）。
- 闪存：8 GB，`/data` 可用约 3.3 GB。
- 无线：5621DS 模块（uwe5621ds）。本镜像已移除 Wi-Fi（`persist.vendor.wifi_remove=true`）；蓝牙栈在运行，但配对未实测。本机使用有线网。

## 解码能力

### 可硬解

- H.264：`OMX.amlogic.avc.decoder.awesome`。
- HEVC / H.265：`OMX.amlogic.hevc.decoder.awesome`，在 Kodi 中直接选用后可输出首帧。

### 不可硬解 / 限制

- VP9：`OMX.amlogic.vp9.decoder.awesome` 是 KM9PRO（S905X2）移植镜像残留的空壳。实例进入 Executing 后，首个输入即返回 EINVAL（errno 22）；内核不会创建 VP9 vdec 实例，也不加载 VP9 固件，最终播放报 `CodecNameUnknown`。该空壳节点已在解码配置中注释摘除，迫使播放器回退 AVC 硬解（见下方实测播放）。
- AV1：本机硅片无 AV1 解码。
- Widevine 加密轨（secure 解码器）：不可用。此移植镜像未枚举到 TEE/安全内存设备节点，`OMX.amlogic.avc.decoder.awesome.secure`、`OMX.amlogic.hevc.decoder.awesome.secure` 虽在解码配置中注册，但分配保护缓冲即返回 `InsufficientResources (0x80001000)`，`MediaCodec.start()` 失败并重置 Surface。官方 ATV YouTube 遇到带 cenc 加密轨的片子（电影、剧集、部分 MV）会为加密段选择 secure 解码器，反复启动失败，表现为黑屏转圈；Widevine CDM 为 L3 软件版，联网完成 provisioning 后密钥可用，卡点在 secure 解码器这一步，不在 CDM provisioning。
- AC3/E-AC3 5.1 音频（Jellyfin TV 直连）：本机压缩音频只有 Amlogic OMX 的 ac3/eac3/dtshd 节点，Google 软解覆盖 AAC/MP3/Opus/Vorbis/FLAC/ALAC/APE/G.711/ADPCM/raw，没有软解 AC3 兜底。一部 H.264 480p、单音轨 AC3 5.1(side) 48kHz 448kbps 的 MKV 直连播放时有画面无声；音量、静音、音频焦点、HDMI PCM 路由均正常，其他 AAC/Opus 片源有声，排除整机音频通路故障。该 Amlogic AC3 节点虽进入 Executing，但移植镜像上无法下混成立体声 PCM：Dolby DS 音效链拒绝 3 声道配置（`SET_CONFIG Invalid argument`），节点没有输出解码帧；AC3 直通在立体声电视上也没有可解码的接收端。
- 软解 Google VP9 上限 1280×1280，超出无法播放。

### 实测播放

- YouTube 客户端（SmartTube）锁定 720p30 AVC。
- `avc1.4D401F` 1280×720 30fps、约 2.5 Mbps 硬解稳定。
- 原生 YouTube TV 摘除 VP9 空壳节点后：协商 `video/mp4; codecs="avc1.64001F"`，`CreateVideoMediaCodec: video_codec=avc, 1280x720`，`OMX.amlogic.avc.decoder.awesome` 进入 Executing 并 Presenting，日志无 `0x80001009`、无 Surface 重置；与 SmartTube 不同，官方端没有强制传统解码器或 AVC 优先选项，回退靠系统层摘除死节点实现。
- 2026-11-29 复测：VP9 摘除改动仍在；普通开放片源协商 `avc1.4D401F` 1280×720 非安全 AVC 硬解，Prerolling → Presenting，画面连续、无 `0x80001009`、无 Surface 重置。
- 加密内容：官方 YouTube 播放不了上述 cenc 加密轨；改用 SmartTube 播放（自身提取流，不经过官方 DRM/MSE 安全解码器路径），未为此改动系统。
- AC3 无声的实测修复（未改系统/vendor）：Jellyfin TV 设置 → 播放 → 高级播放偏好 → 音频 → 打开「首选 FFmpeg 进行音频播放」（偏好键 `exoplayer_prefer_ffmpeg`，默认关闭）。该开关让 ExoPlayer 扩展渲染器优先于 MediaCodec；App 自带 `libffmpegJNI.so`（armeabi-v7a）含 AC3/E-AC3/AAC/MP3/Opus/FLAC/DTS/TrueHD/Vorbis 解码与 AC3 下混。强停应用重播后，日志加载 `FfmpegAudioRenderer`、不再实例化 OMX AC3 节点，剧集恢复有声。该偏好存在应用默认共享配置中，需应用重启后生效；音频改为软解，在 480p 码率下 CPU 占用很轻。若 FFmpeg 不可用，备选是服务端把 AC3 转 AAC（设备配置里去掉 AC3 直通），或离线重封装为 AAC 立体声音轨。
- 1080p / 4K 的 VP9、AV1 轨道本机无法播放；H.264、HEVC 文件走硬件解码器。

## 刷机过程

- 原厂为中兴原厂固件的移动定制盒。
- 使用 Amlogic USB Burning Tool 经 USB 线刷第三方 ATV 镜像；主板背面短接进入烧录模式。
- 写入时擦除 flash（normal erase）并校验 bootloader；未勾选刷后重启，未覆写 key。
- 第一次刷入后卡在彩色边框开机动画循环，进不了桌面；第二次擦除 flash 后重新刷入，才进入 ATV 桌面。
- 成品镜像沿用 KM9PRO（S905X2 g12a）指纹。

镜像文件名、校验值、电脑路径、MAC、序列号等本机私密信息不在本文件记录。

## 与斐讯 N1 对比

下表本机一列为实测值，N1 一列为公开规格。

| 项目 | 本机 B863AV3.1-M2 | 斐讯 N1 |
|---|---|---|
| SoC / CPU | S905L3A-B，4× Cortex-A53，最高 1.8 GHz，32 位 | S905D，4× Cortex-A53 @1.5 GHz，Mali-450 |
| 内存 / 存储 | 2 GB / 8 GB | 2 GB DDR3 / 8 GB eMMC |
| 系统 | Android 9 第三方移植 ATV 镜像 | Android 7.1，可刷 CoreELEC、Armbian、OpenWrt |
| 网络 | 有线（速率未实测）；本镜像移除 Wi-Fi，蓝牙未实测 | 千兆网口 + 双频 WiFi 5 + 蓝牙 4.1 |
| H.264 / HEVC | 硬解可用 | 硬解可用，4K60 HDR |
| VP9 | 不可用：硅片无 VP9 引擎，镜像 OMX 为移植残留空壳 | 硬解支持 |
| AV1 | 无 | 无 |
| 接口 / 扩展 | 未单独盘点 | HDMI 2.0a 4K@60，2× USB 2.0 |
| 可玩性 | 运营商盒子，仅第三方 ATV 镜像 | CoreELEC 播放、Armbian NAS/下载机、OpenWrt 旁路由等固件生态成熟 |

本地 4K / VP9 / 高码率片源，以及旁路由、NAS、下载机、Linux 玩法，N1 更强；本机只适合已配好的 ATV 轻量日常使用。两台都不支持 AV1。

## 未实测

蓝牙配对、语音助手、投屏；实体遥控器按键与多日日常使用尚未复测。
