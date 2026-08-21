# 6. 性能调优 / Performance Tuning

> **目标**：理解瓶颈在哪、怎么压榨 RK3588 的性能
> **数据来源**：RK3588 开发板实测（300/1000 帧回归）

---

## 📊 实测基准 / Measured Baseline

### 帧率 / Frame Rate

| 输入帧率 | 输出帧率 | 稳定性 | 备注 |
|---|---|---|---|
| 30 FPS | **29.96~30.03 FPS** | ✅ 稳定 | 标准模式 |
| 60 FPS | **~50 FPS** | ✅ 良好 | 每帧处理时间约 20ms |
| 120 FPS | **~110 FPS** | ✅ 良好 | 每帧处理时间约 9ms |

### 单帧耗时分解 / Per-Frame Latency Breakdown

| 阶段 | 耗时 | 占比 | 硬件 |
|---|---|---|---|
| RGA 主体拷贝 | **~1.728 ms** | 46% | RGA 2D 引擎 |
| GPU 接缝融合 | **~0.970 ms** | 26% | Mali GPU |
| BGR 格式转换 | **~1.075 ms** | 28% | RGA 2D 引擎 |
| **合计** | **~3.773 ms** | 100% | — |

> **解读**：单帧全景合成只要 **3.8ms**，远低于 30 FPS 的 33ms 帧预算。瓶颈**不在合成器**，而在上游（采集+解码+warp）。

### 确定性验证 / Determinism

1000 帧静态输入（摄像头盖住）的接缝区域像素哈希：

```
b2ae3d8cc078cd25   ← 1000 帧全部一致
```

**意义**：管线无竞态、无随机性——同样的输入必出同样的输出。这对嵌入式部署（确定性、可测试性）至关重要。

---

## 🔍 瓶颈分析 / Bottleneck Analysis

### 30 FPS 模式的真实瓶颈

```text
每帧 33.3ms 预算分配：
┌────────────────────────────────────────────┐
│ V4L2 采集等待（摄像头帧率决定）~33ms        │ ← 最大头
│ MPP 解码        ~2-4ms                      │
│ GPU warp        ~1-2ms                      │
│ RGA 合成        ~3.8ms                      │
└────────────────────────────────────────────┘
```

**结论**：30 FPS 下管线各阶段都远低于帧预算，输出帧率 ≈ 输入帧率（29.96~30.03）。

### 60 FPS 模式为什么是 ~50 而不是 60？

60 FPS 时每帧预算 16.7ms，而整条链路（采集→解码→warp→合成）串行耗时约 20ms，所以稳定在 ~50 FPS。**瓶颈在链路的串行深度**，不是某个单点。

### 120 FPS 为什么能到 ~110？

120 FPS 时摄像头输出帧率更高，但每帧处理时间约 9ms（低于 120 FPS 的 8.3ms 预算一点），所以稳定在 ~110 FPS。**接近理论极限**——链路已经非常高效。

---

## 🛠️ 调优手段 / Tuning Knobs

### 1. 接缝宽度调优 / Seam Width

```cpp
// panorama_composer.h
kSeams: 36 / 36 / 34 像素
```

| 接缝宽度 | 效果 | 性能 |
|---|---|---|
| 更宽（如 64px） | 融合更平滑，但 GPU 负载翻倍 | GPU 耗时 ~+1ms |
| 更窄（如 16px） | 融合稍生硬，可能看到接缝线 | GPU 耗时 ~-0.5ms |
| **当前 34~36px** | **平滑度与性能的最佳平衡** | 0.970ms |

**调优建议**：先用当前值跑通，若发现接缝可见，逐步加宽（40→48→56）直到视觉可接受。

### 2. RGA 操作合并 / RGA Op Batching

当前 3 次 RGA 调用（主体拷贝 + 转换 + 裁剪）可合并为更少的 RGA 任务：

