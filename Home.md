# RK3588 全景 + NPU 完整链路集成 · Wiki

> **Panorama + NPU Full-Pipeline Integration on Rockchip RK3588**
> 把四路全景拼接 → 三核 NPU 裂缝检测 → 可插拔输出（TCP H.264 推流）串成一条端到端管线，全程 DMA-BUF 零拷贝。

---

## 🚀 这个项目能做什么 / What This Project Does

把两个上游模块串成一条**完整闭环**：

- 🎥 **4 路 USB 摄像头** → 全景拼接 → 2248×330 BGR DMA-BUF
- 🧠 **三核 NPU 推理** → PackedStrips 打包 → 输出 2248×1024 BGR 检测画布
- 📡 **TCP 推流插件** → 裸 H.264 推流 + UDP 状态广播 → PC 端 ffplay / Qt 客户端

**关键特点**：全程 DMA-BUF 零拷贝（无 CPU memcpy），输出层可插拔。

---

## 📖 Wiki 导航 / Navigation

### 🟢 入门路径 / Getting Started

| 页面 | 你将学到 | 适合 |
|---|---|---|
| **[1. 快速开始](Quick-Start)** | 30 分钟跑通"克隆→依赖→编译→推流" | 第一次接触本项目 |
| **[2. 硬件准备](Hardware-Setup)** | RK3588 板 + 4 路摄像头 + 上游两模块就绪 | 还没装好硬件 |
| **[3. 软件环境](Software-Setup)** | MPP / RGA / RKNN Runtime / Mali OpenCL 准备 | 刚装好系统 |
| **[4. 依赖安装](Dependency-Setup)** | A 路径变量 vs B `fetch_deps.sh` 双模式详解 | 准备构建 |

### 🟡 进阶路径 / Understanding

| 页面 | 你将学到 | 适合 |
|---|---|---|
| **[5. 架构详解](Architecture-Deep-Dive)** | 全景→NPU→插件 三层零拷贝串联 | 想改代码 |
| **[6. 性能调优](Performance-Tuning)** | 推流链路瓶颈与调优 | 想压榨性能 |
| **[7. 常见问题](FAQ-and-Troubleshooting)** | 编译失败、推流无画面、内存泄漏 | 遇到问题 |

### 🔴 参考路径 / Reference

| 页面 | 你将找到 | 适合 |
|---|---|---|
| **[8. API 参考](API-Reference)** | `NpuPool` / `IOutputSink` / `PanoramaNpuAdapter` 接口 | 集成到自己的项目 |
| **[9. 插件开发](Plugin-Development)** | 自定义输出插件（文件 / RTSP / 共享内存） | 扩展输出能力 |

---

## 🎯 关键特性 / Key Features

| 特性 | 说明 |
|---|---|
| 🔗 **全链路零拷贝** | 全景 BGR DMA-BUF → `submit_external()` 直接喂 NPU，无任何 CPU 图像拷贝 |
| 🧩 **输出插件化** | `IOutputSink` 抽象接口：TCP 推流 / 存文件 / 自定义协议，工厂注册即用 |
| 📡 **TCP 裸 H.264 推流** | MPP 硬编码 + 4 槽引用计数 + 4 并发客户端 + SPS/PPS 补发 + 慢客户端不阻塞 |
| 📊 **UDP 状态广播** | `FPS=xx.x, detected=n` 文本协议，PC 端实时显示板端状态 |
| 🛡️ **所有权契约桥接** | `PanoramaNpuAdapter` 用 `ReleaseBridge`（6 桥对 6 槽）精确传递上游释放回调 |
| 📦 **A+B 双模式依赖** | A：路径变量指向已有仓库；B：`fetch_deps.sh` 自动 clone v1.0.0 + 构建 |
| 🧵 **生产级并发安全** | 锁外 join + 收割（garbage queue）模式，杜绝死锁与泄漏 |
| 📐 **可复刻协议** | 推流协议表格与 PC 端 ffplay/Qt 客户端精确对齐 |

## 📊 性能数据 / Performance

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

## 🔗 相关项目 / Related Projects

| 项目 | 关系 | 关键输出契约 |
|---|---|---|
| [zero-copy-vpu-gpu-rga-stitch](https://github.com/yyyy231209/zero-copy-vpu-gpu-rga-stitch) | 上游：全景拼接 | **2248×330 BGR888** DMA-BUF（stride 2256）|
| [zero-copy-tri-core-npu-inference](https://github.com/yyyy231209/zero-copy-tri-core-npu-inference) | 上游：三核 NPU 检测 | 消费 2248×330，输出 2248×1024 BGR888 |
| galaxy-monitor | 下游：PC 端 Qt 监控客户端 | 按本文「推流协议」接收 TCP 5000 + UDP 5003 |

## 📄 License

MIT License — 详见 [LICENSE](https://github.com/yyyy231209/zero-copy-panorama-npu-pipeline/blob/master/LICENSE)

## 🙏 致谢 / Acknowledgements

- 上游模块：全景拼接 + NPU 检测（同作者开源项目）
- Rockchip MPP / RGA / RKNN Runtime
- PC 接收协议参考：[PC_RECEIVER_QT_DEBUG_GUIDE.md](https://github.com/yyyy231209/RGA_GPU_STITCH)（内部设计文档）
