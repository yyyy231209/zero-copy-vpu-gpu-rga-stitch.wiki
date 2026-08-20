# 1. 快速开始 / Quick Start

> **目标**：30 分钟内从"拿到代码"到"看到全景画面"
> **前提**：你已经有 RK3588 开发板 + 4 个 USB 摄像头 + 已装好的系统

---

## ⏱️ 时间预估 / Time Estimate

| 步骤 | 时间 | 说明 |
|---|---|---|
| 1. 下载代码 | 1 分钟 | git clone |
| 2. 安装依赖 | 5~10 分钟 | apt + MPP 自编译 |
| 3. 编译 | 2~3 分钟 | make |
| 4. 连接摄像头 | 2 分钟 | USB Hub 插 4 个摄像头 |
| 5. 运行 | 1 分钟 | 看到全景画面 |
| **合计** | **~15 分钟** | 不含系统安装 |

---

## 📋 前置检查 / Prerequisites

开始之前，请确认你有：

- ✅ **RK3588 开发板**（任何型号：EVB / Firefly / Orange Pi / Radxa 均可）
- ✅ **4 个 USB 摄像头**（支持 MJPG 输出，推荐 1280×720@30）
- ✅ **1 个 USB Hub**（4 口以上，摄像头接同一个 Hub）
- ✅ **已装好的 Linux 系统**（Debian 11+ / Ubuntu 20.04+，aarch64）
- ✅ **显示器**（HDMI 或 DSI）或 VNC/SSH X11 转发

> **❓ 没有 4 个摄像头？** 可以先看 [FAQ - 只用 2/3 个摄像头能跑吗](FAQ-and-Troubleshooting)

---

## 🚀 Step 1：下载代码 / Clone Repository

```bash
# 在 RK3588 板上执行（不是在 PC 上）
cd ~
git clone https://github.com/yyyy231209/zero-copy-vpu-gpu-rga-stitch.git
cd zero-copy-vpu-gpu-rga-stitch
```

**你会看到**：

```
zero-copy-vpu-gpu-rga-stitch/
├── src/               # 核心实现
├── include/           # 头文件
├── apps/              # 应用程序
├── assets/            # 预标定资产（16MB）
├── calibration/       # 标定工具
├── tests/             # 测试
├── Makefile
└── README.md
```

---

## 📦 Step 2：安装依赖 / Install Dependencies

### 2.1 系统包

```bash
sudo apt-get update
sudo apt-get install -y \
    build-essential \
    git \
    cmake \
    pkg-config \
    libopencv-dev \
    v4l-utils

# OpenCL 头文件（仅当 /usr/include/CL/cl.h 不存在时才需要）：
# sudo apt-get install -y ocl-icd-opencl-dev
```

### 2.2 RGA（通常系统自带）

```bash
# 检查 RGA 是否已安装
ls /usr/lib/aarch64-linux-gnu/librga.so

# 如果没有，看 Software-Setup 的源码编译步骤（不要用 apt 装）
```

### 2.3 MPP（必须自编译官方源码）

> **⚠️ 重要**：不要用系统 `apt` 里的 MPP，必须自编译 Rockchip 官方源码。

```bash
# 1. 克隆 MPP 官方源码
cd ~
git clone -b develop https://github.com/rockchip-linux/mpp.git
cd mpp

# 2. 编译（约 5~10 分钟）
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_INSTALL_PREFIX=/usr/local \
      ..
make -j$(nproc)

# 3. 安装
sudo make install
sudo ldconfig

# 4. 验证
ls /usr/local/lib/librockchip_mpp.so
```

**详细说明**：[3. 软件环境 - MPP 自编译详解](Software-Setup)

### 2.4 Mali OpenCL（RK3588 预装）

RK3588 系统通常预装了 Mali GPU 驱动和 OpenCL。验证：

```bash
ls /usr/lib/aarch64-linux-gnu/libmali-x11/
# 应该看到：libOpenCL.so.1
```

