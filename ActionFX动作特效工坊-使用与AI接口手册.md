# 方块动作特效工坊（MC ActionFX Studio）使用与 AI 接口手册

**作者：Baimor111**

> 一套用来「自由设计《我的世界》Java 1.20.1 人物动作、特效与自定义造物」的工具组合：
> ① 单文件网页设计器 `方块动作特效工坊.html`（3D 预览 + 关键帧 + 粒子/弧光/光束 + 自定义骨骼挂载 + 状态机/连招 + **造物工坊：生物 / Boss / 特殊方块 / 物品外观** + 内嵌附加功能《方块像素工坊》 + AI 控制台）；
> ② 配套 Forge 1.20.1 模组 `mcfax-1.0.0.jar`（显示名 **ActionFX Studio Bridge**，modid `mcfax`），把网页里设计的动作、特效、挂载、状态机、**造物（生物/Boss、特殊方块、物品外观）**在游戏里真实生成与播放；
> ③ 两端都带 AI 操作接口：网页端 `window.mcfStudio` / `postMessage` / 离线自然语言控制台；模组端 HTTP API `/api/v1/*`（含 `/api/v1/craft/*`）+ `/ai/manifest` + SSE 事件流 + 内置 `bridge.js`。
>
> 网页设计器版本 1.2.0 · AI 契约版本 1.2.0 · 模组版本 1.0.0 · Forge 1.20.1-47.x · 无需联网、无需安装（网页双击即可用）
>
> **1.2.0 重点**：面向 AI 创作的整套改造 —— 单一事实源的 AI 契约（`ai_contract.json`，由它生成严格 JSON Schema、MCP / OpenAI 工具定义与自动提示词）、结构化错误自纠、只读查询（投影 / 分页 / 过滤）、`validate` 校验、`dry_run` 预演差异、快照撤销 / 重做、`requestId` 幂等、`ifRevision` 乐观并发、规则层 / 大模型层双层标注、MCP（Streamable HTTP）服务器与自动提示词。详见 §8。

---

## 0. 交付清单

| 文件 | 说明 |
| --- | --- |
| `方块动作特效工坊.html` | 单文件自包含网页设计器（原生 JS + 自写 WebGL，无外链、无 CDN）。双击即可在 Edge / Chrome 打开；也可在线访问（见交付链接）。七个模式 + 内嵌完整版《方块像素工坊》（离线，无需另开文件）。 |
| `mcfax-1.0.0.jar` | Forge 1.20.1 模组（已 reobf，576 KB），放入 `mods/` 即可。内置 `AiContract`（JSON Schema 生成、MCP 工具定义、自动提示词、唯一契约资源 `assets/mcfax/ai_contract.json`）。内置资源包 `studio_core`：34 个动作 / 23 个特效预设 / 8 个挂载 / 7 个骨骼组 / 2 个状态机 / **2 个生物·Boss（暗影领主、熔岩石像） / 2 个特殊方块（符文祭坛、暗影水晶方块） / 2 个物品外观（星界之刃、暗影法球）**。 |
| `方块动作特效工坊-源码包.zip` | 模组完整源码（Gradle 工程、`dev.mcfax.*` 核心引擎、客户端渲染/GUI、造物运行时与渲染器、单元测试 `CoreEngineTest` 19 项 + `CraftDefTest` 7 项 + `AiContractTest` 8 项 = 34 项）+ 网页端源码（含 `i_craft.js`、`j_ai.js`、`pixel_studio_embed.html`、`craft_builtin.json`）与 `build.py` + AI 契约 `ai_contract.json` 与生成器 `tools/gen_ai_contract.py` + 本手册。 |
| 本手册 | 使用说明 + 全部 AI 接口参考。 |

---

## 1. 五分钟上手

### 1.1 只用网页（设计 + 预览 + 导出）

1. 双击 `方块动作特效工坊.html`（或打开在线链接）。首次加载会自带「ActionFX Studio 官方核心预设库」。
2. 顶部七个模式页签：**动作编辑 / 特效工坊 / 骨骼与挂载 / 状态机与连招 / 造物工坊 / AI 控制台 / 游戏联动**。`Tab` 循环切换。
3. 左侧列表选中条目 → 中间 3D 视口拖动旋转视角、滚轮缩放、Shift/右键拖动平移 → 右侧检查器改数值 → 底部时间轴/曲线编辑。
4. 顶部 `导入 / 导出`：可导入 `mcfx-pack` 资源包、整套工程 `mcfxproj`、单动作、单特效 JSON，以及 `.bbmodel` / Java 物品模型；导出的 `.json` 直接丢进 `config/mcfax/packs/` 或在「游戏联动」里一键推送。

### 1.2 装模组（游戏内对接）

1. 准备 Minecraft **Java 1.20.1** + **Forge 47.x**（推荐 47.3.0 及以上）。
2. 把 `mcfax-1.0.0.jar` 放进游戏目录 `mods/`（客户端与服务端都放；专用服务器也要放）。
3. 启动游戏进入存档，聊天框输入 `/mcfax status`：看到 `HTTP AI bridge listening on http://127.0.0.1:25590` 即成功。
4. 按 **K** 打开游戏内「ActionFX Studio」控制面板（五页签：动作 / 特效 / 挂载·状态机 / AI 控制 / 状态），可浏览资源包、一键播放、触发状态机事件、输入自然语言。
5. 回到网页 → 顶部「游戏联动」→ 点「连接并测试」→ 「推送整个资源包」→ 「▶ 游戏内播放当前动作 / 当前特效」。之后你在网页里改的动作/特效，推送后游戏里立刻生效（默认开启热重载）。

> 命令行同样可用：`/mcfax list`、`/mcfax play studio_core:spin_slash`、`/mcfax fx studio_core:fire_explosion`、`/mcfax ai 释放旋风斩然后屏幕闪白`、`/mcfax save`、`/mcfax reload` 等。

### 1.3 模组在游戏里做了什么

- **动作（非侵入式，兼容其它动作模组）**：模组**不再永久替换**任何 `PlayerRenderer` 的模型或 `ItemInHandLayer`。默认状态下玩家的渲染完全走原版 / 其它模组（如 Better Combat + playerAnimator）自己的模型与混入链路；只有当某个玩家正在播放本模组的自定义动作、特效或挂载时，才在 `RenderPlayerEvent.Pre` 里临时把该渲染器的 `model` 字段换成 `StudioPlayerModel`（独立烘焙的皮肤模型实例），并在 `RenderPlayerEvent.Post`（以及每 tick 的兜底 `flushSwappedModels()`）立即换回原模型；`StudioRenderLayer` 只是追加到渲染层列表末尾，`StudioHandLayer` 只在发现严格等于原版 `ItemInHandLayer` 的层时才替换。`StudioPlayerModel` 仅在该玩家有生效姿态时才写回部件变换（`StudioPoseSolver.needsSolve` 为假时直接 `return`，不碰任何部件）；姿态基准直接从渲染器现有模型部件的当前变换读取（`StudioPoseSolver.solve`），所以与 playerAnimator 的姿态混合、Better Combat 的攻击动画不会互相破坏。用与网页端**逐位一致**的姿态解算（`dev.mcfax.core.anim.PoseEngine`，跨语言测试 24640 个浮点最大误差 6.7e-6）驱动原版 64×64 皮肤模型的 6 个部件 + 自定义骨骼几何体；支持多层混合（`fullbody / upper_body / lower_body / head / arms / right_arm / left_arm / add_layer / additive / custom`）、权重、优先级、淡入淡出、播放速度、循环、seek。
- **特效**：`ClientFxEngine` 用与网页同构的预设 JSON 实时渲染粒子（11 种发射形状、60+ 粒子形状/贴图）、弧光（ring / slash / magicCircle / halo / dome / cone / lightning / crack / helixRibbon）、光束、震屏、闪屏、顿帧、FOV 冲击、镜头光晕；`vanilla: true` 的项会退化为原版粒子/音效（供原版客户端可见）。
- **挂载**：几何体方块、物品模型（`item`）、图标（`icon`）绑定到任意骨骼，可被动作轨道驱动位置/旋转/缩放/显隐，支持 `emissive` 自发光、`hideItem` 隐藏原版手持物。
- **状态机与连招**：`StateMachineRunner` 在服务端按 tick 推进状态、自动转移 `finish/next`、处理外部事件（`state_machine_event`）；`sequence` 连招按时间表串起多个动作/特效/震屏/闪屏。
- **造物（生物 / Boss / 特殊方块 / 物品外观）**：资源包新增 `entities` / `blocks` / `items` 三张表。模组用三个通用注册体在游戏里实例化它们：`mcfax:custom_mob`（继承原版怪物 AI：游荡、近战、锁定玩家；带属性、技能冷却/射程/血量阈值、狂暴阶段切换、掉落表、Boss 血条，支持待机/攻击/施法/受击四种程序化动作）、`mcfax:custom_block`（自定义硬度、亮度、是否发光/透明/可碰撞，放置·破坏·每 4 秒一次的常驻环境特效）、`mcfax:studio_item`（把 `items` 的像素画布实时生成动态纹理，做出有厚度的 3D 挤出物品外观；支持主手 / 副手 / 物品栏 / 掉落物渲染）。详见 §2.5。
- **性能**：客户端姿态解算与特效渲染做过零分配/缓存改造（见 §6），不在每帧热路径上创建临时对象；无关实体/方块不产生任何额外开销。

---

## 2. 网页端设计器

### 2.1 七个模式

| 模式 | 作用 |
| --- | --- |
| **动作编辑** | 左侧动作列表（搜索 / 分类 / 新建 / 复制 / 删除）；右侧检查器（名称、id、时长、循环、混合层、混合模式、权重、优先级、淡入淡出、帧率、标签、骨骼变换关键帧、多图层叠加预览、动作事件时间轴）；底部时间轴（按骨骼+通道分组的关键帧行，拖拽/双击插帧）+ 曲线编辑器（XYZ 三色曲线，`ease` 曲线族）。 |
| **特效工坊** | 结构总览（发射器 / 弧光 / 光束 / 音频 / 震屏 / 闪屏 / 光照，可增删）；每个元素的详细参数（时间、绑定骨骼与偏移、发射形状、粒子颜色/大小/寿命/速度/重力/阻力/拖尾、弧光类型/半径/厚度/旋转/颜色渐变…）；底部特效时间条可拖拽调起止。 |
| **骨骼与挂载** | 三个子页签：**挂载**（几何体方块列表 / 物品模型 / 图标；从 `.bbmodel` 或 Java 物品模型一键转挂载）、**骨骼组**（自制翅膀/尾巴/光环等附加骨骼与小方块几何）、**姿态/绑定骨架**（44 个节点）。  **角色身上默认不挂载任何骨骼组 / 挂载项（干净角色）**：在左侧列表或底部「骨骼组 / 挂载项」卡片点「○ 挂载到角色」才会装到身上（可多件叠加，切换模式仍保留），再点「● 已挂载 · 点击卸下」或视口右上角「卸下全部 (N)」一键清空；仅选中条目时只在视口中临时预览（HUD 显示「预览 ××（未挂载）」）。动作里实际驱动到的骨骼组在播放时会自动显示。 |
| **状态机与连招** | 状态机编辑：状态列表 + 转移表 + 画布（可拖动状态卡片布局）；「模拟」按钮按时间推进当前状态并高亮；连招序列（`sequence`）步骤表（时间点 → 动作/特效/闪屏…）。 |
| **造物工坊** | 四个子页签（左侧）：**生物 / Boss**、**特殊方块**、**物品外观**、**像素画室**。① 生物 / Boss：属性（生命/伤害/护甲/击退抗性/移速/索敌范围/模型缩放/碰撞箱/视线高度）、是否 Boss 与血条颜色、模型部件（方块，可指定骨骼、起止坐标、颜色、透明度、发光）、技能列表（绑定特效预设、冷却、射程、施放距离/血量阈值、伤害、特效缩放、朝向偏移）、狂暴阶段（血量阈值 → 特效 + 公告 + 速度/伤害倍率）、掉落表；视口实时播放程序化动作（待机/攻击/施法/受击）并可试放任意技能。② 特殊方块：硬度、亮度、整体发光、实体碰撞、透明、方块的放置/破坏/常驻环境特效（可预览）、模型部件（方块局部坐标 0–1）。③ 物品外观：像素画布（16×16 等）+ 画笔/橡皮/油漆桶/吸管/水平镜像 + 透明度 0–255 滑块 + 导入/导出 PNG + 整层填充/翻转/旋转/反相；视口实时 3D 挤出预览（可拖拽旋转）；底部另带「物品像素绘制器」。④ 像素画室：内嵌完整版《方块像素工坊》附加功能。详见 §2.5。 |
| **AI 控制台** | 左：自然语言（离线规则解析）→ 右侧生成结构化命令 → 「复制」/「▶ 执行」/「+ 命令」手写 JSON；全部原子批执行（任一条失败整批回滚）。最右侧为完整命令参考（含造物命令）。 |
| **游戏联动** | 桥地址（默认 `http://127.0.0.1:25590`）、Token（对应 `config/mcfax.json` 的 `token`）、连接并测试、查看能力清单、在线玩家、一键推送资源包/当前动作/当前特效、游戏内播放、停止全部、从游戏拉取资源包；SSE 实时事件日志。 |

