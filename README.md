### Leica M9 胶片风格自制固件包

- 基础固件：Leica M9/M9P **1.216**
- 与 Leica 无关联
- 两个独立版本，**不能同时装**，切换需要重新刷机：

| 版本 | 内容 | 安装文件 | SHA-256 |
|---|---|---|---|
| **黑白** `v0.1_bw01` | 4 条黑白胶片曲线；彩色保持官方 | `m9-1_216_v01_bw01.upd` | `80c37092…` |
| **彩色** `v0.1_color01` | 4 个彩色 look：曲线 + 矩阵，sRGB/Adobe 双空间 | `m9-1_216_v01_color01.upd` | `b2510de8…` |

完整 SHA-256 见各 Release 的 `SHA256SUMS`。

---

#### 1. 基本原理

**M9 机内的处理链：**

```
raw → 扣黑位 → 白平衡 → Rec.709 亮度 → 2048 点色调曲线 → JPEG
```

黑白路径**不经过 3×3 色彩矩阵**，所以“黑白胶片风格”本质上是换一条**色调曲线**。
彩色路径则同时使用 **3×3 色彩矩阵 + 色调曲线**。

固件中共有：

- **20 条曲线 = 4 组 × 5 个 Contrast 档**，每档 2048 字节
- **20 个色彩矩阵 = sRGB / Adobe 两个 bank × 5 档**

| 曲线组 | 用途 |
|---|---|
| group 0 / 1 | 预览 / 旧路径 / 非 sRGB（未完全确认） |
| **group 2** | **sRGB** 黑白**和**彩色 JPEG |
| **group 3** | **Adobe RGB** 黑白**和**彩色 JPEG |

关键点：

- 同一个 ColorSpace 下，黑白和彩色**共用曲线组**。
- `Standard` 档始终与官方逐字节相同，是参考和安全回退。

---

#### 2. 黑白版 `v0.1_bw01`

- 把 4 条胶片曲线写进 Contrast 的 Low / Med-low / Med-high / High 四个档位；
- **Standard 档完全不动**；保留 `Contrast = Standard` 即官方 JPG 直出的彩色/黑白风格；
- 色彩矩阵、亮度、黑位、降噪表、Saturation 菜单全部未动；
- 只改数据，不改 BF561 代码；CRC 合法。

**bw01 四种黑白胶片风格**

| 档位 | 菜单 | 底片 | 风格 |
|---|---|---|---|
| Low | `TMax100` | Kodak T-Max 100 | 细颗粒、干净、略亮 |
| Med-low | `Delta3200` | Ilford Delta 3200 | 粗颗粒、阴影抬升、低反差 |
| **Standard** | `Standard` | 官方 Leica M9 | **完全没动** |
| Med-high | `DoubleX5222` | Kodak Double-X 5222 | 电影灰、层次多 |
| High | `TriX400` | Kodak Tri-X 400 | 中段厚、暗部有力 |

说明：排序与原档位描述字符串长度限制及反差强度有关。

**效果图**

<img width="1270" height="1244" alt="v2-bw-srgb" src="https://github.com/user-attachments/assets/7feef715-4881-4b15-ac04-a58467a8c629" />

<img width="1770" height="396" alt="v2-delta3200" src="https://github.com/user-attachments/assets/0ffd2336-606d-4c28-b717-fa491fe2ed2e" />

<img width="1770" height="396" alt="v2-doublex5222" src="https://github.com/user-attachments/assets/b1c874c0-b88e-4379-aa49-c09e0387d1c6" />

<img width="1770" height="396" alt="v2-tmax100" src="https://github.com/user-attachments/assets/0d4c115d-f2e5-438a-8fdf-4670b1ae125e" />

<img width="1770" height="396" alt="v2-trix400" src="https://github.com/user-attachments/assets/4be74beb-063f-4078-a641-0ca1386e2924" />

**真机图**

<img width="1320" height="1308" alt="IMG_1545" src="https://github.com/user-attachments/assets/69056792-6530-4614-8185-574f2ec1a7de" />

---

#### 3. 彩色版 `v0.1_color01`

彩色版把 4 个 look 同时写进 **Contrast** 和 **Saturation** 两个菜单：

- **Contrast** 选色调曲线
- **Saturation** 选色彩矩阵

