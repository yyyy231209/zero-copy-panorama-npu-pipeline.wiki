# 2. 硬件准备 / Hardware Setup

> **目标**：理解本项目对硬件的要求，以及与两个上游模块的硬件关系
> **核心**：所有功能跑在同一块 RK3588 上，全靠 DMA-BUF 共享内存

---

## 🧩 硬件拓扑 / Hardware Topology

```text
┌────────────────────────────────────────────────────────┐
│ 同一块 RK3588 板                                        │
│                                                         │
│  ┌──────────────────────┐                              │
│  │ 全景拼接模块           │                              │
│  │ (zero-copy-vpu-gpu-   │                              │
│  │  rga-stitch)          │                              │
│  │ 4×USB 摄像头          │                              │
│  │  → 2248×330 BGR      │                              │
│  │   DMA-BUF（6 槽）     │                              │
│  └──────────┬───────────┘                              │
│             │ 共享内存（fd 交接，零拷贝）               │
│             ▼                                          │
│  ┌──────────────────────┐                              │
│  │ 本项目（集成层）        │                              │
│  │ PanoramaNpuAdapter    │  ← 你在这里               │
│  │ IOutputSink 插件框架   │                              │
│  └──────────┬───────────┘                              │
│             │ submit_external 零拷贝                     │
│             ▼                                          │
│  ┌──────────────────────┐                              │
│  │ NPU 检测模块           │                              │
│  │ (zero-copy-tri-core-  │                              │
│  │  npu-inference)        │                              │
│  │ 6 FrameSlot           │                              │
│  │ 三核并行（PackedStrips）│                              │
│  │  → 2248×1024 BGR     │                              │
│  │   检测画布（6 槽）     │                              │
│  └──────────┬───────────┘                              │
│             │ 共享内存                                  │
│             ▼                                          │
│  ┌──────────────────────┐                              │
│  │ IOutputSink 插件       │                              │
│  │ tcp_h264：MPP 编码     │                              │
│  │  → TCP :5000 H.264   │                              │
│  │  → UDP :5003 状态     │                              │
│  └──────────────────────┘                              │
│                                                         │
│  系统总线                                              │
│                                                         │
└────────────────────────────────────────────────────────┘
         │ TCP/UDP（局域网）
         ▼
    PC 端 ffplay / Qt 客户端
```

## 🔧 硬件要求 / Hardware Requirements

| 组件 | 要求 | 说明 |
|---|---|---|
| **开发板** | **Rockchip RK3588**（任意型号）| NPU 3 核 + MPP + Mali GPU + RGA 是硬性要求 |
| **内存** | ≥ 4GB（推荐 8GB）| 6 槽全景 + 6 槽 NPU + 6 槽 插件 = 数百 MB |
| **存储** | eMMC ≥ 8GB | 系统 + 两个上游仓库 + 模型文件 |
| **摄像头 ×4** | USB UVC，MJPG 1280×720@30 | 全景模块要求；**必须接同一 USB Hub**（下游模块按 USB 端口识别）|
| **USB Hub** | 外部供电 4 口+ | 劣质电源会丢帧 |
| **显示器** | HDMI / VNC / SSH X11 转发 | 调试用（生产可不接）|

> **💡 为什么必须 RK3588？**
> 三个上游模块都依赖 RK3588 的特定硬件：全景用 MPP/Mali OpenCL/RGA，NPU 用 3 核 NPU（`rknn_set_core_mask` 绑 CORE_0/1/2），本项目用 RGA imcrop + MPP 硬编码。RK3568 只有 1 核 NPU，RK3576 NPU API 不同。

## 📹 摄像头接线 / Camera Wiring

**关键约束**：4 个摄像头必须接在**同一 USB Hub** 上（下游模块通过 USB Hub 端口号识别相机身份）。

```
RK3588 板 ──USB 3.0── USB Hub（外部供电）──┬── 摄像头 A（Hub 端口 2）
                                              ├── 摄像头 B（Hub 端口 3）
                                              ├── 摄像头 C（Hub 端口 4）
                                              └── 摄像头 D（Hub 端口 5）
```

**为什么必须 Hub？** 4 路 USB 直接插板，端口号顺序由系统枚举决定（每次重启可能变）；通过 Hub 端口号固定 → 相机身份稳定。

## 📊 资源占用估算 / Resource Footprint

| 资源 | 估算 |
|---|---|
| NPU | 3 核全用（默认 6 Worker 共享 3 核）|
| CPU | ~1-2 核（集成层 producer/consumer + 后处理）|
| GPU | 无（本项目不用 GPU，全部走 RGA）|
| 内存 | ~300-500MB（两个 6 槽池 + RKNN contexts + NV12 双缓冲）|

## 🧊 散热 / Thermal

3 核 NPU + MPP 编码 + RGA 同时满载，整板功耗 ~12-15W。建议：

- 散热片（覆盖 CPU+NPU 区域）
- 长时间运行加 5V 静音风扇
- 监控温度：`cat /sys/class/thermal/thermal_zone0/temp`（毫摄氏度）

## 🛒 部署清单 / Deployment Checklist

```
✅ RK3588 开发板（任意外形）
✅ 4×USB 摄像头（MJPG 支持）
✅ 1×USB Hub（4 口+ 外部供电）
✅ 板卡电源 12V 3A+
✅ 两个上游模块已构建（libpanorama_pipeline.a + libnpu_detect_core.a）
✅ models/best.rknn（YOLOv8s-P2 INT8）
✅ assets/open_chain_v1/（预标定全景资产，32 文件）
```

## 🆘 摄像头不被识别？

看 [7. 常见问题](FAQ-and-Troubleshooting)。

---

**上一页**：[1. 快速开始](Quick-Start) | **下一页**：[3. 软件环境](Software-Setup)
