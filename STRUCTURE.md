# 太诡异学园（school_Survival）ECS Architecture

<!-- Scoped to a single tag (see ROADMAP.md). Captures the structure as
     it exists at the END of this tag — i.e., previous tags' systems +
     this tag's additions / refactors. -->

**Tag:** v0.1.0

## Dimension: 2D

## Input Actions

| Action | Keys |
|--------|------|
| move_left | A, Left |
| move_right | D, Right |
| move_up | W, Up |
| move_down | S, Down |
| interact | Space, Enter |
| inventory | I |

## Component Registry

<!-- All components in the game. Each component is pure data — no methods, no logic. -->
<!-- Field types use GDScript types: int, float, String, Vector2, Vector3, bool, Array, Dictionary -->

### Core Components

| Component | Field | Type | Default | Description |
|-----------|-------|------|---------|-------------|
| C_Transform | position | Vector2 | Vector2.ZERO | World position (gecs Entity has no built-in position) |
| C_Transform | facing | int | 0 | Facing direction: 0=down,1=left,2=right,3=up |
| C_NodeRef | node | Node | null | Reference to root Node in scene tree |

### Game Components

| Component | Field | Type | Default | Description |
|-----------|-------|------|---------|-------------|
| C_MovementIntent | direction | Vector2 | Vector2.ZERO | Desired movement direction from input |
| C_MovementIntent | speed | float | 120.0 | Movement speed in pixels/sec |
| C_Sprite | texture_path | String | "" | Path to sprite texture resource |
| C_Sprite | animation | String | "idle" | Current animation name |
| C_Sprite | frame_index | int | 0 | Current animation frame |
| C_Sprite | direction | int | 0 | Sprite facing direction |
| C_Physics | shape | String | "circle" | Collision shape type |
| C_Physics | radius | float | 12.0 | Collision radius in pixels |
| C_Interactable | interaction_type | int | 0 | 0=dialogue,1=pickup,2=scene_transition,3=gate_check |
| C_Interactable | target_id | String | "" | Dialogue ID / item ID / scene path / gate ID |
| C_Interactable | prompt_text | String | "" | Text shown in interaction prompt |
| C_PickupItem | item_id | String | "" | Item type identifier |
| C_PickupItem | quantity | int | 1 | Stack size |
| C_Inventory | items | Dictionary | {} | item_id -> quantity mapping |
| C_Inventory | max_slots | int | 20 | Max inventory capacity |
| C_Equipment | equipped_items | Dictionary | {} | slot -> item_id mapping |
| C_Equipment | appearance_overrides | Dictionary | {} | slot -> texture_path mapping |
| C_Pressure | current | int | 0 | Current pressure value (0-100) |
| C_Pressure | max | int | 100 | Maximum pressure |
| C_Hunger | current | int | 100 | Current hunger value (0-100) |
| C_Hunger | max | int | 100 | Maximum hunger |
| C_Energy | current | int | 1800 | Current energy (seconds remaining) |
| C_Energy | max | int | 1800 | Maximum energy |
| C_SkillLevel | chinese | int | 1 | Chinese skill grade (1-6) |
| C_SkillLevel | math | int | 1 | Math skill grade (1-6) |
| C_SkillLevel | english | int | 1 | English skill grade (1-6, locked in v0.1.0) |
| C_SkillLevel | pe | int | 1 | PE skill grade (1-6, locked in v0.1.0) |
| C_SkillLevel | art | int | 1 | Art skill grade (1-6, locked in v0.1.0) |
| C_SkillReq | subject | String | "" | Subject identifier for this skill-giver |
| C_SkillReq | required_item | String | "" | Item ID needed to level up |
| C_SkillReq | required_count | int | 1 | Quantity of item needed |
| C_DeathTrigger | trigger_type | int | 0 | 0=pressure_overflow,1=hunger_zero,2=instant_death_zone,3=fake_item_pickup |
| C_DeathTrigger | clue_id | String | "" | Clue granted on death |
| C_GateCondition | required_equipment | String | "" | Equipment item ID required to pass |
| C_GateCondition | fail_dialogue | String | "" | Dialogue shown when blocked |
| C_GateCondition | pass_dialogue | String | "" | Dialogue shown when allowed |
| C_SceneTransition | target_scene | String | "" | Path to target scene |
| C_SceneTransition | spawn_point | String | "" | Spawn marker name in target scene |
| C_SaveData | save_slot | String | "" | Save slot identifier |
| C_SaveData | last_save_time | int | 0 | Unix timestamp of last save |
| C_ClueCollection | clues | Dictionary | {} | clue_id -> {text, is_new} mapping |
| C_TutorialState | step | int | 0 | Current tutorial step (0=not started) |
| C_TutorialState | completed | bool | false | Whether tutorial is finished |
| C_GameState | is_first_play | bool | true | Whether this is the player's first session |
| C_GameState | current_scene | String | "" | Currently active scene path |
| C_Notification | message | String | "" | Notification text |
| C_Notification | duration | float | 2.0 | Display duration in seconds |
| C_AnimState | state | String | "idle" | Animation state machine state |
| C_AnimState | frame_time | float | 0.0 | Time accumulator for frame advance |
| C_NPCData | npc_id | String | "" | NPC identifier for dialogue lookup |
| C_NPCData | dialogue_tree | String | "" | Dialogue tree resource path |
| C_InteractionIntent | triggered | bool | false | Set by InputSystem when interact key pressed; consumed by InteractionSystem |
| C_ItemData | item_id | String | "" | Item type identifier for effect lookup |
| C_ItemData | effect_type | int | 0 | 0=none,1=restore_hunger,2=reduce_pressure,3=restore_energy |
| C_ItemData | effect_value | int | 0 | Magnitude of the effect |
| C_ItemData | equip_slot | String | "" | Equipment slot identifier (empty if not equippable) |
| C_PressureSource | amount | int | 0 | Pressure change amount (positive=gain, negative=loss) |
| C_FoodSource | amount | int | 0 | Hunger change amount (positive=restore, negative=decay) |
| C_DialogueState | is_active | bool | false | Whether dialogue is currently open |
| C_DialogueState | current_node | String | "" | Current dialogue node ID |
| C_DialogueState | speaker | String | "" | Current speaker name |
| C_DialogueState | text_buffer | String | "" | Full text of current line |
| C_DialogueState | reveal_index | int | 0 | How many characters have been revealed |
| C_DialogueState | choices | Array | [] | Available branch choices |
| C_DialogueState | awaiting_input | bool | false | Waiting for player to advance |

