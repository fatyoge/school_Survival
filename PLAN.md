# Game Plan: 太诡异学园（school_Survival）

<!-- Decomposed from GDD.md by /gm-gdd. See GDD.md for full game design.
     Scoped to a single tag (see ROADMAP.md). -->

**Tag:** v0.1.0

## Game Description

小学生误入里世界诡异学校，靠吃辣条喝奶茶缓解压力、学习搞笑天阶功法，最终五科全满逃出升天。v0.1.0 为"初入里世界"——玩家首次进入诡异学校，学会基础操作，遇到保安被拦、找到书包后装备通过，在教室学习第一个技能，触发并规避第一个即死剧情，管理压力/饥饿/精力三值，在 30 分钟内探索并安全回家存档。

Genre: 2D 生存 RPG (Top-down)
Target audience: 小学生（8-12 岁）
Session length: ≤ 30 分钟（精力系统硬性限制）

## Tag Mechanics

<!-- Game mechanics this tag MUST deliver. Each gets a stable id `<Tag>-M<N>`.
     State gameplay behavior. -->

- [v0.1.0-M1] WASD/方向键/虚拟摇杆四向移动：玩家按住方向键时角色在场景中向对应方向移动，松开时停止，播放对应方向行走动画
- [v0.1.0-M2] 交互系统：靠近可交互对象时显示交互提示，按空格/回车/点击触发交互（对话、拾取、场景切换）
- [v0.1.0-M3] 物品拾取：走到地面物品上自动拾取，物品进入背包，屏幕角落显示获得提示
- [v0.1.0-M4] 物品使用：打开物品栏（I/背包按钮）→ 点击物品使用；消耗品触发效果（恢复饥饿/降低压力等）；装备类标记为"已装备"并改变角色外观
- [v0.1.0-M5] 装备系统：装备类物品（书包、手电筒）可装备/卸下；装备后角色外观变化（如背上书包）；装备状态影响剧情判定
- [v0.1.0-M6] 压力系统：初始值 0，最大值 100，硬上限（达到 100 即失败）；增加来源包括即死剧情触发（+10~30）；降低来源包括辣条（-15）、奶茶（-20）、游戏机（-30）；>75% 条变橙闪烁 + 角色表情紧张；>90% 条变红快速闪烁 + 心跳警告音效
- [v0.1.0-M7] 饥饿系统：初始值 100，最大值 100，自然衰减每 15 秒 -1；补充来源包括作业本（+20）、试卷（+30）、食堂盒饭（+50）；<25% 条变橙闪烁 + 角色表情饥饿；<10% 条变红快速闪烁 + 肚子叫音效；归零即失败
- [v0.1.0-M8] 精力系统（里世界限制）：初始值 1800，每 1 秒 -1，30 分钟耗尽；耗尽时强制回家，自动存档；<20% 条变黄闪烁，手表提示"精力不足，建议回家"
- [v0.1.0-M9] 技能学习（语文/数学）：与对应科目老师交互并完成条件后科目等级 +1；语文 1→2 需交付"古籍残卷"×1，2→3 需交付"古籍残卷"×2；数学 1→2 需解答"上古算题"×1，2→3 需解答"上古算题"×2；升级时播放升级特效，头顶弹出搞笑技能名
- [v0.1.0-M10] 即死型剧情：触发前无提示；触发后主角"惊醒"在家，读前一天晚上存档，同时获得对应线索永久保留；v0.1.0 包含 2 个：ID-01 走廊黑影（未装备"手电筒"进入黑暗走廊）、ID-02 假满分试卷（操场角落拾取地上的"满分试卷"陷阱）
- [v0.1.0-M11] 关卡型剧情：与特定 NPC 互动触发，满足条件通过，否则被阻挡；v0.1.0 包含 1 个：学校门口保安检查书包 → 未装备"书包"则被拦住无法进入学校 → 装备后即可通过
- [v0.1.0-M12] 存档系统：每晚在家自动存档；随时可手动存档；每次场景切换时自动存档；失败/即死后读前一天晚上存档（物品和技能进度回滚，线索永久保留）
- [v0.1.0-M13] 场景切换：家门/学校大门等切换点触发场景转换，切换时自动存档；v0.1.0 包含 4 个场景：家（小房间）→ 马路 → 学校操场 → 教室区
- [v0.1.0-M14] 新手教程：首次新游戏强制进入，不可跳过；约 30-60 秒，在家小房间完成；步骤包括移动引导、房门交互引导、物品栏引导、存档说明、目标说明
- [v0.1.0-M15] HUD 常驻显示：左上角压力条（红色）、饥饿条（绿色）、精力条（蓝色）；右上角五科技能等级缩略；右下角物品栏按钮；中央下方交互提示
- [v0.1.0-M16] 线索系统：每次即死剧情失败后在家获得对应线索，提示规避方法；线索永久保留，在家可通过手表/公告栏查看

