# Assets: 太诡异学园（school_Survival）

<!-- Cross-tag accumulating asset manifest. Assets are reusable across
     tags — an explosion sprite added in v0.1.0 may still be used in
     v0.5.0, so this file is not split per tag. The `Tag` column on
     every row marks which tag introduced the asset (use the earliest
     tag that needed it; later tweaks keep the original tag).

     /gm-gdd initial mode writes the skeleton.
     /gm-asset every tag appends rows for that tag's new assets and
     refines paths/status; it does not rewrite existing rows. -->

## Visual Style Source

Visual prompt language lives in `STYLE.md`.

## Asset Table

<!-- Master manifest of all visual assets across all tags. Each row's
     `Tag` is the tag that introduced the asset. -->

| # | Tag | Name | Type | Size | Generation Params | File Path | Status |
|---|-----|------|------|------|-------------------|-----------|--------|
| 1 | v0.1.0 | player_sprite | spritesheet | 128x128 (4 dirs x 4 frames) | Pixel art, elementary school student in uniform, 4-direction walk cycle (down/left/right/up), 32x32 per frame, top-down perspective, Q版 proportions, expressive face, consistent pixel density | assets/sprites/player.png | MISSING |
| 2 | v0.1.0 | guard_sprite | sprite | 32x48 | Pixel art, security guard in serious uniform, stiff expression, standing pose, top-down perspective, dark uniform with badge | assets/sprites/guard.png | MISSING |
| 3 | v0.1.0 | chinese_teacher_sprite | sprite | 32x48 | Pixel art, teacher with glasses holding pointer stick, standing pose, top-down perspective, professional attire | assets/sprites/chinese_teacher.png | MISSING |
| 4 | v0.1.0 | math_teacher_sprite | sprite | 32x48 | Pixel art, teacher with messy hair holding triangle ruler, standing pose, top-down perspective, slightly disheveled look | assets/sprites/math_teacher.png | MISSING |
| 5 | v0.1.0 | shadow_sprite | sprite | 32x48 | Pixel art, black humanoid figure with no facial features, ominous silhouette, top-down perspective, pure black with slight purple tint | assets/sprites/shadow.png | MISSING |
| 6 | v0.1.0 | classmate_sprite | sprite | 32x48 | Pixel art, generic student figure, standing pose, top-down perspective, school uniform, reusable with color variations | assets/sprites/classmate.png | MISSING |
| 7 | v0.1.0 | home_tileset | tileset | 256x256 (8x8 tiles) | Pixel art, small room interior: bed, desk, floor tiles, walls, window, door, top-down perspective, muted warm colors, cozy but slightly eerie | assets/tilesets/home.png | MISSING |
| 8 | v0.1.0 | street_tileset | tileset | 256x128 (8x4 tiles) | Pixel art, street/road: pavement, road markings, blurred building silhouettes on sides, top-down perspective, gray-blue muted palette | assets/tilesets/street.png | MISSING |
| 9 | v0.1.0 | playground_tileset | tileset | 256x256 (8x8 tiles) | Pixel art, school playground: ground tiles, basketball hoop, school gate, fence, top-down perspective, gray-green muted palette with red accents | assets/tilesets/playground.png | MISSING |
| 10 | v0.1.0 | classroom_tileset | tileset | 256x256 (8x8 tiles) | Pixel art, classroom interior: desks, chairs, blackboard, podium, windows, floor tiles, walls, top-down perspective, dark wood and gray-green palette | assets/tilesets/classroom.png | MISSING |
| 11 | v0.1.0 | item_backpack | icon | 24x24 | Pixel art, school backpack, bright color, recognizable silhouette, small icon | assets/items/backpack.png | MISSING |
| 12 | v0.1.0 | item_exam_paper | icon | 24x24 | Pixel art, exam paper with red 100 score mark, white paper with red accents | assets/items/exam_paper.png | MISSING |
| 13 | v0.1.0 | item_spicy_stick | icon | 24x24 | Pixel art, latiao (spicy stick snack), red packaging, recognizable snack shape | assets/items/spicy_stick.png | MISSING |
| 14 | v0.1.0 | item_milk_tea | icon | 24x24 | Pixel art, bubble milk tea cup, beige cup with brown pearls visible | assets/items/milk_tea.png | MISSING |
| 15 | v0.1.0 | item_homework | icon | 24x24 | Pixel art, homework notebook, blue cover with lines | assets/items/homework.png | MISSING |
| 16 | v0.1.0 | item_flashlight | icon | 24x24 | Pixel art, handheld flashlight, silver body with yellow light beam indicator | assets/items/flashlight.png | MISSING |
| 17 | v0.1.0 | item_game_console | icon | 24x24 | Pixel art, handheld game console, retro style, gray body with screen | assets/items/game_console.png | MISSING |
| 18 | v0.1.0 | item_lunch_box | icon | 24x24 | Pixel art, cafeteria lunch box, rectangular with food visible, steam lines | assets/items/lunch_box.png | MISSING |
| 19 | v0.1.0 | item_diary_page | icon | 24x24 | Pixel art, torn diary page, yellowed paper with handwritten lines | assets/items/diary_page.png | MISSING |
| 20 | v0.1.0 | item_ancient_scroll | icon | 24x24 | Pixel art, ancient Chinese scroll fragment, beige with black text lines | assets/items/ancient_scroll.png | MISSING |
| 21 | v0.1.0 | item_math_puzzle | icon | 24x24 | Pixel art, ancient math puzzle tablet, stone-like texture with symbols | assets/items/math_puzzle.png | MISSING |
| 22 | v0.1.0 | ui_dialogue_box | UI | 640x180 | Pixel art, dialogue box background, semi-transparent dark panel with decorative border, space for Chinese text and speaker portrait | assets/ui/dialogue_box.png | MISSING |
| 23 | v0.1.0 | ui_inventory_bg | UI | 400x500 | Pixel art, inventory/backpack background, dark panel with grid slots for items, leather texture hint | assets/ui/inventory_bg.png | MISSING |
| 24 | v0.1.0 | ui_button | UI | 128x48 | Pixel art, menu button background, dark with bright border, normal/hover/pressed states (3 frames) | assets/ui/button.png | MISSING |
| 25 | v0.1.0 | ui_title_bg | background | 1280x720 | Pixel art, title screen background, dark eerie school exterior at dusk, silhouettes, mysterious atmosphere, muted colors with single bright window light | assets/ui/title_bg.png | MISSING |
| 26 | v0.1.0 | player_backpack | overlay | 32x48 | Pixel art, backpack worn on player back, visible when equipped, matches backpack item style, attaches to player sprite | assets/sprites/player_backpack.png | MISSING |
| 27 | v0.1.0 | sfx_pickup | sfx | 0.5s | Short cheerful "ding" sound, item pickup feedback | assets/audio/pickup.wav | deferred |
| 28 | v0.1.0 | sfx_inventory_open | sfx | 0.3s | Paper/page flip sound, inventory open | assets/audio/inventory_open.wav | deferred |
| 29 | v0.1.0 | sfx_inventory_close | sfx | 0.3s | Paper/page flip sound, inventory close | assets/audio/inventory_close.wav | deferred |
| 30 | v0.1.0 | sfx_eat | sfx | 0.5s | Eating/chewing sound, food consumption | assets/audio/eat.wav | deferred |
| 31 | v0.1.0 | sfx_drink | sfx | 0.5s | Drinking/slurping sound, beverage consumption | assets/audio/drink.wav | deferred |
| 32 | v0.1.0 | sfx_dialogue_popup | sfx | 0.2s | Short popup sound, dialogue box appear | assets/audio/dialogue_popup.wav | deferred |
| 33 | v0.1.0 | sfx_heartbeat | sfx | 1.0s loop | Low frequency heartbeat, pressure warning at >90% | assets/audio/heartbeat.wav | deferred |
| 34 | v0.1.0 | sfx_death | sfx | 2.0s | Sudden scream/distorted noise followed by silence, instant-death plot trigger | assets/audio/death.wav | deferred |
| 35 | v0.1.0 | sfx_level_up | sfx | 1.5s | Cheerful celebratory sound, skill level up | assets/audio/level_up.wav | deferred |
| 36 | v0.1.0 | sfx_ui_click | sfx | 0.1s | Short click sound, UI button press | assets/audio/ui_click.wav | deferred |
| 37 | v0.1.0 | sfx_stomach | sfx | 1.0s loop | Stomach growling, hunger warning at <10% | assets/audio/stomach.wav | deferred |
| 38 | v0.1.0 | sfx_footstep | sfx | 0.2s | Light footstep, different variants for indoor/outdoor | assets/audio/footstep.wav | deferred |

