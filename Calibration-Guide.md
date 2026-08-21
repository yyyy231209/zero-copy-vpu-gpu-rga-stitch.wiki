# 4. 标定指南（使用篇）/ Calibration Guide (Usage)

> **目标**：理解预标定资产、学会在新场景下生成自己的标定资产

---

## 🎯 为什么需要标定？ / Why Calibration?

4 路相机拍摄的画面要拼成一张全景图，需要知道：

1. **每路相机的畸变参数**（鱼眼畸变 → 校正）
2. **相机之间的相对位置**（旋转/平移 → 对齐）
3. **相邻画面的重叠区**（→ 接缝位置和融合权重）

这些参数通过**离线标定**得到，生成"冻结资产"，板端运行时直接使用。

---

## 📦 预标定资产 / Pre-Calibrated Assets

仓库自带一份标定好的资产，位于：

```bash
assets/open_chain_v1/          # 16 MB，32 个文件
```

### 资产清单 / Asset Inventory

`assets/open_chain_v1/` 是**扁平目录**（无子目录），32 个文件，16 MB：

| 文件 | 内容 | 格式 |
|---|---|---|
| `cam1_map_x.f32` `cam1_map_y.f32` | 相机 1 的 X/Y 采样映射表 | float32 |
| `cam2_map_x.f32` `cam2_map_y.f32` | 相机 2 的映射表 | float32 |
| `cam3_map_x.f32` `cam3_map_y.f32` | 相机 3 的映射表 | float32 |
| `cam4_map_x.f32` `cam4_map_y.f32` | 相机 4 的映射表 | float32 |
| `camN_valid.u8` | 有效像素掩码（0=盲区） | uint8 |
| `seamN_left_y.f32` `seamN_right_y.f32` | 接缝 N 的 Y 平面左右权重 | float32 |
| `seamN_left_uv.f32` `seamN_right_uv.f32` | 接缝 N 的 UV 平面左右权重 | float32 |
| `seamN_coverage_y.u8` `seamN_coverage_uv.u8` | 接缝 N 的覆盖掩码 | uint8 |
| `manifest.json` | 元数据 + 全部资源 SHA-256 校验 | JSON |
| `validation.json` | 标定验证结果（重投影误差等） | JSON |

> **💡 相机编号**：文件命名用 `cam1~cam4`（1 起始），与 `calibration/camera_order.json` 的逻辑顺序 `[2,1,4,3]` 对应（逻辑 cam2 的文件是 `cam2_map_x.f32`）。

### 验证资产完整性 / Verify Integrity

```bash
cd assets/open_chain_v1
# 检查 manifest.resources 声明的 SHA-256 与实际文件是否一致
python3 -c "
import json, hashlib, pathlib
m = json.loads(pathlib.Path('manifest.json').read_text())
res = m['resources']
ok = True
for f, meta in res.items():
    if not pathlib.Path(f).exists():
        print(f'MISSING: {f}'); ok = False; continue
    actual = hashlib.sha256(pathlib.Path(f).read_bytes()).hexdigest()
    if actual != meta['sha256']:
        print(f'MISMATCH: {f}'); ok = False
print('OK: all assets verified' if ok else 'FAIL: see above')
"
```

**成功标志**：`OK: all assets verified`

---

## 🧮 映射表是什么？ / What Are the Maps?

每个 warp 输出像素的 `(x, y)`，映射表 `map_x[x,y]` / `map_y[x,y]` 告诉 GPU：

> "warp 输出上 (x,y) 这个像素，应该从**该路相机输入图像**的 (map_x, map_y) 位置采样"

```
warp 输出区域（destination_width × destination_height）
   ┌──────────────────────────────────┐
   │ pixel (x=100, y=50)              │
   │   ↓ 查表                          │
   │ map_x[100,50] = 610.3            │
   │ map_y[100,50] = 380.7            │
   │   ↓ 采样                          │
   │ 该路相机 NV12 输入的 (610,380)    │
   └──────────────────────────────────┘
```

