# 5. 架构详解 / Architecture Deep-Dive

> **目标**：理解全景→NPU→插件三层零拷贝如何串联，每个组件的职责与所有权
> **适合**：想改代码、想集成、想面试讲清楚原理的工程师

---

## 🔗 全链路数据流 / End-to-End Data Flow

```text
┌──────────────────────────────────────────────────────────────────┐
│ 上游模块 #1：全景拼接（zero-copy-vpu-gpu-rga-stitch）             │
│  V4L2 → MPP MJPG 解码 → GPU OpenCL remap → RGA 拼接             │
│  → 2248×330 BGR DMA-BUF（6 槽池）                               │
└─────────────────────┬────────────────────────────────────────────┘
                      │ PanoramaFrameRef
                      │   - dma_fd (BGR 输出 fd)
                      │   - release_callback
                      │   - release_context
                      ▼
┌──────────────────────────────────────────────────────────────────┐
│ 本项目 #1：集成核心 — PanoramaNpuAdapter                        │
│  - ReleaseBridge[6]：把上游 release 回调桥接给 NPU 槽位          │
│  - 校验几何契约（2248×330/stride 2256/无 nullptr）             │
│  - submit_external(fd, slot)：所有权转移                        │
└─────────────────────┬────────────────────────────────────────────┘
                      │ DmaImageView
                      │   - fd
                      │   - width/height/stride
                      │   - PixelFormat::kBgr888
                      ▼
┌──────────────────────────────────────────────────────────────────┐
│ 上游模块 #2：NPU 检测（zero-copy-tri-core-npu-inference）         │
│  RGA imcopy（源 → 私有 canvas + 打包到 NPU 输入）               │
│  3 核 NPU 并行推理（PackedStrips 一次推理 1024×1024）           │
│  CPU 解码 + 后处理 + RGA 画检测框                               │
│  → 2248×1024 BGR 检测画布（6 槽 FrameSlot）                      │
└─────────────────────┬────────────────────────────────────────────┘
                      │ FrameSlot* (按 frame_id 重排)
                      ▼
┌──────────────────────────────────────────────────────────────────┐
│ 本项目 #2：输出插件 — IOutputSink                                │
│  - create_sink("tcp_h264") → TcpH264Sink                        │
│  - RGA imcrop（2248×1024 → 2256×336）                           │
│  - MPP H.264 编码（4 Mbps CBR, GOP 50）                        │
│  - TCP 多客户端推流（4 槽引用计数）                             │
│  - UDP 状态广播（FPS=xx.x, detected=n）                         │
└─────────────────────┬────────────────────────────────────────────┘
                      │ TCP :5000 裸 H.264
                      │ UDP :5003 文本状态
                      ▼
              PC 端：ffplay -f h264 tcp://<ip>:5000
```

**全链路零拷贝**：从全景输出 fd 到 PC 端解码器，图像像素**无一次** CPU memcpy。所有传输都是 DMA-BUF fd 共享（板内）或 TCP 字节流（板-端间）。

---

## 🧵 线程模型 / Thread Model

```text
主线程（apps/panorama_npu_live.cpp）
  │
  ├─→ Producer 线程
  │     while (!g_stop && producer_error==0) {
  │         pool.acquire(slot)
  │         panorama.acquire(&frame, 2000)        // 阻塞等全景新帧（2s 超时）
  │         adapter.submit(pool, slot, frame, frame_id)  // 零拷贝交接
  │         pool.close_input() at exit
  │     }
  │
  ├─→ Consumer 线程
  │     while (!g_stop) {
  │         pool.take_ready(slot)                  // NPU 完成时返回
  │         按 frame_id 重排（6 槽重排窗口）
  │         sink->send(OutputFrame{...})           // 输出插件
  │         pool.release(slot)
  │     }
  │     pool.shutdown() at exit
  │
  └─→ 统计输出线程（主循环里，每 5 秒输出 FPS）

插件内部线程（sink 实现负责）：
  tcp_h264:
    - accept 线程（listen_fd）
    - 最多 4 个 client send 线程
    - reaper 逻辑（garbage queue 收割）
```

### 帧所有权流转

```text
全景:   buf[n] = fdX   （全景内部缓冲池 #n）
        ↓ acquire() → PanoramaFrameRef（引用 fdX + release 回调）
NPU:    submit_external(slot, fdX)  内部 mpp_buffer_import(fdX) → NPU 内部 buf
        ↓ RGA 复制 fdX → 私有 canvas（不读 fdX 即可归还）
        触发 release_bridge(fdX) 回调
全景:   release buf[n]   （通过 release_callback 还给上游）
```

---

## 🧩 PanoramaNpuAdapter：所有权桥接

**为什么需要这个？** 全景的 `PanoramaFrameRef` 自带 release 回调（用于把 BGR 缓冲区归还全景内部池），但 NPU 异步处理时这个帧可能还没被 NPU 读完。所以不能立即归还——必须等 NPU 复制完。