## Visual Asset Contract

<!-- Runtime contract for visible assets. Each gameplay-visible object, non-text
     UI element, and scene reference should map to an ASSETS.md row or to
     `procedural`, `UI text`, or `not required this tag`.
     Use `asset_name / assets/...` for concrete asset bindings.
     `not required this tag` needs a deferral reason in Readability Requirement. -->

| Tag | Scene / Mechanic | Visible Object | Asset Row / Path | Runtime Size | Visual Role | Readability Requirement | Source |
|-----|------------------|----------------|------------------|--------------|-------------|-------------------------|--------|
| v0.1.0 | Gameplay / [v0.1.0-M1] | player character | player_sprite / assets/sprites/player.png | 32-48px world units | controllable player | readable silhouette against dark backgrounds; 4-dir facing clearly distinguishable | anchor |
| v0.1.0 | Gameplay / [v0.1.0-M5] | backpack overlay on player | player_backpack / assets/sprites/player_backpack.png | 32-48px world units | equipment visual | clearly visible when equipped, attaches to player back | derivative of player sprite |
| v0.1.0 | SchoolPlayground / [v0.1.0-M11] | security guard NPC | guard_sprite / assets/sprites/guard.png | 32-48px world units | gate keeper | readable figure at school gate, distinct uniform | style anchor |
| v0.1.0 | Classroom / [v0.1.0-M9] | chinese teacher NPC | chinese_teacher_sprite / assets/sprites/chinese_teacher.png | 32-48px world units | skill trainer | glasses and pointer stick clearly visible | style anchor |
| v0.1.0 | Classroom / [v0.1.0-M9] | math teacher NPC | math_teacher_sprite / assets/sprites/math_teacher.png | 32-48px world units | skill trainer | messy hair and triangle ruler clearly visible | style anchor |
| v0.1.0 | Classroom / [v0.1.0-M10] | shadow entity | shadow_sprite / assets/sprites/shadow.png | 32-48px world units | instant-death threat | ominous silhouette, instantly recognizable as danger | style anchor |
| v0.1.0 | All gameplay / [v0.1.0-M3] | ground items (pickupables) | item_* / assets/items/ | 16-24px world units | collectibles | bright enough to stand out against dark tilesets | style anchor |
| v0.1.0 | HomeRoom | home background | home_tileset / assets/tilesets/home.png | full viewport | safe zone atmosphere | cozy but slightly eerie, warm muted colors | style anchor |
| v0.1.0 | Street | street background | street_tileset / assets/tilesets/street.png | full viewport | transition atmosphere | gray-blue muted, blurred building sides | style anchor |
| v0.1.0 | SchoolPlayground | playground background | playground_tileset / assets/tilesets/playground.png | full viewport | first danger zone | gray-green with red accent gate | style anchor |
| v0.1.0 | Classroom | classroom background | classroom_tileset / assets/tilesets/classroom.png | full viewport | learning/danger zone | dark wood, gray-green, blackboard visible | style anchor |
| v0.1.0 | All scenes / [v0.1.0-M15] | pressure bar | procedural (red fill + dark frame) | 20%w x 3%h | status display | red fill clearly visible against dark frame | procedural |
| v0.1.0 | All scenes / [v0.1.0-M15] | hunger bar | procedural (green fill + dark frame) | 20%w x 3%h | status display | green fill clearly visible against dark frame | procedural |
| v0.1.0 | All scenes / [v0.1.0-M15] | energy bar | procedural (blue fill + dark frame) | 20%w x 3%h | status display | blue fill clearly visible against dark frame | procedural |
| v0.1.0 | All scenes / [v0.1.0-M15] | skill level display | procedural (numbers/icons) | viewport-relative | progression display | Chinese numerals 1-6 readable at 1280x720 | procedural |
| v0.1.0 | All scenes / [v0.1.0-M2] | interaction prompt | UI text (procedural) | viewport-relative | input hint | Chinese text "按空格对话" readable | procedural |
| v0.1.0 | Dialogue / [v0.1.0-M2] | dialogue box | ui_dialogue_box / assets/ui/dialogue_box.png | 80%w x 25%h | conversation UI | text area large enough for Chinese dialogue lines | style anchor |
| v0.1.0 | Inventory / [v0.1.0-M4] | inventory panel | ui_inventory_bg / assets/ui/inventory_bg.png | 60%w x 70%h | inventory UI | grid slots visible, item icons readable at 24px | style anchor |
| v0.1.0 | TitleScreen / [v0.1.0-M17] | title background | ui_title_bg / assets/ui/title_bg.png | full viewport | menu identity | dark eerie school atmosphere, title text readable on top | style anchor |
| v0.1.0 | TitleScreen / [v0.1.0-M17] | menu buttons | ui_button / assets/ui/button.png | 15%w x 8%h | menu navigation | normal/hover/pressed states visually distinct | style anchor |
| v0.1.0 | All scenes / [v0.1.0-M14] | tutorial text | UI text (procedural) | viewport-relative | onboarding | Chinese tutorial text readable in dialogue box | procedural |
| v0.1.0 | All scenes / [v0.1.0-M10] | death overlay | procedural (black rect + text) | full viewport | death sequence | "又是这个梦……" text centered and readable | procedural |
| v0.1.0 | HomeRoom / [v0.1.0-M16] | clue list | UI text + NEW badge (procedural) | viewport-relative | clue display | clue text readable, NEW badge clearly visible | procedural |

