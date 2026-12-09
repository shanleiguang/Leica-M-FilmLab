### Leica M9 黑白胶片风格自制固件包

- 基础固件：Leica M9/M9P **1.216**
- 本包版本：**v0.1.0-bw01** bw01代表内置黑白胶片组合编号
- 安装文件：`m9-1_216_v01_bw01.upd`
- SHA-256：`80c37092…`（完整值见 `SHA256SUMS`）
- 与 Leica 无关联。

#### 1. 基本原理

**M9 机内黑白的处理链：**

```
raw → 扣黑位 → 白平衡 → Rec.709 亮度 → 2048 点色调曲线 → JPEG
```

黑白路径**不经过 3×3 色彩矩阵**，所以“黑白胶片风格”本质上是换一条**色调曲线**。固件中共有 **20 条曲线 = 4 组 × 5 个 Contrast 档**，每档 2048 字节：

| 曲线组 | 用途 |
|---|---|
| group 0 / 1 | 预览 / 旧路径 / 非 sRGB（未完全确认） |
| **group 2** | **sRGB** 黑白**和**彩色 JPEG |
| **group 3** | **Adobe RGB** 黑白**和**彩色 JPEG |

关键点：同一个 ColorSpace 下，黑白和彩色**共用曲线组**。

#### 2、定制固件内容

- 把 4 条胶片曲线写进 Contrast 的 Low / Med-low / Med-high / High 四个档位；
- **Standard 档完全不动**；考虑实用性，保留`Contrast = Standard`不动，即保留原厂 JPG 直出的彩色/黑白风格。
- 色彩矩阵、亮度、黑位、降噪表、Saturation 菜单全部未动；
- 只改数据，不改 BF561 代码；CRC 合法。

**bw01 版本四种黑白胶片风格**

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

### 3. 安装与回滚

1. **备份官方固件 `m9-1_216.upd`**，用于回滚。
2. 把 `m9-1_216_v01_bw01.upd` 改名为 **`m9-1_216.upd`**。
3. 放到 SD 卡**根目录**。
4. 电池充满（或接 AC），相机用英文菜单。
5. `SET → Firmware → Update`。
6. 更新约 3–5 分钟，**不要断电**。

### 4、其他说明

- Contrast 中虽名称和参数更新为黑白胶片，但彩色 JPG 拍摄仍可选用，且也会略带胶片风格。
- 这个包只改色调曲线数据和 4 个 Contrast 菜单字串；Standard 与官方逐字节相同。
- 色彩矩阵、亮度、黑位、降噪表、Saturation 菜单均未改动。
- 目前只实测 sRGB 黑白；彩色和 Standard 基线待补。

### 5、免责声明

本项目是修改过的官方固件，风险自负。