`PanoramaNpuAdapter` 用 6 个 `ReleaseBridge`（对应 NPU 6 个 FrameSlot）来同步：

```cpp
struct ReleaseBridge {
    PanoramaNpuAdapter* owner;          // 反指 owner
    PanoramaReleaseCallback upstream_callback;  // 暂存全景的释放回调
    void* upstream_context;
    uint64_t expected_frame_id;
    std::atomic<bool> in_use{false};
};
```

**关键路径**：

```cpp
int PanoramaNpuAdapter::submit(NpuPool& pool, FrameSlot* slot,
                                PanoramaFrameRef& frame, uint64_t frame_id) {
    // 1. 校验几何契约
    if (frame.width() != 2248 || frame.height() != 330 || frame.stride() != 2256) {
        ++submit_failures_;
        return -EINVAL;
    }
    // 2. 占用对应 slot 的桥
    ReleaseBridge& bridge = bridges_[slot->slot_id];
    if (!bridge.in_use.compare_exchange_strong(expected=false, true))
        return -EBUSY;
    // 3. 暂存全景的释放回调
    bridge.upstream_callback = frame.release_callback();
    bridge.upstream_context = frame.release_context();
    bridge.expected_frame_id = frame_id;
    // 4. 提交给 NPU（静态成员函数 release_bridge 作为 release callback）
    pool.submit_external(slot, source, frame_id, frame.timestamp_ns(),
                        &PanoramaNpuAdapter::release_bridge, &bridge);
    // 5. 移交所有权给 NPU（detached：全景不能再访问 frame）
    frame.detach();
    return 0;
}

void PanoramaNpuAdapter::release_bridge(void* context, uint64_t frame_id) {
    auto* bridge = static_cast<ReleaseBridge*>(context);
    // 1. 归还前回调上游：此时 NPU 已 RGA 复制完，源 fd 可安全归还
    auto callback = bridge->upstream_callback;
    auto ctx = bridge->upstream_context;
    bridge->in_use.store(false);
    if (callback) callback(ctx, frame_id);  // 全景 buf[n] 回收
}
```

**关键设计点**：
- ✅ 6 个桥对应 6 槽，**避免单桥成为争用热点**（producer 线程只访问 `slot->slot_id` 对应的桥）
- ✅ `in_use` 是 atomic + CAS，避免 lock
- ✅ `release_bridge` 是 NPU 线程触发的（**可能是 Worker 线程**），所以必须 noexcept + 不阻塞

## 🧵 槽状态机 / Slot State Machine

```
FREE → FILLING → QUEUED → PROCESSING → READY → WRITING → FREE
                   \             \          \
                    +-----------> ERROR <----+
                                   |
                                   +-> FREE
```

**全景/NPU 集成特有**：
- `FREE` 槽可能来自 NPU 内部池（6 个 FrameSlot）
- `FILLING` 由本项目 `pool.acquire(slot)` 触发
- `QUEUED` 由本项目 `submit_external` 触发
- `PROCESSING` 由 NPU Worker 线程占用
- `READY` 后 NPU 触发 `release_bridge` 回调（同时把 fd 归还全景）
- `WRITING` 由本项目 Consumer 线程占用（输出插件 send）
- `ERROR` → `FREE` 由 `pool.release(error)` 触发

## 📡 输出插件：IOutputSink 接口

```cpp
// include/output_sink.h
class IOutputSink {
public:
    virtual int init(const std::string& config) = 0;
    virtual int send(const OutputFrame& frame) = 0;
    virtual void close() noexcept = 0;
    virtual const char* name() const noexcept = 0;
};

struct OutputFrame {
    int bgr_fd;            // 2248×1024 BGR DMA-BUF fd（含检测框）
    int width, height;     // 2248, 1024
    int stride;            // 2256
    uint64_t frame_id;
    size_t detection_count;
};
```

**注册机制**（线程安全）：

```cpp
int register_sink_factory(const char* name, SinkFactory factory);
std::unique_ptr<IOutputSink> create_sink(const std::string& name);
```

**内置插件**（静态注册）：
- `null` —— 丢弃，用于基准测试
- `tcp_h264` —— 完整生产实现

**用户扩展**示例（`rtsp_sink`）：

```cpp
class RtspSink final : public IOutputSink {
public:
    int init(const std::string& cfg) override;
    int send(const OutputFrame& f) override;
    void close() noexcept override;
    const char* name() const noexcept override { return "rtsp"; }
};

namespace {
struct Register {
    Register() {
        panorama_npu::register_sink_factory("rtsp", []() {
            return std::make_unique<RtspSink>();
        });
    }
} g_register;
}
```

## 🔌 TcpH264Sink 内部架构