### Tag Components

<!-- Tags have no fields — they mark entity archetypes or states. -->

| Tag | Purpose |
|-----|---------|
| T_Player | Identifies the player entity |
| T_NPC | Identifies NPC entities |
| T_Enemy | Identifies enemy/hostile entities (e.g., shadow) |
| T_Item | Identifies ground item entities |
| T_Destroy | Marks entity for end-of-frame destruction |
| T_Equipped | Marks an item as currently equipped |
| T_DeathEvent | Marks a death event for ClueSystem processing |
| T_PickupEvent | Marks an item pickup event for NotificationSystem |
| T_LevelUpEvent | Marks a skill level-up event for NotificationSystem |
| T_ClueEvent | Marks a clue discovery event for NotificationSystem |
| T_EventTrigger | Marks an event for AudioSystem processing |

## System Schedule

<!-- All systems, grouped by phase, in execution order within each phase.
     Each system declares its data dependencies for DAG validation.
     "creates_node" and "requires_node" are for init-time node creation ordering. -->

### Phase: Input

| Order | System | Reads | Writes | Creates Node | Requires Node |
|-------|--------|-------|--------|-------------|---------------|
| 1 | InputSystem | T_Player | C_MovementIntent, C_InteractionIntent | — | — |

### Phase: Gameplay

