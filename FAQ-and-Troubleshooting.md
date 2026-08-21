# 7. 常见问题 / FAQ & Troubleshooting

> **目标**：把嵌入式工程师会踩的坑提前列出来
> **遇到这里没有的问题**：去仓库 Issues 提问

---

## 🔌 摄像头相关 / Camera Issues

### Q: 只用 2/3 个摄像头能跑吗

**能跑，但需要修改代码**。本项目硬编码为 4 路（`camera_order.json`、四路 Producer、同步器均按 4 路设计）。

**2/3 路的最小改动**：
1. `panorama_pipeline.cpp` 中 Producer 数组改为 2/3 个
2. `FrameSynchronizer` 构造传 2/3 个 Producer
3. 全景合成器的 `kInputs` 布局去掉缺的相机
4. 输出尺寸不变（2248×330），缺的区域由 valid 掩码覆盖

**更简单的方式**：用任意摄像头凑满 4 路（哪怕画面不重要），先把全流程跑通。

### Q: 摄像头不被识别（/dev/video* 为空）

**排查步骤**：

```bash
# 1. 看 USB 设备
lsusb
# 期望看到 4 个摄像头设备

# 2. 看内核日志
dmesg | tail -50
# 常见错误：device descriptor read/64, error -71（供电不足）

# 3. 检查供电
# 4 个摄像头 + Hub 必须有外部供电！
```

**原因与解决**：
| 现象 | 原因 | 解决 |
|---|---|---|
| `error -71` | USB 供电不足 | Hub 接外部电源 |
| 完全没有设备 | Hub 或线坏了 | 换 Hub/线 |
| 只有 2~3 个 | 部分摄像头电流超限 | 逐个插，确认哪个不稳定 |

### Q: 摄像头只支持 YUYV 不支持 MJPG

**影响**：YUYV@1280×720@30 需要 ~110MB/s USB 带宽，4 路 = 440MB/s，**超过 USB 3.0 实际带宽**，会丢帧。

**解决**：
1. 换支持 MJPG 的摄像头（推荐）
2. 或降低分辨率/帧率（YUYV@640×480@15 ×4 路勉强可行，但全景质量下降）
3. 验证 MJPG 支持：`v4l2-ctl --list-formats-ext | grep MJPG`

### Q: 帧率不稳定（时快时慢）

**排查**：

```bash
# 1. 检查 USB 带宽占用
cat /sys/kernel/debug/usb/devices | grep -A5 "B:"

# 2. 检查是否有其他 USB 设备抢占带宽（如 U 盘、WiFi 模块）
lsusb -t
# 期望 4 个摄像头在同一根 Hub 下，没有其他高速设备
```

**解决**：
- 摄像头专用 Hub（不插其他设备）
- Hub 接 USB 3.0 口（不是 2.0）
- 关闭摄像头的自动曝光/自动白平衡（减少帧内容变化）

### Q: 花屏 / 绿色条纹 / 画面撕裂

**原因**（按概率排序）：
1. **供电不足**（最常见）：花屏是 USB 丢包的直接表现
2. DMA-BUF 生命周期错误：上游释放了仍被下游使用的 buffer
3. 摄像头本身质量问题

**解决**：先解决供电；再跑 `panorama_output_lease_test` 验证槽位契约；最后换摄像头。

---

## 🧱 编译相关 / Build Issues

### Q: `make check-libs` 报 "Mali OpenCL driver is not selected"

```bash
# 检查实际路径
ls /usr/lib/aarch64-linux-gnu/libmali-x11/libOpenCL.so.1
```

**解决**：
- 若路径不同：改 Makefile 的 `LDFLAGS` 里的 Mali 路径
- 若文件缺失：查板卡文档装 Mali GPU 驱动包（通常叫 `libmali-x11` 或 `mali-midgard`）

### Q: 编译报 `clImportMemoryARM` 未声明

**原因**：OpenCL 头文件版本旧，没有 ARM 扩展声明。

**解决**：
```bash
# 检查头文件
grep -r "clImportMemoryARM" /usr/include/CL/
# 若没有，手动安装新版：
sudo apt-get install ocl-icd-opencl-dev
# 或从 Khronos 官方下载 cl_ext.h 覆盖
```

### Q: 链接报 `undefined reference to rockchip_mpp_*`

**原因**：MPP 库没装或没在链接路径。

**解决**：
```bash
# 确认 MPP 已安装
ls /usr/local/lib/librockchip_mpp.so*
# 若不存在，回 Software-Setup Step 3 自编译
# 确认 loader 能找到：
echo "/usr/local/lib" | sudo tee /etc/ld.so.conf.d/mpp.conf
sudo ldconfig
```

### Q: 编译报 RGA 头文件缺失

**解决**：
```bash
# 安装 librga 开发包
sudo apt-get install librga-dev
# 或从源码装（见 Software-Setup Step 2）
```

---

