<!-- notebook: {"version":1,"title":"面试复盘 03 · ALSA、SD 卡与断线续传","notebook":"GsyTrace 面试复盘","created":"2026-12-17T15:56:21Z","updated":"2026-12-17T15:56:21Z","favorite":false,"trashed":false,"source":null} -->

# 面试复盘 03 · ALSA、SD 卡与断线续传

本篇覆盖原清单 **Q27–Q38**。重点是把“本地可靠落盘”和“网络恢复补传”讲成两条独立链路：**录制不依赖网络，网络只负责后来上报和按需取片**。

[返回 112 问总索引](#note/notes%2Fgsytrace-interview-index.md) · [上一篇 02 · 采集与 MP4](#note/notes%2Fgsytrace-interview-02-media.md) · [下一篇 04 · LVGL、回放与模型链路](#note/notes%2Fgsytrace-interview-04-ui.md)

## Q27 · 音频采集链路是什么

**考点与原理**

ALSA（Advanced Linux Sound Architecture，高级 Linux 声音架构）用 **PCM（Pulse-Code Modulation，脉冲编码调制）** 接口把声卡中的声音样本交给应用。理解音频链路要抓住四个量：

- 采样率：16 kHz（Hz，赫兹），每秒 16000 个采样点；
- 位宽：16 bit，有符号小端 `S16_LE`；
- 通道：硬件双声道交错，代码再从其中选左声道或右声道；
- 单位：`snd_pcm_readi()` 的返回值是**采样帧数**，一帧双声道包含左右两个样本。

**GsyTrace 落点**

`m2/audio_capture.c`：

1. `snd_pcm_open(&pcm, "hw:0,0", SND_PCM_STREAM_CAPTURE, SND_PCM_NONBLOCK)` 打开声卡 0、设备 0 的采集流。
2. `snd_pcm_set_params()` 设置 `S16_LE`、`SND_PCM_ACCESS_RW_INTERLEAVED`（交错）、双声道、16 kHz、软件重采样关闭，并传入 500000 微秒（约 0.5 秒）的延迟参数。
3. 配置 ALSA 单调时钟时间戳；两路 ready 后调用 `snd_pcm_start()`。
4. 循环中 `snd_pcm_wait(pcm, 100)` 等数据，`snd_pcm_readi(pcm, stereo, 640)` 每次最多读约 40 ms；按 `stereo[i * 2 + r->mic]` 抽单声道。
5. 第一次读样本时，用 `snd_pcm_status_get_htstamp()` 和 `snd_pcm_status_get_delay()` 把“缓冲里还没播完/还没取完的帧数”扣除，估算首样本时间；以后按累计样本数推算时间。
6. 音频块进入 50 块环形队列，写盘线程每 160000 个样本封一个 WAV，约 10 秒；结束时修正 WAV 头。

**可直接回答**

> 音频线程用 `snd_pcm_open()` 打开 `hw:0,0`，模式是采集、非阻塞。`snd_pcm_set_params()` 设为 S16_LE 小端 16 位、双声道交错、16 kHz。两路都准备好后显式调用 `snd_pcm_start()`，再用 `snd_pcm_wait()` 等待数据，`snd_pcm_readi()` 每次最多读 640 帧，大约 40 毫秒。读取后按 `stereo[i * 2 + mic]` 选出左声道或右声道，组成单声道样本。第一次读样本时我读取 ALSA 单调时钟，并扣除设备延迟，之后按累计样本数推算时间。样本送入音频队列，写线程每 160000 个样本切一个 WAV 分片，并在结束时修正 WAV 头。项目只做 PCM 保存，不在这条链路里编码 Opus 或 AAC。

**常见追问**

- **“为什么先读双通道再选一路？”** 回答：声卡硬件一次输出的是交错双声道数据，`stereo[i*2]` 是左，`stereo[i*2+1]` 是右。软件按 `mic` 参数选一路，能避免重新配置硬件通道。
- **“采样帧和视频帧一样吗？”** 回答：名字相同，含义不同。音频一帧是同一采样时刻的两个通道样本；视频帧是一幅图像。
- **“为什么要扣 ALSA delay？”** 回答：`snd_pcm_status` 取得的时间戳对应驱动/硬件状态，`delay` 表示缓冲里还有多少帧未走完，不扣除会让首样本时间偏移几十毫秒。

## Q28 · ALSA 全称与职责

**考点与原理**

**ALSA（Advanced Linux Sound Architecture，高级 Linux 声音架构）** 包含两部分：

- 内核侧：声卡、PCM、控制接口和 DMA；
- 用户态库 `alsa-lib`：提供 `snd_pcm_open()`、`snd_pcm_readi()`、`snd_pcm_writei()`、`snd_pcm_delay()` 等 API。

**XRUN** 是音频缓冲运行异常。采集端读得不够快叫 **overrun**，播放端写得不及时叫 **underrun**，常见错误码 `EPIPE`。

**GsyTrace 落点**

采集链路用 `snd_pcm_readi()`；回放链路 `m6/player.c` 用 `snd_pcm_writei()` 写原声，再用 `snd_pcm_delay()` 估算实际播放位置。采集端遇到 XRUN 会打印 `[audio] XRUN` 并退出，没有做无缝恢复。

**可直接回答**

> ALSA 是 Advanced Linux Sound Architecture，Linux 高级声音体系结构。它包括内核里的声卡、PCM 和控制接口，以及用户态 `alsa-lib`。应用通过 `snd_pcm_readi()` 采集、通过 `snd_pcm_writei()` 播放，通过 `snd_pcm_delay()` 查询声卡里还没播完的帧数。保存 WAV 文件头和分段是应用自己做的。XRUN 是音频缓冲运行异常，采集端读太慢叫 overrun，播放端写太慢叫 underrun，常见错误是 EPIPE。当前采集遇到 XRUN 会报错退出，没有做无缝恢复。

**常见追问**

- **“ALSA 和驱动是什么关系？”** 回答：内核 ALSA 框架和板级驱动负责把声卡、DMA、时钟、音频通路注册成 PCM 设备；应用通过 alsa-lib 调这些 PCM 设备，不直接操作寄存器。
- **“为什么会 XRUN？”** 回答：采集时应用读得不够快，环形缓冲被覆盖；播放时应用没及时补数据，硬件没有样本可播。它反映的是实时调度、缓冲大小和负载匹配问题。

## Q29 · ASoC 分哪几部分

**考点与原理**

**ASoC（ALSA System on Chip，面向片上系统的 ALSA 音频框架）** 把板级音频拆成三块：

- **Platform**：处理器侧的音频接口、PCM、DMA；
- **Codec**：音频编解码芯片及其驱动，负责模数/数模转换、增益和音频通路；
- **Machine**：板级连接关系，描述“哪个 CPU 接口接哪个 Codec、时钟和路由怎么连”。

注意这里的 **Codec** 是硬件音频编解码器，不是 AAC、Opus 这种压缩音频格式。

**GsyTrace 落点**

底层声卡和 ASoC 驱动来自 SDK，GsyTrace 做的是用户态 ALSA PCM 采集，以及回放时的 PCM 写入和音频时钟估算。不要把应用层采集说成自己写了 ASoC 驱动。

**可直接回答**

> ASoC 是 ALSA System on Chip，面向片上系统的音频框架。经典上分 Codec、Platform 和 Machine。Codec 负责模数和数模转换、增益与音频通路，例如音频编解码芯片。Platform 负责处理器侧数字音频接口和 PCM、DMA 数据搬运。Machine 负责把板上的处理器和 Codec 连成一张声卡，描述时钟、路由和连接关系。这里的 Codec 指硬件音频编解码器及其驱动，不是 AAC、Opus 这种压缩格式。GsyTrace 里底层声卡和 ASoC 驱动来自 SDK，我做的是上层 ALSA PCM 采集和 WAV 存储。

**常见追问**

- **“Machine 驱动解决什么问题？”** 回答：同一颗 SoC 可以接不同 Codec，Machine 描述具体板级连接、DAI 链接、时钟和路由。
- **“Codec 在项目里可能是哪颗芯片？”** 回答：如果平台用外部音频编解码芯片，需要按原理图和声卡驱动确认；面试里只讲角色即可，不要去猜具体芯片型号。

## Q30 · SD 卡实际是什么文件系统

**考点与原理**

Linux 能挂载并不等于你亲自选了某个文件系统。要以 `/proc/mounts`、`mount` 或历史板外备份里的 `board.json` 为准。**vfat** 是 Linux 对 FAT 文件系统家族的驱动名称，单凭 vfat 不能严格断言一定是 FAT32，也可能是其他 FAT 变体。

**GsyTrace 落点**

历史挂载记录显示 `/dev/mmcblk1p1` 挂载到 `/mnt/sdcard`，类型是 `vfat`，不是 ext3。项目沿用了卡上原有格式，没有专门把它改成 ext3。切段的主要原因是独立解码、缩小单文件故障范围、方便按需传输；如果确定是 FAT32，4 GiB 单文件上限只是额外考虑。

**可直接回答**

> 我查到的历史挂载记录显示，录像卡是以 vfat 类型挂载的，属于 FAT 文件系统家族。我当时沿用了卡上原有格式，没有专门选择 ext3。现场那次是 Linux 的 vfat 驱动识别并挂载的，但仅凭挂载类型不能严格判断是 FAT32 还是其他 FAT 变体，需要再看分区卷信息。FAT 家族的卡通常可以直接插到 Windows 读取。切段的主要目的还是独立解码、缩小故障范围和方便按需传输，FAT32 单文件大小限制只是额外考虑。

**常见追问**

- **“为什么面试时我先说 ext3 是错的？”** 回答：ext3 是 Linux 常见文件系统，但 SD 卡上更常见的是 FAT 家族；没有查挂载记录就凭印象回答不可靠。后续按 `/proc/mounts` 和历史记录改为 vfat。
- **“FAT32 单文件最大能有多大？”** 回答：常见 FAT32 卷的单文件上限约为 4 GiB（Gibibyte，二进制千兆字节）减 1 字节；切段能避免单个文件过大，但当前分段主要不是为了卡限额。

## Q31 · 热插拔、写满、损坏、写失败怎么处理

**考点与原理**

“代码有保护”和“所有异常都实板测过”是两回事。可以把回答拆成两层：**已经写在 `session_store.c` 的防误写保护**，以及**还没有做完整实卡破坏性测试**。

**GsyTrace 落点**

`m2/session_store.c` 做了几件事：

- `session_store_begin()` 先 `open()` 和 `realpath()` 挂载目录，再通过 `check_mount()` 检查保存的 `mount_fd` 与当前挂载点和 `/` 的设备号、inode；
- 读取 `/proc/self/mounts`，确认 `/mnt/sdcard` 仍是 `rw`，防止卸载后误写根文件系统；
- `check_space()` 检查 `ST_RDONLY` 并读取 `fstatvfs()`，默认预留 **256 MiB**，空间不足直接返回 `ENOSPC`；
- 录制主循环定期 `session_store_check()`，发现错误时停止本次录制；
- 打开分片时在挂载目录下用 `openat()`，写入错误会向线程传播；
- 进程重启时 `recover_sessions()` 会把状态仍是 `recording` 的会话恢复成 `interrupted`，不会把中断会话标成 complete。

**没有验证的部分要明确说**：没有把真实 64 GB SD 卡填满，没有完成热拔卡、损坏卡和写入中途 EIO 的完整恢复验收。

**可直接回答**

> 录制开始和打开每个分片时，`session_store.c` 会通过已打开的挂载目录检查设备号和 inode，防止 SD 卡卸载后误写到系统根文件系统。它还会检查 `/proc/self/mounts` 里的 `rw` 标志，并用 `fstatvfs()` 保证剩余空间高于预留值，默认预留 256 MiB。写入、同步和摘要过程中报 ENOSPC、EROFS、EIO 等错误时，会停止采集并尽力把会话记为 interrupted。需要诚实说明的是，我没有把一张真实卡填满，也没有完成拔卡、损坏卡的完整恢复验收。下一步我会用较大的 `--reserve-mib` 测空间不足启动失败，再用隔离小容量卷或故障注入覆盖录制中途写失败。

**常见追问**

- **“怎么防止卡被拔掉后写到根文件系统？”** 回答：不是只保存一个路径字符串。程序持有挂载目录 fd，检查它的设备号和 inode 与当前挂载点一致，并用 `openat()` 在该 fd 下创建文件；卸载后检查失败就停止。
- **“为什么只预留 256 MiB？”** 回答：给文件系统和临时元数据留余量，避免百分之百写满；这个值是工程默认值，不同卡和文件系统要按实测调整。

## Q32 · 怎么不用填满 64GB 就测试写满

**考点与原理**

写满测试分两层：**启动前空间不足**和**录制中途空间耗尽**。只测第一层不能说明中断处理一定正确，因为写入过程中还可能遇到 ENOSPC、只读切换和 fsync 失败。

**GsyTrace 落点**

`m2/recorder.c` 支持 `--reserve-mib N`，会把 `reserve_bytes` 传给 `session_store_begin()`。如果把预留值设得比当前可用空间还大，程序应在开始录制前就拒绝启动。

第二层应使用独立测试卷或故障注入：

1. 准备一个隔离的小容量卷或测试分区，不碰正式录像卡；
2. 在录制中途制造空间不足、只读或写失败；
3. 观察程序是否停止采集、尝试封尾、把会话标成 `interrupted`；
4. 检查已完成的旧分片仍能解码；
5. 检查没有误写到根文件系统。

**可直接回答**

> 最好分两层。第一层把 `--reserve-mib` 设得比当前可用空间还大，验证程序在开始录制前就拒绝启动。第二层用独立的测试卷或故障注入模拟录制中途空间耗尽、变成只读和写入失败，检查它是否停止录制、保证旧文件仍可解码、不会误写到根目录，并把本次会话标成不完整。只做第一层不能说明中途失败处理正确。

**常见追问**

- **“用 `dd` 填满真实卡可以吗？”** 回答：可以作为极端场景，但会破坏卡上其他数据，不适合反复测；隔离卷或故障注入更可控。
- **“测完怎么确认程序没写坏根文件系统？”** 回答：提前比较根文件系统可用空间和设备号，检查挂载检查日志，并确认代码路径只在挂载 fd 下 `openat()`。

## Q33 · 为什么选 WebSocket，不用裸 TCP 或普通 HTTP

**考点与原理**

- **TCP（Transmission Control Protocol，传输控制协议）** 只提供可靠、有序的字节流，不保留应用消息边界；粘包、拆包、长度字段、心跳都要自己设计。
- **HTTP（Hypertext Transfer Protocol，超文本传输协议）** 是请求/响应模型，普通请求由客户端发起；服务端反向推数据要靠轮询、长连接或额外协议。
- **WebSocket** 先做一次 HTTP 升级，之后在 TCP 上提供双向消息帧，既能传文本控制消息，也能传二进制块。

**GsyTrace 落点**

清单提交只用一次请求也能用 HTTP，但原片通道需要 Hub 主动发 `original.request`，RV1106 再发二进制分块，Hub 回 `chunk_ack`。这种双向控制在这里更自然。1.0.3 复用同一套 WebSocket 客户端完成 `/sync` 和 `/originals`，没有实现实时直播。

**可直接回答**

> 裸 TCP 只提供可靠有序字节流，不保留消息边界，应用要自己做长度字段、粘包拆包和心跳。WebSocket 在 TCP 上提供文本和二进制消息边界，也支持全双工。GsyTrace 最需要双向性的是原片通道：RV1106 主动连上 Hub 后，Hub 可以反向发 `original.request`，随后 RV1106 发送二进制分块，Hub 回 `chunk_ack`。普通 HTTP 也能通过轮询和 Range 实现类似功能，但对这种双向控制和分块确认，WebSocket 更自然。清单提交只用一次请求也可以，但我复用了同一套 WebSocket 客户端。这个版本没有做实时直播，也没有把 HTTP 说成不能断点续传。

**常见追问**

- **“TCP 已经可靠了，为什么 WebSocket 还要 ACK？”** 回答：TCP 的 ACK 保证字节到达 TCP 接收缓冲，不等于业务事务已经写进 SQLite 或文件已经 `fsync`。WebSocket/TCP 连接断开后，发送端不知道业务层有没有处理成功，所以还需要业务级 ACK 和幂等。
- **“HTTP Range 不就能续传吗？”** 回答：可以。HTTP Range 适合单方向取文件，WebSocket 更适合双向消息控制；选择协议要看交互模式，不是 HTTP 做不到。

## Q34 · WebSocket 怎么建立连接

**考点与原理**

WebSocket 建连分两层：

1. TCP 三次握手；
2. 在同一 TCP 连接上发 HTTP/1.1 升级请求。

请求里有：

- `Upgrade: websocket`
- `Connection: Upgrade`
- `Sec-WebSocket-Key: <随机值的 Base64>`
- `Sec-WebSocket-Version: 13`

服务端验证后返回：

- `HTTP/1.1 101 Switching Protocols`
- `Upgrade: websocket`
- `Connection: Upgrade`
- `Sec-WebSocket-Accept: Base64(SHA-1(Key + GUID))`

之后才进入 WebSocket 帧通信。若使用 `wss://`，TCP 与 HTTP 升级之间还要做 TLS 握手。

**GsyTrace 落点**

客户端使用 WebSocket++ 和 Boost.Asio，升级细节由库完成；升级完成后，业务层还发 `hello`，Hub 检查版本、设备类型和 `device_id`，回 `hello_ack`。当前 `/sync` 和 `/originals` 使用 `ws://` 明文。

**可直接回答**

> 先建立 TCP 连接，然后客户端发 HTTP/1.1 GET 升级请求，携带 `Upgrade: websocket`、`Connection: Upgrade`、`Sec-WebSocket-Key` 和版本 13。服务端校验后返回 101 Switching Protocols 和 `Sec-WebSocket-Accept`，之后才进入 WebSocket 帧通信。GsyTrace 使用 WebSocket++ 和 Boost.Asio，这些升级细节由库完成。连接打开后，代码还会发业务层 hello，Hub 检查版本、类型和 `device_id`，回复 `hello_ack`。当前 `/sync` 和 `/originals` 使用 `ws://` 明文，没有做 TLS。如果使用 `wss://`，会在 TCP 和 HTTP 升级之间先做 TLS 握手。

**常见追问**

- **“为什么要 `Sec-WebSocket-Accept`？”** 回答：服务端对客户端的 Key 做固定算法变换，证明它确实理解 WebSocket 升级，避免普通 HTTP 代理误把连接当普通请求。
- **“升级之后协议还是 HTTP 吗？”** 回答：不是。101 之后双方按 WebSocket 帧格式收发，文本和二进制帧有自己的头、掩码和长度字段。

## Q35 · 哪一项功能你能讲清楚技术栈、实现和理由

**考点与原理**

面试官在找“你自己能负责讲清楚的部分”。选一个有**校验、事务、幂等和故障注入**的功能：清单同步。

**GsyTrace 落点**

RV1106 侧 `m3/catalog.cpp` 的 `load_catalog()`：

- 读取 `session.json`，只接受 `version = 1`、`state = "complete"`、UUID 合法、时间范围合法的会话；
- 逐行读取 `segments.jsonl`，每行最多 1024 字节；
- 校验 `track`、`seq`、文件名格式、起止时间、`bytes`、64 位十六进制 SHA-256；
- 用 `std::set` 去重 `(track, seq)`；
- 空清单、重复项、非法内容都会拒绝。

Hub 侧 `m3/hub.py` 的 `validate_manifest()` 再检查一次消息外壳和字段，不信任发送端。`m3/store.py` 的 `store_manifest()`：

- 关闭自动提交，使用 `BEGIN IMMEDIATE` 拿写事务；
- 查 `(device_id, session_id)`；
- 不存在就插入 `sessions` 和 `segments`；
- 已存在则比较会话元数据和完整分片列表，一致返回 `already_present`，不一致抛出 `ManifestConflict`；
- `commit()` 成功后才返回；任何异常回滚。

`m3/hub.py` 只有在 `store_manifest()` 返回后才发送 `manifest.ack`，把 ACK 对应到“数据库已提交”这个事实。

**可直接回答**

> 我最能讲清的是清单同步。RV1106 的 `load_catalog()` 先读取 `session.json`，只接受 `state` 为 `complete` 的会话，再逐行读取 `segments.jsonl`，校验 UUID、文件名、序号、时间和 SHA-256。Hub 的 `validate_manifest()` 再验证一遍。`store_manifest()` 用 `BEGIN IMMEDIATE` 开启 SQLite 事务，把 `sessions` 和 `segments` 一起写入。如果同一 `device_id + session_id` 已存在，它会比较完整内容，完全一致返回 `already_present`，不一致就报冲突。只有数据库 `commit()` 成功后才发 `manifest.ack`。这样即使 ACK 丢失后小板重发，也不会产生重复数据。

**常见追问**

- **“为什么不先发 ACK 再写库？”** 回答：那样发送端以为已经提交，接收端重新启动或写库失败后数据就不一致了。ACK 必须代表业务事务真的完成。
- **“如果数据库写成功，但 ACK 在空中丢了？”** 回答：RV1106 会重发同一会话清单；Hub 查到内容一致返回 `already_present`，再发 ACK，这就是幂等。

## Q36 · 主要调 SDK 接口，你的工作怎么体现

**考点与原理**

不要把“调用 SDK”说成没有工程价值，也不要假装自己实现了 H.264 编码算法。应用层的价值在于**按接口契约管理缓冲、时间、并发、文件和故障**。

**GsyTrace 落点**

一个真实例子是 M1 的取包偏移 bug：旧实现要求每个 VENC 包的偏移都是 0，结果第一包偏移 0 能写入，第二包偏移 6912 被自己拦下，文件只有第一包。修正后保留包数、有效长度、缓冲大小检查，改成“先复制数据、再归还 VENC 缓冲”。后续又补上队列、时间戳、IDR 切段、清单、摘要和断点续传。

**可直接回答**

> 我没有实现 H.264 编码算法，厂商的 MPI 负责编码，我负责按接口契约管理缓冲区、时间戳、队列和文件。比如 M1 曾出现只写出第一包的问题。我把取包日志和写文件日志分开看，发现第一包长度 6850、偏移 0，第二包长度 1964、偏移 6912，但原代码硬性要求偏移为 0，把第二包自己拦掉了。修正后我保留包数、有效长度和缓冲区大小检查，先拷贝再归还 VENC 缓冲。M2 又加了队列、时间戳、IDR 切段和摘要。我的价值是把编码器的输出可靠地变成可恢复的文件。

**常见追问**

- **“SDK 里最关键的知识是什么？”** 回答：缓冲生命周期的契约。哪些调用返回借用的内存、什么时候必须归还、出错时谁负责释放，这些比记住某个函数名更重要。
- **“如果 SDK 返回异常怎么办？”** 回答：检查返回值、长度、句柄和缓冲大小，错误路径按资源状态反向清理，不让失败会话变成“完整录像”。

## Q37 · 断线录制和重连补传怎么实现

**考点与原理**

把三个层面分开：

1. **录制**：不依赖网络，数据先落到 SD 卡。
2. **清单**：恢复网络后提交 `session.json` 和 `segments.jsonl`，用事务和幂等保证一致。
3. **原片**：只有 Hub 需要时才请求某个分片，按 `.part` 的已确认字节数续传，最后校验摘要。

**GsyTrace 落点**

- `m3-sync --watch` 扫描 SD 卡会话目录，只提交 `load_catalog()` 返回 `complete` 的会话。
- 失败后按 1、2、4、8、15 秒退避，成功回到 1 秒；对反复失败会话按 UUID 轮转，避免一个坏目录挡住其他会话。
- 清单以 `(device_id, session_id)` 幂等。
- `OriginalReceiver.transfer()` 根据 `.part` 文件长度发 `original.request`。
- RV1106 的 `OriginalSender` 检查请求里的长度、SHA-256 与本地清单一致，用 `pread()` 最多读 64 KiB，前面加 8 字节大端偏移，作为二进制 WebSocket 帧发送。
- Hub 校验偏移和长度，写入 `.part` 后 `fsync()` 再回 `chunk_ack`；全部收齐后核对长度和 SHA-256，`os.replace()` 原子改名，再同步目录。
- 已有 M3.5 实板验收记录显示，传输中断后可从 131072 字节处继续，最终摘要一致。

**可直接回答**

> 录制进程完全不等网络，先通过 `session_store` 把 MP4 和 WAV 写成正式文件，更新 `session.json` 和 `segments.jsonl`。`m3-sync --watch` 扫描 SD 卡目录，只提交 `complete` 会话，失败后按 1、2、4、8、15 秒退避。清单以设备号和会话 UUID 幂等。原片通道按需工作，Hub 的 `OriginalReceiver` 根据 `.part` 文件长度发 `original.request`，请求从该偏移续传。RV1106 核对请求和本地清单，长度和 SHA-256 必须一致，然后用 `pread()` 读最多 64 KiB，前面加 8 字节大端偏移发给 Hub。Hub 校验字节位置，写入 `.part` 并 `fsync()` 后才回 `chunk_ack`。最后核对完整文件和摘要，用 `os.replace()` 原子改名，再同步目录。实测中断后从 131072 字节续传，最终摘要一致。

**常见追问**

- **“如果 Hub 发来的偏移不对怎么办？”** 回答：RV1106 校验请求偏移不超过文件长度，Hub 也校验每个块的偏移等于自己期望的 offset；不匹配就拒绝传输，不能盲目写。
- **“为什么最后还要原子改名？”** 回答：`.part` 文件名表示“未完成”，只有摘要和长度都核对通过才改成正式文件名；页面或回放只认正式文件，避免拿到半截内容。

## Q38 · 为什么断线录制不先上传，补传和实时谁优先

**考点与原理**

1.0.3 的产品目标不是监控直播，而是现场采集、可靠保存和事后复盘。现场的摄像头和麦克风只出现一次，如果先追求实时上传，网络抖动会反过来占用采集和写卡资源，甚至丢现场数据。把录制和网络解耦，是把“不可重来的数据”放在第一位。

**GsyTrace 落点**

代码里没有连续的实时视频上传流，因此也没有“实时流与历史补传争带宽”的全局优先级调度。当前策略是：

- 录制和封段优先落盘；
- 网络恢复后补清单；
- 原片只有 Hub 明确请求时才传，每次只发一块，等 `chunk_ack` 再发下一块；
- 通过有界队列和退避控制资源占用。

**可直接回答**

> GsyTrace 1.0.3 没有连续的实时视频上传流，所以代码里没有“实时流和历史流争带宽”的全局优先级。当前策略是现场优先完整落盘，网络恢复后再补清单，原片只有 Hub 请求时才传。同步扫描按 UUID 排序并轮转，避免一个坏会话长期挡住其他会话。原片任务每次只发一块，等 ACK 后再发下一块。如果未来加实时直播，我会把实时帧设更紧的延迟预算，给补传限速，或者在录制队列水位较高时降低后台读卡负载，再通过延迟和队列水位实测调度效果。

**常见追问**

- **“如果现场是安防监控，实时性更高怎么办？”** 回答：那就要把实时上传纳入设计，给实时流预留带宽和优先级，同时限制补传速率；还要接受录制队列可能受网络反压影响的权衡。
- **“你怎么评价当前策略的缺点？”** 回答：它的缺点是不能实时看到现场画面，且原片传输需要额外请求。但对硬件调试复盘，保住原始文件和一致性更重要。

[返回 112 问总索引](#note/notes%2Fgsytrace-interview-index.md) · [上一篇 02 · 采集与 MP4](#note/notes%2Fgsytrace-interview-02-media.md) · [下一篇 04 · LVGL、回放与模型链路](#note/notes%2Fgsytrace-interview-04-ui.md)
