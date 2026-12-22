# 围棋 · Weiqi

单文件纯 JS 的网页围棋小游戏——打开就能下，不用注册、不用联网。
也是飞牛 fnOS 应用包 `weiqi.fpk` 的项目页。

![开局](screenshots/01-kaiju-19lu.png)

## 玩法

- 点击交叉点落子，你执黑先行，电脑执白
- 三档棋力：易 / 中 / 难
- 三种棋盘：9 路 / 13 路 / 19 路，贴目按尺寸自动设置（5.5 / 6.5 / 7.5）
- 完整实现提子、禁自杀、打劫规则
- 悔棋、停一手（pass）、认输、终局数子（中国规则：子 + 单方围空）
- 浅色 / 深色双主题，选择记住在本机
- 右侧 10 条围棋小常识轮播（可暂停、可点选）

## 直接玩

- 在线：<https://lt91888.github.io/weiqi/>
- 离线：下载 `index.html` 双击打开即可（单个文件，零依赖）

## 飞牛 fnOS 应用

- 应用包：`weiqi.fpk`（需在应用中心手动安装；依赖 `nodejs_v22`）
- 网关路径：`https://<NAS>:5666/app/weiqi/`
- 服务端：`server/server.js` 零依赖 Node 静态服务，只读 `www/`，监听 `app.sock`（Unix socket）
- 数据全部在浏览器 localStorage，服务端无存储

## 截图

| 19 路开局 | 19 路中盘 | 9 路 · 浅色主题 |
|---|---|---|
| ![](screenshots/01-kaiju-19lu.png) | ![](screenshots/02-zhongpan-19lu.png) | ![](screenshots/03-9lu-light.png) |

## 技术说明

- 游戏本体是单个 `index.html`（内联 CSS/JS，零外部请求，二维码为 base64）
- 规则引擎与 AI 用纯函数写成，可直接在 Node 里 `require` 做回归测试
- AI：易档带随机、中档蒙特卡洛、难档加大模拟量并做死活判断
- 无账号、无广告、无内购、无网络请求

## 许可

仅供个人学习与娱乐使用。代码版权归作者所有，转载/商用请先联系。