```text
TcpH264Sink::send(frame) {
    1. RGA imcrop：画布(2248×1024) → 裁剪区(0,280,2248,330) → NV12(2256×336)
    2. mpp_buffer_import(NV12 fd) → MppBuffer
    3. encoder.encode(nv12_buf)
    4. while (pkt = encoder.take_packet()) {
         streamer.push(pkt);  // 4 槽引用计数 + 4 客户端线程
       }
    5. mpp_buffer_put(nv12_buf)
    6. 每 10 帧：UDP 广播 "FPS=xx.x, detected=n"
}
```

**TcpStreamer 关键设计**：
- **4 槽引用计数**（`Slot.pkt` + `Slot.refs`）：MPP packet 通过 mpp_buffer_import 引用底层 DMA-BUF，不能直接复制。
- **每客户端独立发送线程**：避免慢客户端阻塞主链路。
- **队列满则丢帧**（慢客户端）：`if (next == qhead) continue;`。
- **SPS/PPS 缓存 + 补发**：新客户端接入时先发缓存的 SPS/PPS 前缀，ffmpeg 才能初始化解码器。

## 🛡️ 并发安全设计 / Concurrency Safety

### 锁内 join 死锁陷阱

❌ **错误**（会导致死锁）：
```cpp
void close() {
    std::lock_guard lock(lock_);
    for (c : clients_) c->thread.join();  // 持锁等线程结束
}
// client_thread 退出时需要拿同一把锁 → 死锁！
```

✅ **正确**（锁外 join）：
```cpp
void close() {
    { lock; shutdown(sock); collect ptrs; }   // 锁内只 shutdown
    listener.join();                          // 锁外
    for (c : collected) c->thread.join();    // 锁外
    reap_garbage();                           // 锁外 join 已退出线程
    { lock; 清数组 + 释放槽引用; }              // 锁内清理
}
```

### 收割（reaper）模式

client_thread 退出时**不自删**，而是：
1. 锁内把自己从 clients_ 数组移除
2. 归还所有持有的 slot 引用
3. close(sock)
4. 锁内 push 到 `garbage_` 列表
5. detach 自己的 std::thread（让对象可被销毁）

listener 每次循环 / close() 都调用 `reap_garbage()`：
1. 锁内取 garbage_ 快照
2. 锁外 join 各个 thread
3. 锁内 erase 已 join 的
4. 锁外 delete Client

## 🏗️ 静态库与可执行文件

```
libpanorama_npu_adapter.a（核心库，PUBLIC 头文件）
├── output_sink.cpp             ← 插件注册表
├── panorama_npu_adapter.cpp    ← 全景→NPU 桥接
└── sinks/tcp_h264_sink.cpp     ← 内置插件（含 MppEncoder/TcpStreamer/UdpStats）

panorama_npu_live（可执行）
├── main.cpp                    ← 完整链路演示
├── libpanorama_npu_adapter.a   ← 核心库
├── libpanorama_pipeline.a      ← 全景静态库（外部）
└── libnpu_detect_core.a        ← NPU 静态库（外部）
```

**链接顺序**：依赖的静态库必须**最后**列出（本项目用 CMake target_link_libraries PRIVATE 自动处理）。

## 🖥️ PC 客户端协议要点 / PC Client Protocol Notes

PC 端（ffplay / Qt 监控客户端）要正确接收本项目推流，必须按以下协议对接：

| 项 | 协议值 |
|---|---|
| TCP 监听端口 | **5000**（裸 H.264 Annex-B）|
| TCP 包头 | 无（直接是 H.264 NALU）|
| 客户端解码 | **必须**用 H.264 parser（如 FFmpeg `av_parser_parse2` + `AVCodecParserContext`）—— 不能假设一次 `recv()` 是一帧 |
| SPS/PPS 行为 | 新客户端接入时服务端**主动补发**缓存的 SPS/PPS（用 `cache_sps_pps` 实现）|
| 慢客户端 | 队列满（4 帧）则**丢帧**而非阻塞主链路 |
| 关闭检测 | TCP 客户端发数据（非纯接收）或 POLLHUP → 自动断开 |
| UDP 状态端口 | **5003**（有限广播 `255.255.255.255`，PC 绑定 `0.0.0.0:5003`）|
| UDP 文本格式 | `FPS=<一位小数>, detected=<非负整数>`，每 10 帧刷新 |
| 客户端 UDP 选项 | `QUdpSocket::bind(AnyIPv4, 5003, ShareAddress | ReuseAddressHint)`（Qt）|
| 客户端 FFmpeg | `avcodec_find_decoder(AV_CODEC_ID_H264)` + `AV_CODEC_FLAG_LOW_DELAY`，转 `BGRA` 给 Qt 显示 |

**典型 PC 端播放命令**：
```bash
ffplay -fflags nobuffer -flags low_delay -framedrop \
       -f h264 tcp://<板端IP>:5000
```

详见 README 的推流协议段。

---

**上一页**：[4. 依赖安装](Dependency-Setup) | **下一页**：[6. 性能调优](Performance-Tuning)
