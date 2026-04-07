# EMOnster 情绪怪兽
> Emotion IN, Monster OUT
> Feed your bad emotions to a monster. Watch it grow.
>
> 把你的坏情绪喂给一只怪兽，看它长大。

---

## What is this? 这是什么？

Emotion Monster is an experimental emotional tool disguised as a digital pet. Instead of suppressing or "fixing" negative emotions, you externalize them — type what you feel, and a procedurally generated monster absorbs it, evolves, and becomes a living portrait of everything you've been through.

情绪怪兽是一个伪装成电子宠物的情绪实验工具。你不需要压抑或"修复"负面情绪——只需要把感受打出来，一只程序生成的怪兽就会吸收它、进化、变成你所有经历的视觉化肖像。

**One monster per moment, per day, One relationship.**

**一只怪兽可以是一个瞬间的坏情绪，某一天的焦虑，一段关系发生冲突后的伤感。**

---

## How it works 怎么运作

### Feed 喂食

Super easy. Type anything you feel into the text box. Press Enter. The system detects which emotion channel your text hits, transforms it into a shaped food item, and the monster eats it.

无敌简单，只需在文本框里打出你的感受，按回车。系统会识别你的文字命中了哪个情绪通道，把它变成一个有形状的食物，怪兽会吃掉它。

### 5 Emotion Channels 五个情绪通道

| Channel 通道 | Color 颜色 | Food Shape 食物形状 |
|---|---|---|
| **Rage** 愤怒 | Red 红 | Spiky urchin 带刺海胆 |
| **Sorrow** 悲伤 | Blue 蓝 | Teardrop 水滴 |
| **Dread** 焦虑 | Green 绿 | Vibrating orb 颤抖球体 |
| **Friction** 挫败 | Orange 橙 | Cracked chunk 碎裂块 |
| **Void** 孤独 | Purple 紫 | Hollow ring 空心环 |

### Growth = Complexity, Not Size 成长 = 复杂度，不是体积

The monster's body size caps early (~10 feeds). After that, every feed adds visual complexity instead of making it bigger. Two people who feed the same number of times but with different emotions will have completely different monsters.

怪兽体积很快就会封顶（约 10 次喂食）。之后每次喂食会一句输入内容来随机提高视觉复杂度。两个人喂同样多次但情绪不同，怪兽会完全不同，自由度极高。

**Emotion-driven features 某些情绪驱动的小彩蛋：**

- Rage > 40 → horns 角 | > 100 → crown 皇冠
- Dread > 60 → third eye 第三只眼 | > 120 → scatter eyes 身上长眼
- Sorrow > 50 → tear marks 泪痕
- Friction > 50 → cracks 裂纹
- Void > 50 → hollow patches 空洞

**Feed-count features 喂食次数特征：**

- 6+ → spots 斑点
- 12+ → energy veins 能量纹路
- 18+ → orbiting particles 轨道粒子
- 25+ → rune marks 符文
- 35+ → aura ring 光环

### Kill & Fossilize 杀死 & 化石化

When you're ready to say goodbye to your emonster, you can kill it. It doesn't just disappear — it crystallizes into a fossil whose shape and color are determined by its emotional DNA.

当你准备放手，可以杀掉怪兽。它不会简单消失——它会结晶成一颗化石，形状和颜色由它的情绪 DNA 决定。

- Rage fossil → jagged crystal 尖锐结晶
- Sorrow fossil → teardrop amber 水滴琥珀
- Dread fossil → glass sphere 玻璃球
- Friction fossil → broken shard 碎片
- Void fossil → hollow ring 空心环

### Graveyard 墓地

Every killed monster is preserved in a timeline graveyard (☠ button, top right). Each fossil shows: visual crystal, dominant emotion, feed count, lifespan in days, birth/death dates, and a mini emotion DNA bar.

每只被杀掉的怪兽都会保存在墓地时间线里（右上角 ☠ 按钮）。每颗化石展示：结晶外观、主导情绪、喂食次数、存活天数、出生/死亡日期、迷你情绪 DNA 条。

A new monster always starts completely fresh — no inheritance.

新怪兽永远从零开始——不继承。

---

## Evolution Stages 进化阶段

| Stage 阶段 | Feeds 喂食次数 |
|---|---|
| Dormant 休眠 | 0 |
| Awakening 苏醒 | 1–2 |
| Forming 成形 | 3–5 |
| Growing 成长 | 6–10 |
| Thriving 繁盛 | 11–20 |
| Ancient 远古 | 21+ |

Tentacles appear at Growing (tier 3+). Feature complexity continues indefinitely.

触须在"成长"阶段（tier 3+）出现。特征复杂度可以无限增长。

---

## Tech Stack 技术栈

**Single HTML file. No build step. No backend.**

**单个 HTML 文件。无需构建。无需后端。**

- React 18 (CDN)
- Babel Standalone (in-browser JSX)
- CSS animations (morphing, floating, blinking, tentacle sway, feeding)
- localStorage (monster data + fossil collection)
- Keyword-based emotion detection (no AI API needed)

---

## Usage 使用方法

### Run locally 本地运行

Just open `emotion_monster.html` in any modern browser. That's it.

用任何现代浏览器打开 `emotion_monster.html`，就这样。

### Deploy 部署

Drop the file into any static hosting:

把文件放到任何静态托管上：

- GitHub Pages
- Netlify (drag & drop)
- Vercel
- Or just send the file to a friend via WeChat / email / AirDrop

---

## Data & Privacy 数据与隐私

All data is stored locally in the browser's `localStorage`. Nothing is sent to any server. Each user has their own monster and fossil collection on their own device.

所有数据存储在浏览器的 `localStorage` 中。不会发送到任何服务器。每个用户在自己的设备上拥有自己的怪兽和化石收藏。

- Monster data: `emo-monster-v1`
- Fossil collection: `emo-fossils-v1`

Clear browser data = reset everything.

清除浏览器数据 = 重置一切。

---

## Status 状态

🧪 **MVP / Prototype** — this is an early exploration, not a finished product.

🧪 **MVP / 原型** — 这是一个早期探索，不是成品。

---

## License 许可

MIT