- map_x/map_y/valid 的元素数 = `destination_width × destination_height`（warp 输出尺寸）
- 每个 map 值可带**亚像素精度**（如 610.3），kernel 内做双线性插值
- UV 平面是半分辨率，kernel 采样时坐标 `× 0.5`

这就是 **GPU remap**：每个输出像素查一次表、采样一次。Mali GPU 用 `clImportMemoryARM` 直接读 DMA-BUF，并行处理所有像素，CPU 不参与。

---

## 🔄 什么时候需要重新标定？ / When to Re-Calibrate?

| 场景 | 需要重新标定？ | 原因 |
|---|---|---|
| 用仓库自带的资产 + 相同型号摄像头 + 相同布局 | ❌ 不用 | 直接可用 |
| 换了不同型号摄像头 | ✅ 需要 | 内参（畸变）变了 |
| 摄像头位置/角度变了 | ✅ 需要 | 外参（相对位姿）变了 |
| 换成 60/120 FPS 模式 | ✅ 需要 | 帧率变化影响同步和接缝 |
| 光照环境大变 | ⚠️ 建议 | 接缝权重可重新搜索 |

---

## 🛠️ 重新标定流程概览 / Re-Calibration Overview

完整流程在仓库的 `calibration/` 目录，包含两个脚本：

```bash
calibration/
├── stitch_360.py              # 标定算法：fisheye 标定 + open-chain 投影 + 接缝搜索
├── export_open_chain_assets.py # 导出：生成板端冻结资产
├── calib_cam1.npz ~ cam4.npz  # 四路相机内参（K/D 矩阵）
└── camera_order.json          # 相机逻辑顺序
```

### 流程 / Pipeline

```text
PC 端（Python 3 + OpenCV + NumPy）
  │
  ├── ① 每路相机拍标定板照片（≥20 张）
  │     ↓
  ├── ② stitch_360.py：fisheye 标定 → 内参 K/D
  │     ↓
  ├── ③ open-chain 投影：四路相机拼进全景坐标系
  │     ↓
  ├── ④ 接缝搜索：自动找重叠区最优接缝
  │     ↓
  └── ⑤ export_open_chain_assets.py：导出冻结资产
        │
        ▼
板端 assets/open_chain_v1/（16MB 映射表+权重）
```

### 快速体验（PC 端跑通标定）

```bash
cd calibration
# ① stitch_360.py：实时标定预览（open-chain 投影 + 自动接缝）
python3 stitch_360.py --live --devices 0 1 2 3 --open-chain --auto-seams

# ② export_open_chain_assets.py：导出板端冻结资产（golden 参考目录 → 输出目录）
python3 export_open_chain_assets.py \
  --golden-dir <golden_images_dir> \
  --output-dir assets/open_chain_v1
```

> **⚠️ 注意**：两个脚本参数不同——`stitch_360.py` 用 `--live/--devices/--open-chain/--auto-seams`，`export_open_chain_assets.py` 用 `--golden-dir/--output-dir`。完整参数以各脚本 `--help` 输出为准。

---

## 📐 资产格式详解 / Asset Format Details

| 格式 | 元素类型 | 尺寸 | 说明 |
|---|---|---|---|
| map_x/map_y | float32 | 输出宽×高 | 采样坐标（带亚像素精度） |
| valid | uint8 | 输出宽×高 | 1=有效像素，0=无效（盲区） |
| seam left/right | float32 | 接缝宽×高 | 融合权重（0~1，左右渐变） |
| coverage | uint8 | 输出宽×高 | 该路相机的覆盖区域 |

---

## 🔗 深入学习 / Learn More

相机标定的完整原理（畸变模型、单应求解、重投影误差）可参考 OpenCV 官方标定文档（`cv2.calibrateCamera` / `cv2.findHomography`）。

**现阶段**：使用仓库自带资产即可跑通全流程；如需在新场景重新标定，按本指南上述「标定资产生成」各步操作。

---

**上一页**：[3. 软件环境](Software-Setup) | **下一页**：[5. 架构详解](Architecture-Deep-Dive)