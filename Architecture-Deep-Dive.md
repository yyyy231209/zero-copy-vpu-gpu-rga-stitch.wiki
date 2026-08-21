# 5. 架构详解 / Architecture Deep-Dive

> **目标**：理解零拷贝管线的每个环节、线程模型、状态机与 DMA-BUF 生命周期
> **适合**：想改代码、想集成到自己项目、想面试时讲清楚原理的工程师

---

## 🔗 全链路数据流 / End-to-End Data Flow

```text
┌─────────────────────────────────────────────────────────────────┐
│ 摄像头 ×4                                                       │
│  USB 摄像头 (1280×720 MJPG@30)                                  │
└──────┬──────────────────────────────────────────────────────────┘
       │ V4L2 驱动（内核态）
       │ DMA-BUF 采集（mmap 映射，零拷贝）
       ▼
┌──────────────────────┐
│ v4l2_streaming       │  ← 采集线程：dequeue 帧，只拿 fd 不碰像素
└──────┬───────────────┘
       │ MJPG 压缩帧 (DMA-BUF fd)
       ▼
┌──────────────────────┐
│ MPP 硬解码           │  ← VPU：MJPG → NV12（YUV420 半平面）
└──────┬───────────────┘
       │ NV12 (DMA-BUF fd)
       ▼
┌──────────────────────┐
│ GpuWarpRoi           │  ← Mali GPU OpenCL
│ clImportMemoryARM    │  ← 导入 DMA-BUF 为 cl_mem（零拷贝关键）
│ map_x/map_y 查表     │  ← 每个输出像素查表采样输入
└──────┬───────────────┘
       │ 4 路 warped NV12 (DMA-BUF)
       ▼
┌──────────────────────┐
│ FrameSynchronizer    │  ← 四路帧按时间戳配对（spread < 40ms）
└──────┬───────────────┘
       │ 4 路时间对齐帧组
       ▼
┌──────────────────────┐
│ PanoramaComposer     │
│ ① RGA 主体拷贝       │  ← 95.7% 区域：RGA 2D 硬件加速
│ ② GPU 窄缝融合       │  ← 3 条 34~36px 接缝：OpenCL 权重混合
│ ③ NV12→BGR 转换      │  ← RGA 格式转换 + 裁剪
└──────┬───────────────┘
       │ BGR888 (2248×330, stride 2256)
       ▼
┌──────────────────────┐
│ BGR 6 槽输出池       │  ← 租赁式：acquire()/release()
└──────┬───────────────┘
       │ PanoramaFrameRef (dma_fd + release callback)
       ▼
    下游（显示 / 编码 / NPU 推理）
```

**全链路零拷贝**：从 V4L2 采集到 BGR 输出，**图像像素数据没有一次 CPU memcpy**。CPU 只做控制流（出队、调度、状态管理）。

---

## 🧵 线程模型 / Thread Model

```text
┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐
│ Producer 0 │  │ Producer 1 │  │ Producer 2 │  │ Producer 3 │
│ (cam A)    │  │ (cam B)    │  │ (cam C)    │  │ (cam D)    │
│            │  │            │  │            │  │            │
│ V4L2 采集  │  │ V4L2 采集  │  │ V4L2 采集  │  │ V4L2 采集  │
│ MPP 解码   │  │ MPP 解码   │  │ MPP 解码   │  │ MPP 解码   │
│ GPU warp   │  │ GPU warp   │  │ GPU warp   │  │ GPU warp   │
│ 3 槽缓冲   │  │ 3 槽缓冲   │  │ 3 槽缓冲   │  │ 3 槽缓冲   │
└─────┬──────┘  └─────┬──────┘  └─────┬──────┘  └─────┬──────┘
      └───────────────┴──────┬───────┴───────────────┘
                             ▼
                  ┌──────────────────────┐
                  │ FrameSynchronizer    │  ← 主线程调用
                  │ 4 路时间戳配对       │
                  └──────────┬───────────┘
                             ▼
                  ┌──────────────────────┐
                  │ PanoramaComposer     │  ← 主线程调用（同步）
                  │ RGA 拷贝 + GPU 接缝  │
                  └──────────┬───────────┘
                             ▼
                  ┌──────────────────────┐
                  │ BGR 6 槽输出池       │  ← 下游异步消费
                  └──────────────────────┘
```

### 线程职责 / Thread Responsibilities

| 线程 | 数量 | 职责 |
|---|---|---|
| Producer worker | 4 | 每路相机一个：采集→解码→warp 循环 |
| 主线程 | 1 | 同步器配对 + 合成器拼接 + 输出池管理 |
| 下游（可选） | 任意 | 消费 BGR 输出（显示/编码/NPU） |

---

## 🗂️ 缓冲池与状态机 / Buffer Pools & State Machines

### WarpProducer 3 槽池 / Warp Producer Pool (kSlotCount=3)

```text
FREE → WRITING → READY → READING → FREE
         ↑                  │
         └──────────────────┘
```

| 状态 | 含义 |
|---|---|
| FREE | 槽位空闲，可被 Producer 写入 |
| WRITING | Producer 正在写入（采集+解码+warp） |
| READY | 新帧就绪，等待同步器读取 |
| READING | 同步器正在读取（下游持有中） |

**为什么 3 槽？** 1 个在写、1 个在读、1 个缓冲。帧率 30 FPS 时每帧处理 ~33ms，3 槽足以流水。

### 全景输出池 / Panorama Output Pool (kBgrSlots=6)

```text
FREE → LEASED → FREE
```

| 状态 | 含义 |
|---|---|
| FREE | 槽位空闲 |
| LEASED | 下游持有（acquire() 后未 release()） |

