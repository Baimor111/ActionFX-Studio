# 方块动作特效工坊 · ActionFX Studio — 源码包（网页 + AI 契约 v1.2.0 / 模组 1.0.0）

**作者：Baimor111**

《我的世界》Java 1.20.1 人物动作、特效与**自定义造物（生物 / Boss / 特殊方块 / 物品外观）**设计工具 + Forge 对接模组（modid `mcfax`，显示名 ActionFX Studio Bridge），并内嵌附加功能《方块像素工坊》像素画编辑器。

## 交付物

| 文件 | 说明 |
| --- | --- |
| `方块动作特效工坊.html` | 单文件网页设计器：七个模式（动作编辑 / 特效工坊 / 骨骼与挂载 / 状态机与连招 / 造物工坊 / AI 控制台 / 游戏联动），内嵌资源包与像素画室，离线可用。 |
| `mcfax-1.0.0.jar` | Forge 1.20.1 模组，放进 `mods/` 即可；负责在游戏里播放动作 / 特效 / 状态机，并生成资源包里定义的生物、特殊方块与自定义外观物品。 |
| `方块动作特效工坊-源码包.zip` | 本包：完整源码 + 构建脚本 + 手册。 |
| `ActionFX动作特效工坊-使用与AI接口手册.md` | 使用说明、资源包 JSON 结构（含 `entities / blocks / items`）、全部 AI 接口（网页 `mcfStudio`、postMessage、结构化命令、自然语言；模组 HTTP、MCP、SSE、`/mcfax` 命令）、性能优化与修复日志；**§8 为 1.2.0「AI 创作友好化」完整参考（契约 / JSON Schema / 结构化错误 / query / validate / dry_run / undo-redo / 幂等 / 乐观并发 / MCP / 自动提示词 / 双层标注）**。 |

## 目录结构

