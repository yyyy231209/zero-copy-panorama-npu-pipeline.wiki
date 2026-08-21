# 6. 性能调优 / Performance Tuning

> **目标**：理解推流链路的瓶颈与调优手段
> **数据来源**：上游模块实测 + 本项目设计目标

---

## 📊 推流链路目标 / Pipeline Targets

| 项 | 设计值 | 实测 |
|---|---|---|
| 全景输入帧率 | 25 FPS | 25 FPS（USB 摄像头）|
| 全景输出帧率 | ≈ 23.6~25 FPS | 23.6~25 FPS（板端业务）|
| 编码尺寸 | 2256×336 | 2256×336 |
| 编码码率 | 4 Mbps CBR | 3.75~4.25 Mbps（实测）|
| GOP | 50 帧 | 50 帧 |
| TCP 客户端数 | 上限 4 | 4（满载测试）|
| 每客户端队列 | 4 帧 | 4（满则丢帧）|
| UDP 状态 | 每 10 帧刷新 | 每 10 帧 |

> **说明**：本项目是**串联层**——全景编码、推流、状态广播是本项目做的；推理性能由上游 NPU 模块决定（30.82 FPS Packed）。

## 🔍 瓶颈分析 / Bottleneck Analysis

按数据流从上游到下游逐段分析：

```
┌─────────────────────────────┬──────────┬──────────┐
│ 阶段                         │ 硬件     │ 耗时      │
├─────────────────────────────┼──────────┼──────────┤
│ 全景拼接（上游）              │ GPU+RGA  │ ~3.8ms   │
│ 集成 acquire→submit          │ CPU      │ <1ms     │
│ NPU 推理 + 后处理（上游）    │ 3 核 NPU │ ~95ms   │
│ RGA 裁剪 + MPP 编码（集成） │ RGA+MPP  │ ~3-5ms  │
│ TCP 推流                     │ 内核     │ <1ms/帧  │
│ UDP 状态广播                 │ 内核     │ <1ms/帧  │
├─────────────────────────────┼──────────┼──────────┤
│ 单帧总耗时                    │          │ ~100ms   │
│ 理论上限                      │          │ ~10 FPS  │
│ 实际输出（3 核 NPU 并行）     │          │ 30.82 FPS│
└─────────────────────────────┴──────────┴──────────┘
```

**结论**：NPU 推理（~95ms/帧）是**绝对大头**。三核并行让 3 个 Worker 同时跑不同帧 → 实际输出约 30 FPS。

**本项目编码阶段**（~3-5ms/帧）不是瓶颈——但有调优空间。

## 🛠️ 调优手段 / Tuning Knobs

### 1. 输出插件选择

| 场景 | 推荐 | 说明 |
|---|---|---|
| 实时性 + 多客户端 | `tcp_h264`（默认）| 4 Mbps CBR，4 客户端，~3-5ms 编码延迟 |
| 纯基准测试 | `null` | 0 编码开销，只测全景→NPU 链路 |
| 自定义后处理 | 写自己的 sink（`rtsp` / `file` / `shared_mem`）| 见 [9. 插件开发](Plugin-Development) |

### 2. tcp_h264 配置调优

通过命令行参数调整：

```bash
./build/panorama_npu_live ... tcp_h264 "tcp_port=5000,fps=15,bps=2000000,crop_x=0,crop_y=280,crop_w=2248,crop_h=330,udp_stats_port=5003" 6
```

| 参数 | 默认 | 调优建议 |
|---|---|---|
| `fps` | 25 | 网络差时降到 15；CPU 紧张时降到 10 |
| `bps` | 4000000 | WiFi 改 2 Mbps；有线 LAN 4~6 Mbps；多客户端 ≤ 4 Mbps 总 |
| `crop_x/y/w/h` | 0/280/2248/330 | 视全景有效区调整 |
| `udp_stats_port` | 5003 | 不要 0 关闭（PC 客户端依赖）|

### 3. TCP 推流客户端数

`TcpStreamer` 硬编码最多 4 个并发客户端（`kMaxClients = 4`）。修改 `src/sinks/tcp_h264_sink.cpp` 常量并重新编译——通常**不建议超过 4**（4 Mbps 码率下更多客户端会因队列满而丢帧）。