## Animated Sprites

<!-- Spritesheet breakdown for animated assets. -->

### player_sprite (tag: v0.1.0)
- **File:** assets/sprites/player.png
- **Frame size:** 32x32 (or 48x48)
- **Frames:** 16 (4 directions x 4 frames each)
- **FPS:** 8
- **Loop:** true
- **Directions:** down, left, right, up
- **Layout:** 4x4 grid — row 0: down, row 1: left, row 2: right, row 3: up

### ui_button (tag: v0.1.0)
- **File:** assets/ui/button.png
- **Frame size:** 128x48
- **Frames:** 3
- **FPS:** 0 (state-driven, not time-driven)
- **Loop:** false
- **Directions:** single
- **Layout:** 1x3 horizontal — frame 0: normal, frame 1: hover, frame 2: pressed

## 3D Models

<!-- Only for 3D projects. Omit section for 2D. -->

## Audio

<!-- Sound effects and music. -->

| # | Tag | Name | Type | Duration | File Path | Status |
|---|-----|------|------|----------|-----------|--------|
| 1 | v0.1.0 | sfx_pickup | sfx | 0.5s | assets/audio/pickup.wav | deferred |
| 2 | v0.1.0 | sfx_inventory_open | sfx | 0.3s | assets/audio/inventory_open.wav | deferred |
| 3 | v0.1.0 | sfx_inventory_close | sfx | 0.3s | assets/audio/inventory_close.wav | deferred |
| 4 | v0.1.0 | sfx_eat | sfx | 0.5s | assets/audio/eat.wav | deferred |
| 5 | v0.1.0 | sfx_drink | sfx | 0.5s | assets/audio/drink.wav | deferred |
| 6 | v0.1.0 | sfx_dialogue_popup | sfx | 0.2s | assets/audio/dialogue_popup.wav | deferred |
| 7 | v0.1.0 | sfx_heartbeat | sfx | 1.0s loop | assets/audio/heartbeat.wav | deferred |
| 8 | v0.1.0 | sfx_death | sfx | 2.0s | assets/audio/death.wav | deferred |
| 9 | v0.1.0 | sfx_level_up | sfx | 1.5s | assets/audio/level_up.wav | deferred |
| 10 | v0.1.0 | sfx_ui_click | sfx | 0.1s | assets/audio/ui_click.wav | deferred |
| 11 | v0.1.0 | sfx_stomach | sfx | 1.0s loop | assets/audio/stomach.wav | deferred |
| 12 | v0.1.0 | sfx_footstep | sfx | 0.2s | assets/audio/footstep.wav | deferred |