如果没有，参考 [3. 软件环境 - Mali OpenCL 配置](Software-Setup)。

---

## 🔧 Step 3：编译 / Build

```bash
cd ~/zero-copy-vpu-gpu-rga-stitch

# 编译（约 2~3 分钟）
make all

# 检查运行时库链接（依赖已编译的 display 程序，必须放 make all 之后）
make check-libs
```

**成功标志**：

```
build/
├── libpanorama_pipeline.a       # 核心静态库
├── panorama_display             # 显示程序（视觉验收用）
└── panorama_output_lease_test   # 输出槽租赁测试
```

**❌ 编译失败？** 看 [7. 常见问题 - 编译错误](FAQ-and-Troubleshooting)

---

## 📹 Step 4：连接摄像头 / Connect Cameras

**关键要求**：4 个摄像头必须接在**同一个 USB Hub**上，并且 Hub 的下游端口号会被用于相机身份识别。

### 接线方式

```
RK3588 板 ── USB 3.0 口 ── USB Hub ──┬── 摄像头 1（Hub 口 2）
                                    ├── 摄像头 2（Hub 口 3）
                                    ├── 摄像头 3（Hub 口 4）
                                    └── 摄像头 4（Hub 口 5）
```

### 验证摄像头识别

```bash
# 插上摄像头后，检查设备节点
ls /dev/video*
# 应该看到 4 个 video 节点（如 /dev/video0 ~ /dev/video7，
# 每个摄像头占 2 个节点）

# 检查摄像头格式（任选一个节点）
v4l2-ctl --device=/dev/video0 --list-formats-ext
# 应该看到 MJPG 格式
```

**❓ 摄像头没被识别？** 看 [7. 常见问题 - 相机不识别](FAQ-and-Troubleshooting)

---

## ▶️ Step 5：运行 / Run

### 5.1 视觉验收（看到全景画面）

```bash
cd ~/zero-copy-vpu-gpu-rga-stitch

# 运行显示程序（需要显示器或 X11 转发）
./build/panorama_display assets/open_chain_v1
```

**成功标志**：
- 屏幕上出现 **2248×330 的横向全景画面**
- 4 路摄像头的画面被拼接在一起
- 画面实时更新（30 FPS）

**❌ 看不到画面 / 画面异常？** 看 [7. 常见问题](FAQ-and-Troubleshooting)

### 5.2 输出槽租赁测试（验证 API 契约）

```bash
# 先 Ctrl+C 关掉 panorama_display（V4L2 设备独占，两个程序不能同时采集）
cd ~/zero-copy-vpu-gpu-rga-stitch
./build/panorama_output_lease_test assets/open_chain_v1 /tmp/lease_report.txt
```

**成功标志**：

```
passed=1
```

这验证了 6 槽输出池的 acquire/release 契约正确（6 个唯一 fd、第 7 个阻塞、槽位复用）。

---

## ✅ 完成！ / Done!

如果你看到了全景画面，恭喜！🎉

**接下来可以**：

| 你想... | 去这里 |
|---|---|
| 理解原理 | [5. 架构详解](Architecture-Deep-Dive) |
| 部署到自己的摄像头 | [4. 标定指南](Calibration-Guide) |
| 集成到自己项目 | [8. API 参考](API-Reference) |
| 做 NPU 检测 | [配套项目：zero-copy-tri-core-npu-inference](https://github.com/yyyy231209/zero-copy-tri-core-npu-inference) |
| 提升性能 | [6. 性能调优](Performance-Tuning) |

---

## 🆘 遇到问题？

先查 [7. 常见问题](FAQ-and-Troubleshooting)，如果没有答案，去 [GitHub Issues](https://github.com/yyyy231209/zero-copy-vpu-gpu-rga-stitch/issues) 提问（请附上硬件环境 + 错误日志）。

---

**上一页**：[Home](Home) | **下一页**：[2. 硬件准备](Hardware-Setup)