## Inherited Mechanics

<!-- Omit for v0.1.0 (initial mode). -->

## Playable Unit

<!-- This tag's player-experienced game content. -->

- **Player experience:** 首次进入里世界，在家完成新手教程学会移动和交互，经过马路抵达学校操场，被保安拦下后找到书包装备通过，进入教室与语文老师交互交付古籍残卷学习第一个技能（语文升级），在探索中可能触发即死剧情（如走廊黑影），死后获得线索并复盘规避方法，在 30 分钟内管理压力/饥饿/精力三值并安全回家存档
- **Unit outcome:** 精力耗尽回家存档（正常退出）；饥饿归零/压力超限回家（失败，读前一天档）；学会第一个技能、获得第一条线索（进展）
- **Scenes involved:** TitleScreen, HomeRoom, Street, SchoolPlayground, Classroom, GameOverOverlay, HUDOverlay, InventoryOverlay, DialogueOverlay

| Mechanic | Player operation / content | Expected effect | Required visible content | Evidence |
|----------|----------------------------|-----------------|--------------------------|----------|
| [v0.1.0-M1] | 按住 WASD 移动 | 角色向对应方向移动，播放行走动画 | 角色 sprite 在场景中移动，方向正确 | E2E: player position changes over time with key input |
| [v0.1.0-M2] | 靠近 NPC/物品/门，按空格 | 触发对应交互（对话/拾取/场景切换） | 交互提示文字出现在屏幕中央下方 | E2E: interaction prompt visible when near interactable |
| [v0.1.0-M3] | 走到地面物品上 | 物品进入背包，显示获得提示 | 物品从场景消失，角落弹出获得提示 | E2E: item count in inventory increases after pickup |
| [v0.1.0-M4] | 按 I 打开物品栏，点击物品 | 消耗品被消耗，触发效果；装备类标记已装备 | 物品栏 UI 打开，物品效果生效（如饥饿值上升） | E2E: hunger increases after using food item |
| [v0.1.0-M5] | 在物品栏点击"书包"装备 | 角色外观变化（背上书包），装备状态改变 | 角色 sprite 变化显示书包；物品栏中书包标记"已装备" | E2E: equipped flag set, player sprite changes |
| [v0.1.0-M6] | 遭遇即死剧情或吃辣条/奶茶 | 压力值按规则增减；超过阈值时 UI 变色闪烁 | 压力条颜色变化（橙/红），角色表情变化 | E2E: pressure bar color changes at thresholds |
| [v0.1.0-M7] | 自然衰减或使用食物 | 饥饿值按规则增减；低于阈值时 UI 变色闪烁 | 饥饿条颜色变化（橙/红），角色表情变化 | E2E: hunger decreases over time, increases with food |
| [v0.1.0-M8] | 在里世界中时间流逝 | 精力值每秒 -1；低于阈值时变黄闪烁 | 精力条数值下降，颜色变黄闪烁 | E2E: energy decreases at ~1/sec rate |
| [v0.1.0-M9] | 与语文老师对话，交付古籍残卷 | 语文等级 +1，头顶弹出搞笑技能名 | 技能缩略 UI 中语文等级数字变化，弹出升级文字 | E2E: chinese_skill level increments after turn-in |
| [v0.1.0-M10] | 未装备手电筒进入黑暗走廊 | 屏幕快速变黑，播放"惊醒"动画，显示"又是这个梦……" | 黑屏转场，回到家中场景，获得线索提示 | E2E: death sequence plays, player respawns at home |
| [v0.1.0-M11] | 未装备书包与保安对话 | 保安拒绝进入，玩家被阻挡在学校操场 | 保安对话显示拒绝文本，玩家无法穿过校门 | E2E: gate remains blocked without backpack equipped |
| [v0.1.0-M12] | 走到家门/场景切换点 | 自动存档，场景切换 | 存档提示出现，场景过渡动画 | E2E: save notification on scene transition |
| [v0.1.0-M13] | 与家门/校门交互 | 场景从家切换到马路，或操场切换到教室 | 场景背景改变，角色位置重置到对应出生点 | E2E: scene background changes after transition |
| [v0.1.0-M14] | 首次启动新游戏 | 强制进入教程，手表依次弹出引导文本 | 教程对话框依次出现，玩家需按引导操作 | E2E: tutorial dialog sequence plays on first launch |
| [v0.1.0-M15] | 游戏进行中 | HUD 常驻显示三条状态条和技能等级 | 压力/饥饿/精力条在左上角，技能缩略在右上角 | Screenshot: HUD elements visible at correct positions |
| [v0.1.0-M16] | 触发即死剧情后回家 | 在家查看新获得的线索，带"NEW"标记 | 线索列表中出现新条目，带 NEW 标记 | E2E: clue list contains new entry after death |

