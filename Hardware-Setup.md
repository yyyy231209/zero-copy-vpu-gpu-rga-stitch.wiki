# 2. 硬件准备 / Hardware Setup

> **目标**：让 RK3588 + 4×USB 摄像头稳定跑起来
> **核心要求**：4 个摄像头**必须接在同一个 USB Hub 上**

---

## 🔧 硬件清单 / Bill of Materials

| 组件 | 要求 | 推荐型号 | 备注 |
|---|---|---|---|
| **RK3588 开发板** | aarch64 + Mali GPU + NPU + MPP | Firefly ROC-RK3588S-PC / Orange Pi 5 Plus / Radxa Rock 5B | 任一型号均可 |
| **摄像头 ×4** | USB UVC，MJPG 1280×720 | 罗技 C270 / C310 / 任何 MJPG 支持的摄像头 | 必须支持 MJPG（不要只 YUYV） |
| **USB Hub** | USB 3.0 或 2.0，**外部供电** | ORICO 4 口带电源 Hub | 4 路同芯片同型号时优先带电源 |
| **电源** | 12V 3A+（4 路摄像头稳定供电） | 板卡官方适配器 + Hub 适配器 | 劣质电源会导致帧率不稳 |
| **存储** | eMMC 8GB+ 或 SD 16GB+ | 系统已安装 |
| **显示器** | HDMI / VNC / X11 转发 | — | 验收用 |

> **💡 选购提示**：4 个摄像头最好**同型号**，避免色彩差异需要后期调色。

---

## 📹 USB Hub 拓扑 / USB Hub Topology

**这是本项目最重要的硬件约束**：

```
RK3588 板
   │ USB 3.0
   ▼
USB Hub（必须外部供电）
   │
   ├── 下游端口 2 ── 摄像头 A
   ├── 下游端口 3 ── 摄像头 B
   ├── 下游端口 4 ── 摄像头 C
   └── 下游端口 5 ── 摄像头 D
```

### 为什么必须是 Hub？

- `camera_resolver` 通过 **USB Hub 下游端口号**（如 `1-1.4.2`）识别每个摄像头
- 4 个摄像头插不同 Hub 口 → 端口号固定 → 身份稳定
- 直接插板的 4 个 USB 口 → 端口号顺序由枚举决定 → **不稳定**

### 为什么必须外部供电？

- 4×USB 摄像头峰值电流 > 1A（MJPG 压缩时）
- 板载 USB 供电能力有限（通常 < 1.2A）
- 供电不稳 → 帧率抖动 / 帧丢失 / 花屏

---

## 🔌 接线步骤 / Connection Steps

### Step 1: 装系统
板卡烧录 Debian 11 / Ubuntu 22.04 aarch64 系统（具体镜像见官网）。

### Step 2: 装摄像头
**先不插摄像头**，启动系统后再插，避免枚举顺序错乱。

### Step 3: 验证设备节点

```bash
# 插上 Hub 和 4 个摄像头后
ls /dev/video*
# 应该看到至少 4 个 video 节点（如 /dev/video0 ~ /dev/video7）
# 每个摄像头会占 2 个节点（一个 capture、一个 metadata）

# 检查 Hub 下游端口（这个是识别摄像头的依据）
ls /sys/bus/usb/devices/ | grep -E '^[0-9]+-[0-9.]+\.[0-9]+$'
# 应该看到类似 1-1.4.2、1-1.4.3、1-1.4.4、1-1.4.5 的端口
```

### Step 4: 验证 MJPG 支持

```bash
# 任选一个摄像头节点
v4l2-ctl --device=/dev/video0 --list-formats-ext
```

**成功标志**：输出包含 `MJPG` 格式，1280×720 分辨率。

**❓ 看不到 MJPG？** 看 [FAQ - 摄像头只支持 YUYV](FAQ-and-Troubleshooting)

### Step 5: 验证时钟稳定

```bash
# 连续采集 1000 帧，看会不会丢帧
v4l2-ctl --device=/dev/video0 \
  --set-fmt-video=width=1280,height=720,pixelformat=MJPG \
  --stream-mmap --stream-count=1000 --stream-skip=10 2>&1 | tail -20
```

**成功标志**：无 "dequeue failed" 或 "no buffer" 错误。

---

## 📊 摄像头规格建议 / Camera Spec Recommendations

| 项 | 推荐值 | 原因 |
|---|---|---|
| **分辨率** | 1280×720 | 与预标定资产匹配 |
| **帧率** | 30 FPS | 最稳定；60/120 可用但需自己重新标定 |
| **像素格式** | MJPG（Motion JPEG） | 带宽小（~10Mbps），USB 总线压力低 |
| **FOV** | 鱼眼 ≥180° 或广角 ≥120° | 太小会有大面积盲区 |
| **自动曝光** | **关掉**（设手动） | 4 路同时拍摄要同步曝光，避免亮度差异 |

> **❓ 为什么关自动曝光？**
> 4 路摄像头的自动曝光会**异步触发**，导致每路亮度不同步。手动固定曝光可以保证画面一致。本项目已在标定资产中考虑亮度均衡。

---

## 🧊 散热 / Thermal

4 路 1280×720 MJPG@30 全速解码 + GPU warp + RGA 拼接时，RK3588 板卡 CPU+GPU+NPU 总功耗约 10~15W。建议：

- 加散热片（至少覆盖 CPU 区域）
- 长时间运行加风扇（5V 静音风扇）
- 避免密闭空间安装

---

## 🛒 采购清单模板 / Shopping List

```
✅ RK3588 板 ×1
✅ USB Hub（外部供电）×1
✅ USB 摄像头（MJPG 支持）×4
✅ 板卡电源 12V 3A ×1
✅ Hub 电源 ×1
✅ HDMI 线或 SSH 客户端
```

**预算**：约 ¥800~1500（视摄像头型号）

---

**上一页**：[1. 快速开始](Quick-Start) | **下一页**：[3. 软件环境](Software-Setup)