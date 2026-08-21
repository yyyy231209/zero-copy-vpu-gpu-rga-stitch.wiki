# 8. API 参考 / API Reference

> **目标**：`PanoramaPipeline` 完整接口参考，集成到自己项目时用
> **源码**：`include/panorama_pipeline.h`

---

## 📦 核心类 / Core Classes

```cpp
#include "panorama_pipeline.h"
```

| 类/结构 | 作用 |
|---|---|
| `PanoramaPipeline` | 全景管线主类（init/start/acquire/read/stop/close） |
| `PanoramaFrameRef` | 租赁式帧引用（RAII，移动语义） |
| `PanoramaFrame` | 兼容式帧结构（plain struct） |
| `PanoramaPipelineStats` | 运行统计（帧数/耗时/错误） |
| `PanoramaReleaseCallback` | 帧释放回调（异步下游用） |

---

## 🏗️ PanoramaPipeline

### 生命周期 / Lifecycle

```cpp
class PanoramaPipeline {
public:
    PanoramaPipeline();          // 构造（不分配资源）
    ~PanoramaPipeline();         // 析构（自动 stop + close）

    bool init(const std::string &assets_directory);  // 加载资产 + 分配缓冲
    bool start();                // 启动 4 路 Producer 线程
    void stop();                 // 停止 Producer 线程
    void close();                // 释放全部 DMA-BUF 资源
    bool fatal() const;          // 是否进入致命错误状态
};
```

### 帧获取 / Frame Acquisition

```cpp
// 租赁式（推荐）：下游获得帧的独占使用权
bool acquire(PanoramaFrameRef *frame, int timeout_ms = 1000);

// 兼容式：返回的 buffer 内容在下一次 read() 前有效
bool read(PanoramaFrame *frame, int timeout_ms = 1000);
```

**两者区别**：

| | `acquire()` | `read()` |
|---|---|---|
| 返回类型 | `PanoramaFrameRef`（RAII） | `PanoramaFrame`（plain） |
| 内容有效期 | 直到 `release()` 或转移给下游 | 直到下一次 `read()` |
| 异步下游 | ✅ 支持（转移 callback） | ❌ 不支持 |
| 槽位管理 | 6 槽池，显式 release | 内部持 1 个 lease，自动管理 |
| 适用 | 生产（接 NPU/编码器） | 快速原型/调试 |

### 统计 / Statistics

```cpp
PanoramaPipelineStats stats() const;   // 返回累计统计快照
```

---

## 📄 PanoramaFrameRef（租赁式引用）

```cpp
class PanoramaFrameRef {
public:
    PanoramaFrameRef();                        // 空引用
    ~PanoramaFrameRef();                       // 自动 release（若仍持有）
    PanoramaFrameRef(PanoramaFrameRef &&other); // 移动构造
    PanoramaFrameRef &operator=(PanoramaFrameRef &&other);

    // 不可拷贝（独占语义）
    PanoramaFrameRef(const PanoramaFrameRef &) = delete;

    // 状态
    bool valid() const;                        // 是否持有有效帧
    void release() noexcept;                   // 主动归还
    void detach() noexcept;                    // 放弃所有权（转给下游）

    // 帧数据
    int dma_fd() const;                        // DMA-BUF 文件描述符
    void *data() const;                        // CPU 映射地址（mmap）
    std::size_t bytes() const;                 // 字节数
    int width() const;                         // 2248
    int height() const;                        // 330
    int stride() const;                        // 2256（像素）
    uint64_t sequence() const;                 // 帧序号
    uint64_t timestamp_ns() const;             // 时间戳（组内最大）
    uint64_t camera_spread_ns() const;         // 四路时间戳离散度

    // 异步下游转移
    PanoramaReleaseCallback release_callback() const;
    void *release_context() const;
};
```

### 典型用法 / Typical Usage

```cpp
// ① 同步消费（显示/编码）
PanoramaFrameRef frame;
if (pipeline.acquire(&frame)) {
    // 使用 frame.dma_fd() 或 frame.data()
    cv::Mat view(frame.height(), frame.width(), CV_8UC3,
                 frame.data(), frame.stride() * 3);
    // ... 处理 ...
    frame.release();   // 必须！否则槽位泄漏
}

// ② 异步消费（转给 NPU/编码器）
PanoramaFrameRef frame;
if (pipeline.acquire(&frame)) {
    // 把 release callback 转给下游
    downstream.submit(frame.dma_fd(),
                      frame.release_callback(),   // 下游处理完调用
                      frame.release_context());
    frame.detach();   // 本对象放弃所有权，不触发 release
}

// ③ 兼容式（快速原型）
PanoramaFrame f;
if (pipeline.read(&f)) {
    // 使用 f.data / f.width / ...
    // 不需要手动 release；下一次 read() 前内容有效
}
```