- **Review focus:** MovementSystem + InputSystem integration, InteractionSystem proximity detection, InventorySystem equip/use flow, SkillSystem turn-in validation, DeathSystem save/load rollback logic, SceneTransitionSystem auto-save

## Risk Tasks

<!-- Risk taxonomy: procedural generation, sprite/character animations, complex physics,
     custom shaders, runtime geometry, dynamic navigation, complex camera systems. -->

### 1. Sprite Animation System (4-Directional Walk Cycle)
- **Why isolated:** Character needs 4-direction walk animation with frame-perfect timing; direction changes must feel responsive; pixel art animation requires careful frame coordination with ECS materialization
- **Approach:** Sprite sheet with 4 directions × N frames; AnimationSystem reads MovementIntent direction and SpriteComp state to select correct animation; frame data stored in component, not hardcoded
- **Systems:** AnimationSystem, RenderSystem
- **Components:** SpriteComp (adds animation, direction, frame_index fields), AnimState
- **Verify:**
  - All 4 directions play correct animation frames
  - Idle animation resumes within 1 frame after movement stops
  - No frame desync when rapidly changing directions
  - DAG check passes with AnimationSystem after RenderSystem
  - gdUnit tests cover animation state transitions

### 2. Dialogue System (Branching + UI Overlay)
- **Why isolated:** Dialogue UI must overlay gameplay without blocking ECS updates; branching logic requires state machine; text typing effect needs frame-budget management; Chinese text rendering needs font support
- **Approach:** Dialogue UI as Godot Control overlay (not ECS entity); DialogueSystem manages conversation state machine; text revealed character-by-character with skip support; branches presented as clickable buttons
- **Systems:** DialogueSystem, InteractionSystem
- **Components:** DialogueTrigger, NPCData
- **Verify:**
  - Dialogue overlay does not block background ECS systems
  - Branching choices correctly route to different dialogue paths
  - Text typing completes within expected time budget
  - Chinese characters render correctly at target resolution
  - gdUnit tests cover dialogue state transitions and branching

## Main Build

### Build Tasks

