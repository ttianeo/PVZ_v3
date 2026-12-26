<div align="center">

<h1>🌻 植物大战僵尸（声控版） · PVZ_v3</h1>

<p>
  <strong>基于 HTML5 Canvas、CreateJS 与 Web Speech API 实现的网页端声控《植物大战僵尸》</strong>
</p>

<p>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MITNC--1.1-red.svg" alt="License: MITNC-1.1" />
  </a>
  <img src="https://img.shields.io/badge/Program-100%25%20Human--Written-2ea44f.svg" alt="100% Human-Written" />
  <img src="https://img.shields.io/badge/Engine-CreateJS-1f6feb.svg" alt="Engine: CreateJS" />
  <img src="https://img.shields.io/badge/Voice-Web%20Speech%20API-f59e0b.svg" alt="Web Speech API" />
  <img src="https://img.shields.io/badge/Language-JavaScript%20(ES%20Modules)-f7df1e.svg" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Browser-Chrome%20Recommended-4285F4.svg" alt="Chrome Recommended" />
</p>

<p>
  <a href="#项目简介">项目简介</a> ·
  <a href="#纯人类编程声明">纯人类编程声明</a> ·
  <a href="#核心特性">核心特性</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#操作与语音指令">操作与语音指令</a> ·
  <a href="#植物与实体图鉴">植物与实体图鉴</a> ·
  <a href="#许可证">许可证</a>
</p>

<img src="./assets/imgs/StartGameBG.png" alt="植物大战僵尸（声控版）游戏画面预览" width="680" />

</div>

---

## 目录

