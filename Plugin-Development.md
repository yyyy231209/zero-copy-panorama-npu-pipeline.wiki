# 9. 插件开发 / Plugin Development

> **目标**：手把手教你写一个自定义输出插件（RTSP / 文件 / 共享内存 / 自定义协议）
> **核心**：`IOutputSink` 接口 + 工厂注册 + CMake 集成

---

## 🎯 什么时候需要写插件？

内置 `null` 和 `tcp_h264` 覆盖了大多数场景。以下情况需要自写：

| 场景 | 推荐方案 |
|---|---|
| 推流给 VLC/Web 浏览器 | RTSP 插件（用 live555 或 FFmpeg 库）|
| 存盘分析 | 文件插件（写 MJPEG/H.264 + JSON 检测结果）|
| 共享内存给本地 Qt 应用 | shm 插件（用 shm_open + mmap）|
| WebRTC 低延迟 | WebRTC 插件（libdatachannel）|
| 上传到云（Kinesis/IVS）| 云厂商 SDK 插件 |
| 自研协议给老系统 | 自定义字节流插件 |
| 多路分发（4 路不同协议）| 链式 sink（先写文件 + 推 RTSP）|

---

## 🧱 插件接口 / Plugin Interface

```cpp
// include/output_sink.h
namespace panorama_npu {

class IOutputSink {
public:
    virtual ~IOutputSink() = default;
    IOutputSink(const IOutputSink&) = delete;
    IOutputSink& operator=(const IOutputSink&) = default;  // 注意：移到 default 以支持 move

    virtual int init(const std::string& config) = 0;
    virtual int send(const OutputFrame& frame) = 0;
    virtual void close() noexcept = 0;
    virtual const char* name() const noexcept = 0;
};

struct OutputFrame {
    int bgr_fd = -1;             // 2248×1024 BGR DMA-BUF fd
    int width = 0, height = 0;  // 2248, 1024
    int stride = 0;             // 2256
    std::uint64_t frame_id = 0;
    std::size_t detection_count = 0;
};

std::unique_ptr<IOutputSink> create_sink(const std::string& name);
int register_sink_factory(const char* name, SinkFactory factory);
std::string list_registered_sinks();

}
```

---

## 📝 三个示例 / Three Examples

### 示例 1：文件保存插件（最简单，~100 行）

```cpp
// file_sink.cpp
#include "output_sink.h"
#include <opencv2/opencv.hpp>
#include <fstream>
#include <iomanip>
#include <sstream>

namespace panorama_npu {

class FileSink final : public IOutputSink {
public:
    int init(const std::string& config) override {
        // 解析 config：out_dir=/path prefix=frame fps=30
        // 简化版：直接读 out_dir
        auto eq = config.find("out_dir=");
        if (eq == std::string::npos) return -1;
        out_dir_ = config.substr(eq + 8);
        auto comma = out_dir_.find(',');
        if (comma != std::string::npos) out_dir_ = out_dir_.substr(0, comma);
        return 0;
    }

    int send(const OutputFrame& frame) override {
        // 把 DMA-BUF 映射到 CPU
        void* data = mmap(nullptr, frame.stride * frame.height * 3,
                          PROT_READ, MAP_SHARED, frame.bgr_fd, 0);
        if (data == MAP_FAILED) return -1;

        // 用 OpenCV 保存 JPEG
        cv::Mat img(frame.height, frame.width, CV_8UC3, data, frame.stride * 3);
        std::ostringstream name;
        name << out_dir_ << "/frame_" << std::setw(6) << std::setfill('0') << frame.frame_id << ".jpg";
        cv::imwrite(name.str(), img);

        munmap(data, frame.stride * frame.height * 3);
        return 0;
    }

    void close() noexcept override { /* 关闭文件句柄等 */ }
    const char* name() const noexcept override { return "file"; }

private:
    std::string out_dir_;
};

}  // namespace panorama_npu

// 静态注册
namespace {
struct Register {
    Register() {
        panorama_npu::register_sink_factory("file", []() {
            return std::make_unique<panorama_npu::FileSink>();
        });
    }
} g_register;
}
```

**注册**（CMakeLists.txt）：
```cmake
target_sources(panorama_npu_adapter PRIVATE
    src/output_sink.cpp
    src/panorama_npu_adapter.cpp
    src/sinks/tcp_h264_sink.cpp
    src/sinks/file_sink.cpp        # 新增
)
```

