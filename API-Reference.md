# 8. API 参考 / API Reference

> **目标**：`IOutputSink` 插件接口 + `PanoramaNpuAdapter` 所有权桥接 + 主程序使用
> **源码**：`include/output_sink.h`、`include/panorama_npu_adapter.h`、`apps/panorama_npu_live.cpp`

---

## 📦 核心类 / Core Classes

| 类/结构 | 作用 |
|---|---|
| `IOutputSink` | 输出插件抽象接口（init/send/close/name）|
| `OutputFrame` | 输出帧（BGR DMA-BUF fd + 尺寸 + 检测数）|
| `create_sink` / `register_sink_factory` | 插件工厂 |
| `PanoramaNpuAdapter` | 全景→NPU 所有权桥接 |
| `PanoramaFrame` | 全景兼容式输出结构 |
| `NpuPool` / `FrameSlot` | 来自上游 NPU 仓库（不在本项目 include/） |

> 提示：`NpuPool`/`FrameSlot` 的完整 API 见 NPU 检测仓库的 API-Reference 页。本项目 include/ 不暴露 NPU 头文件（避免重复），CMake 通过 `${NPU_ROOT}/include` 引入 NPU 头文件，直接使用 `npu_detect::NpuPool` / `npu_detect::FrameSlot`。

---

## 🔌 IOutputSink

### 接口 / Interface

```cpp
class IOutputSink {
public:
    virtual ~IOutputSink() = default;
    IOutputSink(const IOutputSink&) = delete;
    IOutputSink& operator=(const IOutputSink&) = delete;

    // 初始化。config 是插件特定字符串（null/tcp_h264 内置特定格式）。
    // 返回 0 成功；非 0 失败（启动中止）。
    virtual int init(const std::string& config) = 0;

    // 发送一帧。frame.bgr_fd 仍属上游（NPU 检测画布），
    // 调用方在 send 成功返回后管理 fd 生命周期。
    // 返回 0 成功（所有权未转移）；非 0 失败。
    // 必须能在任意单线程顺序调用；阻塞时间应受限（参考 tcp_h264 的 4 帧队列）。
    virtual int send(const OutputFrame& frame) = 0;

    // 关闭并释放全部资源。可重复调用；close 后应可重新 init。
    virtual void close() noexcept = 0;

    virtual const char* name() const noexcept = 0;
};
```

### OutputFrame

```cpp
struct OutputFrame {
    int bgr_fd = -1;             // 2248×1024 BGR DMA-BUF fd（含检测框）
    int width = 0;               // 2248
    int height = 0;              // 1024
    int stride = 0;              // 2256（16 对齐后的行 stride）
    std::uint64_t frame_id = 0;  // 帧号（按到达顺序连续）
    std::size_t detection_count = 0;  // 该帧检测框数量
};
```

### 工厂与注册 / Factory & Registry

```cpp
namespace panorama_npu {

using SinkFactory = std::unique_ptr<IOutputSink> (*)();

// 按名称创建已注册插件（线程安全）。
// 返回 nullptr 表示未注册。
std::unique_ptr<IOutputSink> create_sink(const std::string& name);

// 静态注册一个插件工厂（建议在匿名命名空间 + 静态对象中调用）。
// 返回 0 成功；name 冲突返回 -1。
int register_sink_factory(const char* name, SinkFactory factory);

// 列出已注册插件（逗号分隔，日志用）。
std::string list_registered_sinks();

}
```

**已注册插件**：

| 名称 | 配置格式 | 说明 |
|---|---|---|
| `null` | （无）| 丢弃所有帧，基准测试用 |
| `tcp_h264` | `key=value,...` | TCP 推流 + UDP 状态广播 |

---

## 🔗 PanoramaNpuAdapter

### 接口

```cpp
struct SubmitStats {
    std::uint64_t submitted = 0;             // 成功提交数
    std::uint64_t submit_failures = 0;       // 失败数
    std::uint64_t released = 0;              // 释放回调数
    std::uint64_t callback_frame_mismatches = 0;  // frame_id 不匹配
    std::uint64_t bridge_busy = 0;           // 桥被占用次数（应极少）
    int last_submitted_fd = -1;              // 调试用
};

class PanoramaNpuAdapter {
public:
    PanoramaNpuAdapter();
    ~PanoramaNpuAdapter() = default;

    // 提交一帧到 NPU。校验几何契约后调用 NpuPool::submit_external。
    // 成功返回 0（所有权转移给 NPU）。
    // 失败返回 -EINVAL（几何错）/ -EBUSY（对应 slot 桥被占用）/ 其他 NPU 错误码。
    int submit(npu_detect::NpuPool& pool,
               npu_detect::FrameSlot* slot,
               PanoramaFrameRef& frame,
               std::uint64_t frame_id) noexcept;

    [[nodiscard]] SubmitStats stats() const noexcept;
    [[nodiscard]] bool idle() const noexcept;

private:
    // 6 桥，对应 NpuPool::kMaxWorkerCount（=6）
    std::array<ReleaseBridge, npu_detect::NpuPool::kMaxWorkerCount> bridges_;
    // ...
};
```

### 几何契约 / Geometry Contract