### 2.2 视口操作

- 左键拖动 = 旋转轨道相机；右键 / Shift+拖动 = 平移；滚轮 = 缩放；双击视口 = 视角复位。
- 视口右上角还有一个**「卸下全部 (N)」**按钮：N > 0 时出现（表示角色身上当前挂载了 N 项骨骼组/挂载项），点击一键回到干净角色。
- 视口右上角开关：**网格 / 骨骼**（显示骨架线与关节点）/ **洋葱皮**（前后帧半透明叠影，间隔可在时间轴上方调）/ **视角复位**；第二行：**外层**（皮肤第二层）/ **Slim**（Alex 细臂模型）/ **皮肤…**（上传 64×64 皮肤 PNG，仅本地预览，不上传）/ **默认皮肤**。
- 画布上直接点击关节点可选中骨骼；拖动骨骼名旁边的时间轴标记可整体移动关键帧。

### 2.3 快捷键

| 键 | 功能 |
| --- | --- |
| `Space` | 播放 / 暂停 |
| `K` | 在当前时间给选中骨骼的当前通道插入关键帧 |
| `Delete` / `Backspace` | 删除选中的关键帧 |
| `←` / `→` | 逐帧步进 |
| `Tab` | 切换七个模式 |
| `Ctrl+Z` / `Ctrl+Shift+Z` / `Ctrl+Y` | 撤销 / 重做 |
| `Ctrl+S` | 打开导出面板 |
| `Ctrl+N` | 新建当前类型条目 |
| `Ctrl+Enter` | AI 控制台：解析自然语言；`Ctrl+Shift+Enter` 解析并直接执行 |
| `Esc` | 关闭弹窗 / 菜单 |

### 2.4 资源包（`mcfx-pack`）JSON 结构

```jsonc
{
  "format": "mcfx-pack", "version": 1, "id": "studio_core", "name": "…", "author": "…", "description": "…",
  "clips": { "spin_slash": { "id": "spin_slash", "name": "旋风斩", "duration": 1.35, "loop": false,
      "layer": "fullbody", "blendMode": "override", "weight": 1, "priority": 10, "fadeIn": 0.12, "fadeOut": 0.18,
      "bones": { "rightArm": { "rot": [[0, [-30, 0, 20], "easeInOutSine"], [0.25, [-95, -15, 82], "easeOutBack"]] } },
      "events": [ { "t": 0.2, "type": "sound", "id": "entity.player.attack.sweep", "volume": 1.0, "pitch": 0.8 } ],
      "attachments": { "cyan_katana": { "visible": [[0, [1,1,1], "linear"], [1.1, [0,0,0], "linear"]] } } } },
  "fx": { "fire_explosion": { "id": "fire_explosion", "name": "烈焰爆炸", "duration": 2.2, "loop": false,
      "emitters": [ { "start": 0, "duration": 0.4, "bone": "", "offset": [0, 0, 0], "shape": { "type": "sphere", "radius": 0.6 },
          "particle": { "shape": "spark", "size": [0.5, 0.9], "colors": ["#FFE08A", "#FF7A00", "#FF3D00"], "lifetime": [0.4, 0.9] },
          "velocity": { "speed": [1.2, 4.5] }, "motion": { "gravity": -6, "drag": 1.2 } } ],
      "arcs": [ { "kind": "ring", "start": 0, "duration": 0.5, "radius": 1.5, "endRadius": 3.2, "thickness": 0.2, "colors": ["#FFD27A", "#FF5A00"] } ],
      "beams": [], "sounds": [], "shake": [ { "start": 0, "intensity": 0.8, "duration": 0.25 } ],
      "flashes": [ { "start": 0, "color": "#FFD9A0", "intensity": 0.5, "duration": 0.15 } ], "lights": [] } },
  "attachments": { "cyan_katana": { "type": "cubes", "parentBone": "rightHand", "pos": [0, 1.5, -0.8], "rot": [0, 0, 0], "scale": [1, 1, 4],
      "emissive": true, "hideItem": false, "cubes": [ { "from": [-1.15, 1.1, -0.45], "to": [-0.65, 21, 0.45], "color": "#67E8F9" } ] } },
  "rigs": { "demon_wings": { "parentBone": "body", "bones": { "wing_l": { "parent": "back", "pivot": [-2, 4, 3], "cubes": [ { "from": [-14, -2, 0], "to": [-2, 10, 1.2], "color": "#7C3AED" } ] } } } },
  "stateMachines": { "combat_fsm": { "entry": "idle",
      "states": [ { "id": "idle", "clip": "idle_breath", "loop": true }, { "id": "slash", "clip": "slash_combo" } ],
      "transitions": [ { "from": "*", "to": "slash", "event": "slash", "fade": 0.1 }, { "from": "slash", "to": "idle", "event": "finish", "fade": 0.2 } ] } },
  "sequences": { "demo_combo": { "steps": [ { "at": 0, "type": "play", "clip": "slash_combo" }, { "at": 0.5, "type": "fx", "preset": "sword_wave_cyan" } ] } }
}
```

- 关键帧数组两种写法都支持：`[时间, [x,y,z], "ease"]` 与 `{ "t": 0, "v": [x,y,z], "ease": "linear" }`；时间单位秒；旋转单位**度**（欧拉 XYZ，模型空间：角色面朝 **-Z**，+Y 向上为负，+X 为角色左手侧）。
- `bones.<名>.<通道>`：通道 `rot` / `pos`（模型像素，1 方块 = 16 px）/ `scale`；`layer` 可取 `fullbody`、`upper_body`、`lower_body`、`head`、`arms`、`right_arm`、`left_arm`、`additive`（叠加混合）、`custom`（配 `mask:[骨骼…]`）；`blendMode` 为 `override` 或 `additive`。
- 骨骼名（44 节点）：`root`、`body`、`head`、`hat`、`rightArm`、`leftArm`、`rightLeg`、`leftLeg` 及辅助节点 `rightHand`、`leftHand`、`rightFoot`、`leftFoot`、`chest`、`back`、`waist`、`headTop`、`headFront`，加上各 `rigs` 里的自定义骨骼。
- 挂载类型：`cubes`（方块几何）/ `item`（物品模型，`item:"minecraft:diamond_sword"`）/ `icon`（发光图标）。
- 模组端把资源包存放在 `config/mcfax/packs/<packId>.json`；`GET /api/v1/packs/<id>` 返回的 `pack` 字段是 JSON 字符串。
- 造物三张表（均可省略；每个资源包每类最多 64 项，只含造物的包也合法）：

```jsonc
{
  "entities": { "shadow_lord": { "id": "shadow_lord", "name": "暗影领主", "desc": "…", "boss": true, "bossName": "暗影领主", "bossColor": "#FF55FF",
      "health": 360, "damage": 12, "armor": 8, "knockbackResistance": 0.75, "speed": 0.28, "followRange": 32, "scale": 1,
      "hitbox": { "width": 1.4, "height": 3.0 }, "eyeHeight": 2.6,
      "model": { "cubes": [ { "name": "头部", "bone": "head", "from": [-0.34, 2.26, -0.34], "to": [0.34, 3.0, 0.34], "color": "#2E1D65", "emissive": false } ] },
      "skills": [ { "id": "slam", "name": "暗影震击", "fx": "studio_core:shockwave", "cooldown": 8, "range": 6, "hpBelow": 1, "damage": 14, "fxScale": 1.3, "fxOffset": [0, 0.1, 0] } ],
      "phases": [ { "hpBelow": 0.6, "name": "狂暴", "fx": "studio_core:soul_spirit", "speedMul": 1.3, "damageMul": 1.2 } ],
      "loot": [ { "item": "minecraft:ender_pearl", "min": 1, "max": 3, "chance": 0.6 } ] } },
  "blocks": { "rune_altar": { "id": "rune_altar", "name": "符文祭坛", "desc": "…", "hardness": 4.5, "lightLevel": 7, "glowing": true, "solid": true, "transparent": false,
      "model": { "cubes": [ { "name": "石质底座", "from": [0, 0, 0], "to": [1, 0.25, 1], "color": "#334155", "emissive": false } ] },
      "fx": { "place": "studio_core:magic_circle", "break": "studio_core:teleport_burst", "ambient": "studio_core:charge_aura" } } },
  "items": { "star_blade": { "id": "star_blade", "name": "星界之刃", "desc": "…", "category": "武器", "kind": "extruded", "width": 16, "height": 16, "depth": 2, "glow": true,
      "pixels": ["#00FFFFFF", "#00FFFFFF", "…共 width×height 个颜色，格式 #RRGGBBAA，alpha=0 即透明像素…"] } }
}
```

- `entities.<id>`：`model.cubes[].bone` 取 `root / body / head / armR / armL / legR / legL`（坐标单位「格」，脚底 y=0，面朝 -Z）；`skills[].fx` 为 `pack:preset`；`phases[]` 在血量比例首次低于 `hpBelow` 时触发一次。
- `blocks.<id>`：模型坐标 `[0,1]`（1 格），Y 向上；`fx.place / fx.break` 在放置 / 被破坏时播一次，`fx.ambient` 大约每 4 秒（80 tick）在附近 32 格内有玩家时播一次。
- `items.<id>`：`pixels` 是 `width×height` 的 `#RRGGBBAA` 颜色数组（允许任意透明度，`alpha=0` 完全透明）；`depth` 为挤出厚度（格，实际厚度被限制在合理范围），`glow:true` 时附带自发光叠加层。
- 颜色写法统一为 `#RGB` / `#RRGGBB` / `#RRGGBBAA`；不写 alpha 视为不透明。

### 2.5 造物工坊详解（生物 / Boss / 特殊方块 / 物品外观 / 像素画室）

进入顶部「造物工坊」后，左侧第一排的大标签变成四项：**生物 / Boss**、**特殊方块**、**物品外观**、**像素画室**（第二行自动换行，全部可见）。左侧列表上方有搜索框；底部「＋新建 / 复制 / 删除」管理当前类型的条目；右侧是当前条目的检查器；中间 3D 视口左下角提示「左键旋转 · 右键平移 · 滚轮缩放」。

