# 7. 常见问题 / FAQ & Troubleshooting

> **目标**：把集成项目最常见的坑提前列出来
> **遇到这里没有的问题**：去仓库 Issues 提问

---

## 🧱 编译相关 / Build Issues

### Q: CMake 报 `Dependencies not found`

```
Dependencies not found.
Option A: pass -DPANORAMA_ROOT=<dir> -DNPU_ROOT=<dir>
Option B: run ./fetch_deps.sh to clone both repositories into deps/
```

**原因**：`PANORAMA_ROOT` 和 `NPU_ROOT` 都找不到（都不在 `deps/` 也不在 `../`）。

**解决**：
- 选 A：明确指定路径
  ```bash
  cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
    -DPANORAMA_ROOT=$HOME/zero-copy-vpu-gpu-rga-stitch \
    -DNPU_ROOT=$HOME/zero-copy-tri-core-npu-inference
  ```
- 选 B：运行 `./fetch_deps.sh`

### Q: 编译报 `panorama_pipeline.h: No such file`

**原因**：`PANORAMA_ROOT` 指向的目录没有 `include/panorama_pipeline.h`。

**解决**：
```bash
ls $PANORAMA_ROOT/include/panorama_pipeline.h
# 必须存在；不存在说明指错了目录
```

### Q: 链接报 `undefined reference to PanoramaPipeline::acquire`

**原因**：没找到 `libpanorama_pipeline.a`，或路径错。

**解决**：
```bash
ls $PANORAMA_ROOT/build/libpanorama_pipeline.a
# 不存在 → 先在全景仓库 make all
```

### Q: 编译报 C++20 错误（如 `expected ';' before '{' token`）

**原因**：本项目用 C++17，但代码里用了 C++20 特有语法（如 `obj = Type{};` aggregate assignment）。

**解决**：C++20 语法改为 C++17 兼容：
```cpp
// 错误
addr_{};
// 正确（C++17）
std::memset(&addr_, 0, sizeof(addr_));
```

### Q: 链接报 `multiple definition of kBgrWidth`

**原因**：上游两个仓库都定义了同名常量（因为 kBgrWidth 是上游公开常量），版本不一致。

**解决**：用 `fetch_deps.sh` 拉同版本（v1.0.0）的两个上游，ABI 完全匹配。

---

## ▶️ 运行相关 / Runtime Issues

### Q: 启动报 `pool start failed`

**排查**：
1. 检查模型路径正确
   ```bash
   ls /path/to/best.rknn
   ```
2. 检查 RKNN Runtime 可用
   ```bash
   ldconfig -p | grep rknnrt
   ```
3. 用 `gdb` 定位
   ```bash
   gdb --args ./build/panorama_npu_live models/best.rknn assets/open_chain_v1 null
   (gdb) run
   (gdb) bt
   ```

### Q: 启动报 `panorama init failed`

**排查**：
1. 检查全景资产目录正确
   ```bash
   ls $PANORAMA_ROOT/assets/open_chain_v1/
   # 必须有 32 文件（含 manifest.json）
   ```
2. 检查 RGA / Mali OpenCL 可用
   ```bash
   ls /dev/rga
   ls /usr/lib/aarch64-linux-gnu/libmali-x11/libOpenCL.so.1
   ```
3. 检查 V4L2 摄像头（全景模块自己读）
   ```bash
   ls /dev/video*
   v4l2-ctl --device=/dev/video0 --list-formats-ext | grep MJPG
   ```

### Q: 推流无画面（PC 端黑屏/解码失败）

**排查**：
1. **PC 端是否收到 SPS/PPS**：连接后前 1 秒看 ffplay 是否闪一下
2. **端口连通性**：
   ```bash
   # PC 端
   Test-NetConnection <板端IP> -Port 5000
   ```
3. **抓包看 SPS/PPS/IDR**：
   ```bash
   # 板端
   tcpdump -i any -X -s 0 port 5000 | head -200
   # 应看到 00 00 00 01 67 ...（SPS）和 00 00 00 01 68 ...（PPS）
   ```
4. **裁剪坐标错位**：`crop_x=0,crop_y=280,crop_w=2248,crop_h=330` 是否与上游全景的有效输出一致

### Q: 画面有接缝线（能看到 4 路相机的分界）

**原因**：全景模块的 RGA 拼接未正确处理重叠区。

