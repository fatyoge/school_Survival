# Roadmap: 太诡异学园（school_Survival）

## SemVer convention

- **MAJOR** (vX.0.0): core gameplay loop changes (e.g. roguelike → tower defense)
- **MINOR** (v0.X.0): new full system or playable module added on top
- **PATCH** (v0.X.Y): in-tag fixes / small tweaks (rare; usually used after a tag is shipped and a follow-up correction is needed)

The first tag is always **v0.1.0**. Every tag is a minimal playable unit:
describe both the player experience and the features that implement it.

## Mid-flow edits

This file is **append/reorder-friendly for tags that haven't shipped yet**.
Once `git tag <tag>` is created (by /gm-finalize), that entry is frozen.
You may edit, reorder, or insert new tags above the current cursor at any
time — /gm-gdd subsequent-mode will pick up the changes when planning the
next tag.

---

## v0.1.0 — 初入里世界

**Expected player experience**
- 首次进入里世界，在家完成新手教程，学会移动、交互、存档
- 经过马路抵达学校，遇到保安并被拦下，找到书包后装备通过
- 在教室学习第一个技能（语文或数学），体验技能升级
- 触发第一个即死剧情，死后获得线索，复盘规避方法
- 管理压力、饥饿、精力三值，在 30 分钟内探索并安全回家存档

**Features / mechanics**
- 家（小房间）、马路、学校操场、1-2 间教室共 4 个场景
- 基础移动（WASD/方向键/虚拟摇杆）、交互、拾取、场景切换
- 压力/饥饿/精力三系统（含具体数值、衰减、反馈）
- 11 种物品（恢复类、装备类、任务类、线索类）
- 装备系统（书包等装备改变外观并解锁剧情）
- 语文、数学两科技能，各开放至 3 年级
- 2 个即死型剧情（走廊黑影、假满分试卷），死后给线索
- 1 个关卡型剧情（保安查书包）
- 存档系统（每晚自动存档 + 随时手动存档 + 场景切换自动存档）
- 新手教程（强制 30-60 秒，在家完成）
- 基础 HUD（压力条、饥饿条、精力条、技能缩略、物品栏）

## v0.2.0 — 深入校园

**Expected player experience**
- 解锁更多学校场景（食堂、图书馆、体育馆走廊等）
- 遇到新的即死型剧情和关卡型剧情，积累更多线索
- 学习更多技能等级，推进语文/数学至更高年级
- 发现更多搞笑物品和 NPC 互动

**Features / mechanics**
- 新增场景：食堂、图书馆、体育馆走廊、更多教室
- 新增 NPC：食堂阿姨、图书管理员、体育老师等
- 新增即死型剧情（2-3 个）和关卡型剧情（2-3 个）
- 新增物品（10-15 种，含新恢复品和新装备）
- 语文、数学技能开放至 6 年级（完整）
- 线索系统扩展：公告栏可查看已收集的全部线索

## v0.3.0 — 五科全开

**Expected player experience**
- 全部五科（语数英体美）技能系统上线
- 学校大部分区域开放，包括教师办公室、美术教室等
- 英语、体育、美术各有独特的搞笑升级路径
- 接近通关，需要多科高等级才能进入最终区域

**Features / mechanics**
- 新增三科技能：英语、体育、美术（各 1-6 年级）
- 新增对应教室场景和 NPC（英语老师、体育老师、美术老师）
- 新增技能相关物品（英文古籍、体育器材、美术用品等）
- 新增区域准入条件（需多科达到一定等级）
- 新增即死型剧情和关卡型剧情（各 2-3 个）
- 物品总数达到 50+ 种

## v0.4.0 — 毕业之战

**Expected player experience**
- 五科全部达到 6 年级，解锁学校神秘最终区域
- 触发结局剧情，完成从里世界毕业/逃脱
- 体验完整游戏闭环，获得通关成就

**Features / mechanics**
- 最终区域解锁（神秘地下室/校长室等）
- 结局剧情与通关判定
- 五科全满检验机制
- 音乐系统完整上线（各场景背景音乐）
- 成就系统（可选）
- 隐藏彩蛋与收集要素