```
ActionFXStudio/
  ai_contract.json                ★ AI 契约（唯一事实源，72 KB；123 条命令 / 12 个 MCP 工具 / 枚举 / 错误码 / 别名表 / 少样本示例）
  studio_core.json                内置资源包源码（web/build.py 读取；由 tools/gen_builtin_pack.py + gen_craft_builtin.py 生成）
  craft_builtin.json              内置造物数据（2 生物·Boss / 2 特殊方块 / 2 物品外观）
  mod/                            Forge 1.20.1 Gradle 工程（ForgeGradle 5，JDK 17）
    src/main/java/dev/mcfax/
      ActionFXMod.java            模组主类（注册、配置、命令、网络、资源包同步、造物注册入口）
      forge/ModCommands.java      /mcfax 命令族（含 spawn / block / block remove / give）
      forge/ModRegistry.java      custom_mob / custom_block / custom_block(BlockEntity) / studio_item 四个通用注册体
      forge/craft/CraftRuntime.java        造物执行器（生成生物、放置/移除方块、发物品、广播特效）
      forge/craft/CustomMobEntity.java     生物 / Boss 实体（属性、AI、技能、阶段、掉落、Boss 血条、程序化动作）
      forge/craft/CustomBlock.java / CustomBlockEntity.java  特殊方块与方块实体（动态硬度/亮度/碰撞、放置/破坏/常驻特效）
      forge/craft/StudioItem.java          自定义外观物品（NBT 绑定定义、动态渲染）
      net/ModNetwork.java          面板 ↔ 服务端指令包
      server/ForgeBridgeBackend.java 服务端桥后端（玩家目标、动作/特效/状态机调度、craftOp）
      core/                        ★ 不依赖 Minecraft 的核心引擎（可在任意 JVM 运行 / JUnit）
        anim/PoseEngine.java       骨架 + 关键帧 + 多层权重姿态解算（与网页端逐浮点一致；零多余分配）
        anim/TargetAnimState.java  按（细臂, 自定义骨骼签名）缓存骨架与贡献列表
        anim/StateMachineRunner.java 状态机推进
        engine/BridgeHttpServer.java 内嵌 HTTP 服务器（JDK HttpServer）+ SSE + /api/v1/craft/*
        engine/CommandRouter.java  结构化命令分发（含原子批回滚、spawn_entity / place_block / remove_block / give_item）
        engine/NaturalLanguage.java 离线自然语言 → 命令（标注 rules / local-rule-parser-offline / llmUsed:false）
        engine/ApiManifest.java    /ai/manifest 能力清单
        engine/AiContract.java     ★ 读契约 → 生成 JSON Schema（draft 2020-12）、MCP/OpenAI 工具定义、自动提示词、别名归一、风险分级
        engine/PackValidator.java  校验器独立类（hasClip/hasFx 防异常）
        engine/McpServer.java      ★ MCP Streamable HTTP 服务器（initialize / tools / resources / prompts，structuredContent + isError）
        engine/BridgeEngine.java   事务层：dry_run diff、undo/redo 快照、requestId 幂等、ifRevision 乐观并发、原子批回滚、diffStores
        engine/CommandRouter.java  结构化命令分发（含 query 投影/分页、validate、state、history、undo/redo、ai 弹性执行）
        engine/BridgeClientJs.java /bridge.js 客户端
        model/CraftDef.java        造物定义（EntityDef / BlockDef / ItemDef / Skill / Phase / Loot / Cube）+ 颜色解析
        model/CraftLookup.java     造物查找（裸 id 或 pack:id，CRAFT_NOT_FOUND 时列出可用项）
        math/ fx/ util/ model/     Quat/Mat4/Ease、ClipDef/FxPreset/PackDef(含 entities/blocks/items)…、PackStore/PackCodec/BridgeConfig
      client/
        ClientModInit.java / ClientAnimCache.java   客户端入口、缓存（UUID→键映射）；玩家渲染非侵入式临时换入/还原（兼容其它动作模组）
        model/StudioPoseSolver.java                 姿态解算桥：只在有本模组姿态时求解，以当前模型部件变换为基准
        model/StudioPlayerModel.java                玩家模型（仅临时换入；皮肤层可见性同步，零矩阵分配）
        model/StudioRenderLayer.java                追加式挂载/造物渲染层（无状态时第一行返回）
        model/StudioHandLayer.java                  持物层（仅在严格原版 ItemInHandLayer 上替换，支持 hideItem）
        fx/ClientFxEngine.java / RenderHelpers.java / FxRenderTypes.java  特效渲染引擎（复用临时对象、零分配工具重载）
        render/CraftRendererCache.java              造物定义渲染缓存（按 store.revision() 失效）
        render/CraftModelMath.java                  造物骨骼矩阵与姿态（与网页 i_craft.js 同构）
        render/CustomMobRenderer.java               生物 / Boss 渲染（待机 / 攻击 / 施法 / 受击）
        render/CustomBlockRenderer.java             特殊方块方块实体渲染
        render/StudioItemRenderer.java              物品外观动态纹理 + 多层挤出渲染
    src/test/java/dev/mcfax/        CoreEngineTest（19 用例）+ CraftDefTest（7 用例）+ AiContractTest（8 用例）+ SimBackend
    src/main/resources/assets/mcfax/ bridge.js、packs/studio_core.json、models/、blockstates/、lang/、ai_contract.json（= 根目录契约的打包副本）
  web/                              网页设计器源码片段
    a_head.html / b_body.html       页面骨架与样式（含造物工坊布局、像素画室浮层样式）
    c_core.js                       数据模型、撤销重做、资源包存取（entities / blocks / items 归一化与默认值）
    d_gl.js                         WebGL 渲染器（角色 / 特效 / 造物预览）
    e_fx.js                         特效实例引擎与时间轴
    f1_ui_core.js                   主界面：模式切换、视口交互、快捷键
    g_dock.js                       底部面板：时间轴、曲线、造物技能/阶段/掉落/部件列表
    i_craft.js                      ★ 造物工坊：生物/Boss、特殊方块、物品外观（含像素画布与像素绘制器）、像素画室入口
    h_api.js                        window.mcfStudio AI 接口、postMessage、结构化命令、离线自然语言（含 25 个造物命令）；
                                    1.2.0：execCommand 外层契约校验 + execCommands 事务层（dry_run / requestId / ifRevision / undo-redo / 失败回滚）
    j_ai.js                         ★ 1.2.0 网页端 AI 契约层：读 window.MCF_CONTRACT → aiCheckCommand 参数校验、aiSchema（draft 2020-12）、
                                    aiTools（MCP/OpenAI/通用三套）、aiPromptWeb 自动提示词、diffPackArrays、webQuery / webValidate / webState / webHistory、aiErrorInfo
    pixel_studio_embed.html         《方块像素工坊》完整单文件版（作为「像素画室」嵌入）
    build.py                        合并为单文件 mc_actionfx_studio.html（内嵌 studio_core.json、bridge.js、像素画室、ai_contract.json → window.MCF_CONTRACT）
    mc_actionfx_studio.html         构建产物（= 交付的单文件网页）
  tools/gen_builtin_pack.py         内置动作/特效资源包生成脚本
  tools/gen_craft_builtin.py        内置造物数据生成并合并进 studio_core.json 的脚本
  tools/gen_ai_contract.py          ★ AI 契约生成器（输出 ai_contract.json，并同步到 mod/src/main/resources/assets/mcfax/）
  docs/ActionFX动作特效工坊-使用与AI接口手册.md   完整手册
```