**为什么 6 槽？** 下游（如 NPU 推理）可能持有多个帧异步处理。6 槽保证主线程不会因下游慢而阻塞。

### 输出槽租赁契约 / Lease Contract

```cpp
// 下游典型用法
PanoramaFrameRef frame;
if (pipeline.acquire(&frame, timeout_ms)) {
    // ① 使用 frame.dma_fd() / frame.data() / frame.width() ...
    // ② 两种归还方式：
    //    a) 同步：frame.release()                      —— 立即归还
    //    b) 异步：把 release_callback/context 转给下游 —— 下游处理完再归还
    downstream.submit(frame.dma_fd(),
                      frame.release_callback(),
                      frame.release_context());
    frame.detach();  // 调用方放弃所有权，下游接管
}
```

**关键规则**：
1. `acquire()` 返回 true 必须 `release()`，否则槽位泄漏（6 次后阻塞）
2. 异步下游必须调用 `release_callback` 归还（在任意线程安全）
3. `read()` 是兼容接口，内部持有一个 lease，下次 `read()` 前内容有效

---

## 🧠 GPU Warp 详解 / GPU Warp Deep-Dive

### 为什么用 GPU 做 warp？

标定映射表是**逐像素不同的**采样坐标（map_x/map_y），这是典型的**并行逐像素操作**：

| 方案 | 性能 | 原因 |
|---|---|---|
| CPU 循环 | ~100ms/帧（不可接受） | 2248×330×4 路 = 296 万次采样/帧 |
| GPU OpenCL | ~1ms/帧 | Mali GPU 并行处理所有像素 |

### clImportMemoryARM 零拷贝导入

```cpp
// 伪代码：DMA-BUF 直接变 OpenCL 内存对象
cl_mem cl_buf = clImportMemoryARM(
    context,
    CL_MEM_READ_ONLY,
    nullptr,                    // 不用 cl_mem_properties
    dma_buf_fd,                 // ← DMA-BUF 文件描述符
    source_size,
    &err
);
// 之后 kernel 直接读写这个 cl_buf，像素从未经过 CPU
```

**对比传统做法**：

```text
传统：DMA-BUF → mmap → CPU memcpy → clCreateBuffer → GPU 读（3 次拷贝）
本项目：DMA-BUF → clImportMemoryARM → GPU 直接读（0 次拷贝）
```

### Y/UV 双 kernel

NV12 是 Y 平面 + 交错 UV 平面。warp 拆成两个 kernel：

```text
Y kernel：  查 map_x/map_y → 采样 Y 平面 → 写输出 Y
UV kernel： 查 map_x/map_y → 采样 UV 平面 → 写输出 UV
```

分开处理因为 Y 和 UV 的 stride/采样坐标换算不同（UV 是半分辨率）。

---

## 🎨 RGA + GPU 混合拼接 / Hybrid Compositing

### 为什么主体用 RGA、接缝用 GPU？

| 区域 | 操作 | 硬件 | 占比 | 耗时 |
|---|---|---|---|---|
| **主体**（非重叠区） | 直接拷贝 | RGA（2D 加速器） | 95.7% | ~1.728 ms |
| **接缝**（3 条重叠区） | 权重融合 | Mali GPU | 4.3% | ~0.970 ms |
| **格式转换** | NV12→BGR + 裁剪 | RGA | — | ~1.075 ms |

**原因**：
- RGA 是**专用 2D 引擎**，拷贝/转换极快且不占 GPU/CPU
- 接缝需要**逐像素加权混合**（`out = left×w + right×(1-w)`），RGA 不支持这种 blend
- GPU 只处理 3 条 34~36px 窄条 → GPU 负载极小 → 30 FPS 轻松

### 接缝参数

```cpp
kSeams: 3 条接缝，宽度 36/36/34 像素
seams_x: [754, 1156, 1711]   // 接缝在全景画布上的 x 坐标
```

---

## 🏷️ 常量参考 / Constants Reference

```cpp
// 输出（对外契约）
kBgrWidth   = 2248
kBgrHeight  = 330
kBgrStride  = 2256    // 对齐 16，比宽度多 8 像素 padding

// 内部全景（NV12）
kPanoWidth  = 2390
kPanoHeight = 720
kPanoStride = 2432    // 对齐 16

// 裁剪
kCropX = 84, kCropY = 198, kCropW = 2248, kCropH = 330

// 缓冲池
kOutputSlots = 3      // WarpProducer 每路（FREE→WRITING→READY→READING）
kPanoSlots   = 3      // 全景 NV12 中间池（轮转，防止读写冲突）
kBgrSlots    = 6      // 全景输出（租赁式）

// 同步
kMaxSpreadNs = 40ms   // 四路时间戳最大离散
```

---

## 🔄 生命周期 / Lifecycle

```text
PanoramaPipeline::init(assets_dir)
    │ 加载 4 路映射表 + 接缝权重
    │ 创建 4 个 WarpProducer（每个 3 槽）
    │ 创建 BGR 6 槽输出池
    ▼
PanoramaPipeline::start()
    │ 启动 4 个 Producer 线程
    ▼
主循环:
    acquire(&frame) → 下游消费 → release()
    ▼
PanoramaPipeline::stop()
    │ 停止 Producer 线程
    ▼
PanoramaPipeline::close()
    │ 释放所有 DMA-BUF
    ▼
析构（自动 stop + close）
```

**注意**：`init()` 后未 `start()` 前，Producer 不运行；`stop()` 后不能 `acquire()`，但可以重新 `start()`。

---

**上一页**：[4. 标定指南](Calibration-Guide) | **下一页**：[6. 性能调优](Performance-Tuning)