| Task | Game Mechanic Function | Player-Facing Outcome | Affected Systems / Scenes / UI | Integration Point | Verify |
|------|------------------------|-----------------------|--------------------------------|-------------------|--------|
| M01 | Player movement (WASD/arrow keys) | Player moves in 4 directions with walking animation | InputSystem, MovementSystem, AnimationSystem, RenderSystem; all gameplay scenes | Core moment-to-moment loop | Unit: MovementSystem applies correct delta; E2E: position changes with input |
| M02 | Interaction proximity detection + prompt | Player sees "按空格对话" when near interactable | InteractionSystem, ProximitySystem; all gameplay scenes | M01 (must be near to interact) | Unit: proximity distance calculation; E2E: prompt visible at correct range |
| M03 | Item pickup (auto on walk-over) | Items enter inventory, show pickup notification | InventorySystem, PickupSystem, NotificationUI; all gameplay scenes | M01 (must walk to item) | Unit: inventory add/remove; E2E: item disappears, notification shows |
| M04 | Inventory open/close + item use/equip | Player opens backpack, uses consumables, equips gear | InventorySystem, EquipmentSystem, InventoryUI, ItemEffectSystem; all gameplay scenes | M03 (must have items to use) | Unit: item effect application, equip state toggle; E2E: hunger changes after food use |
| M05 | Equipment state + appearance change | Equipped items change player sprite and unlock plot gates | EquipmentSystem, RenderSystem, AppearanceSystem; all gameplay scenes | M04 (must equip item first) | Unit: equip flag propagation; E2E: sprite changes, gate unlocks |
| M06 | Pressure system (gain/loss, thresholds, feedback) | Pressure bar updates, color changes, warnings at thresholds | PressureSystem, StatusBarUI, AudioSystem; all gameplay scenes | Standalone status system | Unit: pressure clamping, threshold triggers; E2E: bar color changes at 75%/90% |
| M07 | Hunger system (decay, food recovery, thresholds, failure) | Hunger bar decays over time, food restores, failure on zero | HungerSystem, StatusBarUI, AudioSystem, DeathSystem; all gameplay scenes | M04 (food items restore hunger) | Unit: decay timing, food effect, failure condition; E2E: hunger decreases, game over on zero |
| M08 | Energy system (decay, threshold warning, force-exit) | Energy counts down from 1800, warning at <20%, force home at 0 | EnergySystem, StatusBarUI, WatchHintSystem, SceneTransitionSystem; all gameplay scenes | M13 (force transition to home) | Unit: decay rate, threshold detection; E2E: energy decreases at 1/sec, transition at 0 |
| M09 | Skill learning (turn-in items to teacher NPC) | Deliver correct items to teacher, level up, show skill name | SkillSystem, InventorySystem, DialogueSystem, LevelUpEffectUI; Classroom scene | M04 (need items in inventory), M02 (interact with teacher) | Unit: skill level increment, item consumption validation; E2E: level up after correct turn-in |
| M10 | Instant-death plot (ID-01 corridor shadow, ID-02 fake exam) | Trigger death sequence, lose progress, gain clue permanently | DeathSystem, ClueSystem, SaveSystem, DeathSequenceUI; Classroom/Playground scenes | M05 (flashlight prevents ID-01), M03 (fake exam is pickup) | Unit: death trigger conditions, save rollback logic; E2E: death sequence plays, clue acquired |
| M11 | Gate plot (security guard backpack check) | Guard blocks entry without backpack, allows with backpack | GateSystem, DialogueSystem, EquipmentSystem; SchoolPlayground scene | M05 (backpack equip state), M02 (interact with guard) | Unit: gate condition evaluation; E2E: blocked without backpack, pass with backpack |
| M12 | Save/load system (auto on scene switch, manual, nightly auto) | Game state persists across sessions, rollback on death | SaveSystem, SceneTransitionSystem; all scenes | M13 (auto-save on transition) | Unit: serialize/deserialize round-trip; E2E: state persists after restart |
| M13 | Scene transition (home ↔ street ↔ playground ↔ classroom) | Smooth transition between scenes with spawn point placement | SceneTransitionSystem, SaveSystem, SpawnSystem; all scenes | M01 (player exists in new scene), M12 (auto-save) | Unit: scene loading, spawn point selection; E2E: scene changes, player at correct spawn |
| M14 | Tutorial (forced, non-skippable, step-by-step) | First-time players learn move, interact, inventory, save, goal | TutorialSystem, DialogueSystem, InputSystem; HomeRoom scene | M01, M02, M04, M12 (teaches these mechanics) | Unit: tutorial state machine progression; E2E: tutorial completes in expected sequence |
| M15 | HUD (3 status bars, skill levels, inventory button, interaction prompt) | Player always sees vital stats and can access inventory | HUDSystem, StatusBarUI, SkillDisplayUI, InventoryButtonUI; all gameplay scenes | M06, M07, M08 (display values), M04 (inventory button) | Unit: UI element positioning, value binding; Screenshot: all HUD elements visible |
| M16 | Clue display (at home, after death, permanent collection) | Player reviews acquired clues with NEW markers | ClueSystem, ClueUI, WatchDialogueSystem; HomeRoom scene | M10 (clues gained from death), M12 (clues persist) | Unit: clue collection state, NEW flag management; E2E: clue appears after death event |
| M17 | Title screen (continue / new game) | Player can start new game or continue from save | TitleScreenUI, SaveSystem; TitleScreen scene | M12 (needs save data for continue), M14 (new game triggers tutorial) | Unit: save existence check; E2E: title screen buttons functional |
| M18 | Game over / death overlay UI | Death sequence UI, "又是这个梦……" text, auto-return home | DeathSequenceUI, DeathSystem; overlay on all gameplay scenes | M10 (death triggers overlay) | Unit: overlay state transitions; E2E: overlay appears on death, transitions to home |