## Budget Tracking

<!-- Track generation costs if using paid APIs. Per-asset rows; the
     totals row sums everything across all tags. -->

| Asset | Tag | Tool | Cost | Notes |
|-------|-----|------|------|-------|
| player_sprite | v0.1.0 | GEMINI_API | $0.00 | |
| guard_sprite | v0.1.0 | GEMINI_API | $0.00 | |
| chinese_teacher_sprite | v0.1.0 | GEMINI_API | $0.00 | |
| math_teacher_sprite | v0.1.0 | GEMINI_API | $0.00 | |
| shadow_sprite | v0.1.0 | GEMINI_API | $0.00 | |
| classmate_sprite | v0.1.0 | GEMINI_API | $0.00 | |
| home_tileset | v0.1.0 | GEMINI_API | $0.00 | |
| street_tileset | v0.1.0 | GEMINI_API | $0.00 | |
| playground_tileset | v0.1.0 | GEMINI_API | $0.00 | |
| classroom_tileset | v0.1.0 | GEMINI_API | $0.00 | |
| item_backpack | v0.1.0 | GEMINI_API | $0.00 | |
| item_exam_paper | v0.1.0 | GEMINI_API | $0.00 | |
| item_spicy_stick | v0.1.0 | GEMINI_API | $0.00 | |
| item_milk_tea | v0.1.0 | GEMINI_API | $0.00 | |
| item_homework | v0.1.0 | GEMINI_API | $0.00 | |
| item_flashlight | v0.1.0 | GEMINI_API | $0.00 | |
| item_game_console | v0.1.0 | GEMINI_API | $0.00 | |
| item_lunch_box | v0.1.0 | GEMINI_API | $0.00 | |
| item_diary_page | v0.1.0 | GEMINI_API | $0.00 | |
| item_ancient_scroll | v0.1.0 | GEMINI_API | $0.00 | |
| item_math_puzzle | v0.1.0 | GEMINI_API | $0.00 | |
| ui_dialogue_box | v0.1.0 | GEMINI_API | $0.00 | |
| ui_inventory_bg | v0.1.0 | GEMINI_API | $0.00 | |
| ui_button | v0.1.0 | GEMINI_API | $0.00 | |
| ui_title_bg | v0.1.0 | GEMINI_API | $0.00 | |
| player_backpack | v0.1.0 | GEMINI_API | $0.00 | |
| **Total** | — | | **$0.00** | |

## Post-Processing Notes

<!-- Any manual steps needed after generation. -->

- player_sprite (v0.1.0): needs grid slicing into 4x4 frames (32x32 or 48x48 per frame); verify 4-direction consistency
- ui_button (v0.1.0): needs grid slicing into 3 horizontal frames (normal/hover/pressed)
- tilesets (v0.1.0): configure in Godot TileSet resource with 32x32 or 16x16 cell size
- item icons (v0.1.0): ensure consistent 24x24 pixel density; may need padding for centered display in inventory grid
- player_backpack (v0.1.0): align attachment point to player sprite back position for overlay rendering