## 构建

```bash
cd mod
./gradlew build            # 需要 JDK 17；产物 build/libs/mcfax-1.0.0.jar（reobf）
./gradlew test             # 核心引擎 JUnit（CoreEngineTest 19 + CraftDefTest 7 + AiContractTest 8 = 34）
cd ../web && python3 build.py     # 重新生成单文件网页 mc_actionfx_studio.html
```

> 若在启用了 HTTPS 代理/自签证书的环境，Gradle 需通过 `-Djavax.net.ssl.trustStore=…` 提供信任库；普通网络直接构建即可。
> 本环境实测命令：`gradle --offline build` 成功（576,324 字节 jar，内含 72,326 字节 `assets/mcfax/ai_contract.json`），测试 34/34 通过。
> 修改 `tools/gen_ai_contract.py` 后须依次执行：`python3 tools/gen_ai_contract.py` → `cd mod && ./gradlew build` → `cd web && python3 build.py`。

## 快速使用

1. 网页：用 Edge / Chrome 打开 `方块动作特效工坊.html`（无需服务器）。顶部「造物工坊」→「生物 / Boss」「特殊方块」「物品外观」「像素画室」。
2. 模组：把 `mcfax-1.0.0.jar` 放进 Minecraft 1.20.1（Forge 47.x）的 `mods/`；进游戏输入 `/mcfax status`，按 `K` 打开面板。
3. 网页「游戏联动」→ 连接并测试 → 推送资源包 → 游戏内播放动作/特效；或直接在游戏/控制台用 `/mcfax spawn studio_core:shadow_lord`、`/mcfax block studio_core:rune_altar`、`/mcfax give studio_core:star_blade 1`。
4. AI 接口：网页 `window.mcfStudio` / AI 控制台 / `postMessage`；模组 `http://127.0.0.1:25590/api/v1/*`（含 `/api/v1/query` `/api/v1/history` `/api/v1/craft/*`）、`/mcp`（MCP Streamable HTTP）、`/ai/schema.json`、`/ai/tools`、`/ai/prompt`、`/ai/manifest`、SSE。
5. 接大模型：把 `GET /ai/prompt`（或 `window.mcfStudio.getAIPrompt()`）整段贴给任意大模型即可开始创作；支持 MCP 的客户端把 `POST /mcp` 填为服务器地址，即可直接看到 12 个 `mcfax_*` 工具与 7 个资源。

## 1.2.1 修复摘要（界面全量回归：列表「新建 / 复制 / 删除」无反应等 8 项）

