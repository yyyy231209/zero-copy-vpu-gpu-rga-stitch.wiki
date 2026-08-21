# RK3588 四路实时全景拼接

> V4L2 采集、MPP 硬解码、Mali GPU OpenCL 变换与 RGA 拼接组成四路全景管线，输出 BGR DMA-BUF。

---

## 项目概览

在 **RK3588** 开发板上，把 **4 路 USB 摄像头**（1280×720 MJPG）实时拼接成 **2248×330 全景画面**：

- 30 FPS 输入 → **29.96~30.03 FPS** 输出
- 60 FPS 输入 → **~50 FPS** 输出
- 120 FPS 输入 → **~110 FPS** 输出
- 从摄像头到输出的图像数据不经过 CPU memcpy
- 输出 **DMA-BUF**，可交给 NPU 等下游模块处理（见「相关项目」）

---

## 页面

| 页面 | 内容 |
|---|---|
| [1. 快速开始](Quick-Start) | 下载、依赖安装、编译与运行 |
| [2. 硬件准备](Hardware-Setup) | 摄像头、USB Hub、供电与连接 |
| [3. 软件环境](Software-Setup) | MPP、OpenCL、RGA 和系统依赖 |
| [4. 标定指南](Calibration-Guide) | 标定资产、映射表与重新标定流程 |
| [5. 架构详解](Architecture-Deep-Dive) | 零拷贝管线、状态机、线程模型和 DMA-BUF 生命周期 |
| [6. 性能调优](Performance-Tuning) | 基准数据、瓶颈分析与调优方法 |
| [7. 常见问题](FAQ-and-Troubleshooting) | 相机、编译、运行和测试问题 |
| [8. API 参考](API-Reference) | `PanoramaPipeline` 接口、输出契约与统计信息 |

---

## 实现要点

| 特性 | 说明 |
|---|---|
| **4 路实时拼接** | 4×1280×720 → 2248×330 全景 |
| **零拷贝架构** | DMA-BUF 全链路（V4L2→MPP→GPU→RGA→输出） |
| **硬解码** | Rockchip MPP（自编译官方源码） |
| **GPU 变换** | Mali OpenCL `clImportMemoryARM` + 预标定映射表 |
| **RGA 拼接** | 主体 95.7% RGA 拷贝 + 3 条 34~36px GPU 窄缝融合 |
| **租赁式输出** | 6 槽 BGR 输出池，支持异步下游（如 NPU） |
| **重新标定** | OpenCV fisheye + open-chain 投影工具链 |

---

## 性能数据

| 输入帧率 | 输出帧率 | 备注 |
|---|---|---|
| 30 FPS | **29.96~30.03 FPS** | 稳定 |
| 60 FPS | **~50 FPS** | |
| 120 FPS | **~110 FPS** | |

| 阶段 | 耗时 |
|---|---|
| RGA 主体拷贝 | ~1.728 ms |
| GPU 接缝融合 | ~0.970 ms |
| BGR 转换 | ~1.075 ms |

详见 **[性能调优](Performance-Tuning)** 页。

---

## 相关项目

| 项目 | 关系 |
|---|---|
| [zero-copy-tri-core-npu-inference](https://github.com/yyyy231209/zero-copy-tri-core-npu-inference) | 下游：三核 NPU 裂缝检测（消费本项目的 DMA-BUF 输出，PackedStrips 一次推理） |
| rockchip-linux/mpp | 依赖：硬解码库（自编译版，见 Software-Setup） |
| airockchip/rknn-toolkit2 | 下游依赖：NPU 推理 |

---

## 许可

MIT License — 详见仓库 `LICENSE` 文件。

