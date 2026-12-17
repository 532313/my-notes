<!-- notebook: {"version":1,"title":"面试复盘 07 · Python、C++ 智能指针、容器与线程同步","notebook":"GsyTrace 面试复盘","created":"2026-12-17T15:56:21Z","updated":"2026-12-17T15:56:21Z","favorite":false,"trashed":false,"source":null} -->

# 面试复盘 07 · Python、C++ 智能指针、容器与线程同步

本篇覆盖原清单 **Q81–Q99**。这些是语言和标准库基础题。回答时先讲清楚标准行为，再说项目中实际怎么用；不要求你去虚构没写过的框架或没研究过的源码。

[返回 112 问总索引](#note/notes%2Fgsytrace-interview-index.md) · [上一篇 06 · 模型部署与项目边界](#note/notes%2Fgsytrace-interview-06-model.md) · [下一篇 08 · 多源 BFS](#note/notes%2Fgsytrace-interview-08-bfs.md)

## Q81 · 平时 Python 和 C++ 哪个用得多

**考点与原理**

面试官在确认你自报的主力语言和项目事实是否一致。项目里实际是 **C 最多，C++ 用于系统客户端和封装，Python 用于工具和服务端**。

**可直接回答**

> 我主力是 C，C++ 能读懂并写中等复杂度代码，Python 主要写工具、测试和服务。GsyTrace 的录制与队列是 C11，同步客户端与模型封装是 C++17，Hub、SQLite 和模型流程是 Python。面试中如果问 C++ 特性，我会结合真实用到的 `unique_ptr`、容器和移动语义回答，不会假装写过大型 C++ 框架。

**常见追问**

- **“那为什么说了解 C++？”** 回答：我能写 RAII 资源封装、容器、迭代器和移动语义，也改过 WebSocket++/json-c 的 C++ 代码；复杂模板和大型架构还没到资深水平。
- **“Python 主要写什么？”** 回答：WebSocket 服务、SQLite 操作、JSON 校验、子进程调度和自动化验收。

## Q82 · 自己了解过 Python 吗

**考点与原理**

“了解”要能用项目证据支撑：脚本、服务、并发、测试和错误处理。

**可直接回答**

> 了解，实习时用 Python 写自动化测试脚本和 pytest 用例，做过 adb 命令、正则表达式匹配和结果断言。GsyTrace 里用 Python 做 WebSocket Hub、SQLite 事务、JSON 校验、文件分块传输和模型推理调度，所以我能读代码、改逻辑和写服务端工具。

**常见追问**

- **“pytest 和普通脚本有什么不同？”** 回答：pytest 用 `assert` 断言、fixture 管理准备/清理、参数化扩大覆盖，测试失败能定位到具体用例；普通脚本通常只有打印和人工观察。
- **“Python 的 GIL 是什么？”** 回答：CPython 的全局解释器锁保证同一进程里同一时刻通常只有一个线程执行 Python 字节码；I/O 等待会释放，计算密集任务用多进程或外部库。项目 Hub 用 `asyncio`，数据库写入放线程，不把它当 CPU 并行。

## Q83 · Python 装饰器是什么

**考点与原理**

装饰器是接收一个可调用对象并返回新可调用对象的高阶函数，用 `@decorator` 语法在函数定义时替换原函数。闭包保存原函数引用；`functools.wraps()` 保留函数名和文档等元信息。

**可直接回答**

> 装饰器是接收函数、返回一个新函数的可调用对象，用 `@decorator` 语法包在原函数外面。它常用于日志、计时、权限、缓存和重试。关键是闭包保存原函数引用，调用装饰后的函数时，先执行外层包装逻辑，再调用原函数。需要保留函数元信息时用 `functools.wraps()`。

```python
from functools import wraps
import time


def timed(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(func.__name__, elapsed)
        return result
    return wrapper


@timed
def work(x):
    return x * 2
```

**常见追问**

- **“不带括号和带括号的装饰器有什么区别？”** 回答：`@decorator` 直接传函数；`@decorator(arg)` 先执行 `decorator(arg)` 得到真正的装饰函数，再拿它装饰目标函数。
- **“装饰器会改变函数签名吗？”** 回答：外层 `wrapper(*args, **kwargs)` 会改变 `inspect` 看到的签名；用 `@functools.wraps(func)` 可以让 `__name__`、`__doc__` 等保留。

## Q84 · C++ 智能指针用过吗

**考点与原理**

智能指针是 RAII（Resource Acquisition Is Initialization）管理动态资源的工具：

- `unique_ptr`：独占所有权，不可拷贝，可移动；
- `shared_ptr`：共享所有权，引用计数归零释放；
- `weak_ptr`：观察 `shared_ptr` 管理的对象，不增加引用计数，用来打破循环引用。

**GsyTrace 落点**

`m3/catalog.cpp` 和 `m3/original_sender.cpp` 用 `std::unique_ptr` 加自定义 deleter 管理 json-c 的 `json_object`、`json_tokener` 和目录句柄；`File` 类管理文件描述符并禁止拷贝，外层再用 `unique_ptr<File>`。

**可直接回答**

> 用过 `unique_ptr`，没有在项目里自己实现完整标准库版本，也没有用 `shared_ptr` 管理共享所有权。GsyTrace 的 `catalog.cpp`、`original_sender.cpp` 里用 `unique_ptr` 配合自定义 deleter 管理 json-c 的 `json_object`、`json_tokener` 和目录句柄，保证异常返回时也能释放。自己管理文件描述符的 `File` 类也显式禁止拷贝，再交给 `unique_ptr` 管理。`shared_ptr` 我会用引用计数说明，但项目没有需要共享所有权的场景。

**常见追问**

- **“自定义 deleter 是干什么的？”** 回答：`unique_ptr` 默认 `delete`，但 json-c 要调 `json_object_put()`，目录要 `closedir()`，所以要在模板里传对应的 deleter。
- **“为什么不用裸指针？”** 回答：裸指针在提前返回或抛异常时很容易漏释放；智能指针把释放放进析构，自动按栈展开。

## Q85 · 有没有自己写过智能指针

**考点与原理**

诚实说“没从零写过”，但把原理讲完整：构造接管指针、析构释放、禁拷贝或实现引用计数、移动构造/赋值后把源置空。

**可直接回答**

> 没有从零实现过完整标准库智能指针，但我能讲架构：保存裸指针，构造接管资源，析构释放，禁止或正确实现拷贝，实现移动构造和移动赋值后把源指针置空。`unique_ptr` 用 RAII 和独占所有权，通常是零额外开销。`shared_ptr` 需要控制块和原子引用计数，`weak_ptr` 用来观察对象而不延长生命周期，避免循环引用。项目里主要是直接使用 `unique_ptr`。

**常见追问**

- **“`shared_ptr` 的引用计数为什么是原子操作？”** 回答：多个线程可能同时拷贝或销毁不同 `shared_ptr` 实例，控制块的引用计数需要原子加减；不过被管理对象的读写线程安全仍由使用者保证。
- **“循环引用怎么破？”** 回答：把其中一个方向改成 `weak_ptr`，在访问时用 `lock()` 临时提升为 `shared_ptr`，对象消失时 `lock()` 返回空。

## Q86 · 主要用 C 还是 C++

**可直接回答**

> 主要是 C，C++ 也用来做资源管理和同步。录制端直接调用 MPI、ALSA、pthread 等 C 接口，用 C 更直接。双板客户端使用 WebSocket++，它的接口大量使用 C++ 模板和对象生命周期，因此用 C++17 更合适。

**常见追问**

- **“C 和 C++ 最大的区别是什么？”** 回答：C++ 支持类、模板、异常、RAII、重载和标准容器，也更强调对象生命周期；C 更接近过程式和手动资源管理。
- **“C 代码里怎么做好资源清理？”** 回答：用 `goto cleanup` 这类单出口模式或封装 init/destroy，把成功申请的资源按逆序释放；项目错误路径按 `bind/recv/venc/vi/mpi/isp` 状态逐项回滚。

## Q87 · 实习时是用 C 吗

**可直接回答**

> 实习里偏 C，也写 Python 自动化脚本。项目侧有 610 和 2131 两边的代码、接口和 AT 指令联调，涉及 Makefile、二进制编译和日志定位。Python 主要用于 pytest 测试、正则匹配、adb 驱动和结果检查。不是主要用 C++ 做业务。

**常见追问**

- **“AT 指令联调做什么？”** 回答：按模组协议发指令、解析返回值、处理超时和错误码，再通过自动化脚本把场景串起来，避免每次手工点。
- **“为什么自动化测试要用 Python？”** 回答：字符串、正则、子进程调用和结果组织更方便；被调用的 adb、串口工具或编译产物仍是 C/C++ 程序。

## Q88 · 你更偏向 C，同时能看懂 C++，对吗

**可直接回答**

> 对，我更熟练的是 C，能独立写 C 代码和排错。C++ 我能看懂并修改，也写过项目里的 `unique_ptr`、移动语义、容器和 WebSocket 封装，但对大型 C++ 工程和复杂模板不敢说特别熟。这个边界我会如实说。

**常见追问**

- **“如果让你用 C++ 写生产者消费者呢？”** 回答：可以用 `std::mutex`、`std::condition_variable` 和 `std::queue`，但要注意 `wait` 的 predicate 和关闭标志；项目里因为直接接 C 接口，选择了 pthread。
- **“C++ 哪里比 C 容易出错？”** 回答：对象生命周期、拷贝/移动语义、引用悬空、异常安全和多态析构都要学；反过来，C 更容易忘记手动释放。

## Q89 · `unique_ptr` 独占所有权，怎么转移给另一个对象

**考点与原理**

`unique_ptr` 禁止拷贝，只允许移动。移动构造或移动赋值时，目标接管裸指针，源指针被置空，保证同一时刻只有一个所有者。

**GsyTrace 落点**

`m3/original_sender.cpp`：

```cpp
auto source = std::make_unique<File>(
    openat(session.get(), segment->file.c_str(), O_RDONLY | O_NONBLOCK | O_NOFOLLOW));
// ... 检查文件大小 ...
source_ = std::move(source);
```

**可直接回答**

> 用移动构造或移动赋值，并显式 `std::move()`。`std::move()` 只是把表达式转成右值，真正转移的是 `unique_ptr` 的移动操作，移动后源指针变空。项目里先创建局部 `auto source = std::make_unique<File>(...)`，验证文件存在和长度正确，再执行 `source_ = std::move(source)`，把文件描述符所有权交给发送器成员。不能用拷贝，因为两个 `unique_ptr` 同时管理同一个资源会导致重复释放。

**常见追问**

- **“`unique_ptr` 怎么传给函数？”** 回答：如果函数要接管所有权，按值传并 `std::move`；如果只是借用，传 `const T*` 或 `T&`，不要无谓转移所有权。
- **“为什么 `unique_ptr` 不能拷贝？”** 回答：独占所有者意味着不能有两个对象同时认为自己拥有同一资源，否则析构时重复释放。

## Q90 · map 和 unordered_map 有什么区别

**考点与原理**

- `std::map` 通常基于红黑树（一种自平衡二叉搜索树），按 key 有序，查找、插入、删除最坏 O(log n)；
- `std::unordered_map` 通常基于哈希表，平均 O(1)，最坏可能 O(n)，不保证遍历顺序；
- 两者都存 key/value，但内存布局、迭代器稳定性、哈希要求和性能特征不同。

**可直接回答**

> `map` 通常基于红黑树，元素按 key 有序，查找、插入和删除最坏是 O(log n)，适合需要范围查询、有序遍历或稳定最坏复杂度的场景。`unordered_map` 通常基于哈希表，平均 O(1)，最坏可能 O(n)，不保证遍历顺序，需要哈希函数和桶数组，可能受扩容影响。两者都保存 key 和 value，但内存布局、迭代器稳定性和性能特征不同。

**常见追问**

- **“为什么 `unordered_map` 最坏 O(n)？”** 回答：大量 key 冲突到同一个桶，查找退化成遍历桶里的链表或结构；好的哈希函数和负载因子控制能降低概率。
- **“元素的引用在容器扩容后还有效吗？”** 回答：标准容器对引用/指针的失效规则不同，涉及扩容和 rehash 时要查对应容器规则，不要假设永远稳定。

## Q91 · map 和 unordered_map 分别适合什么场景

**考点与原理**

需要有序或范围查询用 `map`；高频点查、不关心顺序用 `unordered_map`。

**GsyTrace 落点**

- `m3/edge_sync.cpp` 用 `std::map<std::string, std::string>` 保存每个会话最近一次清单错误，便于稳定遍历和输出；
- `m3/catalog.cpp` 用 `std::set` 去重 `(track, seq)`，不是为了点查。
- 如需高频按 `device_id` 查连接状态，可以用 `unordered_map`，但当前代码规模不需要。

**可直接回答**

> 需要按时间、编号排序，或者要查某个范围，比如按会话 ID、时间区间输出，我会用 `map`。如果业务是高频点查，例如从设备号找连接状态、从单词找计数，而且不关心遍历顺序，就用 `unordered_map`。GsyTrace 的 `edge_sync.cpp` 用 `std::map<std::string, std::string>` 保存每个会话最近一次清单错误，便于稳定遍历；`catalog.cpp` 用 `std::set` 做去重。项目没有盲目全部用哈希表。

**常见追问**

- **“为什么不用 `map` 做高频缓存？”** 回答：每次 O(log n) 的树查找常数也不小，哈希表平均 O(1) 更合适；但需要稳定输出顺序时又要额外排序。
- **“如果 key 是自定义类型？”** 回答：`map` 要提供比较函数；`unordered_map` 要提供哈希函数和相等比较。

## Q92 · malloc 和 new 有什么区别

**考点与原理**

- `malloc` 是 C 库函数，按字节申请未初始化内存，返回 `void*`，失败返回 `NULL`，释放用 `free`；
- `new` 是 C++ 运算符，先分配内存再调用构造函数，返回具体类型指针，普通版本失败抛 `std::bad_alloc`，释放用 `delete`，数组用 `delete[]`；
- 两者不能混用。

**GsyTrace 落点**

C 模块 `video_capture.c` 用 `malloc()` 分配 VENC 包副本，用 `free()` 释放；C++ 模块优先 `vector`、`unique_ptr` 和标准容器。

**可直接回答**

> `malloc` 是 C 库函数，按字节申请未初始化内存，返回 `void*`，失败返回空指针，释放用 `free`。`new` 是 C++ 运算符，先申请内存再调用构造函数，返回具体类型指针，普通版本失败抛 `bad_alloc`，释放用 `delete`，数组用 `delete[]`。两者不能混用。GsyTrace 的 C 模块用 `malloc` 分配视频包副本并用 `free` 释放，C++ 模块优先用 `vector` 和 `unique_ptr` 管理，不直接裸调 `new`。

**常见追问**

- **“`new` 出来的数组为什么用 `delete[]`？”** 回答：数组版析构需要知道元素个数并逐个调用析构；用 `delete` 配 `new[]` 是未定义行为。
- **“`malloc` 能调用构造函数吗？”** 回答：不能。`malloc` 只分配原始内存，C++ 对象需要 placement new 或直接用 `new`。

## Q93 · vector 的 push_back 复杂度

**考点与原理**

`std::vector` 是连续内存数组。容量足够时，`push_back()` 在末尾构造或移动一个元素，常数时间；容量不足时触发扩容，申请新内存、搬移旧元素，这一次是 O(n)。由于容量按倍数增长，n 次插入总搬移成本是几何级数，所以**均摊复杂度是 O(1)**。

**可直接回答**

> 均摊复杂度是 O(1)。当 `size < capacity` 时，直接在末尾构造或移动元素，不重新分配，是常数时间。当 `size == capacity` 时，需要申请更大的新内存，把旧元素搬过去，再释放旧内存，这一次是 O(n)。但扩容间隔按倍数增长，n 次插入总搬迁成本仍与 n 成正比，所以均摊 O(1)。

**常见追问**

- **“均摊 O(1) 是不是每次都快？”** 回答：不是，单次触发扩容是 O(n)，只是长期平均到每次插入是常数。
- **“为什么扩容时要移动而不是把指针头改一下？”** 回答：vector 要求元素连续存放，不能像链表一样改指针；必须搬到一块更大的连续内存。

## Q94 · push_back 什么情况下不是 O(1)

**可直接回答**

> 触发扩容时不是 O(1)，而是本次 O(n)。此外元素的移动或拷贝构造可能很慢，也可能抛异常。如果容量足够并且元素移动是常数时间，通常就是 O(1)。连续插入前可以用 `reserve()` 预留容量，减少扩容次数。

**常见追问**

- **“`reserve` 后容量一定不变吗？”** 回答：`reserve(n)` 只保证至少能容纳 n 个元素；超过后仍会扩容，实际容量由实现决定。
- **“`resize` 和 `reserve` 有什么区别？”** 回答：`resize` 会改变 `size` 并构造/析构元素；`reserve` 只改容量，不改变已有元素数量。

## Q95 · vector 扩容标准和扩多大

**考点与原理**

C++ 标准只要求扩容后能容纳新元素并保证均摊复杂度，没有规定必须乘固定倍数。具体倍率由标准库实现决定。

**可直接回答**

> 标准只要求扩容后能容纳新元素，并保证均摊复杂度，没有规定必须乘以几。具体实现由标准库决定。常见 GNU libstdc++ 大约按 2 倍扩，MSVC 常见约 1.5 倍。扩容会在新空间构造已有元素，更新 `size` 和 `capacity`，失败时尽量保持原 vector 不变。工程上若要稳定行为，可以调用 `reserve()` 固定预期容量，而不是依赖某个实现的倍率。

**常见追问**

- **“为什么不同实现选 1.5 或 2 倍？”** 回答：这是内存浪费和重新分配次数之间的取舍；2 倍增长快但可能浪费更多地址空间，1.5 倍能更好地复用附近空洞内存。
- **“扩容失败会抛异常吗？”** 回答：可能抛 `std::bad_alloc`，实现要尽量保证原容器内容不被破坏。

## Q96 · 为什么按倍数扩容，不用固定增量

**考点与原理**

如果每次只加固定常数 k，容量到 1、k、2k、3k……每次都要搬前 n 个元素，搬移总量约 1+2+…+N/k = O(N²/k)。按倍数扩容时，容量 1、2、4、8……总搬移量是 1+2+4+…+N < 2N，仍然是 O(N)，所以在 N 次插入中均摊下来是 O(1)。

**可直接回答**

> 固定增加一个常数 k，每次达到容量都要重新分配和搬 n 个元素，插入 N 个元素累计会变成 O(N²/k)，例如固定加 1 是 1+2+…+N。按倍数扩容时容量指数增长，搬迁成本满足几何级数，总成本约为最后容量的常数倍，所以 n 次 `push_back` 的总时间仍是 O(n)，均摊 O(1)。代价是可能浪费一部分尾部容量。

**常见追问**

- **“为什么不用一开始分配无限大？”** 回答：内存有限，而且大多数 vector 实际只用到部分容量，浪费不可接受。
- **“有没有办法完全避免扩容？”** 回答：如果提前知道上限，可以 `reserve()`；或者用 `deque`、链表等结构，但会牺牲连续内存和缓存局部性。

## Q97 · mutex 和 condition variable 是什么

**考点与原理**

- **mutex（互斥锁）**：保证同一时刻只有一个线程进入临界区，保护共享数据；
- **condition variable（条件变量）**：让线程在条件不满足时睡眠，条件变化时由另一个线程唤醒。它本身不保护数据，必须和 mutex 配合使用。

**GsyTrace 落点**

`m2/video_queue.c`：

```c
struct video_queue {
    pthread_mutex_t mutex;
    pthread_cond_t ready;
    struct video_packet slots[64];
    size_t head;
    size_t count;
    size_t bytes;
    bool closed;
};
```

写盘线程在队列空且未关闭时等待：

```c
pthread_mutex_lock(&q->mutex);
while (q->count == 0 && !q->closed)
    pthread_cond_wait(&q->ready, &q->mutex);
/* 取出一个包 */
pthread_mutex_unlock(&q->mutex);
```

**可直接回答**

> mutex 是互斥锁，保证同一时刻只有一个线程进入临界区，保护 `head`、`count`、状态机这类共享数据。condition variable 是条件等待机制，本身不保护数据，用于条件未满足就睡眠，条件满足后被唤醒。等待时用 `wait()`，通常要配合一个 predicate 和 mutex。GsyTrace 的视频队列用 mutex 保护环形数组，用条件变量在空队列时阻塞写盘线程，用 `signal` 唤醒消费者。

**常见追问**

- **“为什么 `pthread_cond_wait()` 要传 mutex？”** 回答：它要在检查条件和进入睡眠之间原子地释放锁，醒来后重新拿锁，避免“刚检查完条件就被别人改了”的丢失唤醒。
- **“mutex 和自旋锁怎么选？”** 回答：临界区短且不能睡眠、并发核数多时自旋锁可能合适；会睡眠、临界区较长或单核时 mutex 更合适。用户态 pthread 项目一般先用 mutex。

## Q98 · notify_one 和 notify_all

**考点与原理**

- `notify_one()`：唤醒一个等待线程；
- `notify_all()`（pthread 的 `pthread_cond_broadcast()`）：唤醒所有等待线程。

被唤醒不等于条件一定成立，线程仍要竞争 mutex 并重新检查 predicate。

**GsyTrace 落点**

- 正常入队用 `pthread_cond_signal(&q->ready)`，唤醒写盘消费者；
- `video_queue_close()` 用 `pthread_cond_broadcast(&q->ready)`，因为关闭后所有等待者都应醒来检查 `closed` 并退出。

**可直接回答**

> `notify_one()` 唤醒一个正在等待的线程，适合只有一个消费者、或任一等待者都能处理新数据的场景。`notify_all()` 唤醒所有等待线程，适合关闭、状态变化可能让多个线程都能继续的场景。被唤醒的线程仍要重新竞争互斥锁并再次检查条件，所以 `notify_one()` 不代表一定叫到最合适那个线程。GsyTrace 的 `video_queue_close()` 用 `broadcast`，因为关闭后所有等待者都应退出。正常有包入队用 `signal()`。

**常见追问**

- **“只有两个消费者时用 `notify_one` 会不会漏唤醒？”** 回答：如果只加一个任务，叫一个就够；但如果一次释放了多个资源，只叫一个可能不够，应根据 predicate 和等待者数量选择。
- **“为什么关闭队列要用 broadcast？”** 回答：关闭是全局状态变化，所有等待者条件都可能改变，必须都醒来退出。

## Q99 · 条件变量 wait 为什么必须配合循环

**考点与原理**

两个原因：

1. **虚假唤醒（spurious wakeup）**：等待可能没有明确通知也返回；
2. **竞争窗口**：线程被唤醒到重新拿到 mutex 之间，另一个线程可能已经把条件消耗掉。

所以必须写成：

```c
while (!condition && !closed)
    pthread_cond_wait(&cond, &mutex);
```

**GsyTrace 落点**

`m2/video_queue.c` 的 `video_queue_pop()` 正是 `while (q->count == 0 && !q->closed)`，而不是 `if`。

**可直接回答**

> 有两个原因。第一，条件变量可能出现虚假唤醒，线程醒来时条件可能仍不满足。第二，从被唤醒到重新拿到互斥锁期间，其他线程可能已经把条件消耗掉。因此必须写成 `while (!ready && !closed) wait(...)`，在持锁状态下重新检查 predicate。项目队列代码正是 `while (q->count == 0 && !q->closed) pthread_cond_wait(...)`。

**常见追问**

- **“把 while 换成 if 会怎样？”** 回答：虚假唤醒或竞争导致条件不成立时仍继续向下执行，可能从空队列 pop、访问无效数据或提前退出。
- **“为什么条件检查要在锁里？”** 回答：条件变量只负责睡眠，条件本身由 mutex 保护；不持锁检查会和通知线程产生竞态。

[返回 112 问总索引](#note/notes%2Fgsytrace-interview-index.md) · [上一篇 06 · 模型部署与项目边界](#note/notes%2Fgsytrace-interview-06-model.md) · [下一篇 08 · 多源 BFS](#note/notes%2Fgsytrace-interview-08-bfs.md)
