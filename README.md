# agent-core

零依赖、单文件的 Web 小游戏站点：每个游戏是一个独立的 HTML 页面，直接用浏览器打开即可游玩，无需安装、无需构建。
页头的游戏切换栏可在游戏之间互相跳转，后续会继续扩充更多小游戏。

| 游戏 | 页面 | 预览 |
| --- | --- | --- |
| 霓虹打砖块 | [`index.html`](./index.html) | ![霓虹打砖块](docs/screenshots/after-start.png) |
| 霓虹俄罗斯方块 | [`tetris.html`](./tetris.html) | ![霓虹俄罗斯方块](docs/screenshots/after-tetris-start.png) |

## 霓虹打砖块（[`index.html`](./index.html)）

一个**零依赖、单文件**的 Web 小游戏：霓虹风格的打砖块（Breakout）。

| 预览 | |
| --- | --- |
| 开始界面 | ![开始界面](docs/screenshots/after-start.png) |
| 游戏进行 | ![游戏进行](docs/screenshots/after-gameplay.png) |

### 特性

- **单文件 / 零依赖**：所有渲染、物理、音效、UI 都在 `index.html` 内，离线可用。
- **多端操作**：键盘（`←` `→` / `A` `D` 移动，`空格` 发射）、鼠标移动挡板、移动端触屏拖动。
- **完整玩法**：反弹小球击碎砖块、双血砖块、连击加分、5 个关卡递进加速、3 条生命。
- **道具系统**：加宽挡板、子弹时间、额外生命、双倍得分。
- **表现力**：霓虹辉光、粒子特效、小球拖尾、屏幕震动、WebAudio 音效（可静音）。
- **本地记录**：最高分保存在浏览器 `localStorage`。

### 操作说明

| 按键 | 作用 |
| --- | --- |
| `←` `→` / `A` `D` | 左右移动挡板 |
| `空格` / 点击 | 发射小球 / 开始 / 继续 |
| `P` / `Esc` | 暂停 / 继续 |
| `R` | 重新开始 |
| `M` | 静音 / 开启声音 |

## 霓虹俄罗斯方块（[`tetris.html`](./tetris.html)）

一个**零依赖、单文件**的 Web 小游戏：霓虹风格的俄罗斯方块（Tetris）。

| 预览 | |
| --- | --- |
| 开始界面 | ![开始界面](docs/screenshots/after-tetris-start.png) |
| 游戏进行 | ![游戏进行](docs/screenshots/after-tetris-gameplay.png) |
| 移动端 | ![移动端](docs/screenshots/after-tetris-mobile.png) |

### 特性

- **单文件 / 零依赖**：所有渲染、玩法、音效、UI 都在 `tetris.html` 内，离线可用。
- **完整玩法**：7 种标准方块、7-bag 随机、SRS 式旋转 + 踢墙、幽灵落点、暂存（Hold）、3 个下一块预览。
- **计分升级**：消 1 / 2 / 3 / 4 行得 100 / 300 / 500 / 800 × 等级；每 10 行升一级、下落速度递增；软降 / 硬降额外加分。
- **多端操作**：完整键盘映射；移动端触屏滑动（左右移动、下滑软降、上滑硬降、点按旋转）。
- **表现力**：霓虹辉光、消行粒子与闪烁、屏幕震动、WebAudio 音效（可静音）。
- **本地记录**：最高分保存在浏览器 `localStorage`。

### 操作说明

| 按键 | 作用 |
| --- | --- |
| `←` `→` / `A` `D` | 左右移动方块 |
| `↓` / `S` | 软降（加速下落） |
| `↑` / `W` / `X` | 顺时针旋转 |
| `Z` / `Ctrl` | 逆时针旋转 |
| `空格` | 硬降（立即落底） |
| `C` / `Shift` | 暂存 / 交换方块 |
| `P` / `Esc` | 暂停 / 继续 |
| `R` | 重新开始 |
| `M` | 静音 / 开启声音 |

## 运行方式

1. 用浏览器直接打开任一游戏页面（`index.html` 或 `tetris.html`）；或
2. 起一个静态服务器后访问，例如：

   ```bash
   python3 -m http.server 8000
   # 打开 http://127.0.0.1:8000/index.html 或 http://127.0.0.1:8000/tetris.html
   ```

> 提示：`index.html?autostart=1` 与 `tetris.html?autostart=1` 会自动开始一局，便于截图 / 冒烟测试。
