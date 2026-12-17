<!-- notebook: {"version":1,"title":"面试复盘 04 · LVGL、回放、C++ 基础与模型链路","notebook":"GsyTrace 面试复盘","created":"2026-12-17T15:56:21Z","updated":"2026-12-17T15:56:21Z","favorite":false,"trashed":false,"source":null} -->

# 面试复盘 04 · LVGL、回放、C++ 基础与模型链路

本篇覆盖原清单 **Q39–Q50**。这里既有 GUI（Graphical User Interface，图形用户界面）和音画同步，也有 C++ 移动语义、TCP 与业务可靠性的区别，以及 RKNN 到 RKLLM 的输入衔接。

[返回 112 问总索引](#note/notes%2Fgsytrace-interview-index.md) · [上一篇 03 · ALSA、SD 卡与断线续传](#note/notes%2Fgsytrace-interview-03-sync.md) · [下一篇 05 · 项目陈述与显示排障](#note/notes%2Fgsytrace-interview-05-project.md)

## Q39 · LVGL 具体做过什么，如何移植

**考点与原理**

**LVGL（Light and Versatile Graphics Library，轻量图形库）** 是一个嵌入式图形库，负责控件、布局、事件、绘制和部分显示/输入驱动适配。移植的核心不是把 LVGL 每个源文件改一遍，而是把它接到目标平台的**显示、输入和时钟**三样东西上。

**GsyTrace 落点**

项目使用固定版本 **LVGL 9.2.3**（commit `933b2352bfec08b231e289546286aa0ef63d5ef8`）。`m2/ui/lv_conf.h` 设置：

- `LV_COLOR_DEPTH = 16`，对应 `/dev/fb0` 的 RGB565；
- `LV_USE_LINUX_FBDEV = 1`，使用 Linux framebuffer 显示驱动；
- `LV_LINUX_FBDEV_RENDER_MODE = LV_DISPLAY_RENDER_MODE_PARTIAL`，单缓冲、每次渲染 24 行；
- `LV_USE_EVDEV = 1`，接入 Linux input/evdev。

`m2/ui/platform.c` 的 `ui_platform_init()` 调用 `lv_init()`、`lv_tick_set_cb(tick_ms)`、`lv_linux_fbdev_create()` 和 `lv_linux_fbdev_set_file("/dev/fb0")`，检查屏幕是 320×240、RGB565，再用 `lv_evdev_create()` 打开触摸设备。

`m2/ui/main.c` 创建录制页的状态标签、计时标签、错误标签和「开始」「结束」按钮；`m6/player.c` 复用同一套平台初始化，另外创建 Play、Stop、画布和进度条。

**可直接回答**

> LVGL 是 Light and Versatile Graphics Library，一个轻量图形库，负责控件、布局、输入事件和重绘。GsyTrace 使用 LVGL 9.2.3。`m2/ui/platform.c` 调用 `lv_init()`，注册单调时钟回调，创建 Linux fbdev 显示驱动并绑定 `/dev/fb0`，检查屏幕为 320×240、RGB565，再通过 `lv_evdev_create()` 打开触摸设备。录制页有开始、结束、状态、计时和错误显示，回放页另有 Play、Stop、画布和进度条。移植的核心是显示、输入、时钟和平台适配，不是把 LVGL 每个源文件都自己改一遍。

**常见追问**

- **“为什么要固定 LVGL commit？”** 回答：图形库版本变化会影响 API、渲染缓冲和对 fbdev/evdev 的支持。固定 commit 可以保证干净检出重建时结果一致。
- **“fbdev 和 evdev 分别干什么？”** 回答：fbdev 是帧缓冲显示接口，应用往 `/dev/fb0` 写像素；evdev 是输入事件接口，用户态从 `/dev/input/eventN` 读触摸按下、抬起和坐标。

## Q40 · LVGL 线程安全吗，怎样和其他线程交互

**考点与原理**

LVGL 默认不是线程安全的：对象树、样式、定时器、显示缓冲如果被多个线程同时修改，会读到半成品状态甚至破坏内部结构。最稳定的策略是**由一个 UI 线程独占调用 LVGL**，其他线程只交换普通数据结构，不直接碰控件。

**GsyTrace 落点**

录制页：

- 主线程运行 `lv_timer_handler()` 和 `refresh()` 定时器，每 100 毫秒从快照读状态；
- `m2/ui/recorder_client.c` 的工作线程负责 Unix 套接字请求，用 `pthread_mutex_t lock` 保护 `latest` 状态快照和 `queued` 命令；
- UI 线程拿到快照后再调用 `lv_label_set_text()`、`lv_obj_add_state()` 等 LVGL 接口。

回放页：

- `m6/player.c` 的下载使用独立子进程 `fork/exec wget`，UI 定时器通过 `waitpid(..., WNOHANG)` 检查是否结束；
- 播放和画布刷新都由主循环里的 `tick()` 完成，没有网络线程直接调用 `lv_canvas_set_buffer()` 或刷新控件。

**可直接回答**

> LVGL 默认不能由多个线程无保护地同时修改控件、定时器和对象树。我在项目里坚持由 UI 线程统一操作 LVGL。录制页的工作线程只负责和 Unix 域套接字通信，`recorder_client.c` 用互斥锁保护状态快照和待处理命令，UI 定时器每 100 毫秒读取快照，再由 UI 线程更新标签和按钮。回放页网络下载是独立子进程，UI 线程用 `waitpid(WNOHANG)` 检查状态，下载线程不直接碰 LVGL 控件。加锁不是唯一方案，但必须明确谁拥有 UI 操作权，不能让多个线程随手调用 `lv_label_set_text()`。

**常见追问**

- **“能不能所有 LVGL 调用外面都加一把锁？”** 回答：可以作为一种方案，但要防止定时器和渲染流程持锁过久，也要注意 `lv_timer_handler()` 内部反复调用控件。当前项目采用“单线程拥有 UI，锁只保护快照”的方案，更容易推理。
- **“为什么状态快照也要加锁？”** 回答：工作线程写、UI 线程读，结构体里还有字符串数组，不加锁会出现读到一半的状态和字符串撕裂。

## Q41 · 网络收到画面后怎么交给 LVGL，声画怎么对上

**考点与原理**

要分清楚：**下载的是已经打包好的短片，不是每收到一帧网络消息就直接调用 LVGL**。声画同步要让画面跟随扬声器的播放位置，而不是跟随下载速度或系统“当前时间”。

**GsyTrace 落点**

RK3576 的 `m6/hub.py` 用 FFmpeg 从原片取帧，缩放成 160×90、RGB565 画面；音频提取为 16 kHz、单声道、16 bit PCM。每 100 毫秒作为一个槽位，把该时刻画面和 1600 个音频样本打包成 GSY6：

- 32 字节头：`GSY6`、宽、高、采样率、帧数、帧率、起始偏移；
- 每个槽位：8 字节源时间戳 + 160×90×2 字节 RGB565 + 1600×2 字节 PCM。

RV1106 的 `m6/player.c`：

1. `wget` 把 `/clip` 下载到临时文件 `clip.bin`；
2. `load_clip()` 校验头部和长度后用 `mmap()` 映射；
3. `start_at()` 打开 ALSA 播放设备；
4. 定时器 `tick()` 用 `snd_pcm_writei()` 持续写 PCM；
5. 用 `written - snd_pcm_delay()` 估算已经真正播放的样本数；
6. `index = base + played / 1600` 找到对应的 100 毫秒画面槽，把 RGB565 复制到 LVGL canvas，`lv_obj_invalidate()`，`lv_refr_now()`；
7. `show()` 还会逐行回读 `/dev/fb0`，确认显示缓冲和输入的 RGB565 一致。

**可直接回答**

> 这里实际结构不是网络每收到一帧就在网络线程里调 LVGL。Hub 用 FFmpeg 从原片抽帧，缩放为 160×90 的 RGB565，再和 16 kHz 单声道 PCM 按每 100 毫秒一个槽位打包成 GSY6 短片。RV1106 的播放器用 `wget` 下载完整 `/clip` 到临时文件，完成后 `mmap` 映射。播放时 `snd_pcm_writei()` 持续送音频，`snd_pcm_delay()` 得到声卡里尚未播放的帧数，用已写样本数减去延迟得到当前播放位置，从而确定显示哪一帧。UI 定时器把对应 RGB565 复制到 LVGL canvas，调用 `lv_obj_invalidate()` 和 `lv_refr_now()`，并逐行回读 `/dev/fb0` 核对像素。因此画面尽量跟随扬声器实际播放进度，而不是跟随下载速度。

**常见追问**

- **“为什么不让画面按本地墙上时钟走？”** 回答：音频设备有缓冲和启动延迟，墙钟会先走而声音还没出来，画面就会提前。用 `snd_pcm_delay()` 能估计声卡缓冲里还没播完的部分。
- **“为什么把 PCM 和 RGB565 放在同一个文件？”** 回答：每一槽都固定绑定同一段时间的画面和声音，播放器按槽位索引就能对齐，不需要再解析多个容器和同步两套时钟。

## Q42 · 小屏实测数据与验证方式

**考点与原理**

测性能时要说明**每次测量从哪里开始、到哪里结束**。首帧等待包含下载和解码/准备；手动跳转不重新下载，所以时间短得多。不要把显示刷新统计说成 LCD（Liquid Crystal Display，液晶显示屏）物理扫描率。

**GsyTrace 落点**

历史 M6 实板验收使用 8 秒短片，日志在 `GsyTrace-M6/实板验收/`：

- 热缓存首帧等待：约 **7.92 秒**（`play.log` 中 `7916.57 ms`）；
- 冷缓存首帧等待：约 **20.88 秒**（`20879.45 ms`）；
- 两次手动拖动进度条后刷新：约 **47.40 ms** 和 **51.35 ms**；
- 手动回放显示刷新统计：约 **9.997 fps**（第二个子片段为 10.000 fps）；
- 应用估算声画最大偏差：约 **14.93 ms**（不同轮次有 14.952、14.997 ms）。

验证分三层：

1. Hub 侧检查 80 帧、128000 个样本和 8 秒长度能对上；
2. RV1106 通过 `/dev/fb0` 回读确认显示像素与 RGB565 槽一致；
3. 可选地用板载麦克风回录约 10 秒，与原始 WAV 做波形比对，证明扬声器确实播出了原声。

**可直接回答**

> 回放验收测量的是 8 秒短片。从播放请求到第一帧刷新，热缓存约 7.92 秒，冷缓存约 20.88 秒。拖动进度条松手到新画面刷新，两次约为 47.40 毫秒和 51.35 毫秒，因为短片已经下载到本地，不需要重新取片。手动回放统计约 9.997 帧每秒，这是应用刷新统计，不是 LCD 物理扫描率。日志记录的声画最大估时差约 14.93 毫秒。验证上先独立解码核对 80 帧和 128000 个样本，再通过帧缓冲回读确认显示内容一致，另外用板载麦克风回录与原始 WAV 做波形比对。

**常见追问**

- **“为什么热缓存还要 7.9 秒？”** 回答：这是当前 8 秒短片从请求到首帧的总时间，包含下载完整 GSY6、映射和音频启动；日志口径没有把它拆成网络、存储和 ALSA 启动三段，不能只归因于解码。
- **“47 毫秒是只换画面还是连声音也重新定位？”** 回答：`seek()` 会调用 `start_at()` 重新打开/配置音频并从新槽位开始，日志测的是松手到新画面刷新，不是只换一张静态图。

## Q43 · 按钮怎么绑定业务，点击后经历哪些函数

**考点与原理**

事件驱动 UI 的主线是：**输入事件 → 控件命中 → 回调 → 业务请求 → 服务处理 → 状态刷新**。回调里不能直接执行很慢的录制或网络操作，否则界面会卡住。

**GsyTrace 落点**

1. `m2/ui/main.c` 的 `make_button()` 调 `lv_obj_add_event_cb(button, on_click, LV_EVENT_CLICKED, NULL)`。
2. `start_clicked()` 调用 `ui_recorder_submit(UI_START)`；`stop_clicked()` 调用 `UI_STOP`。
3. `m2/ui/recorder_client.c` 的工作线程通过 Unix 域套接字 `/tmp/gsytrace-m2/rec.sock` 发 JSON：`{"cmd":"start","seconds":60,"mic":0}` 或 `{"cmd":"stop"}`。
4. `m2/control_server.c` 的 `handle_request()` 检查当前是否 `IDLE`，再 `fork()`/`execl()` 启动 `m2-recorder record` 子进程，状态先进 `STARTING`。
5. 控制服务读取子进程日志，看到 `session_dir=...` 和 `START mono_ms=...` 后才把状态改为 `RECORDING`。
6. 点结束时向子进程发送 `SIGINT`，状态进 `STOPPING`，`waitpid()` 回收后检查 `session.json` 是否 `complete`，再回 `IDLE`。
7. 回放页的进度条在 `m6/player.c` 监听 `LV_EVENT_RELEASED`，松手调用 `seek()` → `start_at(..., "Seek", now)`，重新设置音频和画面基准。

**可直接回答**

> 触摸驱动通过 evdev 上报坐标和按下、抬起，LVGL 读事件、做对象命中检测，再分发 `LV_EVENT_CLICKED`。我在 `make_button()` 里用 `lv_obj_add_event_cb()` 注册回调。`start_clicked()` 调用 `ui_recorder_submit(UI_START)`，工作线程把 `{"cmd":"start","seconds":60,"mic":0}` 通过 Unix 套接字发到 `/tmp/gsytrace-m2/rec.sock`。`control_server.c` 收到后校验参数和当前状态，`fork()`/`exec()` 录制子进程。界面先显示 `STARTING`，读到录制器输出 `START` 日志后才进入 `RECORDING`。结束按钮同理发 `stop`，服务向录制子进程发 `SIGINT`，状态进入 `STOPPING`，回收完成后回 `IDLE`。回放进度条使用 `LV_EVENT_RELEASED`，松手后调用 `seek()` 和 `start_at()`，重新设置音频和画面基准。

**常见追问**

- **“为什么按钮会禁用？”** 回答：`refresh()` 只在在线、没有待处理请求且状态允许时启用按钮：空闲才能开始，录制中才能结束；`STARTING` 和 `STOPPING` 不允许重复点击。
- **“为什么按钮不用异步网络请求也能响应？”** 回答：Unix 套接字和状态轮询在工作线程，UI 主线程只读快照并刷新控件，所以触点不会被阻塞。

## Q44 · 哪些代码自己写，哪些用了 AI，能讲清什么

**考点与原理**

面试官在判断诚实度和真实参与度。项目用了 AI 辅助不丢人，丢人的是把 AI 生成说成自己独立手写，结果一追问就答不出来。

**GsyTrace 落点**

可以如实说：项目用了大量 AI 辅助，尤其是部分分段、清单、测试和排障建议；你实际参与了需求、板级适配、编译部署、上板操作和验收。自己能讲清的关键设计包括：VENC 缓冲复制后立刻归还、队列满为什么停录、SQLite commit 之后才发 ACK、`.part` 字节偏移续传、M6 为什么由音频位置驱动画面。

**可直接回答**

> 这个项目确实大量使用了 AI 辅助，尤其是部分分段、清单、测试和排障建议，我不会把它说成每一行都是独立手写。我实际参与了需求确定、设备适配、编译部署、上板操作和验收，并且需要能解释关键数据结构和失败路径。比如视频包复制后谁释放、队满为什么停录、SQLite commit 后才发 ACK、原片为什么按 `.part` 字节数续传，这些我能沿源码讲清楚。厂商 MPI、minimp4、LVGL 和 SenseVoice 属于复用组件，我也会明确区分自己负责的胶水逻辑和它们的内部实现。

**常见追问**

- **“如果让你手写某个模块，你能写什么？”** 回答：比较有把握的是固定容量环形队列、互斥锁和条件变量的生产者消费者、文件写入和错误清理、JSON 字段校验；MP4 封装和模型运行时属于需要继续查文档的部分。
- **“你怎么证明自己理解而不是只会运行？”** 回答：通过改一处参数、看失败日志、解释所有权和复测结果。比如队满时谁会释放副本、`ReleaseStream()` 之后原指针为什么不能再读。

## Q45 · 平时主要用什么语言，各模块用什么

**考点与原理**

技术栈要按“模块 × 语言 × 理由”说，避免只报几个语言名字。

**GsyTrace 落点**

- **C11 + pthread**：`m2-recorder`、`m2/video_capture.c`、`video_queue.c`、`mp4_segmenter.c`、`audio_capture.c`、`m2-ui`、`m6-player`。直接对接 Rockchip MPI、ALSA 和 POSIX 线程。
- **C++17**：`m3/edge_sync.cpp`、`m3/original_sender.cpp`、`m5/native/gsy_vlm.cpp`。使用 `unique_ptr`、容器、WebSocket++ 和模型 C++ 接口。
- **Python**：Hub、SQLite、M4 语音复盘、M5 图注调度、M6 回放准备和验收脚本。

**可直接回答**

> 我主要写 C，项目里 `m2-recorder`、视频队列、MP4 分段、AV 采集和小屏都是 C11。双板同步客户端和原生模型封装用 C++17，Hub、语音复盘、图注框架和回放准备主要是 Python。C 适合直接接 Rockchip MPI、ALSA 和 POSIX 线程接口，C++ 适合 RAII、容器和 WebSocket++，Python 适合 SQLite、JSON、FFmpeg 和模型工具链。多线程本身不是 C++ 专属，C 用 pthread 完全可以做。

**常见追问**

- **“C 和 C++ 混用怎么编译？”** 回答：使用 CMake 分别指定 C 和 C++ 工具链，C 目标链接 pthread、媒体库和 ALSA，C++ 目标链接 WebSocket++/json-c 等库。
- **“为什么 HTTP Hub 用 Python？”** 回答：SQLite、JSON、HTTP、FFmpeg 子进程和模型调度用 Python 开发更快，性能瓶颈主要在模型和视频，不在控制服务本身。

## Q46 · C++ 左值和右值有什么区别

**考点与原理**

左值和右值是**表达式的值类别**，不是“等号左边和右边”。

- 左值（lvalue）有明确对象身份，通常可以取地址；
- 纯右值（prvalue）是临时计算结果，例如 `1 + 2`；
- 将亡值（xvalue）表示资源可以被移动的对象，例如 `std::move(x)` 的结果。

**GsyTrace 落点**

`m3/catalog.cpp` 里 `CatalogSegment segment` 是局部左值；`catalog.segments.push_back(std::move(segment))` 把它转成可移动表达式，交给 `std::vector` 的移动重载，避免复制。

**可直接回答**

> 左值和右值是表达式的值类别。左值表示有明确身份的对象或函数，例如变量 `x`，即使写在等号右边也仍是左值。右值包括纯右值和将亡值，例如 `1 + 2` 是纯右值，`std::move(x)` 的结果是将亡值。判断不能看等号左右，而要看能不能取地址、能不能标识对象以及资源是否允许转移。项目 `catalog.cpp` 里 `segment` 是左值，`push_back(std::move(segment))` 把表达式转成将亡值，让容器可以选择移动重载。

**常见追问**

- **“`int&& r = 10;` 里 `r` 是左值还是右值？”** 回答：`r` 的类型是右值引用，但表达式 `r` 本身有名字，作为表达式是左值。
- **“移动之后原对象一定不能用了吗？”** 回答：标准只要求原对象处于“有效但未指定”的可析构状态；对 `unique_ptr` 通常变空，对自定义类型要看实现。

## Q47 · `std::move` 实际做了什么

**考点与原理**

`std::move()` 本身**不搬运内存**，它本质上是把一个表达式转换成右值引用，近似 `static_cast<T&&>(x)`，让重载决议选择移动构造或移动赋值。真正的资源转移发生在被调用的移动操作里。

**GsyTrace 落点**

`m3/original_sender.cpp` 先用 `std::make_unique<File>` 创建局部文件对象，核对文件长度后执行：

```cpp
source_ = std::move(source);
```

这里发生的是 `std::unique_ptr<File>` 的移动赋值，把文件描述符所有权交给成员 `source_`，局部 `source` 变成空指针。文件内容没有复制。

**可直接回答**

> `std::move()` 本身不做内存搬运，它本质上近似一个 `static_cast<T&&>` 类型转换，让表达式以右值身份参与重载决议。真正移动资源的是后续的移动构造或移动赋值。项目 `original_sender.cpp` 先用 `std::make_unique<File>` 创建局部文件对象，确认文件大小后执行 `source_ = std::move(source)`。真正发生的是 `unique_ptr` 的移动赋值，把文件描述符所有权交给成员，文件内容没有复制，原局部指针变为空。

**常见追问**

- **“对一个只写了拷贝构造的类型调用 `std::move()` 会移动吗？”** 回答：不会自动神奇移动；如果类型没有移动操作，可能退回到拷贝构造，`std::move()` 只是改变值类别。
- **“为什么移动后不要再次释放源资源？”** 回答：所有权已经转移，源对象通常为空或被置为安全状态；再按旧假设释放会重复释放。

## Q48 · 类里有裸指针，只用默认拷贝构造会怎样

**考点与原理**

编译器生成的默认拷贝构造对成员做**逐成员拷贝**。如果成员是裸指针，默认实现只复制地址，不复制指向的堆内存，这叫**浅拷贝**。

**GsyTrace 落点**

如果类在析构里 `delete` 或 `close` 这个指针/句柄，会出现：

- 两个对象都认为自己拥有同一资源；
- 一个对象析构后，另一个对象持有悬空指针；
- 再次访问是释放后使用（use-after-free）；
- 两个对象析构时重复释放，属于未定义行为。

`m3/original_sender.cpp` 的 `File` 类持有文件描述符，析构里 `close()`，所以显式删除拷贝：

```cpp
File(const File &) = delete;
File &operator=(const File &) = delete;
```

外层再用 `std::unique_ptr<File>` 管理。

**可直接回答**

> 默认拷贝构造对裸指针做浅拷贝，只复制地址。如果这个指针拥有资源并在析构里释放，那么两个对象会指向同一块堆内存。一个对象析构后，另一个对象的指针悬空，再访问就是释放后使用，第二次析构就是重复释放，属于未定义行为。如果只是借用指针，则要保证被指对象活得足够久。正确做法是明确所有权，需要唯一所有权就用 `unique_ptr` 并禁止拷贝，需要值语义就做深拷贝。项目里的 `File` 类持有文件描述符，析构关闭它，所以显式删除了拷贝构造和拷贝赋值，外层再用 `unique_ptr` 转移。

**常见追问**

- **“浅拷贝一定错吗？”** 回答：不一定。非拥有型观察指针可以浅拷贝，但生命周期要有人保证；拥有资源的裸指针必须明确所有权、拷贝策略和释放责任。
- **“深拷贝有什么代价？”** 回答：会复制整块数据，时间和内存成本更高；如果资源本来就不可复制，如文件描述符，应该禁止拷贝或定义移动语义。

## Q49 · 为什么 TCP 可靠，还需要 ACK、幂等和断点续传

**考点与原理**

TCP（Transmission Control Protocol，传输控制协议）保证的是**当前连接内的字节可靠、有序、不丢不重**。它不保证：

- 对端应用有没有把数据写入磁盘；
- SQLite 事务有没有 `commit`；
- 断线重发时业务逻辑会不会执行两次；
- 文件已经收到的部分是否在断电后还在。

所以需要业务层 ACK、幂等键、持久化偏移和最终摘要。

**GsyTrace 落点**

- `manifest.ack` 在 Hub 数据库 `commit()` 成功之后才发送；
- 幂等键是 `(device_id, session_id)`，同内容返回 `already_present`，不同内容报冲突；
- 原片用 `.part` 文件长度作为续传偏移，写入后 `fsync`，每块 `chunk_ack`；
- 最后用长度和 SHA-256（Secure Hash Algorithm 256-bit，安全哈希算法 256 位）确认整份文件一致。

**可直接回答**

> TCP 只保证当前连接内的字节可靠、有序，不保证业务事务只执行一次，也不保证发送端知道接收端是不是已经提交。连接断开后，TCP 自己也不知道 SQLite 事务有没有完成。GsyTrace 在 Hub 数据库提交成功后才发 `manifest.ack`，表示业务层已经持久化。幂等用 `device_id + session_id` 和完整内容比较，重复清单返回 `already_present`，内容不一致报冲突。原片续传用 `.part` 的持久化长度作为偏移，最终再核对 SHA-256。TCP 解决字节丢失，业务 ACK、幂等和文件摘要解决断线后的重复执行与状态同步。

**常见追问**

- **“TCP 的 ACK 和 `manifest.ack` 有什么不同？”** 回答：TCP ACK 是操作系统协议栈确认收到字节；`manifest.ack` 是应用确认 Hub 已经把会话和分片安全写入数据库。
- **“为什么传输完还要 SHA-256？”** 回答：TCP 只保证本次收到的字节没丢，不能证明磁盘里保存的整份文件与清单描述一致；SHA-256 可以发现损坏、截断或错误请求。

## Q50 · RKNN 输出的图像特征如何交给 RKLLM

**考点与原理**

RKNN 是 Rockchip 的神经网络推理接口，运行视觉编码模型；RKLLM 是 Rockchip 的大语言模型推理接口，接收文字或多模态输入。视觉模型输出的不是文字，而是一个浮点特征张量，需要按语言模型约定的布局交给 RKLLM。

**GsyTrace 落点**

`m5/native/gsy_vlm.cpp`：

1. `cv::imread()` 读取 PNG，保持比例，四周补灰边到正方形，缩放到 448×448；
2. `cv::cvtColor()` 把 BGR 转 RGB；
3. `rknn_init()` 初始化视觉模型，`rknn_query()` 检查输入输出数量和尺寸；
4. `rknn_inputs_set()` 设置 `RKNN_TENSOR_UINT8`、`RKNN_TENSOR_NHWC` 输入，调用 `rknn_run()`；
5. `rknn_outputs_get()` 取浮点输出，按 token-major 顺序整理成 `image_embed` 和 `n_image_tokens`；
6. 初始化 RKLLM 语言模型后，构造 `RKLLMInput`，设置 `input_type = RKLLM_INPUT_MULTIMODAL`，把特征指针和 token 数放进 `multimodal.image`，并设置 `<|vision_start|>`、`<|image_pad|>`、`<|vision_end|>` 标记；
7. 调用 `rkllm_run()`，在回调中收集生成的图注文字。

**可直接回答**

> 在 `m5/native/gsy_vlm.cpp` 中，先用 OpenCV 读取 PNG，保持比例补灰边，缩放到 448×448，并转成 RGB。然后通过 RKNN API 初始化视觉编码模型，设置输入，执行 `rknn_run()`，取出的输出是视觉特征张量。代码把不同输出层重排成 RKLLM 需要的 token-major 布局，得到 `image_embed` 和 `n_image_tokens`。接着在 `RKLLMInput` 中设置 `RKLLM_INPUT_MULTIMODAL`，把图像特征放入 `multimodal.image`，同时提供 `<|vision_start|>`、`<|image_pad|>`、`<|vision_end|>` 标记和文字 prompt。最后调用 `rkllm_run()`，由 Qwen3.5-0.8B 语言模型生成图注。RKLLM 接收的是视觉编码后的特征，不是直接处理原始像素。

**常见追问**

- **“为什么需要 token-major 布局？”** 回答：多模态语言模型把图像特征看作一组“图像 token”，每个 token 有若干通道；按 token 优先排列，语言模型才能把图像 token 插进文本序列。
- **“图注正确率怎么保证？”** 回答：目前通过固定控制图证明链路可运行，真实样本仍出现过物体和方向误判；帧来源和时间可以核对，语义正确性还需要人工确认和更大样本评测。

[返回 112 问总索引](#note/notes%2Fgsytrace-interview-index.md) · [上一篇 03 · ALSA、SD 卡与断线续传](#note/notes%2Fgsytrace-interview-03-sync.md) · [下一篇 05 · 项目陈述与显示排障](#note/notes%2Fgsytrace-interview-05-project.md)