1. **生物 / Boss**
   - 「生物 / Boss 属性」：名称、id、描述、分类（生物 / Boss）、Boss 级生物开关、Boss 血条标题与颜色（紫/红/金/青/绿/白）、模型缩放；基础属性（最大生命值、近战伤害、护甲值、击退抗性、移动速度、索敌距离）；碰撞箱（宽度、高度、视线高度）。
   - 「模型部件」：每个部件是一块带颜色的方块（起点/终点坐标，单位格，脚底为 0，正面朝 -Z），可挂在 7 个骨骼之一（`root` 躯干根、`body` 躯干、`head` 头部、`armR` 右臂、`armL` 左臂、`legR` 右腿、`legL` 左腿），可勾选「发光」（游戏内全亮度渲染，不受昼夜/光照影响）。每项有「复制」「删除」。
   - 「技能列表」：每行一个技能——名称、绑定特效预设（下拉选择当前资源包内特效）、冷却（秒）、射程（格）、施放距离（格，玩家进入后才施放）、解锁血量（0–1，Boss 低于该比例才解锁该技能）、伤害、特效缩放；「▶ 预览」立即在视口试放，「×」删除；底部「＋ 添加技能」。
   - 「狂暴阶段」：血量比例降到阈值以下时一次性触发：播放特效、Boss 公告、速度倍率、伤害倍率；「▶ 预览」可试放；底部「＋ 添加阶段」。
   - 「掉落表」：死亡时按概率掉落的物品 id、最小/最大数量、概率。
   - 「动作预览 & 游戏指令」：待机（呼吸起伏）、攻击（右臂劈砍 + 前冲）、施法（双臂上举 + 悬浮）、受击（后仰），四项循环播放；另附「■ 停止全部特效」；并给出可直接复制的游戏内指令 `/mcfax spawn studio_core:shadow_lord [x y z]` 与 AI 命令示例。
   - 游戏内行为：`custom_mob` 继承原版怪物 AI（漫游、被玩家吸引、近战攻击），会主动攻击 16 格内玩家；受伤 / 攻击 / 施法时切换动作；Boss 有屏幕顶部血条；被击杀按掉落表掉落。
2. **特殊方块**
   - 「方块玩法属性」：硬度（挖掘时间）、亮度等级 0–15、整体发光渲染、实体碰撞（可碰撞/可穿过）、透明（玻璃式，不遮挡相邻面）。
   - 「触发特效」：放置时、破坏时、常驻环境（每 4 秒）三个下拉框 + 「▶ 预览放置特效 / ▶ 预览破坏特效 / ▶ 预览环境特效」+「清空」。
   - 「方块模型部件」：方块局部坐标 X/Z/Y ∈ [0,1]，1 = 一整格，0.5 = 8 像素；每项可设发光、复制、删除；底部「＋ 添加部件」。
   - 游戏内行为：玩家或命令放置后按 `model` 渲染（方块实体渲染，支持透明混合与自发光），播放 `place` 特效；被破坏时播放 `break` 特效；附近 32 格内有玩家时每 80 tick 播一次 `ambient` 特效；挖掘速度 / 亮度 / 碰撞按定义实时生效。
3. **物品外观**
   - 「物品外观属性」：名称、id、描述、分类、外观类型（像素挤出（有厚度的立体像素物品））、挤出厚度（像素，1–16，默认 2）、描边发光；画布尺寸（16×16 / 32×32 / 64×64）。
   - 「像素画布」：下方左侧是网格画布，直接点击/拖动即可上色；工具条：**画笔 / 橡皮 / 油漆桶 / 吸管 / 水平镜像绘画**；调色板 16 个预设色 + 当前色；**透明度**滑块 0–255（0 = 完全透明像素），「设为透明像素」按钮；「导入 PNG / 导出 PNG / 全填当前色 / 清空画布 / 水平翻转 / 垂直翻转 / 颜色反相」；画布下方显示尺寸、当前工具、颜色与「每笔操作可 Ctrl+Z 撤销」。
   - 视口实时按像素画布生成 3D 挤出模型（多层叠片模拟厚度，有厚度的面与侧面分别着色），可左键旋转、滚轮缩放；空像素（alpha=0）不生成几何。
   - 游戏内行为：`/mcfax give studio_core:star_blade [数量]` 得到该自定义外观物品；手持时按像素画布实时生成动态纹理渲染（多层叠片），物品栏图标也是动态生成的像素图，名称/提示显示定义名与描述。
4. **像素画室（附加功能）**
   - 由早期独立交付的《方块像素工坊》完整内嵌而成（标题「方块像素工坊 · 我的世界像素画编辑器」，16 个画布 / 106 个按钮全部可用），以全屏浮层打开；顶部标题栏右侧「关闭像素画室 · 返回造物工坊」或按 `Esc` 退出。它保留原有全部能力：绘制任意物品像素画（含透明像素）、图层、调色板、镜像、缩放、导出 PNG / 工程等。
   - 也可以点「物品外观」检查器里的像素画布直接在造物工坊内绘制 16×16 物品。

---

## 3. 网页端 AI 接口

### 3.1 `window.mcfStudio`（在控制台 / 油猴脚本 / iframe 父页面中调用）

```js
// 通用执行：一条或一批结构化命令（与 AI 控制台同引擎，原子批）
mcfStudio.execute({ type: 'play', clip: 'studio_core:spin_slash' });
mcfStudio.batch([{ type: 'set_clip', clip: 'spin_slash', fields: { duration: 1.6, loop: true } }, { type: 'select', mode: 'anim', clip: 'spin_slash' }]); // 恒为原子批：任一步失败整批回滚
mcfStudio.exec(['{"type":"fx","preset":"studio_core:fire_explosion"}']);   // 兼容：字符串数组/JSON 字符串
mcfStudio.nlp('释放旋风斩然后屏幕闪白');          // 只解析 → { commands, confidence, notes }
mcfStudio.parseNL('给 rightArm 的 rot 在第 0.3 秒插入关键帧 [-90,0,60]');

// 查询
mcfStudio.getState();            // { packs, mode, selection, time, playing, counts, … }
mcfStudio.listPacks();           // [{ id, name, clips, fx, attachments, rigs, stateMachines }]
mcfStudio.listClips('斩');        // 支持关键字过滤
mcfStudio.listFx();  mcfStudio.listAttachments();  mcfStudio.listRigs();
mcfStudio.getClip('spin_slash');  mcfStudio.getFx('sword_wave_cyan');  mcfStudio.getPack('studio_core');
mcfStudio.getSelection();  mcfStudio.getPose(time?, clipRef?);  mcfStudio.getKeyframes(clipRef, bone, channel);

// 编辑
mcfStudio.setBoneRotation('rightArm', [x, y, z], { time: 0.3, ease: 'easeOutCubic', clip: 'spin_slash' });
mcfStudio.setKeyframe('spin_slash', 'rightArm', 'rot', 0.3, [-90, 0, 60], 'easeOutCubic'); // (clip, 骨骼, 通道, 时间, 值, ease)
mcfStudio.play(clipId?);  mcfStudio.stop();  mcfStudio.playFx(presetId?);  mcfStudio.seek(0.5);
mcfStudio.setMode('anim' | 'fx' | 'rig' | 'fsm' | 'ai' | 'link');
mcfStudio.select({ kind: 'clips' | 'fx' | 'attachments' | 'rigs', id, bone });
mcfStudio.undo();  mcfStudio.redo();  mcfStudio.save();

// 资源包 / 工程
mcfStudio.exportPack('studio_core');   // → mcfx-pack 对象
mcfStudio.exportProject();             // → mcfxproj 对象（全部资源包）
mcfStudio.exportJSON(pretty?);         // 当前资源包 → JSON 字符串
mcfStudio.importJSON(jsonOrText);      // 自动识别 mcfx-pack / mcfxproj / 单 clip / 单 fx
mcfStudio.importPack(packObj);  mcfStudio.loadPack(packObj);  mcfStudio.importObj(obj);

// 事件
mcfStudio.on('change', fn);  mcfStudio.on('executed', fn);  mcfStudio.on('fx', fn);  mcfStudio.on('selection', fn);  mcfStudio.off(type, fn);

// 与模组连接（内嵌 MCFBridge）
mcfStudio.connectBridge('http://127.0.0.1:25590', token?);  mcfStudio.disconnectBridge();  mcfStudio.bridge;  // → MCFBridge 实例

// 角色挂载（会话级：不写入资源包、不持久化；刷新后角色自动恢复干净）
mcfStudio.mounted();                          // → { rigs: ['demon_wings'], attachments: ['cyan_katana'], count: 2 }
mcfStudio.mountRig('demon_wings');  mcfStudio.unmountRig('demon_wings');  mcfStudio.unmountRig();   // 不传参 = 卸下全部骨骼组
mcfStudio.attachItem('cyan_katana');  mcfStudio.detachItem('cyan_katana');  mcfStudio.unmountAll();   // 卸下身上全部（骨骼组 + 挂载项）
```

> 所有写操作都会进入撤销栈（`Ctrl+Z` 可回退）；批量用 `{ atomic: true }` 时任何一步失败自动整批回滚。

### 3.2 `postMessage` 协议（嵌入 iframe / 浏览器扩展 / 外部脚本）

向页面 `window` 发送：

```js
iframe.contentWindow.postMessage({ target: 'mcfax-studio', type: 'command', id: 'c1', command: { type: 'play', clip: 'spin_slash' } }, '*');
iframe.contentWindow.postMessage({ target: 'mcfax-studio', type: 'batch', id: 'c2', commands: [ /* … */ ], atomic: true }, '*');
iframe.contentWindow.postMessage({ target: 'mcfax-studio', type: 'nlp', id: 'c3', text: '触发状态机事件 slash' }, '*');
iframe.contentWindow.postMessage({ target: 'mcfax-studio', type: 'getState', id: 'c4' }, '*');
iframe.contentWindow.postMessage({ target: 'mcfax-studio', type: 'call', id: 'c5', method: 'listClips', args: ['斩'] }, '*');  // 任意 mcfStudio 方法
```

页面回复（收到后 `event.data`）：

```json
{ "source": "mcfax-studio", "type": "response", "id": "c1", "ok": true, "result": { } }
{ "source": "mcfax-studio", "type": "response", "id": "c1", "ok": false, "error": "…" }
```

页面就绪后还会广播 `{ source: 'mcfax-studio', type: 'ready' }`；每次命令执行完广播 `{ source: 'mcfax-studio', type: 'event', event: 'executed', detail }`。

### 3.3 网页端结构化命令（`execute` / AI 控制台「+ 命令」/ 模组 `/api/v1/commands` 同名同义）

`play` `stop` `stop_all` `fx`(`fx_play`) `fx_stop` `flash` `shake` `fov` `hitstop` `sound` `attach` `detach_item` `detach_all` `mount_rig` `unmount_rig` `state_machine` `state_machine_event` `sequence` `sequence_stop` `seek` `set_keyframe` `delete_keyframe` `clear_channel` `set_clip` `clip_patch` `clip_upsert` `delete_item` `rename_item` `set_fx` `fx_patch` `fx_upsert` `fx_add_emitter` `fx_add_arc` `fx_add_beam` `fx_add_sound` `fx_add_shake` `fx_add_flash` `fx_add_light` `fx_patch_emitter` `fx_patch_arc` `fx_patch_beam` `fx_remove` `attachment_upsert` `rig_upsert` `state_machine_upsert` `sequence_upsert` `combo_step_add` `combo_step_remove` `combo_step_clear` `fsm_add_state` `fsm_add_transition` `select` `set_view` `new_pack` `pack_rename` `pack_delete` `import_pack` `import_project` `mount_rig` `set_layer_stack` `set_timeline` `batch` `help`。

**造物命令（网页端，AI 控制台 / `mcfStudio.execute` 同样可用）**：`entity_create` `entity_update` `entity_delete` `entity_cube_add` `entity_cube_remove`(`entity_cube_delete`) `entity_cubes_set` `entity_skill_add` `entity_skill_remove` `entity_phase_add` `block_create` `block_update` `block_delete` `block_cube_add` `block_cube_remove` `block_cubes_set` `item_create` `item_update` `item_delete` `item_pixels_from_ascii`(`item_pixels_set`) `item_pixel_set` `item_fill` `craft_select` `craft_preview` `craft_stop`。

**造物命令（模组端 `/api/v1/commands`、`/api/v1/craft/*`、`/mcfax`）**：`spawn_entity`（别名 `spawn_mob` / `spawn_boss`）`place_block`（别名 `place_custom_block`）`remove_block`（别名 `remove_custom_block`）`give_item`（别名 `give_studio_item`）——需要 OP 权限或本机回环 + 无 token 时由服务端放行（非 OP 玩家触发会返回 `NON_OP_FORBIDDEN`）。

