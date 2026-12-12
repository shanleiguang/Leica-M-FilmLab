# Leica M9/MM 胶片风格自制固件包

非官方、数据层修改的胶片风格固件。仓库不包含 Leica 固件；安装文件只在 Release 提供。

当前保留 **M9** 和 **MM** 两个发布。

## 版本

| 机型 | 版本 | 内容 | 安装文件 | SHA-256 |
|---|---|---|---|---|
| M9 | **m9_v0.2** | 4 款黑白 + 4 款彩色 + Vintage B&W | `m9-1_216_v02.upd` | `594e5872…` |
| MM | **mm_v0.1** | 4 款黑白胶片 | `Mm-1_022_v01_mm01.upm` | `3d252a07…` |

- M9 基础固件：**1.216**
- MM 机型：**Leica M Monochrom (Typ 220)，一代 CCD**
- MM 基础固件：**1.022**

Release：

- [M9 m9_v0.2](https://github.com/shanleiguang/Leica-M-FilmLab/releases/tag/m9_v0.2)
- [MM mm_v0.1](https://github.com/shanleiguang/Leica-M-FilmLab/releases/tag/mm_v0.1)

### M9 v0.2

M9 v0.2 就是原来的合并版：

```
m9-1_216_v01_combined.upd
```

Release 资产改名为 `m9-1_216_v02.upd`，SHA-256 不变：

```
594e5872c56c9a2584ef1de3d4e7ee38eb0a8290eb14bc7dcdf92578484237f6
```

它包含：

- 4 款黑白胶片
- 4 款彩色胶片
- 原厂 `Vintage B&W`

**不是范戴克固件，也没有改动 Vintage 色调。**

---

## M9 菜单

### Contrast / Saturation

| Contrast | 彩色（Saturation 同名） | 黑白（Saturation 选 B&W 或 Vintage） |
|---|---|---|
| `Gold/TM` | Gold200 | T-Max 100 |
| `Portra/3200` | Portra400 | Delta 3200 |
| **`Standard`** | **官方** | **官方** |
| `Ektar/5222` | Ektar100 | Double-X 5222 |
| `VS/TriX` | E100VS | Tri-X 400 |

彩色使用时，Contrast 和 Saturation 选**同一个名字**。

黑白使用时：

- `Saturation = B&W`：中性黑白
- `Saturation = Vintage B&W`：原厂固定暖调
- 再选 Contrast 行决定胶片曲线

`Vintage B&W` 的色调是固定的，不能改成范戴克或蓝晒。

![M9 combined](docs/assets/combined-test-srgb.jpg)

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

## 安装

### M9

1. 保留官方 `m9-1_216.upd` 用于回滚。
2. 把 Release 里的 `m9-1_216_v02.upd` 改名为 **`m9-1_216.upd`**。
3. 放到 SD 卡根目录。
4. 满电或接 AC，英文菜单，`SET → Firmware → Update`。
5. 升级中不要断电。

### MM

1. 保留官方 `Mm-1_022.upm` 用于回滚。
2. 把 `Mm-1_022_v01_mm01.upm` 改名为 **`Mm-1_022.upm`**。
3. 放到 SD 卡根目录。
4. 满电或接 AC，英文菜单，`SET → Firmware → Update`。
5. 升级中不要断电。

**M9 与 MM 固件不可互刷。**

---

## 说明

- 所有版本都保留官方 **Standard**。
- M9 合并版同时包含黑白和彩色；MM 只有黑白。
- M9 v0.2 与合并版字节相同，只是 Release 资产文件名不同。
- 安装前请确认机型和基础固件版本。
- M9 的 RedBoot/UART 恢复路径尚未验证，刷机请自行承担风险。

---

## 免责声明

本项目为非官方修改固件，与 Leica 无关联。刷机有风险，请自行承担；务必保留官方固件用于回滚。Leica、M9、M Monochrom 及胶片名称均为各自所有者的商标。
