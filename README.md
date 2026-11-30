# agent-core

## AI梦幻乐园 · 网页小游戏集成平台

「AI梦幻乐园」是这个仓库里的网站：一个**网页小游戏集成平台**。
打开 [`index.html`](./index.html) 就是乐园首页，每款小游戏都是园里的一个「游乐项目」，
点开即玩，不用安装、不用注册。

| 预览 | |
| --- | --- |
| 乐园首页 | ![乐园首页](docs/screenshots/home-after-hero.png) |
| 游乐项目 · 霓虹打砖块 | ![霓虹打砖块](assets/neon-breakout-cover.png) |
| 游乐项目 · 霓虹俄罗斯方块 | ![霓虹俄罗斯方块](assets/neon-tetris-cover.png) |

### 目录结构

```text
index.html                     乐园首页（网站首页，游戏入口）
games/
  neon-breakout/
    index.html                 霓虹打砖块（零依赖单文件小游戏）
  neon-tetris/
    index.html                 霓虹俄罗斯方块（零依赖单文件小游戏）
assets/                        首页用到的图片（游戏封面等）
docs/screenshots/              界面截图（前后对比证据）
```

### 运行方式

直接用浏览器打开 `index.html`；或起一个静态服务器：

```bash
python3 -m http.server 8000
# 打开 http://127.0.0.1:8000/
```

### 怎么加一款新游戏

1. 在 `games/<游戏名>/index.html` 放一个零依赖的单文件网页游戏（离线可玩）；
2. 在游戏页面顶部加一条返回链接，指回乐园首页（`../../index.html`）；
3. 在首页 `index.html` 的「游乐项目」区域加上这个游戏的卡片和封面图；
4. 从首页点进游戏、再返回，确认整个链路能走通。

### 游乐项目

- **霓虹打砖块**：反弹小球击碎砖块，5 个关卡递进加速，带道具、连击加分、音效，
  支持键盘 / 鼠标 / 触屏，最高分保存在浏览器 `localStorage`。
  详见 [`games/neon-breakout/index.html`](./games/neon-breakout/index.html)，
  在游戏内加 `?autostart=1` 可自动开局（便于截图 / 冒烟测试）。
- **霓虹俄罗斯方块**：经典俄罗斯方块玩法，7 种方块 + 7-bag 随机、旋转踢墙、
  幽灵落点、暂存与下一块预览，消 10 行升一级、越玩越快，支持键盘 / 触屏，
  最高分保存在浏览器 `localStorage`。
  详见 [`games/neon-tetris/index.html`](./games/neon-tetris/index.html)，
  同样支持 `?autostart=1` 自动开局。