**使用**：
```bash
./build/panorama_npu_live models/best.rknn assets/open_chain_v1 \
  file "out_dir=/tmp/panorama_frames"
```

---

### 示例 2：共享内存插件（Qt 客户端读）

```cpp
// shm_sink.cpp —— 写两段 shm：fd 描述符 + BGR 拷贝
#include "output_sink.h"
#include <sys/mman.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <unistd.h>
#include <cstring>

namespace panorama_npu {

class ShmSink final : public IOutputSink {
public:
    int init(const std::string& config) override {
        // 解析：shm_name=/panorama_bgr,meta_name=/panorama_meta
        std::string name = "/panorama_bgr";
        std::string meta = "/panorama_meta";
        // ... 解析 config ...

        // 创建/截断 shm
        shm_unlink(name.c_str());
        shm_unlink(meta.c_str());
        const size_t bgr_size = 2248 * 1024 * 3;
        const size_t meta_size = 64;

        int fd_bgr = shm_open(name.c_str(), O_CREAT|O_RDWR, 0666);
        ftruncate(fd_bgr, bgr_size);
        bgr_map_ = mmap(nullptr, bgr_size, PROT_WRITE, MAP_SHARED, fd_bgr, 0);
        bgr_size_ = bgr_size;

        int fd_meta = shm_open(meta.c_str(), O_CREAT|O_RDWR, 0666);
        ftruncate(fd_meta, meta_size);
        meta_map_ = mmap(nullptr, meta_size, PROT_WRITE, MAP_SHARED, fd_meta, 0);
        return 0;
    }

    int send(const OutputFrame& frame) override {
        // CPU 拷贝到 shm（mmap 已建立）
        // 用 RGA 把 fd 拷到本地 mmapped 区域会更高效（避免 CPU）
        // 简化：先做 CPU 拷贝演示
        void* src = mmap(nullptr, frame.stride * frame.height * 3,
                          PROT_READ, MAP_SHARED, frame.bgr_fd, 0);
        if (src == MAP_FAILED) return -1;
        std::memcpy(bgr_map_, src, frame.width * frame.height * 3);
        munmap(src, frame.stride * frame.height * 3);
        // 写 meta（frame_id, dimensions, detection_count）
        uint32_t* meta = static_cast<uint32_t*>(meta_map_);
        meta[0] = static_cast<uint32_t>(frame.frame_id);
        meta[1] = static_cast<uint32_t>(frame.width);
        meta[2] = static_cast<uint32_t>(frame.height);
        meta[3] = static_cast<uint32_t>(frame.detection_count);
        return 0;
    }

    void close() noexcept override {
        if (bgr_map_) { munmap(bgr_map_, bgr_size_); bgr_map_ = nullptr; }
        // shm_unlink...
    }
    const char* name() const noexcept override { return "shm"; }

private:
    void* bgr_map_ = nullptr;
    size_t bgr_size_ = 0;
    void* meta_map_ = nullptr;
};

}  // namespace
```

**Qt 端读**：
```cpp
int fd = shm_open("/panorama_bgr", O_RDONLY, 0666);
void* map = mmap(nullptr, 2248*1024*3, PROT_READ, MAP_SHARED, fd, 0);
// 读 meta
int mfd = shm_open("/panorama_meta", O_RDONLY, 0666);
uint32_t* meta = (uint32_t*)mmap(nullptr, 64, PROT_READ, MAP_SHARED, mfd, 0);
qint64 frame_id = meta[0];
// 显示 map...
```

---

### 示例 3：基于 FFmpeg 的 RTSP 插件

```cpp
// rtsp_sink.cpp（简化）
#include "output_sink.h"
#include <libavformat/avformat.h>
#include <libavcodec/avcodec.h>
#include <libswscale/swscale.h>

namespace panorama_npu {

class RtspSink final : public IOutputSink {
public:
    int init(const std::string& config) override {
        // 解析 rtsp_url=rtsp://localhost:8554/panorama
        // ... 解析略 ...
        // 1. avformat_alloc_output_context2(&fmt_ctx, nullptr, "rtsp", url)
        // 2. 添加视频流（H.264 2256x336 25fps 4Mbps）
        // 3. avio_open 打开输出
        // 4. avformat_write_header 写 RTSP 头
        return 0;
    }

    int send(const OutputFrame& frame) override {
        // 1. mmap 输入 fd 到 CPU（短暂）
        void* src = mmap(nullptr, frame.stride * frame.height * 3,
                          PROT_READ, MAP_SHARED, frame.bgr_fd, 0);
        // 2. 喂给 FFmpeg sws_scale（YUV420P）→ encoder → AVPacket → 写 RTSP
        // 3. munmap
        return 0;
    }

    void close() noexcept override {
        // av_write_trailer / avio_close / avformat_free_context
    }
    const char* name() const noexcept override { return "rtsp"; }
};

}  // namespace
```