## ▶️ 运行相关 / Runtime Issues

### Q: 启动即崩溃（segfault）

**排查**：

```bash
# 1. 检查资产完整性
# 见 Calibration-Guide 的 manifest 校验

# 2. 检查 DMA-BUF 可用性
ls /dev/dma_heap/
# 期望 cma-uncached

# 3. 用 gdb 定位
gdb ./build/panorama_display
(gdb) run assets/open_chain_v1
(gdb) bt    # 崩溃后看调用栈
```

**常见崩溃原因**：
| 现象 | 原因 |
|---|---|
| init 阶段崩 | 资产缺失/损坏、dma-heap 不可用 |
| start 阶段崩 | 摄像头没接、Producer 线程初始化失败 |
| 运行中偶发崩 | DMA-BUF 生命周期问题（下游 release 过早） |

### Q: 能跑但画面全黑 / 全白

**排查**：
1. 摄像头镜头盖没摘 😄
2. 摄像头不支持当前分辨率（换 640×480 试试）
3. 映射表与摄像头不匹配（换了摄像头没重新标定）

### Q: 画面有接缝线（能看到 4 路的分界线）

**原因**：接缝融合权重失效或光照差异大。

**解决**：
1. 检查接缝权重资产是否加载（`manifest` 校验通过）
2. 统一 4 路摄像头的曝光设置（关自动曝光）
3. 若仍明显：重新标定（见 Calibration-Guide）

### Q: 内存持续增长（内存泄漏）

**排查**：

```bash
# 运行 1 小时后对比
free -h
cat /proc/<pid>/status | grep VmRSS
```

**本项目已通过稳定性验证**（300/1000 帧回归 + 槽位租赁测试），若你的场景出现增长，检查：
1. 下游是否每个 `acquire()` 都配对了 `release()`
2. 异步下游的 release callback 是否真的被调用
3. 是否混用了 `read()` 和 `acquire()`（read 内部持有 lease）

### Q: 输出帧率远低于输入

**排查顺序**：

```bash
# 1. 各阶段耗时
# 用 stats() 打印：
#   rga_body_average_ms / gpu_seam_average_ms / bgr_convert_average_ms

# 2. 检查时间戳同步
# camera_spread_ns 应该 < 40ms
# 若持续接近 40ms，说明某路摄像头延迟大
```

**可能原因**：
- 摄像头自动曝光导致帧内容变化大（MJPG 编码耗时波动）
- USB Hub 带宽不足（有其他设备抢占）
- GPU 频率被调低（thermal throttling）

---

## 🔥 硬件相关 / Hardware Issues

### Q: 运行一段时间后性能下降

**原因**：**Thermal throttling**（过热降频）。

**验证**：

```bash
cat /sys/class/thermal/thermal_zone0/temp   # 温度（毫摄氏度）
cat /sys/class/devfreq/fb000000.gpu/cur_freq  # GPU 频率
```

**解决**：加散热片/风扇（见 Hardware-Setup 散热章节）。

### Q: 4 路摄像头帧率不同步

**现象**：`camera_spread_ns` 持续偏大（接近 40ms 上限）。

**原因**：摄像头内部时钟不同步（USB 摄像头无硬件同步）。

**本项目处理**：FrameSynchronizer 按时间戳配对，40ms 窗口内视为同一帧组。若持续超限会丢帧（`sync_rejected_old_frames` 统计增加）。

**缓解**：
- 4 个摄像头**同型号同批次**
- 关闭自动曝光（减少帧处理时间差异）

---

## 🧪 测试相关 / Testing Issues

### Q: `panorama_output_lease_test` 失败（passed=0）

**含义**：输出槽租赁契约被破坏。

**排查**：
1. 检查是否同时运行了 `panorama_display` 等**其他占用摄像头的进程**（V4L2 设备独占，两个程序同时采集会互相冲突）
2. 检查 dma-heap 是否可用：`ls /dev/dma_heap/`
3. 看测试输出的具体断言（哪个槽位状态不对）

### Q: 想在 x86 PC 上编译测试

**本项目不能**在 x86 编译运行（依赖 RK3588 的 MPP/RGA/Mali OpenCL 硬件）。

**可选**：仓库 `.github/workflows` 提供 ARM 交叉编译语法检查（CI），验证代码语法正确性。

---

## 📞 提问模板 / Issue Template

去 GitHub Issues 提问时，请附上：

```markdown
## 硬件环境
- 开发板：[型号]
- 摄像头：[型号] ×4
- USB Hub：[型号]

## 软件环境
- 系统：[Debian 11 / Ubuntu 22.04]
- MPP：[自编译 develop 分支]
- 内核：[uname -r]

## 问题描述
[现象 + 复现步骤 + 期望 vs 实际]

## 日志
[崩溃栈 / dmesg / 测试输出]
```

---

**上一页**：[6. 性能调优](Performance-Tuning) | **下一页**：[8. API 参考](API-Reference)