| Order | System | Reads | Writes | Creates Node | Requires Node |
|-------|--------|-------|--------|-------------|---------------|
| 2 | TutorialSystem | C_GameState, C_TutorialState, T_Player | C_TutorialState | — | — |
| 3 | MovementSystem | C_MovementIntent, C_Transform | C_Transform | — | — |
| 4 | ProximitySystem | C_Transform, T_Player, C_Interactable | — | — | — |
| 5 | InteractionSystem | C_Transform, T_Player, C_Interactable, C_InteractionIntent | C_InteractionIntent | — | — |
| 6 | PickupSystem | C_Transform, T_Player, C_PickupItem, C_Inventory | C_Inventory, T_Destroy | — | — |
| 7 | GateSystem | C_GateCondition, C_Equipment, C_Interactable | — | — | — |
| 8 | DialogueSystem | C_Interactable, C_NPCData, C_GameState | C_DialogueState | — | — |
| 9 | SkillSystem | C_SkillLevel, C_SkillReq, C_Inventory | C_SkillLevel, C_Inventory | — | — |
| 10 | ItemEffectSystem | C_ItemData, C_Pressure, C_Hunger | C_Pressure, C_Hunger | — | — |
| 11 | PressureSystem | C_Pressure, C_PressureSource | C_Pressure | — | — |
| 12 | HungerSystem | C_Hunger, C_FoodSource | C_Hunger | — | — |
| 13 | EnergySystem | C_Energy | C_Energy | — | — |
| 14 | DeathSystem | C_Pressure, C_Hunger, C_Energy, C_DeathTrigger | C_SaveData, C_ClueCollection | — | — |
| 15 | EquipmentSystem | C_Equipment, C_ItemData | C_Equipment, C_Sprite | — | — |
| 16 | SaveSystem | C_GameState, C_Inventory, C_SkillLevel, C_ClueCollection, C_Equipment | C_SaveData | — | — |
| 17 | SceneTransitionSystem | C_SceneTransition, C_SaveData | C_GameState, C_Transform | — | — |
| 18 | ClueSystem | C_ClueCollection, T_DeathEvent | C_ClueCollection | — | — |
| 19 | NotificationSystem | T_PickupEvent, T_LevelUpEvent, T_ClueEvent | — | — | — |

### Phase: UI

| Order | System | Reads | Writes | Creates Node | Requires Node |
|-------|--------|-------|--------|-------------|---------------|
| 20 | HUDSystem | C_Pressure, C_Hunger, C_Energy, C_SkillLevel, C_Inventory | — | — | — |
| 21 | AudioSystem | C_Pressure, C_Hunger, C_Energy, T_EventTrigger | — | — | — |

### Phase: Materialization

<!-- Systems that project ECS data into Godot scene tree. -->

| Order | System | Reads | Writes | Creates Node | Requires Node |
|-------|--------|-------|--------|-------------|---------------|
| 30 | RenderSystem | C_Transform, C_Sprite | — | Sprite2D | — |
| 31 | PhysicsProjectionSystem | C_Transform, C_Physics | — | CollisionShape2D | — |
| 32 | AnimationSystem | C_Sprite, C_MovementIntent, C_AnimState | C_Sprite, C_AnimState | AnimationPlayer | Sprite2D |

### Phase: Cleanup

| Order | System | Reads | Writes | Creates Node | Requires Node |
|-------|--------|-------|--------|-------------|---------------|
| 99 | DestructionSystem | T_Destroy, C_NodeRef | — | — | — |

## Scene Markers

<!-- Marker nodes placed in Godot scenes. The runtime converter reads these
     and creates ECS entities with the listed component combinations. -->

| Marker Type | Components | Notes |
|-------------|------------|-------|
| PlayerSpawnMarker | C_Transform, T_Player, C_Pressure, C_Hunger, C_Energy, C_MovementIntent, C_Sprite, C_Physics, C_Inventory, C_Equipment, C_SkillLevel, C_SaveData, C_ClueCollection, C_GameState | Single instance per level; carries all player state |
| NPCMarker | C_Transform, T_NPC, C_Sprite, C_Physics, C_NPCData, C_Interactable | One per NPC instance |
| ItemSpawnMarker | C_Transform, T_Item, C_PickupItem, C_Sprite, C_Physics | Ground items |
| SceneExitMarker | C_Transform, C_Interactable, C_SceneTransition | Door/gate transition triggers |
| GateMarker | C_Transform, C_Interactable, C_GateCondition | Plot gate NPCs (e.g., security guard) |
| DeathZoneMarker | C_Transform, C_Physics, C_DeathTrigger | Instant death trigger areas |
| SpawnPointMarker | C_Transform | Named spawn points for scene transitions |