- **【致命】所有列表的「＋ 新建 / 复制 / 删除」点了没反应**（动作 / 特效 / 骨骼组 / 挂载 / 生物 / 方块 / 物品外观 全部受影响）：`web/g_dock.js` 末尾残留的占位函数 `function commit(label, fn) { HIST.commit(label, fn); }` 在脚本加载顺序上覆盖了 `web/c_core.js` 里真正的 `commit()`（撤销快照事务），而 `HIST` 并没有 `.commit` 方法 → 界面上的每一次 `commit(...)` 都立即抛 `TypeError: HIST.commit is not a function`。旧回归脚本走的是 `mcfStudio` / `postMessage` 命令通道（直接操作 `HIST.undo`，不经过 `commit`），所以一直没暴露。修复：删除该占位覆盖，恢复真正的 `commit`。
- **物品外观检查器的「⇪ 导入 PNG / ⇩ 导出 PNG / ⌫ 清空」三个按钮点了没反应**：`miniBtn(label, fn, cls, title)` 被按 `(label, title, fn, cls)` 传参，回调位置变成了字符串。已改正参数顺序。
- **像素画室模式下点「复制」会抛异常**：`duplicateItem('pixel')` 读取了不存在的 `pack.pixel` 表。已为 `pixel` 增加友好提示；同时给「未选中就点复制 / 删除」补了 toast 提示（原来是静默无反应，容易误以为按钮坏了）。
- **切到别的模式再切回造物工坊时，像素画室整页重载、画到一半的作品丢失**：`openPixelStudio()` 每次都重建 iframe。改为复用已创建的 iframe，只切换显示 / 隐藏。
- **旧版自动保存会整体盖住新版内置资源包**（你截图里「生物 / Boss 列表为空」的根因）：此前 `init()` 无条件采用 localStorage 里的 `studio_core`，旧版存档（还没有造物数据）会盖住新版随文件内置的内容。现在 `build.py` 把内置数据的内容哈希写进 `studio-core-data[data-ver]`，打开时若存档没有版本号或版本号不同，就自动用新版内置 `studio_core` 替换存档里的旧副本（自建资源包原样保留）；版本号一致时保留你对内置包的修改（已用两条迁移用例验证）。
- **导出 / 导入会静默丢内容**：`exportPackObj` 漏了 `sequences`（连招序列）；`import_pack` 的「合并到当前资源包」只合并了 5 类（漏 `entities / blocks / items / sequences`，合并时生物 / 方块 / 物品外观直接消失）；替换导入 / 工程导入不做子表规范化。已补齐九类并新增 `normalizePackShapes()`，`newPack()` 也补上 `sequences` 表。
- **连招序列时长被截断到 4 秒**：`curDuration()` 读取了不存在的 `S.sel.kindTab`（应为 `S.sel.fsmTab`），长于 4 秒的连招在方向键逐帧 / 定位时被钳到 4 秒；改为统一走 `curDurForMode()`。
- **预防性静态扫描 + 界面级全量回归**：8 个前端脚本顶层声明重名扫描（唯一重名即 `commit`）、全部 100+ 处 `miniBtn(` 参数顺序扫描（唯一错误即上述 3 个）、`S.sel / S.craft / S.fsm / S.fxPrev` 字段拼写对照（唯一错误即 `kindTab`）、静态 HTML 无内联事件；无头 Edge 界面回归 `ui_fuzz.mjs + ui_probe.js`：**1610 步点击 / 输入，168 项断言全过，0 硬错误、0 死按钮、0 网络噪音**（7 模式 × 8 类别矩阵、每个面板逐按钮逐输入框清扫、列表逐行点选、挂载徽标开关、键盘快捷键、资源包新建 / 重命名 / 删除 / 切换、删除到空列表再新建、旧存档迁移）；旧回归 `ai_check.mjs`（AI 契约全套）与 `v3_check.mjs` 重跑通过、控制台错误 0。

## 1.2.0 更新摘要（本轮：AI 创作友好化）