```json
{ "type": "entity_create", "id": "abyss_guard", "name": "深渊守卫", "boss": true, "health": 500, "damage": 15, "armor": 10 }
{ "type": "entity_skill_add", "entity": "abyss_guard", "name": "暗影震击", "fx": "studio_core:shockwave", "cooldown": 8, "range": 6, "hpBelow": 1, "damage": 14, "fxScale": 1.3, "fxOffset": [0, 0.1, 0] }
{ "type": "entity_cube_add", "entity": "abyss_guard", "cube": { "name": "独角", "bone": "head", "from": [0, 3.2, 0], "to": [0.4, 3.6, 0.4], "color": "#FF0000FF", "emissive": false } }
{ "type": "block_create", "id": "thunder_altar", "name": "雷霆祭坛", "hardness": 5, "lightLevel": 12, "glowing": true }
{ "type": "item_create", "id": "frost_staff", "name": "寒冰法杖", "depth": 4, "width": 16, "glow": true }
{ "type": "item_fill", "item": "frost_staff", "color": "#7DD3FCFF" }
{ "type": "craft_preview", "entity": "abyss_guard", "skill": 0 }
{ "type": "spawn_entity", "entity": "studio_core:shadow_lord", "pos": [8, 70, 8], "yaw": 0 }
{ "type": "place_block", "block": "studio_core:rune_altar", "pos": [10, 70, 10] }
{ "type": "remove_block", "pos": [10, 70, 10] }
{ "type": "give_item", "item": "studio_core:star_blade", "count": 1, "target": "@s" }
```

`mcfStudio` 上的造物便捷方法：`listEntities(q)` `listBlocks(q)` `listItems(q)` `getEntity(ref)` `getBlock(ref)` `getItem(ref)` `createEntity(id, name, boss)` `createBlock(id, name)` `createItem(id, name)` `addEntitySkill(entity, skill)` `addEntityCube(entity, cube)` `setItemPixels(item, rows, palette?)` `previewSkill(entity, skill)` `craftStop()` `openPixelStudio()`。

示例：

```json
{ "type": "play", "clip": "studio_core:spin_slash", "target": "@s" }
{ "type": "fx", "preset": "studio_core:fire_explosion", "position": [8, 64, 8], "yaw": 30 }
{ "type": "state_machine", "stateMachine": "studio_core:combat_fsm", "target": "@s" }
{ "type": "state_machine_event", "event": "slash", "target": "@s" }
{ "type": "set_keyframe", "clip": "spin_slash", "bone": "rightArm", "channel": "rot", "t": 0.3, "v": [-90, 0, 60], "ease": "easeOutCubic" }
{ "type": "fov", "value": 86, "duration": 0.3 }
{ "type": "flash", "color": "#FFFFFF", "intensity": 0.75, "duration": 0.25 }
{ "type": "hitstop", "duration": 0.12 }
{ "type": "batch", "atomic": true, "commands": [ { "type": "play", "clip": "spin_slash" }, { "type": "fx", "preset": "fire_explosion" } ] }
```

### 3.4 离线自然语言示例（AI 控制台 / `mcfStudio.nlp` / 模组 `/api/v1/ai`）

- `释放旋风斩然后屏幕闪白`
- `播放裂地重击并让屏幕震动 0.4 秒`
- `对我挂上下界合金剑，然后触发状态机事件 attack`
- `给 rightArm 的 rot 在第 0.3 秒插入关键帧 [-90, 0, 60]`
- `把旋风斩时长改成 1.6 秒并开启循环`
- `新建一个叫 雷光新星 的特效，持续 2 秒，加一组向外爆发的火花和一圈冰霜光环`
- `新建一个动作 拔刀斩 持续 1.2 秒循环`
- `删除关键帧` / `状态机事件 slash` / `停止` / `跳转到 0.5 秒` / `震屏 强度 0.8 时长 0.3` / `FOV 90` / `顿帧 0.1`
- `挂载 demon_wings` / `挂上苍蓝灵刀` / `卸下苍蓝灵刀` / `卸下全部挂载` / `全部卸下`
- `新建一个叫 深渊守卫 的Boss，血量 500，伤害 15，护甲 10`
- `给深渊守卫加一个技能，用 shockwave，伤害 20，冷却 8 秒，射程 6 格`
- `给深渊守卫添加一个部件 红色 独角，起点 0 3.2 0，终点 0.4 3.6 0.4`
- `新建一个叫 雷霆祭坛 的特殊方块，硬度 5，亮度 12，发光`
- `新建一个叫 寒冰法杖 的物品外观，挤出厚度 4，16×16，发光`

> 内置解析器是**离线规则引擎**（关键词 + 资源包别名匹配，非云端大模型）：常见句式命中率高（16 条固定用例全部命中），复杂创意建议由外部 LLM 生成结构化 JSON 后走 `batch` / `/api/v1/commands` 原子批执行；模组的 `/ai/manifest` 就是给外部 LLM 的系统提示词素材（含全部命令 schema）。

---

## 4. 模组 HTTP AI 接口（Forge 1.20.1）

默认监听 `http://127.0.0.1:25590`（`config/mcfax.json` 可改）。所有响应为 JSON。

### 4.1 认证与安全

- 默认只监听回环地址 `127.0.0.1`；`allowRemote=false` 时即使 `host` 设为 `0.0.0.0` 也拒绝非回环请求。
- `token` 为空时本机免认证；非空时请求需带 `Authorization: Bearer <token>` 或 `X-MCFX-Token: <token>`。
- `enableBlockLights=false`（默认）：光效只走屏幕/粒子，不修改世界方块；`allowCommandEvents=false`（默认）：动作事件里的 `mc_command` 不执行原版命令。

`config/mcfax.json` 字段：`host` `port` `token` `httpEnabled` `allowRemote` `maxBodyBytes` `maxBatchCommands` `hotReload` `enableBlockLights` `allowCommandEvents` `syncBuiltins` `maxConcurrentFxPerPlayer` `maxParticlesPerTickPerFx`。

### 4.2 接口一览

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/api/v1/ping` | 健康检查：`{ok, mod, version, mcVersion, loader, dedicatedServer, httpPort, packs, clips, fxPresets, players…}` |
| GET | `/ai/manifest`（或 `/manifest`） | **AI 能力清单**：名称、版本、协议版本、`baseUrl`、`authRequired`、全部命令 schema、SSE 事件名、`bridge.js` 地址 |
| GET | `/api/v1/schema` | 仅 schema |
| POST | `/api/v1/commands`（别名 `/api/v1/command`） | **主入口**：`{type:"…", …}` 或 `{type:"batch", atomic:true, commands:[…]}`；`{"type":"schema"}` 取完整清单；`{"type":"help"}` 取帮助文本 |
| GET | `/api/v1/state` | 全局状态：`{tick, packRevision, http:{running,host,port,sseClients,requestsServed}, targets, activeFx, sequences, onlinePlayers, players}` |
| GET | `/api/v1/players` | 在线玩家（uuid / name / 位置 / 状态机 / 激活动作 / 激活特效数） |
| GET | `/api/v1/clips` | 动作列表，支持 `?q=关键词`、`?full=true`、`?pack=` |
| GET | `/api/v1/fx` | 特效预设列表（同上参数） |
| POST | `/api/v1/play` | `{clip:"pack:id", target:"@s|@a|玩家名|uuid", fade, speed, loop, seek}` |
| POST | `/api/v1/stop` | `{target, immediate}` |
| POST | `/api/v1/fx/play` | `{preset:"pack:id", target, position:[x,y,z], yaw, speed, scale, intensity, loop, duration}` |
| POST | `/api/v1/fx/stop` | `{instanceId}` 或 `{all:true}` |
| POST | `/api/v1/fx/import` | 导入单个特效 JSON（`preset` 或 `fx` 字段） |
| POST | `/api/v1/fx/upsert` | 覆盖写入特效 |
| GET/POST/DELETE | `/api/v1/packs` · `/api/v1/packs/<id>` · `/api/v1/packs/unload` | 列出（`?full=true` 取完整包）/ 读取（`pack` 字段为 JSON 字符串）/ 删除 |
| POST | `/api/v1/reload` · `/api/v1/save` | 热重载 `config/mcfax/packs` 全部资源包 / 把内存中的包写盘 |
| POST | `/api/v1/state_machine` · `/api/v1/state_machine_event` | 启动/停止状态机，或向目标状态机投递事件 `{event, target}` |
| POST | `/api/v1/ai` | `{text:"中文描述", execute:false|true, target}` → `{commands, confidence, notes, results?}`（离线解析；`execute:true` 时直接执行） |
| POST | `/api/v1/craft/spawn` | **生成自定义生物 / Boss**：`{entity:"pack:id" 或裸 id, pos:[x,y,z], yaw}` → `{ok, ref, entityId, uuid, name, boss, health, dimension, position, …}` |
| POST | `/api/v1/craft/block` | **放置特殊方块**：`{block:"pack:id" 或裸 id, pos:[x,y,z]}` → `{ok, ref, block, pos}` |
| POST | `/api/v1/craft/block/remove` | **移除特殊方块**：`{pos:[x,y,z]}`（该处必须是 `mcfax:custom_block`，否则 `NOT_CUSTOM_BLOCK`） |
| POST | `/api/v1/craft/give` | **发放自定义外观物品**：`{item:"pack:id" 或裸 id, count, target:"@s|@a|玩家名|uuid"}`（目标必须在线，否则 `NEED_PLAYER`） |
| GET | `/api/v1/events` | **SSE 事件流**：`hello`、`fx_play`、`fx_stop`、`clip_play`、`target_play`、`target_stop`、`pack_changed`、`custom:<name>`（`emit_event` 指令触发），带 `retry: 3000` |
| GET | `/bridge.js` | 内置 JS 客户端（见 §4.4） |
| GET | `/health` · `/` | 简版健康检查 / 说明页 |

### 4.3 curl 示例

```bash
curl -s http://127.0.0.1:25590/api/v1/ping
curl -s http://127.0.0.1:25590/ai/manifest -o manifest.json
curl -s -X POST http://127.0.0.1:25590/api/v1/fx/play -H 'Content-Type: application/json' \
     -d '{"preset":"studio_core:fire_explosion","position":[8,64,8],"yaw":30}'