一个完整的 look 需要**两个菜单选同一个名字**。

| 档位 | 菜单 | 底片 | 风格 | sRGB 矩阵 |
|---|---|---|---|---|
| Low | `Gold200` | Kodak Gold 200 | 暖调、黄友好负片 | M1 |
| Med-low | `Portra400` | Kodak Portra 400 | 柔和、肤色温和 | M3 |
| **Standard** | `Standard` | 官方 Leica M9 | **完全没动** | M5 |
| Med-high | `Ektar100` | Kodak Ektar 100 | 红绿饱和负片 | M7 |
| High | `E100VS` | Kodak Ektachrome E100VS | 高饱和、强反转片 | M9 |

- sRGB：M1 / M3 / M5 / M7 / M9
- Adobe：M11 / M13 / M15 / M17 / M19
- `Standard` 的 c12/c17 曲线和 M5/M15 矩阵未动
- group 0/1 未动
- 菜单名全部无空格；`E100VS` 放在 High 的 8 字节槽

**菜单规则**

- `Standard` + `Standard` = 官方彩色，安全回退
- `Gold200` + `Gold200` = 完整 Gold 200
- 两个菜单选不同名字是**未定义效果**，不要用来判断 look

彩色曲线使用 **Tlog 显示曲线**，不是 datasheet 密度曲线直接进机内。
数字化 CSV 只做桌面参考。

**桌面打样**

![Kodak colour looks](docs/assets/color-four.jpg)

*同一张 DNG，Tlog + M5：官方 Standard、Gold 200、Portra 400、Ektar 100、E100VS。  
这是桌面模拟，不是机内 JPG。*

红色“福”场景 3×3 候选表：

![Colour film candidates](docs/assets/color-redfu-3x3.jpg)

*同一张 DNG，8 个候选 look，Tlog + M5；这是选片表，不是最终固件。*

**彩色版注意**

- sRGB 矩阵映射已实测：M1 / M3 / M5 / M7 / M9
- **Adobe 已构建但未实测**：预期 M11 / M13 / M15 / M17 / M19；如果 Adobe 颜色不对，需要再做一次 Adobe probe
- `E100VS` 目前是 Tlog 参数（γ 1.5、饱和 1.5），还没有数字化 E100VS datasheet CSV
- 彩色版**不是黑白版**；正式黑白请用 bw01，或在彩色版里保持 `Contrast = Standard` 拍官方黑白

---

#### 4. 安装与回滚

1. **备份官方固件 `m9-1_216.upd`**，用于回滚。
2. 选择版本：
   - 黑白：`m9-1_216_v01_bw01.upd`
   - 彩色：`m9-1_216_v01_color01.upd`
3. 改名为 **`m9-1_216.upd`**。
4. 放到 SD 卡**根目录**。
5. 电池充满（或接 AC），相机用英文菜单。
6. `SET → Firmware → Update`。
7. 更新约 3–5 分钟，**不要断电**。

**回滚**：把官方 `m9-1_216.upd` 放回卡根目录，按同样流程再刷一次。

M9 的 RedBoot/UART 恢复路径尚未验证；刷机风险自负。

**彩色版机内设置**

| 设置 | 值 |
|---|---|
| ColorSpace | sRGB（矩阵已实测）或 Adobe RGB（预期映射，未实测） |
| Contrast | `Gold200` / `Portra400` / `Standard` / `Ektar100` / `E100VS` |
| Saturation | **与 Contrast 同名** |
| 文件 | JPG fine + DNG Uncompressed |

---

#### 5、其他说明

- bw01 里 Contrast 名称和参数是黑白胶片，但彩色 JPG 仍可拍，且会略带胶片风格。
- color01 里 Standard 与官方逐字节相同；四个彩色名字只用于彩色 look。
- 两个版本都只改数据，不改 BF561 代码。
- 目前彩色版只有桌面打样；机内彩色实测是下一步。
- bw01 只实测了 sRGB 黑白；Adobe 黑白待补。

参考 SHA-256：

```
80c37092…  m9-1_216_v01_bw01.upd
b2510de8…  m9-1_216_v01_color01.upd
```

---

#### 6、免责声明

本项目是修改过的官方固件，风险自负。  
Leica、M9 和各胶片名称是各自所有者的商标；本项目与 Leica 无关联。
