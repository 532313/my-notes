<!-- notebook: {"version":1,"title":"GsyTrace 面试 112 问 · 总索引与使用说明","notebook":"GsyTrace 面试复盘","created":"2026-12-17T15:56:21Z","updated":"2026-12-17T15:56:21Z","favorite":false,"trashed":false,"source":null} -->

# GsyTrace 面试 112 问 · 总索引与使用说明

这份复盘把两场面试和后续追问合并成了 **112 个编号问题**。问题顺序保持原样，方便你和面试录音逐条对照。内容以 **GsyTrace `v1.0.3`（提交 `5d4859f`）** 的源码、简历和实板验收记录为准。早期 M0–M7 的讲解仍以历史发布 `v1.0.0`（`abb9fb8`）为参照，遇到版本差别时以本组复盘写明的 1.0.3 事实为准。

> 读数说明：每道题都尽量区分三件事。第一，**源码实际怎么写的**；第二，**实板真正测过什么**；第三，**目前只是建议、没有验证的想法**。面试里把这三件事分开，比把“我知道”说成“我做过”更可信。

## 112 问怎么分篇

| 分篇 | 覆盖题号 | 主要内容 | 适合什么时候看 |
|---|---|---|---|
| [01 · 自我介绍、板级适配与触摸](#note/notes%2Fgsytrace-interview-01-board.md) | Q1–Q13 | 自我介绍、岗位方向、双板分工、U-Boot、内核、Buildroot、设备树、I²C 引脚复用、触摸坐标 | 面试前热身，遇到板级和驱动问题 |
| [02 · 采集、队列、H.264 与 MP4](#note/notes%2Fgsytrace-interview-02-media.md) | Q14–Q26 | 多线程录制、VI 到 VENC、有界队列、P 帧与 IDR、MP4 封装、掉电 | 音视频链路和项目深挖 |
| [03 · ALSA、SD 卡与断线续传](#note/notes%2Fgsytrace-interview-03-sync.md) | Q27–Q38 | 音频采集、ALSA、ASoC、SD 卡异常、WebSocket、SQLite、ACK、断点续传 | 可靠性和双板通信 |
| [04 · LVGL、回放、C++ 基础与模型链路](#note/notes%2Fgsytrace-interview-04-ui.md) | Q39–Q50 | LVGL 移植与线程安全、回放声画同步、按钮流程、代码归属、移动语义、TCP 与业务 ACK、RKNN 到 RKLLM | 小屏、C++ 和 AI 部署结合题 |
| [05 · 项目陈述、显示排障与通用工程](#note/notes%2Fgsytrace-interview-05-project.md) | Q51–Q65 | 多版自我介绍、项目难点、屏幕反色、SPI 模式、反转字符串和链表 | 让项目叙述更自然 |
| [06 · 模型部署、项目边界与查询优化](#note/notes%2Fgsytrace-interview-06-model.md) | Q66–Q80 | 项目起点、兴趣方向、RKNN/RKLLM、量化、图注误判、自动理解操作、检索效率 | 被追问 AI 和“项目还缺什么” |
| [07 · Python、智能指针、容器与线程同步](#note/notes%2Fgsytrace-interview-07-cpp.md) | Q81–Q99 | Python 装饰器、`unique_ptr`、`map` 与 `unordered_map`、`malloc` 与 `new`、`vector`、互斥锁与条件变量 | C/C++ 基础题 |
| [08 · 多源 BFS 与二维最近零距离](#note/notes%2Fgsytrace-interview-08-bfs.md) | Q100–Q112 | 题目假设、暴力搜索的复杂度问题、多源广度优先搜索、逐行口述追问 | 代码题和当场讲思路 |

## 先记住这 12 个硬事实

1. **录制主语言**：采集和录制模块主要用 **C11 + pthread**（POSIX 线程）；C++17 主要用于双板 WebSocket 客户端和 RKLLM 原生封装；Hub、语音复盘、图注和回放准备主要用 Python。
2. **视频链路**：SC3336 摄像头 → MIPI/CIF/ISP → **VI（Video Input，视频输入）** 输出 NV12（YUV420SP）→ **VENC（Video Encoder，视频编码器）** 做 H.264 硬编码。代码用 `RK_MPI_SYS_Bind()` 把 VI 和 VENC 直接绑定，用户态拿到的是编码后的包。
3. **视频参数**：1920×1080、25 fps（frames per second，每秒帧数）、H.264 CBR（Constant Bit Rate，恒定码率）目标码率字段值 4096、GOP（Group of Pictures，图像组）25。
4. **有界队列**：64 个包槽位，同时限制总载荷 4 MiB（Mebibyte，兆字节）。队满返回 `VIDEO_PUSH_FULL`，本次录制显式失败收尾，不静默丢帧。
5. **MP4 切段**：识别 H.264 的 NAL（Network Abstraction Layer，网络抽象层）类型，SPS 是 7、PPS 是 8、IDR 是 5。达到约 10 秒后，等下一个 IDR 再封旧段、开新段；正常停止时尾段可直接封尾。
6. **MP4 封装库**：使用仓库自带的 minimp4，核心调用是 `MP4E_open()`、`MP4E_add_track()`、`MP4E_set_sps()`、`MP4E_set_pps()`、`MP4E_put_sample()` 和 `MP4E_close()`。它写容器，不负责 H.264 编码。
7. **掉电边界**：普通 MP4 在正常关闭时才写 `moov` 索引。当前正在写、未正常关闭的 `.part` 可能没有 `moov`，不能保证播放；之前正常封尾并同步的段通常能独立播放。**没有做过真实拔电实验**，只用合成 H.264 做过中断对照。
8. **音频链路**：ALSA 打开 `hw:0,0`，采集 16 kHz、16 bit、双声道交错 PCM，按 `mic` 选择左声道或右声道，保存为单声道 WAV。每 160000 个样本切约 10 秒。
9. **清单提交**：RV1106 上报 `session.json` 和 `segments.jsonl`；RK3576 用 SQLite 的 `BEGIN IMMEDIATE` 把会话和分片放进同一事务，`commit()` 成功后才发 `manifest.ack`。同一会话重复提交内容一致返回 `already_present`，内容不同报冲突。
10. **原片续传**：接收端以 `.part` 文件的真实字节数为偏移，发 `original.request`；每块最多 64 KiB（Kibibyte，千字节），前 8 字节是大端偏移，写入后 `fsync` 再回 `chunk_ack`；收齐后核对长度和 SHA-256，再 `os.replace()` 原子改名。
11. **小屏回放**：Hub 用 FFmpeg 把原片抽成 160×90、10 fps 的 RGB565 画面，并把同一时间段的 16 kHz 单声道 PCM 每 100 毫秒对齐打包成 GSY6 短片。RV1106 下载后用 `wget` 落到临时文件、`mmap` 映射，用 `snd_pcm_writei()` 播放原声，用 `written - snd_pcm_delay()` 估算正在播放的位置，驱动画面切帧。
12. **模型图注**：RK3576 的视觉输入缩放到 448×448 RGB，RKNN 视觉编码器输出特征，整理成 token-major 的 `image_embed`，放进 `RKLLMInput` 的多模态字段，再由 Qwen3.5-0.8B（`W4A16_G128`）通过 `rkllm_run()` 生成图注。**帧来源能核对，图注内容仍有人工误判，没有完成量化前后完整准确率评测。**

## 实板数字只按原场景引用

| 数字 | 含义 | 口径 |
|---|---|---|
| 热缓存首帧约 7.92 秒、冷缓存约 20.88 秒 | M6 从点击 Play 到第一帧刷新的总等待时间，短片约 8 秒 | 来自 M6 实板 `play.log`，热缓存约 7916.57 ms、冷缓存约 20879.45 ms；它包含整段短片下载，不等于解码耗时 |
| 手动跳转约 47–51 毫秒 | 拖动进度条松手到新画面刷新 | 实板两次约 47.40 ms、51.35 ms；短片已在本机 mmap，无需重新下载 |
| 回放约 9.997–10.002 fps | 应用层 fb0 刷新统计 | 是每 100 毫秒槽位驱动出的显示刷新率，**不是 LCD（Liquid Crystal Display，液晶显示屏）物理扫描率** |
| 声画估差约 14.93–14.997 毫秒 | 用 `snd_pcm_delay()` 估算的音频播放位置和画面时间戳之差 | 是应用估算值，不是外部示波器测量 |
| 单次图注约 11.6–12.2 秒 | 三个真实样本的 RKNN+RKLLM 总耗时 | 当前每次启动 worker 都会初始化模型，未做完整分阶段剖析，不能直接归因于 NPU 算力 |
| 早期原型连续录 1 小时，342 个视频段 + 360 个音频段共 702 个原件通过 SHA-256，XRUN 0 次 | 早期采集原型的长稳验收 | **不能直接说成 GsyTrace 1.0.3 当前版本实测**，版本和脚本都可能不同 |

## 每个回答都套这个四步

1. **先给结论**：一句话说清“是什么、为什么”。
2. **再说项目落点**：点出文件、函数、结构体或日志，最好说明谁创建、谁释放、失败后怎么办。
3. **补边界**：哪些测过，哪些没测；哪些是 SDK 提供的能力，哪些是自己写的胶水逻辑。
4. **留一个追问入口**：对方追问时，从缓冲区生命周期、事务一致性、时间同步或复测证据继续展开，不急着堆名词。

## 最常用的 30 秒项目开场

> GsyTrace 是一个面向硬件调试和实验过程回看的双板系统。RV1106 靠近摄像头和麦克风，用 Rockchip MPI 把 VI 直接绑定到 VENC，编码 1080p、25 fps 的 H.264，并按 IDR 边界切成约 10 秒一段的 MP4，同时用 ALSA 采集 16 kHz 单声道 WAV 写到 SD 卡。采集和写盘用有界队列解耦，队满时显式报错，不静默丢 P 帧。RK3576 负责 SQLite 会话清单、离线语音转写、RKNN/RKLLM 单帧图注和回放短片服务。两板通过 WebSocket 同步清单，原片传输用 `.part` 字节偏移继续，完成后校验 SHA-256。小屏回放时由音频播放位置驱动 RGB565 画面，尽量保证声画一致。

## 继续阅读

[01 · 自我介绍、板级适配与触摸 →](#note/notes%2Fgsytrace-interview-01-board.md)

[回到 GsyTrace 应用层总览](#note/notes%2Fgsytrace-overview.md)