### Systems & Components

| System | Components (reads) | Components (writes) | Purpose |
|--------|--------------------|---------------------|---------|
| InputSystem | PlayerTag | MovementIntent, InteractionIntent | Convert input to movement and interaction intents |
| MovementSystem | MovementIntent, Transform, PhysicsComp | Transform | Apply movement to player and NPC entities |
| AnimationSystem | SpriteComp, MovementIntent, AnimState | SpriteComp, AnimState | Select and advance animation frames |
| RenderSystem | Transform, SpriteComp | — | Project sprite nodes into scene tree (Sprite2D) |
| InteractionSystem | Transform, PlayerTag, Interactable | InteractionIntent | Detect proximity and trigger interactable events |
| ProximitySystem | Transform, PlayerTag, Interactable | — | Calculate distances for interaction prompt display |
| PickupSystem | Transform, PlayerTag, PickupItem | Inventory, DestroyTag | Auto-pickup items when player walks over |
| InventorySystem | Inventory, ItemData | Inventory, Equipment | Add/remove items, track quantities |
| EquipmentSystem | Equipment, ItemData | Equipment, SpriteComp | Toggle equip state, update appearance |
| ItemEffectSystem | ItemData, Pressure, Hunger, Energy | Pressure, Hunger, Energy | Apply consumable item effects |
| PressureSystem | Pressure, PressureSource | Pressure | Apply pressure changes, check thresholds |
| HungerSystem | Hunger, FoodSource | Hunger | Apply hunger decay and food recovery, check failure |
| EnergySystem | Energy | Energy | Apply energy decay, check thresholds and exhaustion |
| DeathSystem | Pressure, Hunger, Energy, DeathTrigger | SaveData, ClueCollection | Handle failure conditions, rollback to save |
| SkillSystem | SkillLevel, SkillReq, Inventory | SkillLevel, Inventory | Validate turn-ins, increment skill levels |
| GateSystem | GateCondition, Equipment | GateState | Evaluate plot gate conditions (backpack check, etc.) |
| DialogueSystem | DialogueTrigger, NPCData, GameState | DialogueState | Manage conversation flow and branching |
| TutorialSystem | GameState, PlayerTag | TutorialState | Force step-by-step tutorial on first launch |
| SaveSystem | GameState, Inventory, SkillLevel, ClueCollection, Equipment | SaveData | Serialize/deserialize game state |
| SceneTransitionSystem | TransitionTrigger, SaveData | GameState, Transform | Load scenes, place player at spawn points |
| ClueSystem | ClueCollection, DeathEvent | ClueCollection | Manage clue discovery and display |
| NotificationSystem | PickupEvent, LevelUpEvent, ClueEvent | — | Show transient on-screen notifications |
| AudioSystem | Pressure, Hunger, Energy, EventTriggers | — | Play SFX and ambient sounds |
| HUDSystem | Pressure, Hunger, Energy, SkillLevel, Inventory | — | Update HUD UI elements |
| DestructionSystem | DestroyTag, NodeRef | — | Clean up destroyed entities |