- **单一事实源契约** `ai_contract.json`（123 条命令 / 12 个 MCP 工具 / 枚举 / 错误码 / 35+ 参数别名 / 少样本 / 工作流）：由它派生两端的 JSON Schema（draft 2020-12）、MCP + OpenAI + 通用三套工具定义、自动提示词与参数校验。
- **结构化错误 + 自纠**：`code / field / expected / got / allowed / hint / suggestion / example / index / moreErrors`；未知命令拼写建议（`palay`→`play`）、缺字段给示例、枚举 / 范围 / 类型逐条指出；MCP 未知工具 `isError:true`。
- **只读查询**：`query`（what / filter / id / packId / fields 投影 / limit+offset / `hasMore`+`nextOffset` / `<类别>Total` / `what=commands`、`what=all`）、`state`、`history`；新增 `GET /api/v1/query`、`GET /api/v1/history`。
- **`validate` 校验**：动作（通道、关键帧、事件、引用）、特效（发射器形状、生命周期、弧光种类）、状态机、挂载、骨骼、造物（生物 / 方块 / 物品外观）逐项校验并区分 error / warning + hint；修掉 `PackValidator` 在引用缺失时自身抛异常的缺陷。
- **`dry_run` + `diff` 预演**：真正执行后完整回滚，返回 `{dryRun, applied:false, diff, diffCount, valid, revision, hint}`；`runtime` 命令跳过；批内失败也能定位第 N 条；修掉 HTTP `{"type":"dry_run","commands":[…]}` 被当真实批次执行的缺陷（`BridgeHttpServer` 批次信封判定）。
- **事务**：`txId`、`undo` / `redo` 快照（栈深 12，一次撤销回滚整批；网页端修掉撤销栈空洞）、`requestId` 幂等重放（`replayed:true`）、`ifRevision` 乐观并发（`REVISION_CONFLICT`，HTTP 409，`expected:"ifRevision = N"`）。
- **MCP 服务器** `POST /mcp`：initialize / notifications(202) / tools/list / tools/call（`structuredContent` + `isError`）/ resources（7 个 `mcfax://…`）/ prompts（5 个）；`/ai/schema.json` 增 `contractVersion`，`query what=commands` 增 `commandsTotal`，自然语言解析在无玩家时不再吞掉解析结果（`executed:false` + `execution`）。
- **双层标注**：自然语言结果固定带 `parser:"rules"` `parserEngine` `llmUsed:false` `layer:"rules"` `confidence` `notes`（网页与模组一致）。
- **网页端**：新增 `web/j_ai.js`；`mcfStudio` 增 `dryRun` `query` `validate` `history` `getSchema` `getTools` `getAIPrompt` `getContract` 与 `execute/batch` 选项（`dryRun/ifRevision/requestId/returnEnvelope`）；`postMessage` 增 `dryRun/query/validate/getHistory/getSchema/getTools/getPrompt/call/nlp` 并修复信封字段泄漏进 query 过滤；AI 控制台文档面板增「AI 创作友好化（契约 1.2.0，与模组同源）」。
- **验证**：Java 单测 34/34；无头 Edge 回归 `ai_check.mjs`（含 30+ 断言）+ `v3_check.mjs` 全部通过、控制台错误 0；Dedicated Server 冒烟 `POST /mcp` + `/api/v1/*` 38/38 通过（详见手册 §8.10）。
- 详见手册 §8。

## 1.1.1 修复摘要

- **不再全局接管玩家渲染**：移除「永久替换 `PlayerRenderer.model` / `ItemInHandLayer`」，改为仅在本模组动作播放期间于 `RenderPlayerEvent.Pre` 临时换入 `StudioPlayerModel`、`Post` 立即还原（另有每 tick 兜底还原）；`StudioRenderLayer` 改为只追加、无状态零开销；只在严格原版 `ItemInHandLayer` 上替换持物层。已在字节码级分析整合包内 Better Combat 1.9.0 + playerAnimator 1.0.2-rc1 后据此改造（未在真实客户端实机联调）。
- **网页 3D 视口不再被拉扁**：`glResize()` 每帧随视口尺寸同步 WebGL drawing buffer 与宽高比（含折叠保护），窗口 / 面板尺寸变化后人物与网格比例保持不变。
- 详见手册 §7。

详见 `docs/ActionFX动作特效工坊-使用与AI接口手册.md`。
