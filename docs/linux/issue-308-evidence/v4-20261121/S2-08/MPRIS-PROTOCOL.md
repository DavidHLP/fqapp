# S2-08：系统朗读的私有 MPRIS 协议

2026-11-30 19:41–19:44 PST。**MPRIS 协议 verified（静默合成）**：在私有 bus 上定位到应用本体的 owner，读取系统朗读会话的能力、状态、音量和语速，并用 `Pause`/`Play`/`Stop` 控制；状态变化与 Speech Dispatcher 的 `CANCEL SELF`、`SPEAK`、客户端断开逐条对应。

这不是 A3。A3 仍要求 A2 的可听媒体会话；本轮没有可听输出，也没有验证物理媒体键。

## 环境与 owner

v4 候选 B：`fqapp 1.0.207-1`，进程 PID 5290。私有 D-Bus 上：

```
PID=5290
Comm=fqapp
Exe=/usr/lib/fqapp/fqapp
UniqueName=:1.236
```

[owner 记录](owner.txt)

为了让控制窗口足够长，ALSA `null` 改为文件插件写入 FIFO，由常驻读端以约 164 KB/s 消费；数据仍然丢弃，没有任何可听声音。Speech Dispatcher 仍是 `espeak-ng` 与 `zh`/cmn 音色。

## 活跃期属性

开始「从本段听」后，MPRIS 从 `Paused` 进入 `Playing`，读取到：

| 属性 | 值 |
| --- | --- |
| `PlaybackStatus` | `Playing` |
| `CanControl` | `true` |
| `CanPlay` | `true` |
| `CanPause` | `true` |
| `CanSeek` | `false` |
| `CanGoNext` | `false` |
| `CanGoPrevious` | `true` |
| `Volume` | `0.5` |
| `Rate` | `1` |
| `Position` | `43269` µs |
| `MinimumRate` / `MaximumRate` | `0.25` / `4` |
| `Metadata` | `mpris:trackid=/track/1`，标题 `系统朗读 · 第三章 活跃朗读关窗`，专辑 `chinese-tts-three-chapters` |

[属性记录](probe.log)

根接口 `org.mpris.MediaPlayer2` 同时读取到：`Identity=fqapp`，`CanRaise=false`，`CanQuit=false`，`HasTrackList=false`，`SupportedUriSchemes`/`SupportedMimeTypes` 为空；未提供可选的 `DesktopEntry`。[根属性记录](root.log)

## 控制与 SSIP 对应

| 控制 | MPRIS 返回 | 应用状态 | SSIP/服务端 |
| --- | --- | --- | --- |
| `Pause` | 0 | `Paused` | `CANCEL SELF` 于 19:41:37.204 |
| `Play` | 0 | `Playing` | 下一句 `SPEAK` 于 19:41:37.981，`BEGIN` 紧随 |
| `Stop` | 0 | 名称消失 | `CANCEL SELF` 与客户端断开均在 19:41:39.019 |
| `set Volume 0.25` | 0 | 读回 `0.25` | `SET SELF VOLUME -50` |
| `set Rate 1.5` | 0 | 读回 `1.49485` | `SET SELF RATE 29` |

Pause 后应用没有立即提交下一句；直到 Play 之后才出现新的 `SPEAK`，说明控制作用于朗读队列，而不只是修改 MPRIS 状态。[Pause/Play/Stop 服务端记录](pause-play.txt) · [Volume/Rate 记录](volume-rate.txt) · [控制返回与读回](controls.log)

UI 对应：暂停后段落高亮保留，底部胶囊显示「继续播放」。[暂停截图](paused.png) · [播放期截图](playing.png)

## 边界

- 输出仍是静默 FIFO；SSIP 的 `BEGIN`/`END` 表示模块完成本次喂音，FIFO 仍有缓冲，因此本记录不是可听时长或人耳听感测量。
- `CanGoPrevious=true` 是应用实际暴露的值；本轮没有验证上一章/下一章导航语义，不把暴露值写成已通过的控制。
- TTS 不要求 `Seek`，`CanSeek=false` 为实际值，不补造控制。
- 未接物理键盘/全局媒体键；私有 bus 的协议结果不替代全局键验收。
- `#308` 保持打开；A2 与 A3 均未因本结果放行。