- [项目简介](#项目简介)
- [纯人类编程声明](#纯人类编程声明)
- [核心特性](#核心特性)
- [游戏流程与关卡设计](#游戏流程与关卡设计)
- [快速开始](#快速开始)
- [操作与语音指令](#操作与语音指令)
- [植物与实体图鉴](#植物与实体图鉴)
- [项目结构](#项目结构)
- [技术栈与第三方依赖](#技术栈与第三方依赖)
- [常见问题](#常见问题)
- [学术诚信与使用说明](#学术诚信与使用说明)
- [致谢与声明](#致谢与声明)
- [许可证](#许可证)

---

## 项目简介

**PVZ_v3（声控版植物大战僵尸）** 是杭州电子科技大学数字媒体技术专业《交互动画基础》课程设计作品。

项目采用原生 JavaScript（ES Modules）结合 CreateJS 动画框架与浏览器原生 Web Speech API（`webkitSpeechRecognition`）开发，**无需打包构建、无需后端服务**，只需通过静态 HTTP 服务即可在浏览器中运行。玩家既可以使用经典鼠标点击方式种植植物、收集阳光与铲除植物，也可以直接通过中文普通话语音指令完成全程操作。

---

## 纯人类编程声明

> **100% 人类手工编程制作**
>
> 本程序**完全由人类编程制作**。仓库中全部游戏逻辑、动画编排、语音正则匹配、状态管理及页面交互源代码（`index.html` 与 `js/` 目录下所有模块），均由人类开发者在 2022 年 11 月至 12 月期间独立构思、逐行手写并手动调试完成，**未使用任何 AI 编程工具或大语言模型生成代码**。

你可以在本仓库的 Git 提交历史中查阅完整的开发演进记录（自 `2022-11-22` 初始提交至 `2022-12-07` 功能收尾）。

---

## 核心特性

- **语音 + 鼠标双模交互**：支持中文普通话（`cmn-Hans-CN`）实时连续语音识别与经典鼠标点选两种操控方式，并可在页面实时查看当前识别到的指令与关卡可用指令提示。
- **零构建纯前端架构**：基于标准 HTML5 Canvas（`900 × 600`）与 ES Modules 组织模块，内置 CreateJS 四大组件，开箱即用。
- **完整动画与音效反馈**：预加载全部图片与音频资源，包含片头背景巡览、铺草坪卷轴过渡动画（`SodRoll`）、植物待机/射击、僵尸行走/啃食/死亡动画以及循环背景音乐。
- **7 种植物与防御机制**：涵盖豌豆射手、向日葵、樱桃炸弹、坚果墙、双向日葵、机枪射手与双发射手，并配备铲子工具与草坪小推车（`LawnMower`）终极防线。
- **实时状态与冷却管理**：内置阳光数值统计、卡片冷却倒计时、植物生命值检测与场景容器分层（`bgContainer` / `uiContainer` / `plantContainer` / `gameContainer`）。

---

## 游戏流程与关卡设计

游戏包含两个递进关卡与完整的场景切换流程：

1. **启动界面（`GameStart`）**：展示主菜单背景与「进入游戏」遮罩，点击后播放背景音乐并激活音频与语音识别服务；可通过点击或说出「开始游戏」进入选关页。
2. **模式选择（`GameChoose`）**：展示冒险模式入口按钮（含悬停与闪烁精灵图动画）；点击按钮或说出「开始冒险」后淡入过渡并进入第一关（说出「返回」可回到启动界面）。
3. **第一关（`Game001`）**：单行草坪场景（第 3 行），播放镜头平移、假僵尸预览与铺草坪动画。提供豌豆射手、铲子与单行小推车，击败本关僵尸后自动过渡至第二关。
4. **第二关（`GameAll`）**：完整 `5 × 9` 草坪场景，开放全部 7 种植物卡片、铲子及 5 辆小推车，共生成 10 只僵尸分布于 5 条道次，考验综合排兵布阵与语音指令反应速度。

---

## 快速开始

### 环境要求

- **浏览器**：推荐使用最新版 **Google Chrome**（程序使用 `webkitSpeechRecognition` 接口，其他浏览器可能不兼容语音功能）。
- **硬件**：可用麦克风（如需体验语音控制；纯鼠标操作不受影响）。
- **运行方式**：由于项目使用 ES Modules（`<script type="module">`），请通过 **本地 HTTP 服务** 访问，而非直接双击打开 `index.html`。

### 本地运行

1. **克隆仓库**

   ```bash
   git clone https://github.com/ttianeo/PVZ_v3.git
   cd PVZ_v3
   ```

2. **启动静态 HTTP 服务**（任选其一）

   ```bash
   # 使用 Python 3
   python3 -m http.server 8080

   # 或使用 Node.js
   npx serve -l 8080 .
   ```

3. **打开浏览器访问**

   ```text
   http://localhost:8080
   ```

4. **配置麦克风权限（重要）**

   在非 HTTPS 环境下（如局域网 IP 访问）使用语音识别时，请按照页面提示进行设置：

   1. 在 Chrome 地址栏打开 `chrome://flags/#unsafely-treat-insecure-origin-as-secure`；
   2. 将该选项设为 **Enabled**，并填入运行本项目的完整 URL（例如 `http://localhost:8080` 或局域网地址）；
   3. 重启 Chrome 并重新打开页面，点击允许麦克风权限；
   4. 点击页面中的 **「进入游戏」** 即可启动背景音乐与语音监听。

   > 若中途出现无法识别语音的情况，可点击页面下方的 **「重新激活音频服务」** 按钮重新启动 `window.speech.start()`。

---

## 操作与语音指令

本项目支持 **语音交互** 与 **鼠标交互** 并行操作。语音识别语言固定为简体中文（`cmn-Hans-CN`），行列范围支持阿拉伯数字或中文数字（如 `1~5` / `一~五`、`1~9` / `一~九`）。

> 提示：程序内部通过 `land[rowNumber - 1][colNumber - 1]` 索引格子，语音口述时**推荐使用阿拉伯数字**（例如「在第3行第4列种植豌豆射手」），以确保识别和匹配最稳定。

### 菜单与全局指令

| 场景 | 语音指令 | 对应鼠标操作 | 效果说明 |
| :--- | :--- | :--- | :--- |
| 启动界面 | `开始游戏` | 点击「开始游戏」文字 | 进入选关界面 |
| 选关界面 | `开始冒险` | 点击「开始冒险」按钮 | 进入第一关并切换游戏内语音监听 |
| 选关界面 | `返回` | — | 返回启动界面 |
| 局内全局 | `收集太阳` | 点击掉落的阳光 | 收集场上全部阳光（每颗 `+25`） |

### 局内种植与铲除指令

| 操作类型 | 指令模板 | 示例 |
| :--- | :--- | :--- |
| 种植植物 | `在第m行第n列种植<植物名>` | `在第3行第4列种植豌豆射手` |
| 铲除植物 | `移除第m行第n列的植物` / `铲除第m行第n列的植物` | `移除第3行第4列的植物` |

支持的植物关键词：`豌豆射手`、`向日葵`、`樱桃炸弹`（匹配含「樱桃」的词）、`坚果墙`（匹配含「坚果」的词）、`双向日葵`、`机枪射手`、`双发射手`。

- 第一关仅开放第 `3` 行可种植区域，可用植物为 **豌豆射手**；
- 第二关开放第 `1~5` 行 × 第 `1~9` 列完整草坪与全部 7 种植物。

---

## 植物与实体图鉴

以下数值直接整理自 `js/VideoCuts/` 与 `js/Storage/Storage.js` 源码实现：

| 卡片 | 植物名称 | 源码模块 | 阳光消耗 | 生命值 | 冷却计数 | 攻击 / 产出特性 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| <img src="./assets/imgs/Cards/SunFlower.png" width="75" alt="向日葵" /> | **向日葵** | `SunFlower.js` | `50` | `9` | `10` | 首次 `500` tick，此后每 `200` tick 产出 1 颗阳光 |
| <img src="./assets/imgs/Cards/TwinSunflower.png" width="75" alt="双向日葵" /> | **双向日葵** | `TwinSunflower.js` | `150` | `9` | `10` | 每 `300` tick 产出 2 颗阳光 |
| <img src="./assets/imgs/Cards/PeaShooter.png" width="75" alt="豌豆射手" /> | **豌豆射手** | `PeaShooter.js` | `100` | `9` | `10` | 射程 `700`，每 `50` tick 发射 1 颗豌豆（伤害 `1`） |
| <img src="./assets/imgs/Cards/Repeater.png" width="75" alt="双发射手" /> | **双发射手** | `Repeater.js` | `200`¹ | `9` | `10` | 射程 `700`，每 `50` tick 连续发射 2 颗豌豆 |
| <img src="./assets/imgs/Cards/GatlingPea.png" width="75" alt="机枪射手" /> | **机枪射手** | `GatlingPea.js` | `250` | `9` | `10` | 射程 `700`，每 `10` tick 高频发射 1 颗豌豆 |
| <img src="./assets/imgs/Cards/WallNut.png" width="75" alt="坚果墙" /> | **坚果墙** | `WallNut.js` | `50` | `70` | `25` | 高生命防御植物；血量降至 `30`、`10` 时切换破损贴图 |
| <img src="./assets/imgs/Cards/CherryBomb.png" width="75" alt="樱桃炸弹" /> | **樱桃炸弹** | `CherryBomb.js` | `150` | `9` | `20` | 种植后延迟引爆，秒杀周围区域内僵尸（含焦黑死亡动画） |

> 注¹：双发射手卡片点击种植消耗 `200` 阳光，语音指令分支当前扣除 `150` 阳光。冷却计数每 `600ms` 递减 `1`（即 `10` 约 `6s`，`20` 约 `12s`，`25` 约 `15s`）。初始阳光为 `30000`（`Storage.js`），便于演示与语音体验。

其他核心实体：

- **普通僵尸（`Zombie.js`）**：生命值 `8`，具备行走、啃食植物、受击与两种死亡动画（常规倒地 / 爆炸灰烬）。
- **阳光（`Sun.js`）**：点击或通过「收集太阳」指令收集，每颗增加 `25` 点阳光。
- **小推车（`Car.js`）**：每条已开启草坪左侧配备一辆，僵尸触及后启动并清除该行僵尸。
- **铲子（`Shovel.js`）**：鼠标拖动/点击或通过语音指令移除已种植的植物。

---

## 项目结构

```text
PVZ_v3/
├── assets/                     # 游戏静态资源
│   ├── imgs/
│   │   ├── BackGroundS/        # 关卡草坪背景图（BG0S / BG1S / BG5S）
│   │   ├── Cards/              # 7 种植物卡片图片
│   │   ├── Plants/             # 植物精灵图与子弹/爆炸素材
│   │   ├── Zombies/            # 僵尸行走、啃食、死亡精灵图
│   │   └── *.png / *.gif / favicon.ico  # 界面UI、阳光、铲子、小推车、草卷等
│   └── sounds/
│       └── MainBGM.mp3         # 游戏主背景音乐
├── js/                         # 纯人类编写的游戏源码（ES Modules）
│   ├── App.js                  # 入口文件：资源预加载、舞台容器与菜单语音初始化
│   ├── GameStart/
│   │   └── GameStart.js        # 启动主界面场景
│   ├── GameChoose/
│   │   └── GameChoose.js       # 冒险模式选关场景与过场动画
│   ├── Game001/
│   │   └── Game001.js          # 第一关（单行草坪）逻辑与铺草坪动画
│   ├── GameAll/
│   │   └── GameAll.js          # 第二关（五行全阵容）逻辑
│   ├── Storage/
│   │   └── Storage.js          # GameData / LandUnit 全局数据与地块网格管理
│   └── VideoCuts/              # 游戏实体与卡片模块（植物、子弹、阳光、僵尸、小推车、铲子）
├── libs/                       # 内置 CreateJS 第三方运行库
│   ├── easeljs.js              # Canvas 渲染、容器、精灵与交互事件
│   ├── preloadjs.js            # 图片与音频资源预加载队列
│   ├── soundjs.js              # 音频管理支持
│   └── tweenjs.js              # 补间动画引擎
├── index.html                  # 页面入口、Canvas 与语音提示 UI
├── LICENSE                     # MITNC-1.1 许可证全文
├── README.md                   # 项目说明文档
└── 课程设计报告模板.doc        # 课程设计文档模板
```

---

## 技术栈与第三方依赖

| 组件 | 用途 | 来源 / 说明 |
| :--- | :--- | :--- |
| **HTML5 Canvas + ES Modules** | 画面绘制与原生模块化组织 | 浏览器标准 |
| **Web Speech API (`webkitSpeechRecognition`)** | 中文普通话连续语音识别 | 浏览器原生接口（Chrome） |
| **EaselJS** | 舞台分层、精灵动画（`SpriteSheet`）、鼠标事件 | [CreateJS](https://createjs.com/)（内置于 `libs/easeljs.js`） |
| **PreloadJS** | 统一预加载图片与背景音乐资源 | [CreateJS](https://createjs.com/)（内置于 `libs/preloadjs.js`） |
| **SoundJS** | 音频播放支持 | [CreateJS](https://createjs.com/)（内置于 `libs/soundjs.js`） |
| **TweenJS** | 镜头平移、铺草坪卷轴、淡入淡出、阳光下落动画 | [CreateJS](https://createjs.com/)（内置于 `libs/tweenjs.js`） |

---

## 常见问题

<details>
<summary><strong>1. 直接双击 <code>index.html</code> 后画面黑屏或无法加载模块？</strong></summary>

项目使用 ES Modules（<code>&lt;script type="module"&gt;</code>），浏览器出于安全策略会拦截 <code>file://</code> 协议下的模块导入与资源预加载。请按照「<a href="#本地运行">本地运行</a>」使用 Python 或 Node.js 启动本地 HTTP 服务后访问 <code>http://localhost:8080</code>。
</details>

<details>
<summary><strong>2. 语音识别没有反应或提示未授予麦克风权限？</strong></summary>

- 请确认使用 <strong>Google Chrome</strong> 浏览器，并在地址栏左侧权限设置中允许麦克风；
- 若通过非 <code>localhost</code> 的 HTTP 地址访问，请将地址加入 <code>chrome://flags/#unsafely-treat-insecure-origin-as-secure</code> 后重启浏览器；
- 若网络或浏览器休眠导致语音中断，可点击页面下方的 <strong>「重新激活音频服务」</strong> 按钮；
- <code>webkitSpeechRecognition</code> 在部分网络环境下依赖浏览器厂商的云端语音识别服务，如无法连接可直接使用鼠标交互游玩。
</details>

<details>
<summary><strong>3. 为什么说出「在第3行第4列种植向日葵」没反应？</strong></summary>

- 请检查当前是否处于<strong>第一关</strong>：第一关仅开放第 3 行且只配备豌豆射手，完整 5 行草坪与全部 7 种植物需进入<strong>第二关</strong>体验；
- 语音识别结果有时会将数字转写为中文数字，若触发失败可尝试发音清晰并重新点击「重新激活音频服务」。
</details>

<details>
<summary><strong>4. 为什么初始阳光有 <code>30000</code>？</strong></summary>

<code>js/Storage/Storage.js</code> 中将初始阳光设为 <code>30000</code>，方便在课程展示与声控测试时快速种植各类植物，无需等待阳光积累。
</details>

---

## 学术诚信与使用说明

本项目最初作为杭州电子科技大学数字媒体技术专业《交互动画基础》课程设计作品发布，旨在分享实现思路与学习参考：

- 欢迎阅读源码、交流想法、研究交互设计或进行二次创作；
- **切勿抄袭**：请勿将本项目代码直接作为课程作业、毕业设计或考试成果提交。

---

## 致谢与声明

- 感谢 **杭州电子科技大学 数字媒体技术专业《交互动画基础》** 课程提供的创作背景。
- `libs/` 目录下的 [CreateJS](https://createjs.com/)（EaselJS、PreloadJS、SoundJS、TweenJS）遵循其原始版权与许可协议（Copyright (c) 2010 gskinner.com, inc.），不在 MITNC-1.1 重新授权范围内。
- 游戏中使用的《植物大战僵尸》相关美术与音频素材版权归原作者所有，本项目仅用于课程学习与技术演示。
- 如发现问题或有改进建议，欢迎通过 GitHub [Issues](https://github.com/ttianeo/PVZ_v3/issues) 交流反馈。

---

## 许可证

本项目原创源代码及文档采用 **[MIT + No Capture License (MITNC-1.1)](./LICENSE)** 许可协议。

[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-red.svg)](https://github.com/the-shop/mitnc/blob/v1.1/LICENSE)

- **协议标识符**：`SPDX-License-Identifier: LicenseRef-MITNC-1.1`
- **版权声明**：`Copyright (c) 2022-2026 Tianeo`
- **协议性质**：Source-Available License（源码可用协议，**非 OSI 认证的开源协议**）。

### 核心条款摘要（以英文原文为准）

- **对非排除方完全宽松免费**：这里的 `NC` 指 **No Capture（禁止攫取/圈占）**，**并非** Creative Commons 的非商业限制（NonCommercial）。任何未被排除的个人、团队、高校及企业均可免费使用、复制、修改、合并、发布、分发、再许可甚至商业使用本项目。
- **权利保留与排除规则**：本协议明确保留所有文本与数据挖掘权利（含欧盟指令 `EU 2019/790 Art. 4(3)` 及全球等效法规）。对于基于公开第三方作品训练通用/基础 AI 模型，并实施**不对称研究限制**或**不对称 VIP 门控**的实体及其受控集团（Excluded Party），本协议不授予任何许可；若其连续 30 天公开且可验证地停止相关行为，则后续权利可依约自动恢复。
- **保留声明与免责**：任何副本或衍生作品（Covered Artifact）均须保留版权声明、完整 `LICENSE` 文本及 SPDX 标识符。本软件按「原样」（AS IS）提供，不附带任何明示或暗示的担保。

完整且具法律效力的条款请参阅本仓库根目录的 [`LICENSE`](./LICENSE) 文件或官方协议页面 [the-shop/mitnc (v1.1)](https://github.com/the-shop/mitnc/blob/v1.1/LICENSE)。

> 本摘要仅供参考，不构成法律意见；如本摘要与英文许可证原文存在差异，以 [`LICENSE`](./LICENSE) 原文为准。

---

<div align="center">
  <sub>Made with ❤️ by a human · Licensed under <a href="./LICENSE">MITNC-1.1</a></sub>
</div>