---

## 📄 PanoramaFrame（兼容式结构）

```cpp
struct PanoramaFrame {
    int dma_fd = -1;
    void *data = nullptr;
    int width = 0;
    int height = 0;
    int stride = 0;
    uint64_t sequence = 0;
    uint64_t timestamp_ns = 0;
    uint64_t camera_spread_ns = 0;
};
```

**注意**：`read()` 返回的 `PanoramaFrame::data` 指向内部缓冲，**内容在下一次 `read()` 前有效**。若需长期持有，用 `acquire()` 代替。

---

## 📊 PanoramaPipelineStats

```cpp
struct PanoramaPipelineStats {
    uint64_t frames = 0;                    // 成功产出的全景帧数
    uint64_t timeouts = 0;                  // acquire/read 超时次数
    uint64_t errors = 0;                    // 内部错误次数
    uint64_t output_wait_timeouts = 0;      // 输出池等待超时
    uint64_t invalid_output_releases = 0;   // 非法 release 次数
    uint64_t outstanding_output_leases = 0; // 当前未归还的 lease 数
    uint64_t sync_rejected_old_frames = 0;  // 同步器拒绝的旧帧数
    double rga_body_average_ms = 0.0;       // RGA 主体拷贝平均耗时
    double gpu_seam_average_ms = 0.0;       // GPU 接缝融合平均耗时
    double bgr_convert_average_ms = 0.0;    // BGR 转换平均耗时
};
```

### 健康检查 / Health Check

```cpp
PanoramaPipelineStats s = pipeline.stats();

// ① 槽位不泄漏
assert(s.outstanding_output_leases == 0);   // 全部归还

// ② 同步健康
assert(s.sync_rejected_old_frames * 100 < s.frames);  // 丢帧 < 1%

// ③ 各阶段耗时在预期范围
assert(s.rga_body_average_ms < 5.0);        // ~1.728ms 正常
assert(s.gpu_seam_average_ms < 3.0);        // ~0.970ms 正常
assert(s.bgr_convert_average_ms < 3.0);     // ~1.075ms 正常
```

---

## 📐 输出契约 / Output Contract

| 项 | 值 |
|---|---|
| 像素格式 | **BGR888**（3 字节/像素，BGR 通道顺序） |
| 宽 × 高 | **2248 × 330** |
| stride | **2256 像素**（对齐 16，尾部 8 像素 padding 无效） |
| 字节数 | **2256 × 330 × 3 = 2,233,440** |
| 数据后端 | DMA-BUF（`dma_fd`）+ mmap 映射（`data`） |
| 来源 | 内部 NV12 全景（2390×720, stride 2432）裁剪 `(84,198,2248,330)` |

**下游必须遵守**：
1. 只读宽度内的像素（2248），stride 尾部 8 像素是 padding
2. `data()` 是 mmap 映射，CPU 读写前确保 DMA 同步完成（本项目内部已同步）
3. 传给 GPU/NPU 时用 `dma_fd()`（零拷贝），不要用 `data()` 做 memcpy

---

## 🔌 集成示例 / Integration Examples

### 完整最小示例 / Minimal Example

```cpp
#include "panorama_pipeline.h"
#include <cstdio>

int main() {
    PanoramaPipeline pipeline;
    if (!pipeline.init("assets/open_chain_v1")) {
        fprintf(stderr, "init failed\n");
        return 1;
    }
    if (!pipeline.start()) {
        fprintf(stderr, "start failed\n");
        return 1;
    }

    PanoramaFrameRef frame;
    for (int i = 0; i < 300; ++i) {
        if (pipeline.acquire(&frame, 1000)) {
            printf("frame %llu: %dx%d stride=%d fd=%d\n",
                   (unsigned long long)frame.sequence(),
                   frame.width(), frame.height(),
                   frame.stride(), frame.dma_fd());
            frame.release();
        } else {
            fprintf(stderr, "acquire timeout\n");
            break;
        }
    }

    pipeline.stop();
    pipeline.close();
    return 0;
}
```

### 接 NPU 推理（异步下游）/ Feeding NPU Inference

```cpp
// 完整示例见配套项目 zero-copy-tri-core-npu-inference 的 INTEGRATION.md
// 核心模式：
PanoramaFrameRef frame;
if (pipeline.acquire(&frame)) {
    npu.submit_external(
        frame.dma_fd(),          // DMA-BUF 直接给 NPU（零拷贝）
        2248, 330, 2256,         // 几何信息
        frame.sequence(), frame.timestamp_ns(),
        frame.release_callback(), // NPU 用完回调归还
        frame.release_context()
    );
    frame.detach();               // 所有权转移给 NPU
}
```

---

**上一页**：[7. 常见问题](FAQ-and-Troubleshooting) | **回首页**：[Home](Home)