**注意**：
- 引入 FFmpeg 后，插件的 `libpanorama_npu_adapter.a` 体积会增大
- 单独编译这个 sink 为动态库可避免主程序依赖：参见"高级：动态库插件"节

---

## ⚠️ 插件编写注意事项 / Pitfalls

### 1. `send()` 不能长时间阻塞

主程序 `Consumer` 线程在 6 槽重排窗口里调用 `sink->send()`。如果 send 阻塞：
- 主程序帧重排溢出 → 丢帧
- 严重时 Producer 线程在 `pool.acquire()` 等不到空闲槽

**解决方案**：
- 用独立线程 + 队列（如 `tcp_h264_sink` 的 4 槽 + 4 客户端线程）
- 队列满则丢帧（不能阻塞主程序）
- 背压传播：让主程序感知到 sink 卡住，跳过该帧

### 2. `send()` 失败处理

```cpp
int send(const OutputFrame& frame) override {
    if (write(fd_, ...) < 0) {
        // 返回非 0 即可，调用方会保持 frame_id 重排窗口
        // 不要 reset / close 本地资源（下次 send 还能用）
        return -1;
    }
    return 0;
}
```

**不要**在 send 失败时 close（会让后续 send 失败）。可设置一个内部 `degraded_` 标志，Consumer 线程看到连续失败可以主动 close。

### 3. 资源生命周期

```cpp
class MySink final : public IOutputSink {
    ~MySink() override {
        // 子类析构时自动调 close()
        close();
        // 释放自己的资源
    }
};
```

**注意**：`IOutputSink` 析构是 `virtual`，会调子类的 `close()`。但 `close()` 是 `noexcept`——它不能抛异常，析构里也应避免抛。

### 4. fd 所有权

- ✅ 主程序调用 `send()` 后仍**管理** `frame.bgr_fd` 生命周期
- ❌ 插件**不能** `close()` 这个 fd
- ✅ 插件可以做 `mmap(fd)` 短期使用 + `munmap()`，但不能 close
- ✅ 插件调用 `sink->send()` 失败后，**主程序**最终会调 `pool.release(slot)` 归还 fd 给 NPU 的内部池

### 5. 线程安全

`send()` 在主程序 Consumer 线程调用——**单线程顺序**。但其他函数（`init` / `close`）可能在主程序或信号处理线程。

**建议**：
- `init()` 完成后所有状态就绪
- `send()` 不需要锁
- `close()` 用 `noexcept`，可重入（多次调用安全）
- 内部 worker 线程（如 `tcp_h264` 的 4 客户端线程）自己管理锁

---

## 🔬 高级：动态库插件 / Advanced: Shared Library Plugins

如果不想每次加 sink 都重编 `panorama_npu_live`，可让 sink 是动态库：

```cmake
# CMakeLists.txt
add_library(file_sink SHARED src/sinks/file_sink.cpp)
target_include_directories(file_sink PRIVATE include)
target_link_libraries(file_sink PRIVATE panorama_npu_adapter)
# 运行时 dlopen / dlsym 加载 + 调用 register_sink_factory
```

加载器（主程序扩展）：
```cpp
void* h = dlopen("./libfile_sink.so", RTLD_NOW);
auto reg = (void(*)(void))dlsym(h, "register_sink");
reg();
```

> 本项目**当前不支持** dlopen 加载——所有 sink 必须静态链接。改造为 dlopen 需要重写 `create_sink()` 实现（读 `/usr/local/lib/sinks/*.so`），是后续增强项。

---

## 🧪 插件测试 / Plugin Testing

在主程序入口（`apps/panorama_npu_live.cpp`）加断点 / `printf` 验证你的 sink 被调用。

更系统的：把 sink 单独编译为可执行做单元测试：

```cpp
// test_my_sink.cpp
int main() {
    panorama_npu::MySink sink;
    if (sink.init("key=value") != 0) return 1;
    // 模拟构造 OutputFrame（mmap 一个测试 BGR 图像）
    // 调 sink.send(...)
    sink.close();
}
```

---

**上一页**：[8. API 参考](API-Reference) | **回首页**：[Home](Home)