curl -s -X POST http://127.0.0.1:25590/api/v1/ai -d '{"text":"释放旋风斩然后屏幕闪白","execute":false}'
curl -s -X POST http://127.0.0.1:25590/api/v1/commands -d '{"type":"batch","atomic":true,"commands":[{"type":"play","clip":"studio_core:spin_slash","target":"@a"},{"type":"flash","color":"#FFFFFF","intensity":0.75,"duration":0.25}]}'
curl -s -X POST http://127.0.0.1:25590/api/v1/craft/spawn -d '{"entity":"studio_core:shadow_lord","pos":[8,70,8]}'
curl -s -X POST http://127.0.0.1:25590/api/v1/craft/block -d '{"block":"studio_core:rune_altar","pos":[10,70,10]}'
curl -s -X POST http://127.0.0.1:25590/api/v1/craft/block/remove -d '{"pos":[10,70,10]}'
curl -s -X POST http://127.0.0.1:25590/api/v1/craft/give -d '{"item":"studio_core:star_blade","count":1,"target":"@s"}'
curl -s -X POST http://127.0.0.1:25590/api/v1/commands -d '{"type":"spawn_entity","entity":"studio_core:shadow_lord","pos":[8,70,8]}'
curl -N http://127.0.0.1:25590/api/v1/events          # SSE
```

错误响应统一为 `{ "ok": false, "error": { "code": "BAD_REQUEST|UNKNOWN_COMMAND|NOT_FOUND|TARGET_NOT_FOUND|BATCH_ROLLBACK|…", "message": "中文说明" } }`，HTTP 状态 400/404/405/413 对应。

批量原子性：`{type:"batch", atomic:true, commands:[…]}` 中任意一条失败，已经执行的副作用全部回滚，返回 400 `BATCH_ROLLBACK` 并指出失败下标与原因。

`emit_event`：`{type:"emit_event", name:"smoke.test", data:{…}}` → 广播 SSE `event: custom:smoke.test`，供外部程序订阅游戏内事件。

### 4.4 内置 `bridge.js`

`GET /bridge.js` 返回（也打包在 jar 的 `assets/mcfax/bridge.js`，网页「游戏联动」内嵌同一份）：

```js
const cli = new MCFBridge('http://127.0.0.1:25590', 'token');
await cli.ping();  await cli.manifest();
await cli.ping();  await cli.manifest();  await cli.listClips('斩');  await cli.listFx();
await cli.loadPack(pack);                              // 推送整个资源包（{pack}）
await cli.pushClip(clip, { packId: 'studio_live' });  // 推送单个动作
await cli.pushFx(fx, { packId: 'studio_live' });      // 推送单个特效
await cli.playClip('studio_core:spin_slash', '@s');  await cli.playFx('studio_core:fire_explosion', { position: [8, 64, 8] });
await cli.stopAll();  await cli.stopFx({ all: true });  await cli.getPack('studio_core');   // 自动 JSON.parse(pack)
const parsed = await cli.ai('释放旋风斩然后屏幕闪白', { execute: true });
cli.on('*', ev => console.log(ev));   // 也支持 'fx_play' / 'custom:xxx' 等；首次 on 会自动连接 SSE 并重连
cli.connectEvents();                  // 显式订阅 SSE
```

### 4.5 游戏内命令 `/mcfax`

| 命令 | 说明 |
| --- | --- |
| `/mcfax status` | 桥状态、资源包/动作/特效数量 |
| `/mcfax list [clips|fx|packs|players]` | 列出内容 |
| `/mcfax play <动作ID>` / `/mcfax fx <特效ID>` | 给自己播放动作 / 在脚下释放特效 |
| `/mcfax stop` / `/mcfax stopfx` / `/mcfax stopall` | 停止动作 / 特效 / 全部 |
| `/mcfax sm <状态机ID>` / `/mcfax event <事件名>` | 启动状态机 / 触发状态机事件 |
| `/mcfax attach <挂载ID>` · `/mcfax detach` · `/mcfax mount <骨骼组>` · `/mcfax unmount` | 挂载/卸下物品与骨骼组 |
| `/mcfax spawn <生物ID> [x y z]` | 在指定坐标（缺省为脚下）生成自定义生物 / Boss，例：`/mcfax spawn studio_core:shadow_lord` |
| `/mcfax block <方块ID> [x y z]` | 放置特殊方块，例：`/mcfax block studio_core:rune_altar 10 70 10` |
| `/mcfax block remove [x y z]` | 移除准星指向（或指定坐标）的特殊方块 |
| `/mcfax give <物品ID> [数量]` | 给自己发放自定义外观物品，例：`/mcfax give studio_core:star_blade 1` |
| `/mcfax ai <中文描述>` | 自然语言解析并执行（`execute:true`） |
| `/mcfax save` / `/mcfax reload` | 写盘 / 热重载资源包 |
| `/mcfax gui` | 打开可视化面板（同按 **K**） |
| `/mcfax benchmark` / `/mcfax pause` / `/mcfax resume` | 自检基准 / 暂停恢复动画 |

---

## 5. 安装、兼容与限制

- **环境**：Minecraft Java 1.20.1 + Forge 47.x；Java 17。模组仅依赖 Forge，不依赖其他库。
- **装哪儿**：`mcfax-1.0.0.jar` 放 `mods/`。单人游戏只需客户端装；联机时**客户端与服务端都要装**，否则未装模组的一侧只看到原版动作与原版粒子/音效回退。
- **配置文件**：`config/mcfax.json`（首次启动自动生成默认值）；资源包目录 `config/mcfax/packs/*.json`（首次启动会把内置 `studio_core` 同步过去）。
- **构建**：源码包内 `gradlew build`（ForgeGradle 5，JDK 17）。核心引擎 `dev.mcfax.core.*` 不依赖 Minecraft，可直接跑 JUnit（`CoreEngineTest` 19 项 + `CraftDefTest` 7 项，共 26 项）。
- **已验证**：
  - 模组 `gradle build` 成功（reobf jar，497,180 字节）；核心 JUnit 26/26 通过（`CoreEngineTest` 19 + `CraftDefTest` 7）；
  - 真实 Forge 1.20.1 专用服务器冒烟测试通过：启动日志 `HTTP AI bridge listening on http://127.0.0.1:25590`、`已加载 1 个资源包，动作 34 个，特效预设 23 个`；`ping / manifest / schema / clips?q= / state / players / fx/play / fx/stop / batch 回滚 / ai / clips 写入 / fx/import / packs / save / packs 删除` 与 SSE（`hello / custom:smoke.test / fx_play`）全部符合预期；造物通道同样实测：`spawn studio_core:shadow_lord` → `{ok:true, entityId:1, name:"暗影领主", boss:true, health:360}`、`lava_golem` 裸 id → ok、不存在的 id → `CRAFT_NOT_FOUND` 并列出可用项、`place_block rune_altar` 与 `/api/v1/craft/block shadow_crystal` → ok、`/api/v1/craft/block/remove` → `removed:"studio_core:shadow_crystal"`、再次移除 → `NOT_CUSTOM_BLOCK`、无玩家时 `give_item` → `NEED_PLAYER`、`/ai/manifest` 含 `spawn_entity` 等新命令、`/api/v1/state` 的 `activeFx` 出现 `group:"craft"` 的放置/环境特效，服务端日志 `Exception` 计数为 0；
  - Java 与 JS 的姿态解算逐浮点一致（24640 个浮点，最大差 6.7e-6）；
  - 网页端用 Edge 无头浏览器自动化回归通过（清空 localStorage 后冷启动，零 JS 错误；仅有无头浏览器 SwiftShader 的 ReadPixels 性能提示）：七模式切换、全部「停止」路径（停止动作 / 停止特效 / 停止状态机 / `stop` 指令 / 停止全部特效）、16 条自然语言用例 + 造物自然语言用例（新建 Boss / 加技能 / 加部件 / 新建特殊方块 / 新建物品外观全部解析并执行成功）、原子批与回滚、撤销重做、postMessage 6 类消息、特效运行、状态机模拟与事件转移、连招、造物工坊四子页签切换与预览、物品像素绘制器绘制与撤销、像素画室 iframe 加载与关闭返回、角色挂载默认干净与一键卸下，全部通过。
- **与其它动作模组的兼容性（Better Combat 1.9.0 + player-animation-lib 1.0.2-rc1）**：对整合包里的 `bettercombat-forge-1.9.0+1.20.1.jar` 与 `player-animation-lib-forge-1.0.2-rc1+1.20.jar` 做了字节码级分析（`javap`）：playerAnimator 通过 `PlayerModelMixin`（注入 `PlayerModel` 构造与 `setupAnim` 的 `setDefaultBeforeRender / setEmote`）、`BipedEntityModelMixin`（注入 `HumanoidModel` 构造与 `renderToBuffer` 的弯曲）、`PlayerRendererMixin`（注入 `PlayerRenderer.render` 的 `hideBonesInFirstPerson / applyBodyTransforms / notifyModelOfFirstPerson`）以及 `ItemInHandLayer` 等混入工作；Better Combat 自身没有渲染混入，攻击动画全部经由 playerAnimator 的 `AnimationStack / CustomAnimationPlayer` 播放。旧版模组在 `AddLayers` 阶段把每个 `PlayerRenderer` 的 `model` 永久替换成 `StudioPlayerModel`（并替换 `ItemInHandLayer`），导致 playerAnimator 的 `PlayerModel` 注入与「渲染器当前模型」链路断裂、Better Combat 动画完全不生效。本轮改为「按渲染临时换入、渲染后立即还原、只追加渲染层、只替换严格的原版 `ItemInHandLayer`」，并从 `EntityModelSet.bakeLayer` 行为确认每次 `bakeLayer` 都返回全新的 `ModelPart` 树（不与其他模型共享部件），所以临时换入的 `StudioPlayerModel` 不会污染原模型或 playerAnimator 的状态。同时 `StudioPlayerModel.setupAnim` 会按玩家皮肤层设置同步帽子/外套/袖子/裤腿的可见性（因为原版 `PlayerRenderer.setModelProperties` 在本模组换入之前已作用在原模型上）。**验证边界**：以上为字节码分析 + 编译 + 单元测试 + 专用服务器冒烟，未在本机启动带 Better Combat 的真实客户端实机联调；若在实机中发现任何冲突，请在整合包里只保留新版 `mcfax-1.0.0.jar` 后反馈现象。
- **未在真实游戏窗口内人工验收**：客户端 3D 渲染（自定义骨骼/几何/粒子弧光、造物模型的最终观感）、游戏内 GUI 面板、Boss 血条与实际战斗手感只做了编译、单元测试与专用服务器命令通路验证，客户端画面效果请以实际运行为准；如遇渲染细节需要调整，可在 `client/fx/*`、`client/model/*`、`client/render/*` 中修改后重新构建。
- **造物系统实现边界说明**：所有自定义生物共用同一个注册体 `mcfax:custom_mob`、所有特殊方块共用 `mcfax:custom_block`、所有外观物品共用 `mcfax:studio_item`（每个造物的差异由定义数据在运行时决定：属性/碰撞箱/模型/技能/阶段/掉落来自资源包 `entities/blocks/items`）。这样做的好处是任意数量造物都不需要新增注册项、改完资源包热重载即生效；代价是命令补全 / 创造模式物品栏里只显示一个通用条目，实际生成请用 `/mcfax spawn|block|give` 或 HTTP `/api/v1/craft/*`。特殊方块的硬度、亮度、碰撞、掉落由动态覆写给出，无独立「掉落物掉落逻辑」（破坏时只播 `break` 特效，不产出专属物品）；自定义生物不写入原版刷怪蛋 / 生物群系自然生成。

---

## 6. 1.1.0 更新与修复日志（本轮）

### 6.1 修复的缺陷（全部已修复并验证）

| 编号 | 现象 | 根因 | 修复 |
| --- | --- | --- | --- |
| 1 | 有些特效点「停止」不会停止（截图反馈） | ①「停止全部特效」只清了渲染实例，没清时间轴 / 状态机 / 连招挂起的待播放项；② 状态机模拟推进中的 `pendingFx` 与连招步骤不响应停止；③ `stop` 指令在不同模式下只停了「当前模式」那一个通道。 | 统一停止入口：`stop_all` / 视口「■ 停止全部特效」/ `craft_stop` 同时清空 `RT.fxInst`、所有运行实例、待播队列、状态机模拟、连招计时器与造物技能预览，并复位时间轴播放头；`fx_stop` / `stop` 按类型精准停止并回收实例；「停止」可重复点击（幂等）。回归用例 `stopAnim / stopFx / stopFsm / stopCmd` 在停止后 `inst=0、rtFx=false`，且「停止后再播 → 再停」仍能归零。 |
| 2 | 造物模型部件整体上移、头身分离（造物工坊 3D 视口） | 绕骨骼枢轴的变换矩阵把枢轴平移重复加了一次（`T(pv)·T(tx, pv.y+ty, pv.z+tz)·R·S·T(-pv)`），静止姿态下每个部件都被额外抬高一个枢轴高度。网页端 `craftBoneMatrix` 与模组端 `CraftModelMath.applyBone` 同源同错。 | 两端同时改为正确的 `M = T(pv + 位移)·R·S·T(-pv)`；静止姿态严格为单位矩阵。修正后截图中身体各部件回到地面、头身对齐，且自动取景改为按模型最高点（含超出碰撞箱的冠饰）计算距离。 |
| 3 | 玩家潜行时头部 / 手臂姿态异常 | 旧版 `StudioPlayerModel.setupAnim` 在计算基础姿态时对整个身体做了逆矩阵再乘，潜行时把头部与手臂的基准位置也一起旋转了。 | 重写 `setupAnim`：各 ModelPart 的基准局部矩阵直接由自身 x/y/z、欧拉角、缩放构造，不再对全身取逆。顺带去掉每帧临时矩阵表分配。 |
| 4 | 造物工坊子标签换行后被截断、像素画室浮层层级不正确 | 布局高度写死为单行 / 浮层未用 `position: fixed`。 | 标签分段自动换行（两行 8 个按钮全部可见）、像素画室浮层改为 `fixed inset` 全屏覆盖（含「关闭像素画室 · 返回造物工坊」按钮，`Esc` 可退出）。 |
| 5 | 造物模型超出碰撞箱时视口裁切 | 自动取景只按碰撞箱高度计算。 | `craftFrameCamera` 改为遍历模型全部方块的最高点并考虑缩放与视场角。 |

### 6.2 游戏内动效性能优化（零额外损耗）

- **姿态解算**：`TargetAnimState` 按（是否细臂、自定义骨骼组签名）缓存骨架与贡献列表，签名不变时不再重建；`ClientAnimCache` 增加 UUID→缓存键映射与无分配归一化快路径；`PoseEngine.solve` 不再复制基础姿态、仅在多于一层贡献时才排序；`StudioPlayerModel.setupAnim` 去掉每帧矩阵表分配与求逆。
- **特效渲染**：`ClientFxEngine` 在 `onRenderLevelStage` 全程复用成员级的渲染临时对象（视图矩阵、日志矩阵、对齐矩阵、粒子坐标缓存），`removeIf` 前先判空，粒子循环改为索引遍历且不再为每个粒子分配 `double[3]/float[3]`；无标记标签时返回共享空列表，GUI 层直接跳过绘制。
- **渲染工具**：`RenderHelpers` 新增 `toView(..., out)`、`modelPointToWorld(..., out)` 等零分配重载，旧签名保留并委托。
- **无造物 / 无特效时**：`custom_mob / custom_block` 的 tick、渲染只读已缓存的定义（按资源包 `revision()` 失效），没有自定义内容时不会多走任何分支；`CustomBlockEntity` 的常驻特效每 80 tick 才检查一次，且要求 32 格内有玩家。

### 6.3 新增内容

- **造物工坊**（网页第四个造物子页签组）：生物 / Boss、特殊方块、物品外观三个编辑器 + 内嵌《方块像素工坊》像素画室（附加功能）+ 物品像素绘制器；内置示例：暗影领主（Boss，15 部件、4 技能、2 阶段）、熔岩石像、符文祭坛、暗影水晶方块、星界之刃、暗影法球。
- **模组造物运行时**：`ModRegistry`（`custom_mob` / `custom_block` + 方块实体 / `studio_item`）、`CustomMobEntity`、`CustomBlock`、`CustomBlockEntity`、`StudioItem`、`CraftRuntime`、`CraftDef / CraftLookup`（定义解析、颜色解析、数值钳制、查找与错误码）；客户端 `CraftModelMath`、`CustomMobRenderer`、`CustomBlockRenderer`、`StudioItemRenderer`（动态纹理 + 多层挤出）、`CraftRendererCache`。
- **AI 接口扩展**：网页端 25 个造物结构化命令与 8 个 `mcfStudio` 便捷方法；模组端 `POST /api/v1/craft/spawn|block|block/remove|give`、`/api/v1/commands` 的 `spawn_entity / place_block / remove_block / give_item`、`/ai/manifest` 同步、`/mcfax spawn / block / block remove / give` 四条 OP 命令；离线自然语言新增造物句式。
- 本地自然语言解析为规则引擎，不联网、不调用大模型；需要更复杂的「一句话生成整套连招」时，把 `/ai/manifest` 交给外部 LLM 产出命令 JSON，再 `POST /api/v1/commands` 执行。

---

## 7. 1.1.1 本轮修复（兼容性 + 视口拉伸）

### 7.1 模组不再全局接管玩家渲染（修复 Better Combat 等动作模组直接失效）

| 项 | 旧实现（问题） | 新实现（修复） |
| --- | --- | --- |
| 玩家模型 | `AddLayers` 时把每个 `PlayerRenderer` 的 `model` 字段永久替换为 `StudioPlayerModel`，替换后不再还原 | 完全不改渲染器默认模型；`RenderPlayerEvent.Pre` 仅在该玩家有生效中的本模组姿态时，临时把 `model` 换成 `StudioPlayerModel`，`RenderPlayerEvent.Post` 立即还原原模型（`SWAPPED` 按渲染器记录原模型；`onClientTick` 末尾 `flushSwappedModels()` 兜底，异常中断也不会残留） |
| 姿态范围 | 该玩家的所有渲染帧都由本模组解算，覆盖其它模组的姿态结果 | `StudioPoseSolver.needsSolve(st)` 为假直接返回，什么都不改；为真时由 `StudioPoseSolver.solve` 以「渲染器当前模型部件的实际变换」为基准做叠加求解，再写回部件 |
| 手臂持物层 | 无条件替换为 `StudioHandLayer` | `swapVanillaHandLayer` 只在某层的运行时类**严格等于**原版 `ItemInHandLayer` 时才替换（别模组改造过的持物层保持不动），且该层只在 `hideItem` / 挂载物存在时改变绘制 |
| 追加层 | 构造 `StudioRenderLayer(renderer, studioModel)` 绑定到替换后的模型 | `StudioRenderLayer(parent)` 只是追加在渲染层列表末尾；玩家无本模组状态时 `render` 第一行直接 `return`，零开销 |
| 皮肤层可见性 | 依赖原版 `setModelProperties` 作用在替换后的模型上 | `StudioPlayerModel.setupAnim` 按 `PlayerModelPart`（HAT/JACKET/LEFT_SLEEVE/RIGHT_SLEEVE/LEFT_PANTS_LEG/RIGHT_PANTS_LEG）同步第二层可见性；不覆盖主部件，保留第一人称隐藏等外部设置 |
| 代码位置 | `ClientModInit.patchPlayerRenderer` | 新增 `client/model/StudioPoseSolver.java`；重写 `StudioPlayerModel.java`、`StudioRenderLayer.java` 与 `ClientModInit.java` 的玩家接管段 |

**结论**：不播放本模组动作时，`PlayerRenderer` 的模型、渲染层与 `ItemInHandLayer` 与未装 `mcfax` 时完全相同；Better Combat 的动作经 playerAnimator 走原版 `PlayerModel` 链路，不再被替换或打断。需要说明的验证边界：已对整合包内 `bettercombat-forge-1.9.0+1.20.1.jar` 与 `player-animation-lib-forge-1.0.2-rc1+1.20.jar` 做 `javap` 字节码级分析并据此改造，重建 jar（`gradle build` 成功、JUnit 26/26 通过）；未在带这两款模组的真实游戏客户端里实机操作验证。

### 7.2 网页端 3D 视口随窗口拉伸变形（人物、网格被拉扁）

- **现象**：把浏览器窗口拉宽 / 拉窄或改高度后，中间 3D 视口里的人物与地面网格被横向或纵向拉扁（截图反馈）。
- **根因**：WebGL 画布只在初始化时按视口尺寸设置过一次 drawing buffer 尺寸（`canvas.width/height`），之后窗口尺寸变化只改了 CSS 尺寸，缓冲区分辨率与投影用的宽高比 `GLX.W / GLX.H` 没有跟着更新，浏览器把旧画布拉伸到新 CSS 尺寸。
- **修复**：`d_gl.js` 的 `glResize()` 增加保护（父容器宽或高 `< 4` 像素时不更新，避免面板折叠时把画布清零）；`e_fx.js` 的 `frame()` 每帧在渲染前调用 `glResize()`，视口尺寸一变（窗口缩放、面板拖拽、侧栏折叠、全屏切换、设备像素比变化）就同步重设 `canvas.width/height` 与 `GLX.W/H/dpr/cssW/cssH`，`renderScene` 每帧用新的宽高比设置投影与 `gl.viewport`，人物与网格比例恒定不变形。每帧只做一次 `getBoundingClientRect` 读取，无尺寸变化时不做任何重分配。

---

## 8. 1.2.0 本轮：AI 创作友好化改造（契约 1.2.0）

目标：让 AI（大模型 Agent、脚本、MCP 客户端）**查得到、改得对、改坏了能恢复、改之前能预演**。所有新增能力在**网页端**与**模组端**同步落地，共用同一份契约。

### 8.1 单一事实源：`ai_contract.json`

- 文件：`ai_contract.json`（工程根，72,326 字节），运行时随模组打包进 `assets/mcfax/ai_contract.json`，并由 `web/build.py` 原样内嵌进单文件网页（`<script id="ai-contract-data" type="application/json">` → `window.MCF_CONTRACT`）。
- 由生成器 `tools/gen_ai_contract.py` 产出：**契约是手写唯一事实源，Schema / 工具定义 / 自动提示词 / 命令校验全部由它派生**，改契约只需改生成器并重跑，不再多处漂移。
- 契约内容：
  - `contractVersion`（当前 `1.2.0`）、`commands`（**123 条**命令；每条含 `cat` / `summary` / `sides`（`m`=模组端、`w`=网页端、`mw` 两端）/ `risk`（`read` / `write` / `runtime`）/ `aliases` / `params`（`t` 类型、`req` 必填、`enum`、`min` / `max`、`desc`、`item`）/ `example`）；
  - `enums`（全部枚举值与含义）、`errors`（错误码 → 说明 + 自纠提示）、`examples`（少样本示例）、`workflow`（推荐工作流步骤）、`conventions`（约定）、`tools`（12 个 MCP 工具，注明每个工具映射的命令组，dispatch 型工具的 `actions` 为「动作名 → 命令名」字典）；
  - `requiredAliases`（**35+ 条**参数别名表，例如 `entity ← id/entityId`、`clip ← clipId/animation/clipRef`、`v ← value`、`t ← time`、`cube ← index/name`、`item ← id/itemId`、`fx ← preset/data`、`block ← id/blockId`、`bone ← ch/channelName` 等），以及 `webRelax`（网页端对 `delete_fx.kind`、`delete_project_item.kind`、`update_item.kind`、`set_key.v`、`insert_keyframe.v` 等历史调用风格的宽容规则）。
- 由契约派生的三件产物（两端一致）：
  1. **JSON Schema（draft 2020-12）**：`GET /ai/schema.json`（网页端 `mcfStudio.getSchema()`）。结构：`$defs.cmd_<命令名>` 每条命令一个定义（`type` 用 `anyOf` 列出本名 + 全部别名、`required`、`properties`、`description`、`x-category`、`x-risk`、`x-sides`、`x-aliases`）、`$defs.command = {oneOf:[…]}`、顶层 `oneOf` + `contractVersion`。模组端 64 个定义（`availableOn(m)` 的命令）+ `command` 包装；网页端 99 个（`j_ai.js` 的 `aiSchema()`，`$id` 带 `-web` 后缀）。
  2. **MCP 工具定义**：`GET /ai/tools`（网页端 `mcfStudio.getTools()`）返回 `{contractVersion, mcp:[12], openai:[12], tools:[12]}` 三套同构定义（MCP 的 `inputSchema`、OpenAI function calling 的 `parameters`、通用 JSON）。
  3. **自动提示词**：`GET /ai/prompt`（模组端约 29,000 字符；网页端 `mcfStudio.getAIPrompt()` 约 25,000 字符，去掉实时数据 `{noLive:true}` 约 24,500 字符），7 节：接入方式 / 工作流 / 约定 / 指令目录 / 错误码与自纠 / 少样本 / **当前实时数据**（包、动作、特效、revision 等摘要，可直接贴给任意大模型）。
- **12 个 MCP / 领域工具**：`mcfax_query`、`mcfax_state`、`mcfax_validate`、`mcfax_schema`、`mcfax_apply_batch`、`mcfax_history`、`mcfax_playback`、`mcfax_fx`、`mcfax_logic`、`mcfax_mount`、`mcfax_craft`、`mcfax_natural_language`（后 8 个是 dispatch 型：`action` + 参数，镜像到具体命令）。

### 8.2 结构化错误 + 自纠信息

所有失败（HTTP / MCP / 网页 `mcfStudio`）都返回同一形状的结构化错误对象，而不是一句字符串：

| 字段 | 含义 |
| --- | --- |
| `code` | 错误码：`MISSING_FIELD` `INVALID_FIELD` `UNKNOWN_COMMAND` `NOT_FOUND` `REVISION_CONFLICT` `CONFLICT` `BAD_REQUEST` `BATCH_ROLLBACK` `UNKNOWN_TOOL` `NEED_PLAYER` `TARGET_NOT_FOUND` `CRAFT_NOT_FOUND` … |
| `field` | 出错的字段名（可定位到嵌套路径，如 `clips.bad_clip.events[0].fx`） |
| `expected` | 期望的类型 / 范围 / 表达式（如 `数值 ≥ 0.05 且 ≤ 10`、`ifRevision = 11`） |
| `got` | 实际收到的值 |
| `allowed` | 允许的候选列表（枚举 / 近似命令 / 近似值） |
| `hint` | 人话修复建议 |
| `suggestion` | 最可能的正确写法（拼写纠错：`palay` → `play`；参数别名提示：`也可以使用别名字段: clipId / animation / clipRef`） |
| `example` | 可直接照抄的最小合法示例（缺必填字段时给出完整示例对象） |
| `index` / `step` | 批处理中第几条命令失败（从 0 起） |
| `causeCode` / `causeMessage` | `BATCH_ROLLBACK` 时携带的原始失败原因 |
| `moreErrors` | 一次校验发现的多条违规（网页端参数校验会汇总全部违规，而不是只报第一条） |
| `details` | `validate` 的逐条问题：`{path, code, message, severity, hint}` |

模组端 `CommandException.toJson()` 统一产出以上字段；HTTP 状态码：参数/校验错误 `400`、版本冲突 `409`、未找到 `404`、未知工具在 MCP 侧用 `isError:true` + `structuredContent.error.code=UNKNOWN_TOOL`。

### 8.3 只读查询：`query` / `state` / `history`（从「盲改」变「查改」）

- 统一命令 `query`（别名 `list` / `search`）：
  - `what`：`all` / `packs` / `clips`（`animations`）/ `fx`（`effects`）/ `rigs` / `attachments` / `state_machines` / `entities` / `blocks` / `items` / `sequences` / **`commands`**（命令目录，含参数表）/ `state`。
  - 过滤：`filter`（或 `q` / `search`，在 id + 名称 + 描述 + 分类 + 标签里做小写包含匹配）、`id`（精确 id 或 `pack:id`）、`packId`（`pack`）。
  - **投影**：`fields`（数组或逗号串，如 `["id","name","duration"]`）只返回指定字段 + 保留 `id` / `ref`；`full:true` 返回完整对象。
  - **分页**：`limit`（1–1000，默认 200）、`offset`；响应带 `<类别>Total`（`clipsTotal` `fxTotal` `commandsTotal` …）、`total`、`count`、`hasMore`、`nextOffset`、`limit`、`offset`、`revision`。
  - 网页端另外返回 `packId` 列表；模组端支持 `GET /api/v1/query?what=fx&filter=火&fields=id,name&limit=3`。
- `state`（别名 `get_state`）：一次性拿全「当前现状」——`revision`（网页为 `AITX.rev`）、模式、当前包、各类数量与 id 列表（`clipIds` `fxIds` `entityIds` `blockIds` `itemIds`）、撤销/重做深度、运行中特效实例与挂载状态（网页端 `webState()`）；模组端返回 `tick`、`packRevision`、`http`、`targets`、`activeFx`、`sequences`、在线玩家等。
- `history`：`{revision, undoDepth, redoDepth, maxUndoDepth, undo:[{txId,label,revisionAfter}], redo:[…], hint}`；模组端 `GET /api/v1/history`。

### 8.4 `validate` 校验（写入前 / 之后自检）

- 网页端 `validatePackDetailed(pack)` 返回 `{path, code, message, severity, hint}` 列表，`validatePack(pack)` 兼容旧调用（只返回 error 字符串数组）。覆盖：
  - **动作 `clips`**：id 一致、`duration > 0`、通道名合法、关键帧 `t ≥ 0` 且升序、未知缓动（warning）、缺 `v`、事件 `type` 白名单（含 `vanilla_particle` / `camera` / `cinematic` 等）、事件 `t` 超过 `duration`（warning）、`fx` / `particle` 事件引用缺失（`MISSING_REF`）、`sound` 事件缺 `sound`。
  - **特效 `fx`**：`duration`、发射器 `shape`（兼容字符串或 `{type,radius}` 对象，`type` ∈ point/sphere/line/box/ring/disc/arc/vortex/cylinder/cone/helix/wave/cube）、`lifetime` 区间、`arcs[].kind` ∈ ring/magicCircle/halo/slash/dome/cone/lightning/crack/helixRibbon。
  - **挂载 `attachments.type`**、**骨骼 `rigs.bones`**、**状态机**（`entry` / `state.clip` / `fx` 引用、`transition from/to`）。
  - **造物**：`entities`（`stats.health ≥ 1`、`hitbox > 0`、`skills[].fx` / `phases[].fx` 引用、`phases[].hpBelow ∈ (0,1)`）、`blocks`（`place/break/ambient fx` 引用、`lightLevel 0–15`、`hardness ≥ 0`、部件颜色）、`items`（16/32/64 且宽高相等、`pixels` 长度、颜色合法含 `null` 透明、`depth 1–64`）。
- 模组端 `PackValidator` + `hasClip/hasFx`（用 try/catch 判存在，避免校验自身抛异常），`validate` 命令返回 `{valid, errors, warnings, errorCount, warningCount, packsChecked, revision, summary}`，可带 `packId` 只校验某个包（不存在 → `NOT_FOUND` 带 `allowed` + `suggestion`）。
- 网页端 `mcfStudio.validate(packId | 对象)`；`mcfStudio.execute('validate')`。

### 8.5 `dry_run` 预演 + `diff` 差异

- 三种写法等价：`{"type":"dry_run","commands":[…]}`、`{"type":"dry_run","command":{…}}`、批处理加 `dryRun:true`（或 URL `?dryRun=true`）；网页端 `mcfStudio.dryRun(cmds, opts)`、`mcfStudio.execute(cmd, {dryRun:true})`、`execCommands(cmds, {dryRun:true})`。
- 预演语义：**真正执行一遍并计算差异，然后完整回滚**（数据、revision、撤销/重做栈、运行态副作用全部还原；`runtime` 类命令在预演里跳过执行并标注 `skipped:true, reason`）；返回
  `{ok:true, dryRun:true, applied:false, valid:true, diffCount, diff:[…], result, revision, hint}`（网页端另带 `results`、`count`）。
- `diff` 条目（模组端 `diffStores` 按 资源包 / 类型 / ID 粒度；网页端 `diffPackArrays` 按 包 / 类型 / ID）：
  - `op`: `added` / `removed` / `modified`
  - `kind`: `pack` / `clip` / `fx` / `rig` / `attachment` / `stateMachine` / `entity` / `block` / `item` / `texture`
  - `id`（+ `packId`），`modified` 带 `changedFields`（只列真实变化的顶层字段名，例如 `["shake"]`）。
  - 新增一个资源包时先给一条 `{op:"added", kind:"pack", id:"user_fx"}`，包内新建的条目再各给一条 `kind:"fx"` 等。
- 预演失败也是结构化错误（模组端 `预演失败（第 N 条命令）: …` 带 `index`；网页端同），不会留下任何脏数据。
- 若 `diffCount == 0`，`hint` 为「预演完成：没有产生任何数据变化」。

### 8.6 事务：`txId` · 撤销 / 重做 · `requestId` 幂等 · `ifRevision` 乐观并发

- **一次写入 = 一次事务**：单个改数据的命令或一个 `batch` 成功后返回 `txId`（模组端 `tx-N`，网页端 `wtx-N`）、`changed:true`、`revision`。模组端每命令结果也带（批内只记一次外层事务）；网页端一次批次压入**唯一**快照，所以一次 `undo` 回滚整个批次。
- **撤销 / 重做**：`{"type":"undo"}` / `{"type":"redo"}`（或 `GET/POST /api/v1/history` 查看栈；网页端 `mcfStudio.history()` / `getHistory()`，命令 `history`）。栈深 12，重做栈在产生新写入时清空。返回 `{ok, undone|redone, txId, label, revision, undoDepth, redoDepth, diff}`；空栈 → `CONFLICT`（网页端抛出带 `info` 的错误；模组端 `undone:false` + `message`）。撤销后 `revision` 前进（`max(当前, 事务后版本) + 1`），不倒退。
- **`requestId` 幂等**：同一 `requestId` 重放直接返回首次结果（附带 `replayed:true, requestId`），不重复执行、不产生新事务；缓存 128 条 LRU（模组端 `BridgeEngine.requestCache`，网页端 `AITX.reqCache`）。`dry_run` 不占用 `requestId`。
- **`ifRevision` 乐观并发**：命令或批处理带 `ifRevision`，与当前 `revision` 不一致 → `REVISION_CONFLICT`（HTTP 409），`field:"ifRevision"`、`expected:"ifRevision = <当前>"`、`got`、`hint`（先查 `history` / `state` 拿最新 revision 再重算）。检查顺序：**先查 `requestId` 重放，再查 `ifRevision`**，所以幂等重放不会被过期版本误伤。
- 原子批失败整体回滚（`BATCH_ROLLBACK`，附 `index` + `causeCode` + `causeMessage`），数据、revision、撤销栈保持原样。
- 网页端：`mcfStudio.execute(cmd, {ifRevision, requestId, dryRun, label, returnEnvelope:true})`、`mcfStudio.batch(cmds, {atomic:true, ifRevision, requestId, dryRun})`；旧 `batch(cmds, 'throw')` 写法仍兼容。

### 8.7 双层（规则层 / 大模型层）明确标注

- 自然语言入口（网页 `parseNL` / `ai` 命令 / AI 控制台，模组 `ai` / `nlp` 命令、`/api/v1/ai`、MCP `mcfax_natural_language`）返回中固定带：
  `parser:"rules"`、`parserEngine`（模组 `local-rule-parser-offline`，网页 `offline-rule-parser`）、`llmUsed:false`、`layer:"rules"`、`confidence`、`notes`、`commands:[…]`。
  也就是**离线规则解析不冒充大模型**；大模型层由外部 AI（MCP / prompt / `mcfStudio` 调用方）承担，两层产物格式完全一致，可无缝混用。
- 模组端 `ai` 命令即使执行阶段失败（例如没有在线玩家导致 `TARGET_NOT_FOUND`），**解析结果仍然返回**：`executed:false`、`execution:{ok:false, error:{…结构错误…}}`，不再把整个解析结果吞掉（本轮修复）。
- 网页端 `ai` 命令返回 `{parser, parserEngine, llmUsed, layer, commands, notes, results, exec}`。

### 8.8 MCP（Streamable HTTP）与发现端点

- **MCP 端点**：`POST /mcp`，JSON-RPC 2.0（单条或数组）。支持：
  - `initialize` → `protocolVersion:"2025-03-26"`、`serverInfo:{name:"mcfax-bridge"}`、`capabilities:{tools:{}, resources:{}, prompts:{}}`；
  - `notifications/initialized` 等通知 → HTTP `202` 空体；
  - `tools/list`（12 个工具）、`tools/call` → `content:[{type:"text",text}]` + **`structuredContent`**（机器可读结果）+ `isError:true`（失败时；`structuredContent.error` 即 8.2 的结构化错误）；
  - `resources/list`（`mcfax://prompt`、`mcfax://contract`、`mcfax://schema/commands`、`mcfax://catalog/packs`、`mcfax://catalog/clips`、`mcfax://catalog/fx`、`mcfax://catalog/commands`）、`resources/read`；
  - `prompts/list`（`design_action_clip`、`design_fx_preset`、`craft_scene`、`fix_errors`、`control_scene`）、`prompts/get`。
- **发现端点**（模组端）：`GET /ai/schema.json`（draft 2020-12 + `contractVersion`）、`GET /ai/tools`、`GET /ai/prompt`（`text/markdown; charset=utf-8`）、`GET /mcp` 说明页、`GET /api/v1/query`、`GET /api/v1/history`、`GET /api/v1/state`。`GET /api/v1/ping` 的 `capabilities` 新增：`jsonSchema` `mcpTools` `mcpStreamableHttp` `structuredErrors` `dryRunDiff` `undoRedo` `idempotency` `optimisticConcurrency` `queryProjection` `autoPrompt`，并带 `contractVersion` `mcpEndpoint` `schemaUrl` `promptUrl`。
- **`POST /api/v1/commands` 的语义（本轮修复）**：只有「不写 `type`」或 `type` 为 `batch` / `commands` / `dry_run` / `dryrun` / `preview_command` 且带 `commands` 数组的请求才按**批次信封**处理（`dry_run` 类信封自动进入预演模式，`batch` 信封可带 `atomic` `ifRevision` `requestId` `dryRun`）；其它 `type` 一律按单条命令分发——修复了此前 `{"type":"dry_run","commands":[…]}` 被当成真实批次直接落盘的缺陷。

### 8.9 网页端 `window.mcfStudio` 新增 / 变更（1.2.0）

| 接口 | 说明 |
| --- | --- |
| `version` / `contractVersion` / `get revision()` | 现为 `1.2.0` / `1.2.0` / 当前数据版本 |
| `execute(cmd, opts?)` | `opts`: `{label, dryRun, ifRevision, requestId, returnEnvelope}`；失败抛出 `cmdError`（带 `info` 结构化错误）；`opts.dryRun` 或 `returnEnvelope:true` 返回外层信封 |
| `execCommand(cmd)` | 单条命令的底层入口（现在做参数契约校验 + 别名归一 + 枚举 / 范围检查） |
| `batch(cmds, atomicOrOpts?)` | 第二个参数可为布尔（兼容旧签名：`true` 原子 / `'throw'` 抛错）或选项对象 `{atomic, dryRun, ifRevision, requestId, label, returnEnvelope}` |
| `dryRun(cmds, opts?)` | 预演并返回 `diff` |
| `query(q)` | 只读投影 / 过滤 / 分页（`{what, filter, id, packId, fields, limit, offset, full}`） |
| `validate(packIdOrObj?)` | 校验全部包 / 指定包 / 任意对象 |
| `history()` / `getHistory()` | 撤销 / 重做栈 |
| `getSchema()` / `getTools()` / `getAIPrompt(opts)` / `getContract()` | JSON Schema / 三套工具定义 / 自动提示词 / 原始契约 |
| `getState()` | 旧字段 + `revision` `contractVersion` + `ai`（`webState()` 全量现状） |
| `nlp(text)` / `ai` 命令 | 结果附带 `parser` `parserEngine` `llmUsed:false` `layer:"rules"` |
| `postMessage` | 新增 `dryRun|dry_run`、`query`、`validate`、`getHistory|history`、`getSchema|schema`、`getTools|tools`、`getPrompt|prompt`、`call`、`nlp`；`command` / `batch` 可带 `{dryRun, ifRevision, requestId}`；回执中原有的 `id/type/target/source` 信封字段不再混入 query 过滤参数（本轮修复）；错误回执带 `errorInfo` |
| 结构化命令新增 | `query|list|search`、`validate|lint`、`state|get_state`、`history`、`undo`、`redo`、`dry_run|dryrun|preview_command`、`ai`（旧命令名全部保留） |

AI 控制台「使用说明 / 文档」面板新增「AI 创作友好化（契约 1.2.0，与模组同源）」段落与扩充后的 `mcfStudio` / `postMessage` 列表。

### 8.10 已验证清单（本轮）

- **Java 单元测试**：`34 / 34` 通过（`CoreEngineTest` 19 + `CraftDefTest` 7 + `AiContractTest` 8：schema / tools / 结构化错误 / query / validate / dry_run / revision+requestId+undoRedo / MCP+HTTP）。
- **`PackValidator` 修复**：`store.resolveClip/resolveFx` 找不到时抛异常而非返回 `null`，改为 `hasClip/hasFx` try/catch 判存在，`validate` 不再自身抛异常；`McpServer.callTool` 未知工具补 `isError:true`。
- **网页端无头 Edge 回归**（`ai_check.mjs` + `v3_check.mjs`）：boot（版本 1.2.0 / 契约 1.2.0 / 123 命令）、schema（draft 2020-12、100 个 `$defs`、99 个 `oneOf`、`play.type` 3 个别名、`play.clip` 必填+别名）、tools（三套各 12）、prompt（25,465 字符 / 无实时 24,525 / 7 节）、query（分页 / 投影 / 过滤 / 精确 id / 全类 / `state_machines` / `commands` / `full` / `packId` / 非法 limit → `INVALID_FIELD`）、validate（核心包 0 错 0 警；不存在包 → `NOT_FOUND` 带 `allowed`+`suggestion`；坏包报出 `MISSING_REF` / `MISSING_FIELD` / shape.type / lifetime / arcs.kind / 事件超时 warning）、dry_run（不落盘、revision 与撤销栈不变、runtime 跳过、空 commands → `MISSING_FIELD`）、幂等（同 `requestId` → `replayed:true` 同 `txId` 同 revision）、`ifRevision`（过期 → `REVISION_CONFLICT` 带 `expected`；正确 → 改名成功）、undo/redo（一次撤销回滚整批、空栈 `CONFLICT`）、结构化错误（未知命令拼写建议 `palay`→`play`、缺字段带 `allowed`+`example`、枚举越界、类型错误、范围越界、批内第 N 条定位、回滚干净）、别名（`play_clip/clipId`、`set_key` 带 `time/value`、`fx_play/fx_stop`、`delete_clip` 不存在 → `NOT_FOUND`）、双层标注、postMessage、最终状态（packs=`studio_core`、valid、文档面板文案）全部通过，控制台错误 0；`v3_check`（停止动画 / 停止特效 / 停止状态机 / 造物 / 像素画室 / 自然语言）全部通过，校验 0 错误。
- **Dedicated Server（`gradle --offline runServer`，127.0.0.1:25590）冒烟 38 / 38 通过**：ping 能力与端点、`/ai/schema.json`（`contractVersion 1.2.0`、65 个 `$defs`、64 个 `oneOf`）、`/ai/tools`（12）、`/ai/prompt`（29,096 字符）、MCP `initialize` / 通知 202 / `tools/list` / `query`（投影 + `clipsTotal`）/ `query commands`（`commandsTotal`）/ `state` / `validate` / 缺参 `MISSING_FIELD`+`example` / 未知工具 `isError`+`UNKNOWN_TOOL` / `schema` / `fx shake` / `history` / 7 个 resources + 读取 / 5 个 prompts / 自然语言（`layer:"rules"`、`llmUsed:false`、无玩家时 `executed:false` 但解析保留）、HTTP `query` 投影、`history`、`dry_run`（`dryRun:true, applied:false, diffCount:1`、`revision` 不变、无残留）、`validate`、过期 `ifRevision` → HTTP 409 `REVISION_CONFLICT`、正确 `ifRevision` 原子批（`txId`、`revision` 前进）、`requestId` 重放（`replayed:true` 同 `txId` 同 revision）、`undo` → 数据消失 → `redo` → 数据回来 → 再次 `undo` 清理干净、拼写建议（`palay`→`play`，候选 `play/delay`）、缺必填（`fx_upsert` 缺 `fx` → `MISSING_FIELD` + `suggestion` + `example`）。

### 8.11 本轮明确未做（可选后续）

- 导出兼容 GeckoLib 生态（`geo.json` + `animation.json`）与 Blockbench `.bbmodel` 导出；
- 审计日志与操作重放（按时间线回放 AI 的每一次事务，产出 diff 报告）；
- MCP 工具定义上的 `annotations`（`readOnlyHint` / `destructiveHint`）风险分级标注（目前风险分级在每条命令的 `risk` 字段与 schema 的 `x-risk` 里，MCP 工具级别尚未写）。

## 9. 1.2.1 修复：界面全量回归（列表「新建 / 复制 / 删除」无反应等 8 项）

### 9.1 缺陷与根因（全部已修复并验证）

| # | 现象 | 根因 | 修复 |
| --- | --- | --- | --- |
| 1 | **所有列表的「＋ 新建 / 复制 / 删除」点了没反应**（动作 / 特效 / 骨骼组 / 挂载 / 生物 / 方块 / 物品外观） | `g_dock.js` 末尾残留占位函数 `function commit(label, fn) { HIST.commit(label, fn); }`，按脚本顺序覆盖了 `c_core.js` 真正的 `commit()`（撤销快照事务），而 `HIST` 没有 `.commit` 方法 → 每次界面 `commit(...)` 抛 `TypeError: HIST.commit is not a function`；旧回归只走 `mcfStudio` / `postMessage` 通道（直接动 `HIST.undo`），未覆盖界面点击 | 删除 `g_dock.js` 里的占位覆盖，恢复真正的 `commit` |
| 2 | 物品外观检查器的「⇪ 导入 PNG / ⇩ 导出 PNG / ⌫ 清空」三个按钮点了没反应 | `miniBtn(label, fn, cls, title)` 被按 `(label, title, fn, cls)` 传参，`onclick` 被赋成字符串 | 改正三处调用的参数顺序 |
| 3 | 像素画室模式下点「复制」抛异常 | `duplicateItem('pixel')` 读取不存在的 `pack.pixel` 表 | 增加 `pixel` 分支提示；所有列表「未选中就点复制 / 删除」补 toast 提示 |
| 4 | 切到别的模式再切回造物工坊，像素画室整页重载、画到一半的作品丢失 | `openPixelStudio()` 每次重建 iframe | 复用已创建的 iframe，仅切换显示 / 隐藏（`exitPixelStudio` 关闭后再次打开同样保留） |
| 5 | 旧版自动保存会整体盖住新版内置资源包（「生物 / Boss 列表为空」的根因） | `init()` 无条件采用 localStorage 里的 `studio_core`，旧存档（无造物数据）盖住新版内置内容 | `build.py` 写入内置数据内容哈希 `studio-core-data[data-ver]`；存档无版本号或版本号不同 → 用新版内置 `studio_core` 替换（自建包保留）；版本号一致 → 保留用户对内置包的修改；`saveLocal()` 记录 `coreVer` |
| 6 | 导出 / 导入静默丢内容 | `exportPackObj` 漏 `sequences`；`import_pack` 合并模式只合并 5 类（漏 `entities / blocks / items / sequences`）；替换导入 / 工程导入不做规范化 | 九类全部纳入导出与合并；新增 `normalizePackShapes()` 用于替换导入与工程导入；`newPack()` 补 `sequences` |
| 7 | 连招序列时长被截断到 4 秒 | `curDuration()` 读取不存在的 `S.sel.kindTab`（应为 `S.sel.fsmTab`） | `curDuration()` 统一委托 `curDurForMode()`（fx / 状态机当前状态动作 / 连招序列 / 动作） |
| 8 | 预防性静检（潜在同类缺陷） | — | 顶层声明重名扫描（唯一重名 `commit`）、100+ 处 `miniBtn(` 参数扫描（唯一错误即 #2）、`S.sel / S.craft / S.fsm / S.fxPrev` 字段拼写对照（唯一错误即 #7）、静态 HTML 无内联事件 |

### 9.2 界面级全量回归（无头 Edge，`ui_fuzz.mjs` + `ui_probe.js`）

- 规模：**1610 步**点击 / 输入 / 断言，**168 项断言全部通过**，硬错误 0、死按钮 0、异常 0、网络噪音 0。
- 覆盖：8 类列表「选中 → 新建 → 复制 → 删除 → 撤销 → 重做」，以及「删到空列表 → 空列表复制 / 删除不报错 → 空后新建」；资源包新建 / 重命名 / 删除 / 下拉切换；7 模式 × 8 类别 56 组矩阵切换；每个模式下对 `#dock` / `#inspector` / `#vpTools` / `#transport` 的**每一个按钮、复选框、输入框、下拉框**逐一点击 / 改值并检测异常；列表逐行点选、挂载徽标挂 / 卸；键盘快捷键（K / Delete / 空格 / 方向键 / Ctrl+Z / Tab）；像素画室浮层开关与复开不重建 iframe；造物工坊语义断言（添加技能 / 阶段 / 部件、全填当前色、清空画布、撤销、检查器快捷按钮已绑定）；导出 → 合并导入 / 改名导入往返（含连招序列与造物九类）；旧存档迁移两条用例（换版本重置内置包 + 同版本保留修改）。
- 旧回归重跑：`ai_check.mjs`（AI 契约全套：schema / tools / prompt / query / validate / dry_run / 事务 / 错误自纠 / 别名 / 双层 / postMessage）与 `v3_check.mjs`（停止即清场 / 造物工坊 / 像素工作室等）均通过，控制台错误 0。
- 复现：`node ui_fuzz.mjs studio_v6.html ui_probe.js ui_fuzz_out.json`（测试脚本随源码包 `tests/ui/` 提供）。
