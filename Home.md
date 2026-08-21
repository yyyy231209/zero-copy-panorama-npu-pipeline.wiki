# RK3588 全景、NPU 检测与 H.264 输出集成

这个仓库不重复实现全景拼接和 NPU 推理，而是链接两个上游静态库，处理帧所有权，并把检测画布交给输出插件。默认数据路径为：

- 4 路 USB 摄像头经全景模块生成 2248×330 BGR DMA-BUF；
- NPU 模块用 PackedStrips 推理，生成 2248×1024 BGR 检测画布；
- `tcp_h264` 插件裁剪、硬编码并通过 TCP 5000 输出 H.264，同时在 UDP 5003 广播状态。

板内图像在模块之间通过 DMA-BUF fd 交接；实际所有权和同步边界见[架构说明](Architecture-Deep-Dive)。

---

## 按问题查页面

- **第一次在板上构建并看到推流画面：**先读[快速开始](Quick-Start)，硬件还未接好时转到[硬件连接](Hardware-Setup)。
- **CMake 找不到上游静态库：**[依赖准备](Dependency-Setup)说明本地路径与 `fetch_deps.sh` 两种方式；板端缺 MPP、RGA、RKNN Runtime 或 OpenCL 时查[软件环境](Software-Setup)。
- **需要确认 fd 由谁持有、何时释放：**读[架构说明](Architecture-Deep-Dive)，再对照[集成层 API](API-Reference)。
- **吞吐或延迟与记录值不同：**按[性能测量](Performance-Tuning)先分离 NPU、编码和网络开销，再到[故障排查](FAQ-and-Troubleshooting)查具体报错。
- **要增加文件、RTSP 或共享内存输出：**从[插件开发](Plugin-Development)的 `IOutputSink` 契约开始。

---

## 实现中有哪些明确约定

| 特性 | 说明 |
|---|---|
| **板内 DMA-BUF 交接** | 全景 BGR DMA-BUF 通过 `submit_external()` 交给 NPU；所有权边界由 release callback 管理 |
| **输出插件接口** | `IOutputSink` 统一 TCP 推流、存文件与自定义协议的入口 |
| **TCP 裸 H.264** | MPP 硬编码、4 槽引用计数、最多 4 个客户端，并在新连接时补发 SPS/PPS |
| **UDP 状态** | 每 10 帧广播一次 `FPS=xx.x, detected=n` 文本 |
| **上游释放桥** | `PanoramaNpuAdapter` 用 6 个 `ReleaseBridge` 对应 6 个 NPU 槽，转交 release callback |
| **两种依赖来源** | 可以传本地仓库路径，也可以用 `fetch_deps.sh` 拉取 v1.0.0 |
| **客户端线程清理** | 发送线程在锁外 join，并通过 garbage queue 延后回收 |
| **固定推流协议** | TCP 5000 传 Annex-B H.264，UDP 5003 传状态，PC 端按该协议解析 |

## 当前配置下记录的性能数据

| 项 | 设计值 |
|---|---|
| 全景输入帧率 | 25 FPS（可调 60/120） |
| 全景输出帧率 | ≈ 23.6~25 FPS（实际业务） |
| 编码尺寸 | 2256×336（裁剪后 16 对齐）|
| 编码码率 | 4 Mbps CBR，GOP 50 |
| TCP 推流并发客户端 | 上限 4 个（kMaxClients）|
| 每客户端队列深度 | 4 帧（满则丢帧，不阻塞主链路）|
| UDP 状态广播 | 每 10 帧刷新 |
| 板端推理侧 | 30.82 FPS Packed / 10.7~10.8 FPS Legacy（来自上游 NPU）|
| 零拷贝收益 | 全景 fd → NPU 槽位：无 CPU memcpy |

详见 **[6. 性能调优](Performance-Tuning)**。

## 上下游仓库

| 项目 | 关系 | 关键输出契约 |
|---|---|---|
| [zero-copy-vpu-gpu-rga-stitch](https://github.com/yyyy231209/zero-copy-vpu-gpu-rga-stitch) | 上游：全景拼接 | **2248×330 BGR888** DMA-BUF（stride 2256）|
| [zero-copy-tri-core-npu-inference](https://github.com/yyyy231209/zero-copy-tri-core-npu-inference) | 上游：三核 NPU 检测 | 消费 2248×330，输出 2248×1024 BGR888 |
| [panorama-detect-monitor](https://github.com/yyyy231209/panorama-detect-monitor) | 下游：PC 端 Qt 监控客户端（配套开源项目） | 按本文「推流协议」接收 TCP 5000 + UDP 5003 |

## 许可

MIT License — 详见仓库根目录 `LICENSE`

## 依赖项目

- 上游模块：全景拼接 + NPU 检测（同系列开源项目）
- Rockchip MPP / RGA / RKNN Runtime