## Entity Archetypes

<!-- Common entity templates as component combinations.
     These are the "prefab" equivalents in ECS — not Godot scenes,
     but named sets of components that spawn together. -->

### Player
C_Transform, T_Player, C_Pressure, C_Hunger, C_Energy, C_MovementIntent, C_Sprite, C_Physics, C_Inventory, C_Equipment, C_SkillLevel, C_SaveData, C_ClueCollection, C_GameState, C_TutorialState

### NPC
C_Transform, T_NPC, C_Sprite, C_Physics, C_NPCData, C_Interactable

### GroundItem
C_Transform, T_Item, C_PickupItem, C_Sprite, C_Physics

### DeathZone
C_Transform, C_DeathTrigger, C_Physics (Area2D trigger, no sprite)

### SceneTransition
C_Transform, C_Interactable, C_SceneTransition, C_Physics (Area2D trigger)

### GateNPC
C_Transform, T_NPC, C_Sprite, C_Physics, C_NPCData, C_Interactable, C_GateCondition

## Node Projection

<!-- Which systems create which Godot nodes for which components.
     This is the "materialization" reference — how ECS data becomes visible. -->

| System | When Component Added | Node Created | Parent |
|--------|---------------------|-------------|--------|
| RenderSystem | C_Sprite | Sprite2D | Entity root Node |
| PhysicsProjectionSystem | C_Physics | CollisionShape2D | Entity root Node |
| AnimationSystem | C_AnimState | AnimationPlayer | Entity root Node |

<!-- Node lifecycle protocol:
     - on_construct: check for existing disabled node first, enable if found, else create new
     - on_destroy (component removed): disable node, do NOT free
     - Entity destruction: DestructionSystem queue_frees root Node (all children freed) -->

## Build Order

<!-- Dependency-aware implementation order.
     Pure logic systems first (no node dependencies), then materialization systems.
     Within each group, leaf dependencies before consumers. -->

1. Component definitions (all components registered)
2. DAG check tool setup
3. Pure logic systems (no node interaction):
   - InputSystem
   - MovementSystem
   - ProximitySystem
   - InteractionSystem
   - PickupSystem
   - GateSystem
   - DialogueSystem (logic layer)
   - SkillSystem
   - ItemEffectSystem
   - PressureSystem
   - HungerSystem
   - EnergySystem
   - DeathSystem
   - EquipmentSystem
   - SaveSystem
   - SceneTransitionSystem
   - ClueSystem
   - NotificationSystem
   - TutorialSystem
4. Materialization systems (create/manage nodes):
   - RenderSystem (creates Sprite2D)
   - PhysicsProjectionSystem (creates CollisionShape2D)
   - AnimationSystem (requires Sprite2D, creates AnimationPlayer)
5. UI systems (read ECS data, update Godot UI):
   - HUDSystem
   - AudioSystem
6. DestructionSystem (always last)
7. Scene marker converter
8. Integration wiring + gdUnit integration tests

## Asset Hints

<!-- Visual assets the architecture needs. The asset planner uses these. -->

- Player sprite (32-48px character, 4-direction walk cycle, school uniform, pixel art)
- NPC sprites (32-48px each: security guard, chinese teacher, math teacher, shadow, classmate)
- Tilesets (home room, street, school playground, classroom — tile-based, consistent pixel density)
- Item icons (16-24px: backpack, exam paper, spicy stick, milk tea, homework, flashlight, game console, lunch box, diary page, ancient scroll, math puzzle)
- UI elements (dialogue box, status bar frames, inventory background, buttons, notification popup)
- Audio SFX (pickup ding, inventory open/close, eat/drink, dialogue popup, heartbeat warning, death scream, level up, UI click)
