# 1. 快速开始 / Quick Start

> **目标**：30 分钟内从"拿到代码"到"TCP 推流画面"
> **前提**：RK3588 开发板 + 4 路 USB 摄像头 + 两个上游模块已就绪

---

## ⏱️ 时间预估 / Time Estimate

| 步骤 | 时间 | 说明 |
|---|---|---|
| 1. 下载代码 | 1 分钟 | git clone |
| 2. 准备依赖（两个上游仓库）| 5~10 分钟 | fetch_deps.sh 或路径变量 |
| 3. 安装硬件库 | 3~5 分钟 | MPP / RGA / RKNN Runtime / Mali OpenCL |
| 4. 编译 | 2~3 分钟 | cmake + make |
| 5. 跑推流 | 1 分钟 | TCP 5000 + UDP 5003 |
| **合计** | **~15 分钟** | 不含系统安装 |

## 📋 前置检查 / Prerequisites

- ✅ RK3588 开发板（NPU 3 核 + MPP + Mali GPU + RGA）
- ✅ 4 路 USB 摄像头（MJPG 1280×720@30，**接同一 USB Hub**）
- ✅ Debian/Ubuntu aarch64，内核 5.10+（dma-heap）
- ✅ 两个上游仓库**已构建**（全景的 `libpanorama_pipeline.a` + NPU 的 `libnpu_detect_core.a`）

## 🚀 Step 1：下载代码

```bash
# 在 RK3588 板上执行：从仓库主页获取代码后
cd zero-copy-panorama-npu-pipeline
```

## 📦 Step 2：准备依赖（A 或 B 二选一）

### 方案 A：路径变量（推荐，已有上游仓库时）

```bash
# 假设你之前已经构建过两个上游仓库
PANORAMA_DIR=$HOME/zero-copy-vpu-gpu-rga-stitch
NPU_DIR=$HOME/zero-copy-tri-core-npu-inference
# 它们都已有 build/lib*.a（否则先去各自目录 make / cmake --build build）
```

### 方案 B：自动拉取（全新部署时）

```bash
./fetch_deps.sh
# 会自动 clone 两个仓库的 v1.0.0 tag 到 deps/ 并构建
```

## 🔧 Step 3：安装硬件库

```bash
sudo apt-get update
sudo apt-get install -y \
    build-essential cmake pkg-config libopencv-dev
```

其他硬件库（MPP / RGA / RKNN Runtime / Mali OpenCL）见 [3. 软件环境](Software-Setup)。

## 🔨 Step 4：编译

```bash
# 方案 A
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
  -DPANORAMA_ROOT=$PANORAMA_DIR -DNPU_ROOT=$NPU_DIR
# 方案 B（fetch_deps.sh 已把依赖放在 deps/）
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j2
```

**成功标志**：

```
build/
├── libpanorama_npu_adapter.a   # 核心库（含插件框架）
└── panorama_npu_live           # 主程序
```

## ▶️ Step 5：跑推流

```bash
./build/panorama_npu_live \
  $NPU_DIR/models/best.rknn \
  $PANORAMA_DIR/assets/open_chain_v1 \
  tcp_h264 \
  "tcp_port=5000,fps=25,bps=4000000,crop_x=0,crop_y=280,crop_w=2248,crop_h=330,udp_stats_port=5003" \
  6
```

**PC 端验证**（同一局域网）：

```bash
ffplay -fflags nobuffer -flags low_delay -framedrop \
       -f h264 tcp://<板端IP>:5000
```

**应看到** 2248×330 的横向检测画面（带裂缝检测框）+ 终端显示 `FPS=xx.x, detected=n`。

## 🧩 不想推流？先跑 null sink 基准

```bash
./build/panorama_npu_live models/best.rknn assets/open_chain_v1 null
# 仅跑全景→NPU→丢弃（用于性能基准）
```

## ❓ 编译失败？

看 [7. 常见问题](FAQ-and-Troubleshooting)。

## 🎯 接下来？

| 你想... | 去这里 |
|---|---|
| 理解全景→NPU→插件怎么串起来 | [5. 架构详解](Architecture-Deep-Dive) |
| 接入全景/NPU 失败 | [3. 软件环境](Software-Setup) |
| 自己写输出插件（RTSP/文件/共享内存）| [9. 插件开发](Plugin-Development) |
| 压榨性能 | [6. 性能调优](Performance-Tuning) |
| 集成到自己项目 | [8. API 参考](API-Reference) |

---

**上一页**：[Home](Home) | **下一页**：[2. 硬件准备](Hardware-Setup)
