# ⛏️ 方块幸存者 · Block Survivor

> **Minecraft × Vampire Survivors** — 一款单文件、零依赖、开箱即玩的网页生存游戏。
> A survival auto-battler fusion of *Minecraft* and *Vampire Survivors*, shipped as a single self-contained HTML file — no dependencies, no build step, playable offline.

[![HTML5](https://img.shields.io/badge/HTML5-单文件-e34f26?logo=html5&logoColor=white)]() [![Canvas](https://img.shields.io/badge/Canvas-2D-4a9a38)]() [![No-Dependency](https://img.shields.io/badge/零依赖-100%25-5da02f)]()

---

## 🎮 在线试玩

👉 **https://artlatte.github.io/block-survivor/** (GitHub Pages 托管)

本地直接玩:下载 [index.html](index.html) 双击即可,或 `node serve.js` 后访问 `http://127.0.0.1:8099/`。

---

## 📸 截图

| | |
|---|---|
| ![主菜单](https://artlatte.github.io/block-survivor/screenshots/title.png) | ![战斗场面](https://artlatte.github.io/block-survivor/screenshots/gameplay.png) |
| ![夜晚与光照](https://artlatte.github.io/block-survivor/screenshots/night.png) | ![恶魂 BOSS 战](https://artlatte.github.io/block-survivor/screenshots/boss.png) |
| ![升级三选一](https://artlatte.github.io/block-survivor/screenshots/levelup.png) | ![结算统计](https://artlatte.github.io/block-survivor/screenshots/stats.png) |

---

## ✨ 特色

- **等距无限方块世界**:程序化生成草原 / 森林 / 雪原 / 沙漠四种生态,树木、池塘冰湖、矿石、火把、萤石、飘动的云与云影
- **自动战斗生存玩法**:靠近敌人自动挥剑(扇形斩击 + 击退),收集经验球升级,三选一强化
- **19 种升级**:剑术、弓箭、三叉戟、铁傀儡、引雷、霜冻光环、暴击、吸血、荆棘、火焰附加、雪球环绕、磁石……可自由构筑 Build
- **7 类敌人 + BOSS**:僵尸、骷髅弓手、蜘蛛、苦力怕(自爆)、史莱姆(分裂)、末影人(瞬移)、精英怪,以及会吐火球的恶魂 BOSS
- **昼夜循环 + 动态光照**:夜晚变暗,火把 / 萤石 / 火球成为真实光源,萤火虫与温暖光晕
- **程序化音效 + 音乐**:WebAudio 合成,昼夜切换音阶,无需任何素材文件
- **粒子与细节**:爆炸、闪电、雪花、落叶、屏幕震动、伤害数字、尸潮方向提示

## 🕹️ 操作

| 按键 | 功能 |
|---|---|
| `W A S D` / 方向键 | 移动(与屏幕方向一致) |
| `空格` | 疾跑闪避(带无敌帧) |
| `1 / 2 / 3` | 升级时选择强化 |
| `滚轮` | 缩放视角 |
| `Esc` | 暂停 |

## 🧱 技术亮点

- **等距 2.5D 渲染**:2:1 等距投影,区块化地面离屏缓存(仅在地块切换 / 水波帧变化时重绘),数千格地形 60fps 流畅
- **程序化像素精灵**:全部角色 / 物品 / 图标用 Canvas 代码生成(方块人、苦力怕、恶魂、三叉戟……),超采样抗锯齿,零图片资源
- **动态光照系统**:夜晚用 `destination-out` 径向渐变挖出光源(玩家 / 火把 / 萤石 / 爆炸闪光),暖光 `lighter` 叠加
- **WebAudio 程序化音频**:打击、爆炸、雷声、升级音效与昼夜两套五声音阶背景音乐
- **纯前端零依赖**:单文件 ~116 KB,可直接双击运行,亦可托管到任意静态服务器

## 🚀 本地运行

```bash
# 方式一:直接双击 index.html

# 方式二:任意静态服务器(仓库自带)
node serve.js
# 打开 http://127.0.0.1:8099/
```

## 📦 文件结构

```
minecraft-survivor/
├── index.html       # 游戏本体(全部代码,约 2600 行 JS)
├── serve.js         # 极简本地静态服务器
├── screenshots/     # README 截图
└── README.md
```

## 📜 License

[MIT](LICENSE) © Artlatte