### 4. 每客户端队列深度

`kQueueDepth = 4`：慢客户端超过 4 帧未消费则丢帧。改小 → 更快丢帧（更省内存）；改大 → 容忍更慢的客户端。

### 5. 代码路径调优

| 优化点 | 影响 | 难度 |
|---|---|---|
| 把 `kMaxClients` 调到 8 | 推更多客户端会触发主板网络栈瓶颈 | 低（改常量）|
| 关闭 UDP 状态广播（`udp_stats_port=0`）| 节省一点 CPU | 极低 |
| 改用硬件编码 ROI（感兴趣区域编码）| 全景 99% 是背景，可大幅降码率 | 中（需改 MPP 配置）|
| 用 GStreamer / FFmpeg 替代自定义 tcp_h264_sink | 更成熟、生态更好 | 中（重写插件）|
| 改用 DMA-BUF → OpenGL 直接渲染（PC 端）| 进一步降延迟 | 高（要 Qt 客户端）|

### 6. NPU 推理侧的调优

不在本项目范围内，但可参考上游 NPU 仓库的 Performance-Tuning 页：
- Worker 数量：3 vs 6
- 模型量化：INT8 / FP16 / INT8+SRAM
- 输入分辨率：1024×1024 是固定（针对 PackedStrips 设计）

### 7. 上游全景侧调优

不在本项目范围内，可参考上游全景仓库的 Performance-Tuning 页：
- 摄像头帧率：25/60/120
- 拼接 RGA vs GPU 比例
- 接缝宽度（影响 GPU seam 耗时）

## 📈 监控方法 / Monitoring

### 网络带宽

```bash
# 板端：看 TCP 实际速率
iftop -i eth0 -f "port 5000"
# 期望：~4 Mbps（如果客户端在拉流）
```

### CPU / 内存

```bash
top -H                  # 线程级 CPU：会看到 accept / send / producer / consumer / 3 NPU worker
free -h                 # 内存（预计 300-500MB）
cat /proc/<pid>/status | grep VmRSS
```

### 板端 NPU 负载

```bash
# NPU 频率 + 占用（需要 NPU 驱动支持）
cat /sys/class/devfreq/fdab0000.npu/cur_freq
```

### 推流统计（PC 端）

- **板端 UDP 5003 文本**：`FPS=23.7, detected=0`
- **PC 端 ffplay**：可看 `Stats` 窗口的实时接收帧率
- **ffprobe**：
  ```bash
  ffprobe -v error -f h264 -show_entries \
    stream=codec_name,profile,width,height,r_frame_rate,avg_frame_rate \
    -of default=noprint_wrappers=1 tcp://<板端IP>:5000
  # 应显示 2256x336 @ 25 FPS
  ```

## ⚖️ 性能 vs 资源 / Performance vs Resources

| 模式 | 推流吞吐 | CPU | 内存 | 场景 |
|---|---|---|---|---|
| `null` sink | 30.82 FPS | 低 | 300MB | 基准测试、调试 |
| `tcp_h264` (4 Mbps) | ≈ 25 FPS | 中 | 350MB | 标准部署 |
| `tcp_h264` (2 Mbps) | ≈ 25 FPS | 中 | 350MB | WiFi/弱网 |
| `tcp_h264` + 4 客户端 | ≈ 25 FPS | 中 | 400MB | 监控室多屏 |

## 🎯 调优目标参考 / Tuning Targets

| 目标 | 手段 | 预期 |
|---|---|---|
| 推流 ≥ 25 FPS | 默认配置 | ✅ 已达成 |
| 推流 ≥ 30 FPS | 减少 crop 区域 + 降低 fps 到输入帧率 | 可尝试 |
| 延迟 < 100ms | GOP 减小（25 而非 50）+ 客户端 jitters 缓冲小 | 需测 |
| 4+ 客户端 | 改 kMaxClients 编译 + 检查网络 | 可尝试但谨慎 |

---

**上一页**：[5. 架构详解](Architecture-Deep-Dive) | **下一页**：[7. 常见问题](FAQ-and-Troubleshooting)