| 项 | 必填值 |
|---|---|
| `frame.width()` | **2248** |
| `frame.height()` | **330** |
| `frame.stride()` | **2256** |
| `frame.dma_fd()` | ≥ 0 |
| `frame.bytes()` | ≥ 2248×330×3 = **2,224,800** |
| `frame.release_callback()` | 非 nullptr |
| `frame.release_context()` | 非 nullptr |
| `slot->slot_id` | 0..5（6 槽）|
| `frame_id` | 任意（用于追踪）|

**违反契约返回 `-EINVAL` 并递增 `submit_failures`。**

### 所有权语义 / Ownership Semantics

- ✅ `submit()` 成功返回 → 帧所有权转移给 NPU
- ❌ `submit()` 失败 → 帧所有权**未**转移，可由调用方继续使用

**关键**：调用方**不能**在 `submit()` 成功后访问 `frame`（已 `detach()`）。如果下游（输出插件）也需要 fd，**等 `take_ready()` 拿到 `slot->canvas.fd`**——那是 NPU 的检测画布（与输入 fd 不同）。

---

## 🖥️ 主程序用法 / Main Program Usage

### 命令行

```bash
./build/panorama_npu_live MODEL ASSETS_DIR [SINK=null] [SINK_CONFIG] [WORKERS=6]
```

| 参数 | 必填 | 默认 | 说明 |
|---|---|---|---|
| `MODEL` | ✅ | — | RKNN 模型路径（如 `models/best.rknn`）|
| `ASSETS_DIR` | ✅ | — | 全景资产目录（如 `assets/open_chain_v1`）|
| `SINK` | ❌ | `null` | 输出插件名（`null` / `tcp_h264` / 自定义）|
| `SINK_CONFIG` | ❌ | （空）| 插件配置字符串 |
| `WORKERS` | ❌ | `6` | NPU Worker 数（1-6，6 为三核共享）|

### 集成示例 / Integration Example

```cpp
// 1. 初始化
npu_detect::PipelineConfig npu_cfg{};
npu_detect::NpuPool pool(npu_cfg);
if (pool.start("models/best.rknn") != 0) return -1;

PanoramaPipeline panorama;
if (!panorama.init("assets/open_chain_v1") || !panorama.start()) return -1;

// 2. 初始化输出插件
auto sink = panorama_npu::create_sink("tcp_h264");
if (!sink || sink->init("tcp_port=5000,fps=25,bps=4000000") != 0) return -1;

// 3. 桥接
panorama_npu::PanoramaNpuAdapter adapter;

// 4. 主循环
uint64_t frame_id = 0;
uint64_t next_stream_id = 0;
std::deque<FrameSlot*> pending;

while (running) {
    // 4a. 拉全景新帧
    FrameSlot* slot = nullptr;
    pool.acquire(slot);
    PanoramaFrameRef frame;
    if (!panorama.acquire(&frame, 2000)) {
        pool.cancel(slot);
        continue;
    }
    // 4b. 提交 NPU
    adapter.submit(pool, slot, frame, frame_id++);
    
    // 4c. 消费完成（按 frame_id 重排）
    FrameSlot* ready = nullptr;
    if (pool.take_ready(ready)) {
        pending.push_back(ready);
        while (!pending.empty()) {
            // 找 frame_id 连续的槽
            auto& s = pending.front();
            panorama_npu::OutputFrame out{
                .bgr_fd = s->canvas.fd,
                .width = 2248, .height = 1024, .stride = 2256,
                .frame_id = s->frame_id,
                .detection_count = s->detections.size()
            };
            if (sink->send(out) == 0) {
                pool.release(s);
                pending.pop_front();
            } else break;
        }
    }
}

// 5. 清理
sink->close();
panorama.stop();
pool.shutdown();
```

详细看 `apps/panorama_npu_live.cpp`（实现完整端到端 demo）。

---

## 📊 内置插件：tcp_h264 配置项

`tcp_h264` 的 `init()` 接收逗号分隔的 `key=value` 文本（无 JSON 依赖）：

| Key | 默认 | 含义 |
|---|---|---|
| `tcp_port` | 5000 | TCP 监听端口（裸 H.264 Annex-B）|
| `fps` | 25 | 编码帧率（MPP rc 参数）|
| `bps` | 4000000 | CBR 目标码率（bit/s）|
| `crop_x` | 0 | RGA 裁剪起点 X（画布坐标）|
| `crop_y` | 280 | RGA 裁剪起点 Y（去掉顶部黑边）|
| `crop_w` | 2248 | 裁剪宽 |
| `crop_h` | 330 | 裁剪高（全景输出行数）|
| `udp_stats_port` | 5003 | UDP 有限广播状态端口；0 = 关闭 |

**完整示例**：
```bash
./build/panorama_npu_live models/best.rknn assets/open_chain_v1 \
  tcp_h264 "tcp_port=5000,fps=25,bps=4000000,crop_x=0,crop_y=280,crop_w=2248,crop_h=330,udp_stats_port=5003" 6
```

---

## 🔧 编译选项 / Build Options

| CMake 变量 | 默认 | 说明 |
|---|---|---|
| `CMAKE_BUILD_TYPE` | — | `Release` / `Debug` |
| `PANORAMA_ROOT` | （自动）| 全景仓库路径 |
| `NPU_ROOT` | （自动）| NPU 仓库路径 |

---

**上一页**：[7. 常见问题](FAQ-and-Troubleshooting) | **下一页**：[9. 插件开发](Plugin-Development)