**解决**：
1. 确认是上游全景的问题（`null` sink 模式运行，看 NPU 接收的 fd 对不对）
2. 检查全景资产 `assets/open_chain_v1/manifest.json` 的 `seams_x` 字段
3. 重新标定（属于上游全景问题）

### Q: UDP 5003 收不到 `FPS=xx.x`

**排查**：
1. **板端 UDP 实际发出**：抓包确认
   ```bash
   tcpdump -i any udp port 5003
   ```
2. **PC 端绑定**：
   ```powershell
   # Windows PowerShell
   $udp = New-Object System.Net.Sockets.UdpClient 5003
   $udp.Client.SetSocketOption("ReuseAddress", $true)
   $udp.EnableBroadcast = $true
   while ($true) { $data = $udp.ReceiveOne(); Write-Host $data }
   ```
3. **Windows 防火墙**允许 UDP 5003 入站
4. **共享网络/路由**：5GHz 家用 AP 经常隔离客户端，确认 PC 与板端同 LAN

### Q: 内存持续增长

**排查**：
1. `cat /proc/<pid>/status | grep VmRSS` 运行 10 分钟看是否线性增长
2. 用 valgrind 跑 `null` 模式看是否有泄漏
3. 检查下游 PC 客户端 release 回调是否真的被调用（本项目 `release_bridge` 是关键路径）

---

## 🔌 上游接入相关 / Upstream Integration

### Q: 上游全景是单缓冲输出，能接入吗？

**不能直接接入**。本项目异步处理中，上游若覆盖同一缓冲会破坏数据。

**解决**：
- 确认上游全景的输出池**至少 6 槽**（默认就是 6 槽）
- 全景必须处于正常 "全景→6 槽池" 运行模式（不能是单帧直接出）

### Q: 改了上游代码，重新构建后本项目需要重编译吗？

**如果只改上游的实现（.cpp）：只重链接（cmake 自动检测）—— 不需要重编译本项目。**
**如果改了上游的 ABI（.h 头文件）：必须重编译本项目。**

`fetch_deps.sh` 拉取 v1.0.0 tag → 不会自动更新上游。但 `make -C deps/panorama_pipeline` 会增量编译。

### Q: 三个项目的版本不匹配会出问题吗？

**会**。本项目 README 假设上游 v1.0.0 提供了 `PanoramaPipeline::acquire(PanoramaFrameRef*, int)` 接口。不同版本可能有 ABI 差异。

**用 `fetch_deps.sh` 固定 tag** 是最安全的——保证 ABI 一致。

---

## 🧪 测试相关 / Testing Issues

### Q: 单元测试有吗？

本项目是**串联层**，没有自己的单元测试。两个上游仓库各有 ctest：
- 全景：`ctest --test-dir build`（panorama_output_lease 测试）
- NPU：`ctest --test-dir build`（interface_contract / global_postprocess / packed_postprocess）

集成层的"测试"是**端到端验收**：
- 跑 `null` sink：验证全景→NPU 链路正常（无崩溃、无内存泄漏）
- 跑 `tcp_h264` sink + ffplay：验证推流正常

### Q: 能在 x86 PC 上编译吗？

**不能**。依赖 RK3588 的 MPP/RGA/Mali OpenCL/RKNN Runtime 硬件库。CI 提供交叉语法检查（验证代码正确性），但**实际运行必须在 RK3588 板**。

---

## 📞 提问模板 / Issue Template

```markdown
## 硬件环境
- 开发板型号：[如 Firefly RK3588 / Orange Pi 5]
- 摄像头：[型号 ×4 + USB Hub]
- 内存：[大小]
- 上游模块版本：[全景 v1.0.0 / NPU v1.0.0 / 自编译]

## 软件环境
- 系统：[Debian 11 / Ubuntu 22.04]
- MPP：[自编译 develop / 版本]
- RKNN Runtime：[版本]
- 代码版本：[commit SHA]

## 部署模式
- 方案 A（路径变量）/ B（fetch_deps.sh）

## 问题描述
[现象 + 复现步骤 + 期望 vs 实际]

## 日志
- 启动输出
- ffplay 错误
- 崩溃栈（gdb bt）

## 已尝试
[已做的排查]
```

---

**上一页**：[6. 性能调优](Performance-Tuning) | **下一页**：[8. API 参考](API-Reference)
