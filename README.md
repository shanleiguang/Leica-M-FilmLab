### Leica M9 胶片风格自制固件包

- 基础固件：Leica M9/M9P **1.216**
- 黑白、彩色、合并版三个版本

| 版本 | 内容 | 安装文件 | SHA-256 |
|---|---|---|---|
| **黑白** `v0.1_bw01` | 4 条黑白胶片曲线；彩色保持官方 | `m9-1_216_v01_bw01.upd` | `80c37092…` |
| **彩色** `v0.1_color01` | 4 个彩色 look：曲线 + 矩阵 | `m9-1_216_v01_color01.upd` | `b2510de8…` |
| **合并版** `v0.1_combined` | 一套固件：4 黑白 + 4 彩色 + Vintage | `m9-1_216_v01_combined.upd` | `594e5872…` |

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
| **group 0** | **黑白 sRGB** |
| **group 1** | **黑白 Adobe RGB** |
| **group 2** | **彩色 sRGB** |
| **group 3** | **彩色 Adobe RGB** |

关键点：

- 黑白和彩色**分开使用曲线组**：黑白 group 0/1，彩色 group 2/3。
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

---

#### 3. 彩色版 `v0.1_color01`

彩色版把 4 个 look 同时写进 **Contrast** 和 **Saturation** 两个菜单：

- **Contrast** 选色调曲线
- **Saturation** 选色彩矩阵

| 档位 | 菜单 | 底片 | 风格 |
|---|---|---|---|
| Low | `Gold200` | Kodak Gold 200 | 暖调、黄友好负片 |
| Med-low | `Portra400` | Kodak Portra 400 | 柔和、肤色温和 |
| **Standard** | `Standard` | 官方 Leica M9 | **完全没动** |
| Med-high | `Ektar100` | Kodak Ektar 100 | 红绿饱和负片 |
| High | `E100VS` | Kodak Ektachrome E100VS | 高饱和、强反转片 |

**注意事项**

- `Standard` + `Standard` = 官方彩色
- `Gold200` + `Gold200` = 完整 Gold 200
- 两个菜单选不同名字是**未定义效果**，不建议使用

**彩色版注意**

- sRGB 矩阵映射已实测：M1 / M3 / M5 / M7 / M9
- Adobe 已构建但未实测：预期 M11 / M13 / M15 / M17 / M19；如果 Adobe 颜色不对，需要再做一次 Adobe probe
- 彩色曲线使用 Tlog 显示曲线；数字化 CSV 只做桌面参考
- `E100VS` 目前是 Tlog 参数（γ 1.5、饱和 1.5），尚无数字化 datasheet CSV
- 彩色样图是桌面模拟；机内彩色实测是下一步

**效果图**

<img width="1322" height="1366" alt="candidates-redfu-3x3" src="https://github.com/user-attachments/assets/dbb4cbe0-fe3d-4507-a35f-b190fd22da47" />

---

#### 4. 合并版 `v0.1_combined`

一套固件同时包含黑白和彩色，不需要重刷切换：

| Group | 路径 | 内容 |
|---|---|---|
| 0 | 黑白 sRGB | T-Max 100 / Delta 3200 / Double-X 5222 / Tri-X 400 |
| 1 | 黑白 Adobe | 同上四条黑白曲线 |
| 2 | 彩色 sRGB | Gold200 / Portra400 / Ektar100 / E100VS + M1/M3/M7/M9 |
| 3 | 彩色 Adobe | 同上四条彩色曲线 + M11/M13/M17/M19 |

Contrast 使用“彩色在前”的合并名：

| Contrast | 彩色模式（Saturation 选彩色名） | 黑白模式（Saturation 选 B&W / Vintage） |
|---|---|---|
| `Gold/TM` | Gold200 | T-Max 100 |
| `Portra/3200` | Portra400 | Delta 3200 |
| **`Standard`** | **官方** | **官方** |
| `Ektar/5222` | Ektar100 | Double-X 5222 |
| `VS/TriX` | E100VS | Tri-X 400 |

用法：

- 彩色：Saturation 选彩色名，Contrast 选同一行的合并名
- 黑白：Saturation 选 `B&W` 或 `Vintage B&W`，Contrast 选同一行
- `Standard + Standard` = 官方

**机内测试**

- 黑白：四组全部匹配 group0 的 slot0/1/3/4，RMSE **1.26–1.33**，确认通过。
- 彩色：白纸相对测试通过；四个矩阵/菜单组合都产生不同结果。Portra 最柔，E100VS 最强，Gold/Ektar 居中。
- 绝对色准尚未用 ColorChecker 认证；Adobe 矩阵是预期映射，尚未单独 probe。

![combined B&W + colour](docs/assets/combined-test-srgb.jpg)

![colour white-paper test](docs/assets/combined-chart-srgb.jpg)

#### 5. 安装与回滚

<img width="660" alt="IMG_1545" src="https://github.com/user-attachments/assets/69056792-6530-4614-8185-574f2ec1a7de" />

1. **备份官方固件 `m9-1_216.upd`**，用于回滚。
2. 选择版本：
   - 黑白：`m9-1_216_v01_bw01.upd`
   - 彩色：`m9-1_216_v01_color01.upd`
   - 合并版：`m9-1_216_v01_combined.upd`
3. 改名为 **`m9-1_216.upd`**。
4. 放到 SD 卡**根目录**。
5. 电池充满（或接 AC），相机用英文菜单。
6. `SET → Firmware → Update`。
7. 更新约 3–5 分钟，**不要断电**。

**回滚**：把官方 `m9-1_216.upd` 放回卡根目录，按同样流程再刷一次。

---

#### 6、其他说明

- bw01 里 Contrast 名称和参数是黑白胶片，但彩色 JPG 仍可拍，且会略带胶片风格。
- color01 里 Standard 与官方逐字节相同；四个彩色名字只用于彩色 look。
- 三个版本都只改数据，不改 BF561 代码。
- bw01 的 sRGB 黑白已实测；Adobe 黑白使用 group 1，也已用 color01 验证。
- combined 的黑白 group0/1 已验证；彩色是功能性相对验证，绝对色准待 ColorChecker。
- combined 已在机内验证：黑白精确匹配，彩色功能性相对验证通过。

---

#### 7、免责声明

本项目是修改过的官方固件，风险自负。  
