# 3. 软件环境

本页列出编译和运行依赖。MPP 需从官方源码编译，Mali OpenCL 需支持 `clImportMemoryARM`。

---

## 依赖总览

| 依赖 | 类型 | 来源 | 是否必须自编译 |
|---|---|---|---|
| GCC (C++17) | 编译 | 系统 apt | 否 |
| make / CMake | 编译 | 系统 apt | 否 |
| OpenCV（仅显示程序） | 运行 | 系统 apt | 否 |
| RGA (librga.so) | 运行 | 系统自带或官方源码 | 可选 |
| **MPP** (librockchip_mpp.so) | 运行 | **官方源码自编译** | 是 |
| **Mali OpenCL** (libOpenCL.so.1) | 运行 | 系统预装 | 否（预装但需验证） |
| dma-heap (/dev/dma_heap) | 内核 | 内核配置 | 否（需启用） |

---

## 第 1 步：安装系统包

```bash
sudo apt-get update
sudo apt-get install -y \
    build-essential \
    git \
    cmake \
    pkg-config \
    libopencv-dev \
    v4l-utils

# OpenCL 头文件：仅当 /usr/include/CL/cl.h 不存在时才装
# sudo apt-get install -y ocl-icd-opencl-dev
```

| 包 | 作用 |
|---|---|
| `build-essential` | g++、make 等编译工具链 |
| `libopencv-dev` | **仅** `panorama_display`（显示程序）需要；核心库不依赖 OpenCV |
| `ocl-icd-opencl-dev` | OpenCL 头文件（**可选**：RK3588 固件已自带 `/usr/include/CL/` 时跳过，避免 ICD loader 与 Mali 库冲突） |
| `v4l-utils` | `v4l2-ctl` 命令行工具（验证摄像头用） |

---

## 第 2 步：配置 RGA

RK3588 官方系统镜像通常**自带** RGA。验证：

```bash
ls /usr/lib/aarch64-linux-gnu/librga.so
# 或者
ldconfig -p | grep rga
```

**如果没有**，从 Rockchip 官方源码编译：

```bash
cd ~
git clone https://github.com/airockchip/librga.git
cd librga
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local ..
make -j$(nproc)
sudo make install
sudo ldconfig
```

> 本项目用 RGA 处理主体拼接（95.7% 的画面区域）。RGA 是 Rockchip 的 2D 硬件加速器，可执行图像拷贝、格式转换和旋转，不占用 CPU/GPU 计算单元。

---

## 第 3 步：编译 MPP

### 为什么必须自编译？

| 系统自带 MPP | 自编译 MPP |
|---|---|
| 版本旧，API 可能缺失 | 最新 develop 分支 |
| 编译参数不可控 | 可按需裁剪/优化 |
| 可能有私有 patch | 官方源码，可追溯 |
| **本项目的 MPP 接口按官方源码开发** | 与项目使用的 API 保持一致 |

### 编译步骤

```bash
# 1. 克隆官方源码
cd ~
git clone https://github.com/rockchip-linux/mpp.git
cd mpp

# 2. 使用官方构建脚本（aarch64）
cd build/linux/aarch64
./make-Makefiles.bash
make -j$(nproc)

# 3. 安装到 /usr/local（不动系统库）
sudo make install
sudo ldconfig
```

### 验证

```bash
# 库文件
ls /usr/local/lib/librockchip_mpp.so*
# 应该看到 librockchip_mpp.so.0 等

# 官方测试程序（可选）
./test/mpi_dec_test -h
```

验证结果应为：`librockchip_mpp.so` 位于 `/usr/local/lib/`，且 `ldconfig` 无报错。

---

## 第 4 步：验证 Mali OpenCL

RK3588 系统镜像通常**预装** Mali GPU 驱动 + OpenCL。验证：

```bash
# 1. 检查 Mali 库
ls /usr/lib/aarch64-linux-gnu/libmali-x11/
# 应该看到 libOpenCL.so.1 或 libOpenCL.so

# 2. 检查 clImportMemoryARM 支持（关键！）
clinfo | grep -i "import_memory\|cl_arm"
# 或者用 grep 查 libOpenCL 的导出符号：
nm -D /usr/lib/aarch64-linux-gnu/libmali-x11/libOpenCL.so.1 | grep clImportMemoryARM
```

验证结果应包含 `clImportMemoryARM` 符号。

`clImportMemoryARM` 是 ARM Mali 的专有扩展，可将 **DMA-BUF fd 直接导入为 OpenCL 内存对象**（cl_mem）。MPP 解码输出由此可供 GPU 读取，不需要 CPU 拷贝。

未找到 `clImportMemoryARM` 时，参见 [FAQ - OpenCL 不支持导入](FAQ-and-Troubleshooting)。

---

## 第 5 步：检查 dma-heap 内核配置

项目使用 `/dev/dma_heap/cma-uncached` 分配零拷贝内存。验证：

```bash
ls /dev/dma_heap/
# 应该看到 cma-uncached 或 system-uncached-dma32
```

**如果没有**：
1. 检查内核配置：`CONFIG_DMABUF_HEAPS=y`、`CONFIG_DMABUF_HEAPS_CMA=y`
2. 官方 Rockchip 5.10 BSP 内核通常已启用
3. 若未启用需重新编译内核（超出本页范围，查板卡文档）

---

## 验证清单

全部跑一遍，确认环境就绪：

```bash
# 1. 编译器
g++ --version | head -1          # 期望 GCC 10+ (aarch64)

# 2. RGA
ldconfig -p | grep rga           # 期望 librga.so

# 3. MPP
ls /usr/local/lib/librockchip_mpp.so*  # 期望存在

# 4. Mali OpenCL
ls /usr/lib/aarch64-linux-gnu/libmali-x11/libOpenCL.so.1  # 期望存在

# 5. dma-heap
ls /dev/dma_heap/                # 期望 cma-uncached

# 6. 摄像头工具
v4l2-ctl --version               # 期望 ≥ 1.20
```

全部通过后，回 [Quick-Start Step 3](Quick-Start) 继续编译。

---

## 常见环境问题

| 症状 | 原因 | 解决 |
|---|---|---|
| `ldconfig` 报 "cannot find librockchip_mpp.so" | MPP 安装路径不在 loader 搜索路径 | `echo "/usr/local/lib" \| sudo tee /etc/ld.so.conf.d/mpp.conf && sudo ldconfig` |
| `clinfo` 报 "no platforms found" | Mali OpenCL 驱动未加载 | 检查 `/dev/mali0` 是否存在；查板卡文档加载 GPU 驱动 |
| `v4l2-ctl` 报 "Permission denied" | 用户不在 video 组 | `sudo usermod -aG video $USER` |
| dma-heap 只有 `system` 无 `cma-uncached` | 内核配置缺 CMA heap | 重新编译内核启用 `CONFIG_DMABUF_HEAPS_CMA` |

---

**上一页**：[2. 硬件准备](Hardware-Setup) | **下一页**：[4. 标定指南](Calibration-Guide)