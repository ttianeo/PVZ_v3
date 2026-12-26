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
