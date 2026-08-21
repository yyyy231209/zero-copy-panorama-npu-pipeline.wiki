# 3. 软件环境 / Software Setup

> **目标**：配置好编译 + 运行所需的全部软件依赖
> **关键**：硬件库（MPP / RGA / RKNN Runtime / Mali OpenCL）必须板端可用

---

## 🗺️ 依赖全景 / Dependency Overview

| 依赖 | 类型 | 来源 | 是否必须 |
|---|---|---|---|
| GCC (C++17) | 编译 | 系统 apt | ✅ |
| CMake ≥ 3.10 | 编译 | 系统 apt | ✅ |
| OpenCV | 运行（仅展示+部分测试）| 系统 apt | 可选（apps 用了 imread/imwrite）|
| **MPP** (librockchip_mpp.so) | 运行 | **自编译官方源码** | ✅ 核心 |
| **RGA** (librga.so) | 运行 | 系统包或官方源码 | ✅ 核心 |
| **RKNN Runtime** (librknnrt.so) | 运行 | Rockchip RKNN SDK | ✅ 核心 |
| **Mali OpenCL** (libOpenCL.so.1) | 运行 | RK3588 系统镜像预装 | ✅（被上游全景用）|

> 本项目**不直接调用** MPP/RGA/Mali OpenCL——它们由两个上游模块加载。但 RKNN Runtime 直接用（`libnpu_detect_core.a` 静态链接时会拉入）。

## 📦 Step 1：系统包 / System Packages

```bash
sudo apt-get update
sudo apt-get install -y \
    build-essential \
    cmake \
    pkg-config \
    libopencv-dev
```

> 提示：本项目核心库**不依赖 OpenCV**。OpenCV 仅在 `panorama_npu_live` 主程序用于 imread/imwrite 场景（如果扩展了 OpenCV 输出插件）。最小化部署可不装。

## 🧠 Step 2：MPP（自编译官方源码）

### 为什么必须自编译？

| 系统自带 MPP | 自编译 MPP |
|---|---|
| 版本旧，API 可能缺失 | 最新 develop 分支 |
| 编译参数不可控 | 可按需裁剪/优化 |
| 可能有私有 patch | 官方源码，可追溯 |

本项目依赖的 MPP 在两个上游模块里都直接调用了，所以**版本必须与上游一致**（我们要求 v1.0.0 时两个上游都用同一份 MPP）。

### 编译步骤

```bash
cd ~
git clone -b develop https://github.com/rockchip-linux/mpp.git
cd mpp
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local ..
make -j$(nproc)
sudo make install
sudo ldconfig
```

### 验证

```bash
ls /usr/local/lib/librockchip_mpp.so*
# 期望：librockchip_mpp.so.0 + librockchip_mpp.so

ldconfig -p | grep rga
# 期望：librga.so
```

## 🎨 Step 3：RGA

```bash
# 系统包（Ubuntu 23.04+ / Debian 12+）
sudo apt-get install -y librga-dev

# 或从官方源码
cd ~
git clone https://github.com/airockchip/librga.git
cd librga
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local ..
make -j$(nproc)
sudo make install
sudo ldconfig
```

## 🧠 Step 4：RKNN Runtime

```bash
# 验证
ldconfig -p | grep rknnrt
# 期望：librknnrt.so
```

来源：Rockchip RKNN SDK（含 runtime + toolkit）。若没有，从 airockchip/rknn-toolkit2 仓库的 release 页面下载 runtime 部分安装。

## ☁️ Step 5：Mali OpenCL

```bash
ls /usr/lib/aarch64-linux-gnu/libmali-x11/libOpenCL.so.1
# 应该看到 libOpenCL.so.1
```

RK3588 官方系统镜像**预装**了 Mali GPU 驱动 + OpenCL 库。若未预装，查板卡文档安装。

> **💡 关键 API**：`clImportMemoryARM`（ARM Mali 专有扩展）把 DMA-BUF fd 直接导入为 OpenCL 内存对象，实现零拷贝。本项目**不直接调用**它，但上游全景模块依赖。

## 🔨 Step 6：构建 / Build

依赖就绪后，回到仓库根目录：

```bash
# 方案 A：路径变量
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
  -DPANORAMA_ROOT=$HOME/zero-copy-vpu-gpu-rga-stitch \
  -DNPU_ROOT=$HOME/zero-copy-tri-core-npu-inference

# 方案 B：自动拉取（依赖已在 deps/）
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release

cmake --build build -j2
```

## ✅ 验证清单 / Verification Checklist

```bash
# 1. 编译器
g++ --version | head -1          # GCC 10+ (aarch64)

# 2. 核心硬件库
ldconfig -p | grep -E 'librknnrt|librga|librockchip_mpp'

# 3. Mali OpenCL
ls /usr/lib/aarch64-linux-gnu/libmali-x11/libOpenCL.so.1

# 4. 摄像头
ls /dev/video*                   # 期望至少 4 个 video 节点
v4l2-ctl --device=/dev/video0 --list-formats-ext | grep MJPG

# 5. 依赖库（方案 A）
test -f $HOME/zero-copy-vpu-gpu-rga-stitch/build/libpanorama_pipeline.a
test -f $HOME/zero-copy-tri-core-npu-inference/build/libnpu_detect_core.a

# 6. 模型
test -f $HOME/zero-copy-tri-core-npu-inference/models/best.rknn

# 7. 全景资产
test -d $HOME/zero-copy-vpu-gpu-rga-stitch/assets/open_chain_v1
```

全部通过后，回 [Quick-Start Step 4](Quick-Start) 继续。

## 🆘 常见环境问题 / Common Environment Issues

| 症状 | 原因 | 解决 |
|---|---|---|
| `ldconfig` 找不到 librockchip_mpp.so | MPP 未安装或不在搜索路径 | `echo /usr/local/lib \| sudo tee /etc/ld.so.conf.d/mpp.conf && sudo ldconfig` |
| CMake 报 `RGA_LIB not found` | librga-dev 未装或路径不对 | `apt install librga-dev` 或源码编译 |
| `RKNNSession failed to init` | rknnrt 版本与 RKNN Toolkit 不匹配 | 用同一 SDK 工具链（runtime ↔ 模型导出）|
| `libOpenCL.so.1 not found` | Mali 驱动未装 | 查板卡 GPU 驱动安装包 |
| 编译报 `im2d.h` 缺失 | librga-dev 缺头文件 | 源码编译 librga 或装 dev 包 |

## 📚 参考链接

- [rockchip-linux/mpp](https://github.com/rockchip-linux/mpp) — MPP 官方
- [airockchip/librga](https://github.com/airockchip/librga) — RGA 官方
- [airockchip/rknn-toolkit2](https://github.com/airockchip/rknn-toolkit2) — RKNN Toolkit（含 runtime）

---

**上一页**：[2. 硬件准备](Hardware-Setup) | **下一页**：[4. 依赖安装](Dependency-Setup)
