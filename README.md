# Leica M9/MM 胶片风格自制固件包

非官方、数据层修改的胶片风格固件。仓库不包含 Leica 固件；Release 提供定制固件，包括 **M9** 和 **MM** 两个发布。

## 版本

| 机型 | 版本 | 内容 | 安装文件 | SHA-256 |
|---|---|---|---|---|
| M9 | **m9_v0.3** | **9 款胶片**（5 黑白 + 4 彩色）+ ISO 2500G 颗粒档 | `m9-1_216_v03.upd` | `b9c49396…` |
| MM | **mm_v0.1** | 4 款黑白胶片 | `Mm-1_022_v01_mm01.upm` | `3d252a07…` |

- M9 基础固件：**1.216**
- MM 机型：**Leica M Monochrom (Typ 220)，一代 CCD**
- MM 基础固件：**1.022**

Release：

- [M9 m9_v0.3](https://github.com/shanleiguang/Leica-M-FilmLab/releases/tag/m9_v0.3)
- [MM mm_v0.1](https://github.com/shanleiguang/Leica-M-FilmLab/releases/tag/mm_v0.1)

## M9 菜单

### Contrast / Saturation

共 **9 款胶片**：5 款黑白（T-Max 100 / Delta 3200 / Acros 100 II / Double-X 5222 / Tri-X 400）+ 4 款彩色（Gold200 / Portra400 / Ektar100 / E100VS）。

| Contrast | 彩色（Saturation 同名） | 黑白（Saturation 选 B&W 或 Vintage） |
|---|---|---|
| `Gold/TM` | Gold200 | T-Max 100 |
| `Portra/3200` | Portra400 | Delta 3200 |
| `Standard` | 官方 | **Acros 100 II**（v0.3 起） |
| `Ektar/5222` | Ektar100 | Double-X 5222 |
| `VS/TriX` | E100VS | Tri-X 400 |

1. 彩色使用时：Contrast 和 Saturation 选**同一个名字**。
2. 黑白使用时：`Saturation = B&W`为中性黑白，`Saturation = Vintage B&W`为原厂固定暖调，再选 Contrast 胶片曲线。
3. **黑白 `Contrast = Standard` 即 Acros 100 II**。
4. **ISO 2500 变成 `2500G`（颗粒档）**。替换 ISO2500 降噪表，小差值放大、大差值不动，让传感器自身的颗粒显出来。实测 raw 域噪点 σ +37%，直出 JPEG 约 +10~30%（效果略少些），颗粒尺寸不变。


![M9 combined](docs/assets/combined-test-srgb.jpg)

![M9 v0.3 B&W Standard = Acros 100 II](docs/assets/m9-v0.3-bw-standard-acros.jpg)

---

## MM 菜单

| Contrast | 胶片 |
|---|---|
| Low | `FP4 Plus` |
| Med-low | `Acros 100 II` |
| **Standard** | **官方** |
| Med-high | `Double-X 5222` |
| High | `Tri-X 400` |

![MM film4](docs/assets/mm-film4-final.jpg)

---

## 安装

### M9

1. 保留官方 `m9-1_216.upd` 用于回滚。
2. 把 Release 里的 `m9-1_216_v03.upd` 改名为 **`m9-1_216.upd`**。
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

- 所有版本都保留官方 **Standard**，M9 反差 Standard 代表 Acros100。
- M9 合并版同时包含黑白和彩色；MM 只有黑白。
- 安装前请确认机型和基础固件版本。

---

## 免责声明

本项目为非官方修改固件，刷机有风险，请自行承担；务必保留官方固件用于回滚。Leica、M9、M Monochrom 及胶片名称均为各自所有者的商标。

---

## 赞助支持

<img width="571" height="397" alt="sponsor_new" src="https://github.com/user-attachments/assets/3a843bc6-c1d7-41a2-aca2-674a0fbdfbee" />

