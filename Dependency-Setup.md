# 4. 依赖安装 / Dependency Setup

> **目标**：把两个上游模块（全景 + NPU）正确集成进本项目
> **关键**：本项目是**串联层**，必须先构建好两个上游的静态库

---

## 🎯 设计选择 / Design Choice

本项目是"胶水层"——它**不重复**全景拼接 / NPU 推理的代码，而是把两个上游仓库的静态库链接进自己的可执行文件。

依赖关系：

```text
   ┌─────────────────┐         ┌─────────────────┐
   │ zero-copy-vpu-   │         │ zero-copy-tri-   │
   │ gpu-rga-stitch   │         │ core-npu-        │
   │                 │         │ inference        │
   │ libpanorama_    │         │ libnpu_detect_   │
   │ pipeline.a      │         │ core.a           │
   └────────┬────────┘         └────────┬────────┘
            │                            │
            └─────────────┬──────────────┘
                          ▼
            ┌─────────────────────────────┐
            │ panorama_npu_live（主程序）   │
            │ libpanorama_npu_adapter.a   │  ← 本项目核心库
            └─────────────────────────────┘
```

提供**两种集成方式**：

| 方式 | 适用场景 | 命令 |
|---|---|---|
| **A：路径变量** | 已有两个上游仓库的本地副本 | `cmake -DPANORAMA_ROOT=... -DNPU_ROOT=...` |
| **B：自动拉取** | 全新部署，仓库里没上游 | `./fetch_deps.sh`（自动 clone v1.0.0 + 构建）|

---

## 方式 A：路径变量（推荐）

### 适用场景

- 你之前已经开发或部署过两个上游模块
- 想用本地开发版（HEAD 而非固定 tag）调试
- 嵌入式 CI 中两个仓库独立构建

### 用法

```bash
# 1. 假设两个上游仓库都在 $HOME
PANORAMA_DIR=$HOME/zero-copy-vpu-gpu-rga-stitch
NPU_DIR=$HOME/zero-copy-tri-core-npu-inference

# 2. 确保两个仓库都已构建（产生 .a 文件）
make -C $PANORAMA_DIR all          # 全景：Makefile 项目
cmake -S $NPU_DIR -B $NPU_DIR/build -DCMAKE_BUILD_TYPE=Release
cmake --build $NPU_DIR/build -j2  # NPU：CMake 项目

# 3. 编译集成项目
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
  -DPANORAMA_ROOT=$PANORAMA_DIR -DNPU_ROOT=$NPU_DIR
cmake --build build -j2
```

### 路径变量如何被使用

CMake 查找顺序：
1. `-DPANORAMA_ROOT=...` 显式指定
2. `deps/panorama_pipeline`（方案 B 生成）
3. `../panorama_pipeline`（同级目录约定）

任一找到就停止查找。

---

## 方式 B：自动拉取（fetch_deps.sh）

### 适用场景

- 全新 RK3588 板，未装上游仓库
- 一键部署（CI/容器环境）
- 想要**完全可复刻**（tag 固定 = 行为确定）

### 用法

```bash
./fetch_deps.sh
```

它会：

1. Clone `zero-copy-vpu-gpu-rga-stitch` 的 `v1.0.0` tag 到 `deps/panorama_pipeline/`
2. Clone `zero-copy-tri-core-npu-inference` 的 `v1.0.0` tag 到 `deps/npu_crack_detect/`
3. 在 `deps/panorama_pipeline/` 执行 `make all`（构建全景静态库）
4. 在 `deps/npu_crack_detect/` 执行 cmake + make（构建 NPU 静态库）
5. 输出"deps ready"信息

之后用默认 CMake 配置即可（会自动找到 `deps/`）：

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j2
```

### 升级上游版本

修改 `fetch_deps.sh` 顶部的 `TAG` 变量：

```bash
TAG="v1.1.0"   # 升级到新版本
./fetch_deps.sh
```

---

## 🔍 CMake 依赖查找逻辑

```
find PANORAMA_ROOT:
  1. -DPANORAMA_ROOT=... 显式指定
  2. deps/panorama_pipeline/include 存在
  3. ../panorama_pipeline/include 存在
  → 找不到则报错，提示运行 fetch_deps.sh

find NPU_ROOT:
  1. -DNPU_ROOT=... 显式指定
  2. deps/npu_crack_detect/include 存在
  3. ../npu_crack_detect/include 存在
  → 找不到则同上
```

如果都找不到，CMake 会打印友好错误：

```
Dependencies not found.
Option A: pass -DPANORAMA_ROOT=<dir> -DNPU_ROOT=<dir>
Option B: run ./fetch_deps.sh to clone both repositories into deps/
```

## 📊 链接产物 / Link Artifacts

| 文件 | 来源 | 用途 |
|---|---|---|
| `libpanorama_pipeline.a` | 全景仓库的 `build/` | 链接到主程序，提供 `PanoramaPipeline` 类 |
| `libnpu_detect_core.a` | NPU 仓库的 `build/` | 链接到主程序，提供 `NpuPool` / `FrameSlot` 类 |

两个静态库被**直接链接**进 `panorama_npu_live` 可执行文件（不是动态加载）——这意味着：
- ✅ 部署简单（单文件 + 共享系统库）
- ⚠️ 上游 ABI 变更需要重新编译本项目
- ✅ 没有版本不匹配风险

## 🆘 常见依赖问题 / Common Dependency Issues

### Q: 编译时找不到 `panorama_pipeline.h`

```
fatal error: panorama_pipeline.h: No such file or directory
```

**原因**：`PANORAMA_ROOT` 指向的目录没有 `include/panorama_pipeline.h`，或指向了错误目录。

**解决**：

```bash
# 验证上游 include 目录存在
ls $PANORAMA_ROOT/include/panorama_pipeline.h
# 确认是源码根目录（含 Makefile / build/）
ls $PANORAMA_ROOT/Makefile
```

### Q: 链接时 undefined reference to `PanoramaPipeline::acquire`

**原因**：`libpanorama_pipeline.a` 没生成或路径错。

**解决**：

```bash
ls $PANORAMA_ROOT/build/libpanorama_pipeline.a
# 不存在？先构建：
make -C $PANORAMA_DIR all
```

### Q: 静态库 ABI 不匹配

```
multiple definition of `kBgrWidth` ...
```

**原因**：两个上游仓库都定义了同名常量（因为我们用 `kBgrWidth` 等是上游公开常量），用 `static` 限定即可避免——但若两个静态库版本不匹配，可能有冲突。

**解决**：用方案 B `fetch_deps.sh` 拉取**同版本**（v1.0.0）的两个上游，ABI 完全匹配。

## 🎯 集成模式选择建议

| 场景 | 推荐 |
|---|---|
| 首次部署 | **B**（fetch_deps.sh 一键搞定）|
| 嵌入式产品固化 | **B**（tag 固定 = 行为固定）|
| 调试上游 | **A**（指向本地开发版）|
| CI 自动构建 | **B**（CI 里加 `./fetch_deps.sh && cmake ...`）|
| 学习研究 | **A**（方便修改上游看效果）|

---

**上一页**：[3. 软件环境](Software-Setup) | **下一页**：[5. 架构详解](Architecture-Deep-Dive)
