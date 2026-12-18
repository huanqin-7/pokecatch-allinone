# Poke'Catch 全能助手 (Poke'Catch All-in-One Helper)

![Version](https://img.shields.io/badge/Version-v3.0.2-0ea5e9?style=flat-square) ![Game](https://img.shields.io/badge/Game%20Sync-v0.6.252-4ade80?style=flat-square) ![Manifest](https://img.shields.io/badge/Manifest-V3-6366f1?style=flat-square) ![Language](https://img.shields.io/badge/Language-%E4%B8%AD%E6%96%87%20%2F%20English-f59e0b?style=flat-square)

一款专为 **Poke'Catch Online** 打造的浏览器扩展辅助工具（by **huanqin7**）。集成全屏离线图鉴、隔离实战引擎沙盒推演、全套 Mega 宝石保底预测、地下通道寻优、首领配队、闪光/游戏厅透视与全站中英文一键切换，**100% 本地运行，不上传任何存档数据**。

> **English Summary:** A local-only Chrome/Edge (Manifest V3) companion extension for *Poke'Catch Online* featuring a full-screen 825-form Pokédex, isolated real-game battle/underground sandbox, v0.6.252 Mega Stone pity trackers, Boss team builder, RNG predictors, one-click ZH/EN bilingual switch, and built-in GitHub update checker.

---

## ✨ 核心功能

### 📖 全屏交互图鉴（825 形态离线秒开）

* **6 地区收集 & 闪光加成总览**：整合关都至卡洛斯各地区图鉴捕获数、闪光数、当前全属性加成（`+0% ~ +20%`）及距离下一档 `+2%` 所需闪光数。
* **官方精灵图 & 闪光切换**：支持普通 / 闪光立绘一键切换，离线或加载失败自动降级。
* **多维检索 & 招式反查**：支持按中/英文名、编号、地区、属性、稀有度、未捕获/未闪光筛选，支持输入中/英文招式名（如 `剧毒`、`催眠粉`）反查全部可学宝可梦。
* **完整详情页与全站联动**：展示六维种族值、属性弱点/抗性、可点击跳转的进化链、全部 237 处双语地图出没点与完整招式表；全站任意表格中点击宝可梦名字均可直达图鉴详情。

### 💎 游戏 v0.6.252 全套 Mega 宝石保底同步

* **野外刷怪**：接入 `mega.nd` 干涸保底（`1%` 档 100 次 / `1.5%` 档 75 次 / `3%` 档 50 次起，每次 `+0.5%`），实时展示连空次数与当前掉率。
* **地下至尊晶洞三石**：接入 `under.stoneDry` 保底（第 10 颗起每次 `+2.5%`），同步预测未来 10 颗晶洞与剩余出石颗数。
* **Mega 副本 & 定点彩蛋**：完整同步普通 30 胜 `+0.5%` / 闪光 10 胜 `+1%` 副本公式与 35 次起保的定点彩蛋公式。

### ⚔️ 隔离实战引擎沙盒（首领配队 & 地下通道）

* **首领配队**：1:1 复刻游戏实战引擎进行真胜率模拟，支持逐位换人优化与禁技/解禁策略；自动对齐官方周二传说 Mega 团战首领。
* **地下通道寻优**：支持方案 A 极速快算、点击任意槽位插队深度寻优、排除其他待发槽位已选，并横向对比游戏内一键推荐层数。
* **端设备自适应**：PC 端自动启用后台静默预热与多核 Web Worker 并行池；移动端保持省电单线程模式。

### 🎯 实用透视 & 娱乐工具

* **刷新表 / 榜单 / 口味**：实时追踪天气/昼夜/首领刷新，查看战力与稀有度榜单，一键规划树果口味需求。
* **闪光预测 / 游戏厅 / 欧非鉴定**：支持路闪/化石闪/蛋闪、老虎机/弹珠台/推币机与个人欧非战绩统计。

### 🌐 全站双语 & 自动更新检测

* **中 / EN 一键切换**：覆盖 9 大 Tab、全屏图鉴、顶部状态栏、更新日志弹框及游戏页外层抽屉壳。
* **内置更新检测 & 更新日志**：多源并发检测 GitHub 最新版本（支持直链 + 国内加速镜像下载），点击顶部版本号即可在弹框内查看历代更新记录。

---

## 📦 安装教程（Chrome / Edge）

1. 前往本仓库右侧 **[Releases](https://github.com/huanqin-7/pokecatch-allinone/releases)** 页面，下载最新版的 `PokeCatch-AllInOne-vX.X.X.zip`。
2. 将压缩包**完整解压**到一个固定文件夹（不要删除该文件夹）。
3. 在浏览器地址栏输入并打开：
   * Chrome：`chrome://extensions/`
   * Edge：`edge://extensions/`
4. 打开右上角（或左侧）的 **「开发者模式」** 开关。
5. 点击 **「加载已解压的扩展程序」**，选择刚刚解压出来的文件夹即可。
6. 刷新游戏页面，点击屏幕侧边的 **「助手」** 悬浮按钮即可展开使用。

---

## 🔄 如何更新版本

* 插件每 12 小时会自动检查一次新版本，也可以随时点击助手顶部的 **`v3.0.2`** 按钮手动检查。
* 发现新版后，在顶部提示横幅或更新日志弹框中点击 **「⬇ 直接下载」** 或 **「⚡ 国内加速下载」**。
* 将新版压缩包解压并**直接覆盖**原扩展文件夹，然后在浏览器扩展管理页点击本扩展的 **「刷新」** 按钮，切回游戏页面刷新即可完成升级。

---

## 🔒 隐私与安全声明

* **纯本地运行**：所有存档解析、图鉴查询、沙盒战斗推演均在你的浏览器本地完成，**绝不上传任何账号或存档数据**。
* **只读同步**：仅读取当前游戏页面的本地存档状态用于分析展示，不修改游戏存档、不发送任何游戏操作请求。
* **最小网络权限**：仅在检查插件更新时向本 GitHub 仓库的 `version.json` 发起只读 GET 请求，离线环境下所有本地功能均可正常使用。

---


## ⚠️ 免责声明

本项目为玩家自制开源辅助与数据分析工具，仅供学习交流与单人进度规划使用，与 Poke'Catch Online 官方及任天堂 / The Pokémon Company 无任何隶属关系。

**Author:** [huanqin-7](https://github.com/huanqin-7)