### Assets Needed

- Player sprite: 4-direction walk cycle, 32-48px, pixel art, school uniform
- NPC sprites: security guard, chinese teacher, math teacher, shadow, classmate — each 32-48px, pixel art
- Tilesets: home room, street, school playground, classroom — tile-based, consistent pixel density
- Item icons: backpack, exam paper, spicy stick, milk tea, homework, flashlight, game console, lunch box, diary page, ancient scroll, math puzzle — 16-24px icons
- UI elements: dialogue box, status bar frames, inventory background, buttons, notification popup
- Audio SFX: pickup ding, inventory open/close, eat/drink, dialogue popup, heartbeat warning, death scream, level up, UI click

### Terrain Approach

Sprite placement (individual scene elements) — each scene uses tilemap layers for ground/walls plus individual Sprite2D nodes for furniture, NPCs, and interactive objects. No procedural generation.

### Runtime Asset Assignments

| Task / Mechanic | Visible Content | Asset Row / Path | Runtime Size | Verification |
|-----------------|-----------------|------------------|--------------|--------------|
| M01 / [v0.1.0-M1] | Player character (4-dir walk) | player_sprite / assets/sprites/player.png | 32-48px world units | Screenshot: player visible, facing correct direction |
| M02 / [v0.1.0-M2] | Interaction prompt text | UI text (procedural) | viewport-relative | Screenshot: prompt visible near interactable |
| M03 / [v0.1.0-M3] | Ground items (pickupables) | item_icons / assets/items/ | 16-24px world units | Screenshot: items visible on ground |
| M04 / [v0.1.0-M4] | Inventory UI panel | inventory_bg / assets/ui/inventory_bg.png | 60%w × 70%h | Screenshot: inventory opens, items displayed |
| M05 / [v0.1.0-M5] | Equipped backpack on player | backpack_overlay / assets/sprites/player_backpack.png | 32-48px world units | Screenshot: player sprite shows backpack when equipped |
| M06 / [v0.1.0-M6] | Pressure bar | status_bar_frame + red fill (procedural) | 20%w × 3%h each | Screenshot: bar visible, color correct at thresholds |
| M07 / [v0.1.0-M7] | Hunger bar | status_bar_frame + green fill (procedural) | 20%w × 3%h each | Screenshot: bar visible, color correct at thresholds |
| M08 / [v0.1.0-M8] | Energy bar | status_bar_frame + blue fill (procedural) | 20%w × 3%h each | Screenshot: bar visible, color correct at thresholds |
| M09 / [v0.1.0-M9] | Level-up skill name popup | UI text (procedural) | viewport-relative | Screenshot: popup visible above player on level up |
| M10 / [v0.1.0-M10] | Death sequence (black screen + text) | UI text + black overlay (procedural) | full viewport | E2E: screen blacks out, text appears |
| M11 / [v0.1.0-M11] | Security guard NPC | guard_sprite / assets/sprites/guard.png | 32-48px world units | Screenshot: guard visible at school gate |
| M12 / [v0.1.0-M12] | Save notification | UI text (procedural) | viewport-relative | Screenshot: "已存档" text appears briefly |
| M13 / [v0.1.0-M13] | Scene backgrounds | tileset layers per scene / assets/tilesets/ | full viewport | Screenshot: scene background changes |
| M14 / [v0.1.0-M14] | Tutorial dialogue boxes | dialogue_box / assets/ui/dialogue_box.png | 80%w × 25%h | Screenshot: tutorial text appears in sequence |
| M15 / [v0.1.0-M15] | HUD elements (all bars + skill display) | status_bars + skill_icons (procedural + assets) | viewport-relative | Screenshot: all HUD elements at correct positions |
| M16 / [v0.1.0-M16] | Clue list with NEW markers | UI text + NEW badge (procedural) | viewport-relative | Screenshot: clue list visible with NEW markers |
| M17 / [v0.1.0-M17] | Title screen background + buttons | title_bg / assets/ui/title_bg.png + button assets | full viewport | Screenshot: title screen with buttons |
| M18 / [v0.1.0-M18] | Death overlay | black overlay + "又是这个梦……" text (procedural) | full viewport | Screenshot: overlay visible on death |

