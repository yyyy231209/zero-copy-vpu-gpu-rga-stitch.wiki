# RK3588 四路实时全景拼接 · Wiki

> **Four-Camera Real-Time Panorama Pipeline on Rockchip RK3588**
> V4L2 → MPP 硬解码 → Mali GPU OpenCL 变换 → RGA 拼接 → BGR DMA-BUF 输出，全程零拷贝

---

## 🚀 这个项目能做什么 / What This Project Does

在 **RK3588** 开发板上，把 **4 路 USB 摄像头**（1280×720 MJPG）实时拼接成 **2248×330 全景画面**：

- ✅ 30 FPS 输入 → **29.96~30.03 FPS** 稳定输出
- ✅ 60 FPS 输入 → **~50 FPS** 输出
- ✅ 120 FPS 输入 → **~110 FPS** 输出
- ✅ **全程零拷贝**：从摄像头到输出，CPU 不复制任何图像数据
- ✅ 输出 **DMA-BUF**，可直接喂给 NPU 推理（见下方「相关项目」）

---

## 📖 Wiki 导航 / Navigation

### 🟢 入门路径（30 分钟跑通 / Getting Started）

| 页面 | 你将学会 | 适合 |
|---|---|---|
| **[1. 快速开始](Quick-Start)** | 最短的"下载→编译→看到全景画面"路径 | 第一次接触本项目 |
| **[2. 硬件准备](Hardware-Setup)** | 怎么接线、摄像头怎么选、USB Hub 要求 | 还没买硬件 |
| **[3. 软件环境](Software-Setup)** | MPP 自编译、OpenCL 配置、依赖安装 | 系统刚装好 |

### 🟡 进阶路径（理解原理 / Understanding）

| 页面 | 你将学会 | 适合 |
|---|---|---|
| **[4. 标定指南](Calibration-Guide)** | 摄像头标定、映射表生成、接缝调整 | 自己部署到新场景 |
| **[5. 架构详解](Architecture-Deep-Dive)** | 零拷贝管线、状态机、线程模型、DMA-BUF 流转 | 想改代码 |
| **[6. 性能调优](Performance-Tuning)** | 提升帧率、降低延迟、CPU/GPU/NPU 负载分析 | 想压榨性能 |

### 🔴 参考路径（查问题 / Reference）

| 页面 | 你将找到 | 适合 |
|---|---|---|
| **[7. 常见问题](FAQ-and-Troubleshooting)** | 相机不识别、花屏、帧率低、编译错误 | 遇到问题时 |
| **[8. API 参考](API-Reference)** | `PanoramaPipeline` 接口详解、输出契约、统计信息 | 集成到自己项目 |

---

## 🎯 关键特性 / Key Features

| 特性 | 说明 |
|---|---|
| 🎥 **4 路实时拼接** | 4×1280×720 → 2248×330 全景 |
| ⚡ **零拷贝架构** | DMA-BUF 全链路（V4L2→MPP→GPU→RGA→输出） |
| 🔥 **硬解码** | Rockchip MPP（自编译官方源码） |
| 🧠 **GPU 变换** | Mali OpenCL `clImportMemoryARM` + 预标定映射表 |
| 🎨 **RGA 拼接** | 主体 95.7% RGA 拷贝 + 3 条 34~36px GPU 窄缝融合 |
| 📦 **租赁式输出** | 6 槽 BGR 输出池，支持异步下游（如 NPU） |
| 🔧 **可重新标定** | 完整标定工具链（OpenCV fisheye + open-chain 投影） |

---

## 📊 性能数据 / Performance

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

## 🔗 相关项目 / Related Projects

| 项目 | 关系 | 链接 |
|---|---|---|
| **zero-copy-tri-core-npu-inference** | 下游：消费本项目的全景 DMA-BUF 做 NPU 裂缝检测 | [GitHub](https://github.com/yyyy231209/zero-copy-tri-core-npu-inference) |
| rockchip-linux/mpp | 依赖：硬解码库（自编译版） | [GitHub](https://github.com/rockchip-linux/mpp) |
| airockchip/rknn-toolkit2 | 下游依赖：NPU 推理 | [GitHub](https://github.com/airockchip/rknn-toolkit2) |

---

## 🙋 我该从哪开始？ / Where to Start

| 你是... | 从这里开始 |
|---|---|
| 第一次接触嵌入式视觉 | [1. 快速开始](Quick-Start) |
| 刚买了 RK3588 板 | [2. 硬件准备](Hardware-Setup) |
| 系统装好了不知道下一步 | [3. 软件环境](Software-Setup) |
| 想部署到自己的摄像头 | [4. 标定指南](Calibration-Guide) |
| 想理解零拷贝原理 | [5. 架构详解](Architecture-Deep-Dive) |
| 遇到问题了 | [7. 常见问题](FAQ-and-Troubleshooting) |

---

## 📄 License

MIT License — 详见 [LICENSE](https://github.com/yyyy231209/zero-copy-vpu-gpu-rga-stitch/blob/master/LICENSE)

---

> **💡 提示**：如果你是第一次接触嵌入式零拷贝概念，建议按 1→2→3→5 的顺序阅读；如果你是工程师想快速集成，直接看 [Quick Start](Quick-Start) + [API Reference](API-Reference)。