```text
当前：copy_body → convert → crop   （3 次 RGA 任务）
优化：copy_body+convert 合并        （2 次 RGA 任务）
```

合并能省 1 次 RGA 任务调度开销（~0.1~0.2ms），但需要 RGA 支持组合操作（im2d 的 `improcess` 支持）。

### 3. GPU kernel 优化 / Kernel Optimization

- **float4 向量化**：map_x/map_y 采样用 float4 一次读 4 个像素
- **本地内存缓存**：相邻像素的映射表访问有空间局部性，用 `__local` 缓存
- **双 kernel 合并**：Y/UV kernel 合并为一个（减少一次 kernel launch）

### 4. 输出池大小 / Output Pool Size

```cpp
kBgrSlots = 6   // BGR 输出池
```

| 下游场景 | 建议 |
|---|---|
| 同步消费（显示） | 6 槽足够 |
| 异步消费（NPU 推理） | 6 槽足够（NPU 每帧 ~95ms，6 槽可缓冲 ~200ms） |
| 极慢下游（编码+上传） | 考虑 8 槽（需改代码） |

### 5. CPU 亲和性 / CPU Affinity

RK3588 是 4×A76 + 4×A55。建议：

```bash
# 把显示/编码线程绑到大核
taskset -c 0-3 ./build/panorama_display assets/open_chain_v1
```

Producer 线程和主线程默认由内核调度，通常不需要手动绑核——除非看到 A55 小核负载过高。

---

## 📈 监控方法 / Monitoring

### CPU/内存

```bash
# 运行中另一个终端
top -H          # 看各线程 CPU 占用（H 显示线程）
free -h         # 内存
```

### GPU 负载

```bash
cat /sys/class/misc/mali0/device/utilization   # Mali GPU 利用率（0~100）
cat /sys/class/devfreq/fb000000.gpu/cur_freq    # GPU 当前频率
```

### RGA 负载（间接）

RGA 无独立负载统计，可通过统计接口：

```cpp
PanoramaPipelineStats stats = pipeline.stats();
printf("rga_body: %.3f ms\n", stats.rga_body_average_ms);
printf("gpu_seam: %.3f ms\n", stats.gpu_seam_average_ms);
printf("bgr_convert: %.3f ms\n", stats.bgr_convert_average_ms);
```

### 帧率验证

```bash
# 输出槽租赁测试：验证 6 槽契约（acquire/release 正确性）
sudo ./build/panorama_output_lease_test
# 期望 passed=1
```

---

## 📊 资源占用（30 FPS 输入实测）/ Resource Usage (30 FPS input, measured)

| 指标 | 数值 | 条件 |
|---|---|---|
| CPU 占用 | ~24.7–24.8% | 八核 SoC 口径 |
| GPU 占用 | ~11% | 1000 MHz |
| DDR 占用 | ~11–13% | 2112 MHz |
| 系统内存 | ~33%（实时进程 RSS ~167 MiB） | 4 路输入 |

> 数据采集于 RK3588 开发板，四路 USB 摄像头，预热后持续采样（见仓库 README「性能数据」）。

**建议**：无特殊需求用 30 FPS（链路余量充足、稳定）；60/120 FPS 需更高帧率摄像头输入，功耗与散热随之上升。

---

## 🎯 调优目标参考 / Tuning Targets

| 目标 | 手段 | 预期 |
|---|---|---|
| 输出帧率 = 输入帧率 | 默认配置 | 已达成（30 FPS 下 29.96~30.03） |
| 60 FPS → 稳定 60 | 合并 RGA 操作 + GPU kernel 向量化 | 可尝试（预计 +10~15%） |
| 接缝更平滑 | 加宽接缝 36→48px | 视觉提升，GPU +0.5ms |
| 确定性验证 | 1000 帧哈希 | 已达成（b2ae3d8cc078cd25） |

---

**上一页**：[5. 架构详解](Architecture-Deep-Dive) | **下一页**：[7. 常见问题](FAQ-and-Troubleshooting)