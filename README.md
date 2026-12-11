# Leica M9/MM 胶片风格自制固件包

## 版本

| 机型 | 版本 | 内容 | 安装文件 | SHA-256 |
|---|---|---|---|---|
| M9 | **v0.1_bw01** | 4 款黑白胶片，彩色保持官方 | `m9-1_216_v01_bw01.upd` | `80c37092…` |
| M9 | **v0.1_color01** | 4 款彩色胶片 | `m9-1_216_v01_color01.upd` | `b2510de8…` |
| M9 | **v0.1_combined** | 4 款黑白 + 4 款彩色 + Vintage | `m9-1_216_v01_combined.upd` | `594e5872…` |
| MM | **v0.1_mm01** | 4 款黑白胶片 | `Mm-1_022_v01_mm01.upm` | `3d252a07…` |

- M9 基础固件：**1.216**
- MM 机型：**Leica M Monochrom (Typ 220)，一代 CCD**
- MM 基础固件：**1.022**

---

## M9 菜单

**黑白版**

| Contrast | 胶片 |
|---|---|
| Low | `TMax100` |
| Med-low | `Delta3200` |
| **Standard** | **官方** |
| Med-high | `DoubleX5222` |
| High | `TriX400` |

**彩色版**

| Contrast / Saturation | 胶片 |
|---|---|
| Low | `Gold200` |
| Med-low | `Portra400` |
| **Standard** | **官方** |
| Med-high | `Ektar100` |
| High | `E100VS` |

彩色使用时，**Contrast 和 Saturation 选同一个名字**。

**合并版**

| Contrast | 彩色（Saturation 同名） | 黑白（Saturation 选 B&W / Vintage） |
|---|---|---|
| `Gold/TM` | Gold200 | T-Max 100 |
| `Portra/3200` | Portra400 | Delta 3200 |
| **`Standard`** | **官方** | **官方** |
| `Ektar/5222` | Ektar100 | Double-X 5222 |
| `VS/TriX` | E100VS | Tri-X 400 |

---

## MM 菜单

| Contrast | 胶片 |
|---|---|
| Low | `FP4 Plus` |
| Med-low | `Acros 100 II` |
| **Standard** | **官方** |
| Med-high | `Double-X 5222` |
| High | `Tri-X 400` |

MM 曲线按**无浅黄滤镜**拟合；使用黄镜会改变天空和蓝色的表现。

![MM film4](docs/assets/mm-film4-final.jpg)

---

## M9 效果

![M9 B&W](https://github.com/user-attachments/assets/7feef715-4881-4b15-ac04-a58467a8c629)

![M9 colour](https://github.com/user-attachments/assets/dbb4cbe0-fe3d-4507-a35f-b190fd22da47)

---

## 安装

### M9

1. 保留官方 `m9-1_216.upd` 用于回滚。
2. 选择版本，改名为 **`m9-1_216.upd`**。
3. 放到 SD 卡根目录。
4. `SET → Firmware → Update`。

### MM

1. 保留官方 `Mm-1_022.upm` 用于回滚。
2. 把版本文件改名为 **`Mm-1_022.upm`**。
3. 放到 SD 卡根目录。
4. `SET → Firmware → Update`。

**M9 与 MM 固件不可互刷。**

---

## 说明

- 所有版本都保留官方 **Standard**。
- M9 合并版同时包含黑白和彩色；MM 只有黑白。
- 安装前请确认机型和基础固件版本。

---

## 免责声明

本项目为非官方修改固件，与 Leica 无关联。刷机有风险，请自行承担；务必保留官方固件用于回滚。Leica、M9、M Monochrom 及胶片名称均为各自所有者的商标。