### Verify

- Player input -> entity response feels correct
- Movement direction matches input
- Animation direction matches movement direction
- Interaction prompt appears at correct proximity range
- Inventory open/close does not freeze gameplay
- Item effects apply correct stat changes
- Equipment state correctly gates plot progression
- Pressure/hunger/energy values clamp correctly and trigger thresholds
- Death sequence plays fully before save rollback
- Save data round-trips correctly (serialize → deserialize → compare)
- Scene transitions are smooth with correct spawn placement
- Tutorial progresses only on correct player actions
- HUD readable, no overflow or overlap
- Chinese text renders correctly in all UI elements
- No missing textures (magenta/checkerboard)
- Gameplay flow matches game description
- No visual glitches, clipping, or placeholder assets
- reference.png consistency: color palette, scale, camera angle, visual density
- DAG check passes (no circular node-creation dependencies)
- All gdUnit tests pass (pure logic systems + materialization systems)
- Optional VQA validation on screenshots

## Task Status

<!-- Update after each task completes. This is the resume point. -->

| # | Task | Status | Notes |
|---|------|--------|-------|
| R1 | Sprite Animation System (4-Directional Walk Cycle) | pending | |
| R2 | Dialogue System (Branching + UI Overlay) | pending | |
| M01 | Player movement (WASD/arrow keys) | pending | |
| M02 | Interaction proximity detection + prompt | pending | |
| M03 | Item pickup (auto on walk-over) | pending | |
| M04 | Inventory open/close + item use/equip | pending | |
| M05 | Equipment state + appearance change | pending | |
| M06 | Pressure system (gain/loss, thresholds, feedback) | pending | |
| M07 | Hunger system (decay, food recovery, thresholds, failure) | pending | |
| M08 | Energy system (decay, threshold warning, force-exit) | pending | |
| M09 | Skill learning (turn-in items to teacher NPC) | pending | |
| M10 | Instant-death plot (ID-01 corridor shadow, ID-02 fake exam) | pending | |
| M11 | Gate plot (security guard backpack check) | pending | |
| M12 | Save/load system (auto on scene switch, manual, nightly auto) | pending | |
| M13 | Scene transition (home ↔ street ↔ playground ↔ classroom) | pending | |
| M14 | Tutorial (forced, non-skippable, step-by-step) | pending | |
| M15 | HUD (3 status bars, skill levels, inventory button, interaction prompt) | pending | |
| M16 | Clue display (at home, after death, permanent collection) | pending | |
| M17 | Title screen (continue / new game) | pending | |
| M18 | Game over / death overlay UI | pending | |
