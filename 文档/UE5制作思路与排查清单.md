# UE5 制作思路与常见问题排查清单

| 项 | 内容 |
| --- | --- |
| 日期 | 2026-12-26 |
| 工程 | `D:/coking_project/我的项目`（UE 5.9，纯蓝图，无 C++ 模块） |
| Git | 分支 `feature/m0-arch-baseline`；`.uasset/.umap` 二进制，冲突以一侧为准再重做 |
| 关联文档 | `动作全清单与分解.md`、`建模与美术资源需求清单.md`、`M0-执行记录.md`～`M4-可视动作与引导补完记录.md` |

---

## 一、当前项目基线（评审时的真实状态）

- **玩法范围**：单机 Demo 已闭环。`L_Canteen_BigPot`（98 个 Actor，含本轮补的辣椒箱组）；三阶段 备料 70s → 烹饪 60s → 出餐 110s → 单关结算 8s；一天 3 关、共 7 天；6 道菜按 `((Day-1)*3+(Round-1)) mod 6` 轮转；8 种食材、8 份/锅、8 名学生/关（12s 一个、最多等 3 人）、余菜 ¥3/份打包、日租 ¥30、小份半价并扣 ¥2、抖勺滑落扣 ¥1。
- **核心蓝图**：
  - `BP_CanteenGameMode`：全部规则状态机（Phase 0～5、计时、菜谱、学生、账目、`StationOf(HX,HY)`、手持状态、`DoInteract/DoPrimary/DoSecondary/Scoop`、`Action(Kind,HX,HY)`、`Sfx(Id)`、HUD 文本）。
  - `BP_CanteenPC`（继承模板 PC）：`Key|E / LeftMouseButton / G / R → DoAction(Kind)`；`DoAction` 取相机位置 + `ControlRotation.yaw`，前向 150cm 得 `HX,HY` 调 `GM.Action`。Tick 负责懒生成手持物/浮标/双手、摆放两只静态手与手持物、浮标、瞄准/流程/目标/操作提示。
  - `BP_CanteenHandProp`（手持物/双手展示）、`BP_CanteenMarker`（工位浮标）。
  - `BP_FirstPersonCharacter`（模板角色，`/Script/Engine.Character`）：Enhanced Input 移动/视角/跳跃；新增 `ReceiveBeginPlay` 隐藏 `FirstPersonMesh`；`CharacterMesh0` 保持 `OwnerNoSee`。
- **美术/音频现状**：Poly Haven CC0 5 件（木箱、案板、木桶、苹果/番茄、红薯/土豆）；25 个纯色 `MI_*` + 1 主材质；16 个合成短音 `S_*`；其余场景/工具/食材是 Cube/Cylinder/球/色块；学生为 Manny/Quinn 静态；HUD 为 `PrintString` 文本；无 VFX、无 UMG、无正式动作。
- **本轮已修复与验证（2026-12-26）**：补辣椒箱实体（94→98 Actor）；GM/PC 提示文字节流（`HudTimer`，0.15s）；默认启动地图与 GameMode 写入 `DefaultEngine.ini`；`DefaultGame.ini` 加 `DirectoriesToAlwaysCook=/Game/Canteen` 与 `bUseZenStore=False`；**Cook 实测 0 error、退出码 0**；**规则数据表化**：菜谱/食材（`DT_Recipes` / `DT_Ingredients`）＋数值配置（`DT_Balance`）；自动化回归 相机链路 23/23、三关全流程 193/193、数据表测试 13/13、9 关六菜轮转 82/82、辣椒箱拾取 10/10。

---

## 二、制作思路

### 2.1 分阶段推进（每条都能独立验收）

1. **P0 主链可看可玩**：按《动作全清单与分解.md》P0 项重建手部骨骼 + 蒙太奇与正式模型（8 食材、6 成品、锅/灶/台/池/桶/刀/铲/勺/盘），加灶火/沸腾/蒸汽/水花/颠勺/飞锅/起锅/盛菜/抖勺特效；学生 3 变体 + 基础动作；UMG 替换 PrintString。
2. **P1 异常与反馈**：全部拒绝/失败动作、阶段横幅、收入飘字、结算面板、场景装饰、正式音效与环境音。
3. **P2 丰富与多人**：传菜/打包、表情与快捷短语、员工角色、多人全身动画、装饰大件、BGM。

### 2.2 规则与表现解耦（仍保持纯蓝图）

现状是所有规则与状态都塞在 `BP_CanteenGameMode`。往下的建议分层：

- **数据外置（菜谱/食材已落地）**：
  - `Content/Canteen/Data/S_CanteenRecipeRow`（UDS：`DishName/ReqA/ReqACount/ReqB/ReqBCount/DishPrice`，引擎保留默认 `MemberVar_0` 不使用）+ `DT_Recipes`（行名 `"0"`～`"5"` = 6 道菜，数值 12/16/10/20/12/9）。
  - `S_CanteenIngredientRow`（`Label/CutNeed`）+ `DT_Ingredients`（行名 = 料箱工位 `Tomato…Chili`）。
  - `StartRound`：`RecipeIndex → Conv_IntToString → Conv_StringToName → |GetDataTableRow(DT_Recipes) → break S_CanteenRecipeRow` 写入 6 个 GM 字段；`DoInteract` 料箱分支：`HeldKind=Station`，Label/CutNeed 从 `DT_Ingredients` 行读取。
  - `StationOf` 的工位坐标/半径仍保留在代码中（属建模美术冻结契约：不改坐标）；后续可扩展 `UnlockDay/Icon/Mesh` 等字段。
  - **数值配置表 `DT_Balance`（行 `Default`）**：`S_CanteenBalanceRow`（18 字段）→ `PrepTime 70 / CookTime 60 / ServeTime 110 / SettleTime 8 / DaySettleTime 8 / ArrivalInterval 12 / FirstArrivalDelay 4 / TossWindow 0.4 / TossStep 25 / PackPrice 3 / Rent 30 / SmallServePenalty 2 / SmallServeRatio 0.5 / ShakeDropPenalty 1 / MaxWaiting 3 / MaxDays 7 / StudentsPerRound 8 / PortionsPerPot 8`。`ReceiveBeginPlay` 查表写回 18 个 GM 变量（`DayIndex/RoundIndex/Money/TotalNet/RunTime` 仍初始化复位）；`StartRound/StartCook/StartServe/StartSettle/FinishDay/Tick/DoInteract/DoSecondary` 的时长、租金、打包价、小份比例/罚款、抖勺罚款、颠勺窗口/步长、等待上限均改读这些变量。调平衡只需改表；提示文案中的“4 次/每下+25%”为展示文本，改 `TossStep` 时需同步改文案。
- **状态分层（联机前置）**：
  - `GameState`：Phase、PhaseTimeLeft、菜谱、锅进度、桶份数、学生计数、今日/累计钱等**共享状态**。
  - `PlayerState` / 角色组件：每个玩家的 `HeldKind/Label/Stage/Cuts/CutNeed/Portion`、岗位权限、贡献值。
  - `GameMode`：只在服务端做规则判定、阶段流转与 RPC 入口。
- **表现层独立**：把 PC 中的手持物/双手/浮标/提示拆成组件或独立 Actor（如 `BPC_HeldItemView`、`BPC_PromptHUD`）；动画走手部骨骼 + AnimBP + 蒙太奇。
- **判定即时、表现可打断**：规则在按键瞬间生效，动作只是演出，不阻塞输入与计时（现原则保留）。
- **UMG 替换**：`CANTEEN_HUD / FLOW / GOAL / AIM / PROMPT / HELP` 迁移到 WBP（A-51～A-68）；调试期 PrintString 用开关或按值变化触发。

### 2.3 资源管线与替换规则

- **替换只改网格/材质**：不动 Actor 标签、工位坐标、`StationOf` 半径、`HeldKind` 枚举、相机挂点（双手 cam(43, ±19, −15)、手持物 cam(50, 19, −6)）。
- **命名/规格**：`SM_/SK_/MI_/T_/NS_/WBP_/A_/S_`；厘米单位、角色面朝 +X；pivot 放在握持点/底部中心；面数预算见《建模与美术资源需求清单.md》；贴图 PBR（法线关闭 sRGB）。
- **授权留痕**：CC0/可商用资源（Poly Haven、ambientCG、Kenney、Quaternius；Freesound 仅 CC0；字体 OFL），导入目录放 `SOURCE.txt`。
- **灯光路线**：当前全动态 + `force_no_precomputed_lighting`（1 定向光 3.5、天光 0.55 实时捕获、8 盏无阴影补光 20–38、灶台/前台点光 55、SkyAtmosphere、Cube 天花板遮天）。正式场景上量后评估回 Stationary 烘焙或收敛灯数。

### 2.4 联机化路线（后置但提前留口）

1. 先收口输入入口：`PC 输入 → Server RPC → GameState/权威逻辑`，每人手持状态迁出 GameMode。
2. `GameState` 复制；`PlayerState` 复制手持枚举供他人表现；仅服务端修改共享状态。
3. 物理保持 D3 定案：`bEnablePhysicsPrediction + PredictiveInterpolation`；2 人先通，再 4/6 人。
4. 双客户端验证用 `PIE_LISTEN_SERVER` + NetworkEmulation（50ms、2% 包损）。

---

## 三、常见问题排查清单

### A. 保存、自动化与蓝图编写

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 改了蓝图/关卡重启丢失 | `save_asset` 只改内存；编辑器未落盘 | 结束前跑 `EditorLoadingAndSavingUtils.save_packages(pkgs, False)`，确认 `get_dirty_content_packages()` 为空；地图用 `[world.get_outermost()]` |
| PIE 实例改了属性没保留 | PIE 生成的是实例，非 CDO | 改蓝图/CDO 默认值，不要在运行实例上改 |
| 提交混入无关配置 | 编辑器自动向 `Config/DefaultEngine.ini` 写 AndroidFileServer SecurityToken | 提交前 `git checkout -- 我的项目/Config/DefaultEngine.ini` |
| MCP 连接失败 / 8000 被占 | 已有编辑器实例占用端口 | 只保留一个编辑器；重启后等 20–40s 再连；`execute_python` 只返回最后一行表达式，结尾 `json.dumps(out)` |
| 蓝图 DSL 写入报错 | 语法与引擎 DSL 规则不符 | 先看 `CompileBlueprint` 返回：跨蓝图调用写 ``(`/Game/.../BP_X.Fn` target args)``；Cast 用资产路径+`_C`；空对象比较用 `null`；**`BreakRotator` 输出顺序 (Roll, Pitch, Yaw)**；`MakeTransform` 配 `MakeVector`+`MakeRotator`；函数写全名（`KismetMathLibrary.Abs`）；if/elif 用嵌套 `else { if }` 不能同层并列 `elif + else` |
| 删变量后图逻辑“恒真/失效” | 删除变量时引用被改写成常量（如 `if true`） | 先改图再删变量；或用保留守卫变量；删后重读 DSL 抽查；**变量删了又加回不会恢复引用** |
| `Accessed None` / 蓝图运行时错误 | Tick 早于对象生成，或组件为空 | 所有外部引用用 `if (== ref null)` 守卫；一次性初始化用 `PartsReady` 之类守卫；看 `Saved/Logs/我的项目.log` 中 `Blueprint Runtime Error` 行定位节点 |
| `CompileBlueprint` 返回空数组 | 无错误 | 仍要看日志里的 Warning（未连接引脚、废弃节点等） |

### B. 启动、退出码与画面

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 独立窗口退出码 3 | Git Bash 把 `/Game/...` 转成本地路径 | `MSYS_NO_PATHCONV=1 MSYS2_ARG_CONV_EXCL="*" "D:/UE/UE_5.9/Engine/Binaries/Win64/UnrealEditor.exe" "...uproject" "/Game/Canteen/Maps/L_Canteen_BigPot" -game -windowed -ResX=1280 -ResY=720 -NoSplash` |
| 退出码 130 | 进程被手动结束/中断 | 非报错；需要再启动即可 |
| 退出码 1073807364（0x40010004） | 进程被强杀 / 重复实例冲突 | 确认无残留 `UnrealEditor.exe` 再启动 |
| 首次启动黑屏 10–30s | 首次着色器编译 | 等编译完成，不是死机 |
| 画面全黑 | ①Stationary 灯未烘焙；②无 SkyAtmosphere 导致可移动天光捕获为空；③曝光/灯强过低 | 灯全改 Movable；WorldSettings 开 `force_no_precomputed_lighting`；补 SkyAtmosphere；检查 Point/Directional intensity 与 PostProcess 曝光 |
| 画面过曝发白 | 定向/天光/补光叠加过高 | 参考现值（定向 3.5、天光 0.55、补光 20–38、灶台/前台 55）；必要时在 PostProcess 手动曝光收范围，别只靠压暗灯 |
| 出生仰天/对墙/穿模 | PlayerStart 旋转错误 | 参考 `PlayerStart_Default (-420,55,100)`、pitch −14、yaw −90；改完 `save_packages([level.get_outermost()])` |
| 第一人称看到机器人手臂/自己身体 | 模板 `FirstPersonMesh` 仅本人可见；`CharacterMesh0` 需 `OwnerNoSee` | `BP_FirstPersonCharacter.ReceiveBeginPlay` 调 `FirstPersonMesh.SetVisibility(false,false)`；相机近裁剪面别太小 |
| 屏显文字刷屏/叠字/卡顿 | 每帧对多 Key 调 `PrintString` | 本轮已加 `HudTimer`（PC/GM 0.15s 刷新）；正式版换 UMG |
| 截图/自动化聚焦错窗口 | `SetForegroundWindow` 被系统拦截 | Alt 键轻按 + `ShowWindow(SW_RESTORE)` + `SetWindowPos(HWND_TOPMOST)` 后再截 |

### C. 输入与交互

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 自动化注入键鼠在嵌入式 PIE 无反应 | 嵌入式 PIE 焦点/输入路由问题 | 用独立 `-game` 窗口验证真实键鼠；点击视口确保焦点 |
| 对准工位不触发/串位 | `StationOf` 半径放大后判定顺序冲突；前向采样只看偏航角 | 判定顺序保持 水槽→案板→锅→料箱→桶→前台；采样点=相机位置+偏航前 150cm；改半径后重跑 23 项相机链路/193 项全流程回归 |
| 手里东西放不掉/卡手 | 新增状态漏清或不在放回分支 | 非锅工位 `G` 放回（I-38）；`StartRound`、`StartServe` 显式清 `HeldKind/Label/Stage/Cuts/CutNeed/Portion` |
| `R` 没反应 | 只在 Phase 4/5 允许重开 | 其余阶段提示“只能在日结/通关画面按 R 重新开始”，属设计行为 |

### D. 规则与经济

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 阶段卡死 | 缺超时兜底 | 每阶段必须有超时出口：备料超时→`StartSettle`；烹饪超时：`CookDone` 则自动起锅满桶进 `StartServe`，否则直接结算；出餐超时：剩余等待计 `Missed`、清零后结算 |
| 账目不对 | 扣款/打包/租金节点混淆 | 单关：`RoundPack=桶份数×3`、`RoundNet=(RoundSales+RoundPack)−RoundPenalty`、`Money+=RoundNet`；日结：`RoundNet=Money−30`、`TotalNet+=RoundNet`；次日 `Money=0`；`TotalNet` 只在日结累计 |
| 食谱轮转错 | 索引/数据表 | `RecipeIndex=((Day-1)*3+(Round-1)) mod 6`；改数据表后回归 6 道菜与价格（12/16/10/20/12/9） |
| 学生/份数异常 | 到达节奏或等待上限 | 8 人/关；`ArrivalTimer` 初始 4s、间隔 12s；等待 >3 时新到记 `Missed`（当前不扣钱，仅统计） |
| 飞锅/抖勺/下锅判定不生效 | 阶段、间隔、手持阶段条件不满足 | 颠勺要求 Phase 1、料齐、未熟、非飞锅、上次颠勺后 ≥0.4s；下锅要求 Phase 0、已洗已切、本关所需、未放够；抖勺要求 `HeldKind="Plate"` |

### E. 资源、性能与打包

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 材质粉红/贴图丢失 | MI 父材质丢失、路径变更、贴图导入异常 | 检查 MI 的 parent；法线贴图关 sRGB；Alpha/压缩格式；路径改名后建 Redirector 或批量替换引用 |
| glTF 模型比例/朝向不对 | 导入单位/轴向差异 | 导入后看 bounds 与 pivot，在关卡里校正缩放/旋转（Poly Haven 套件当前是手工缩放对齐） |
| 掉帧卡顿 | 多盏动态灯 + 全动态天光 + 实时捕获 + PrintString | `stat unit` 分离 GPU/Game/帧时间；优先关补光阴影、降实时捕获；静态件后回烘焙；粒子控制并发与粒子上限 |
| 打包后场景空/生成物丢失 | 蓝图用字符串路径（`SpawnActorFromClass`、材质、音效）引用的资产不自动进 Cook | 本轮已在 `Config/DefaultGame.ini` 加 `[/Script/UnrealEd.ProjectPackagingSettings]` `+DirectoriesToAlwaysCook=(Path="/Game/Canteen")`；或改用直接/软引用；打包后跑 `-game` 冒烟 |
| Cook 大量 `LogZenStoreWriter` 404、退出码 1 | UE 5.9 Zen Cook Store 的 oplog 路由不接受中文工程目录名（`/prj/我的项目...` → 404 No suitable route）；包其实已 Cook 完（677/684） | 本轮已在 `DefaultGame.ini` 设 `bUseZenStore=False` 回退文件系统输出；重跑后 `Success - 0 error(s), 1 warning(s)`、退出码 0（仅剩 `LogEOSShared: ProductName=我的项目 contains invalid characters`，局域网可忽略） |
| 音效不响 | 资产路径为空、SoundClass 被静音、并发被抢 | 检查 `GM.Sfx(Id)` 路径与 `/Game/Canteen/Audio/S_*`；避免同帧重复播放同一 2D 音 |
| 动画不播/卡住 | 蒙太奇或状态机被规则阻塞；资产未引用 | 规则判定与表现解耦，不要等动画结束再改状态；确认 AnimBP 资产已设置且在打包目录内 |

### F. 联机调试（M3/M4 时用）

- 只在服务端改共享状态；RPC 校验 Authority/Owned；不要把每人状态放 `GameMode`（服务端独占、客户端没有实例）。
- PIE 双客户端：`PIE_LISTEN_SERVER`、`play_number_of_clients=2`、`run_under_one_process=True`、NetworkEmulation（`50ms` + `2%`）。
- 物理预测沿用 D3 定案（`bEnablePhysicsPrediction` + `PredictiveInterpolation`），不引入 C++ 模块。

---

## 四、本轮已解决与验证（2026-12-26）

1. **辣椒箱缺失**：关卡原来只有规则坐标 (80,−150) 的 Chili 站点而没有实体。已补 4 个 Actor：`Crate_Chili`（Cube + MI_Chili，(70,−155,58)，scale 0.17/0.17/0.15）、`Produce_Chili_b`（(90,−154,58)，0.16/0.16/0.14）、`Produce_Chili_c`（(80,−142,58)，0.15/0.15/0.13）、`CrateWood_Chili`（`wooden_crate_01`，(80,−150,20)，0.82/1.25/1.25），与 GreenBean 一组摆法一致；关卡 94→98 Actor，已落盘。
2. **每帧 PrintString 刷屏**：`BP_CanteenGameMode` 与 `BP_CanteenPC` 新增 Float `HudTimer`；GM 的 HUD+操作栏、PC 的瞄准+流程+目标提示改为每 0.15s 刷新一次（显示时长 0.25–0.3s，视觉不闪烁）；PIE 实测计时器在 0.15s 循环、HUD 正常显示、无运行时错误。
3. **默认启动入口**：`Config/DefaultEngine.ini` 增加 `[/Script/EngineSettings.GameMapsSettings]`：`EditorStartupMap` / `GameDefaultMap` = `/Game/Canteen/Maps/L_Canteen_BigPot.L_Canteen_BigPot`，`GlobalDefaultGameMode` = `/Game/Canteen/Core/BP_CanteenGameMode.BP_CanteenGameMode_C`；`DefaultEditor.ini` 的 `SimpleMapName` 从模板示例地图（工程内不存在）改为食堂地图。启动编辑器/独立游戏默认直接进食堂关卡。
4. **Cook 实测（打包资源收集验证）**：首次 Cook 退出码 1、687 条 `LogZenStoreWriter` 404 —— 根因是中文工程目录名导致 Zen Cook Store 的 oplog 路由失败（Cook 实际已完成 677 包）。在 `DefaultGame.ini` 的 `[/Script/UnrealEd.ProjectPackagingSettings]` 增加 `bUseZenStore=False` 后重跑：`Packages Cooked: 677, Incrementally Skipped: 0, Skipped by Platform: 7, Total Packages: 684`、`Success - 0 error(s), 1 warning(s)`、退出码 0；产物 `我的项目/Saved/Cooked/Windows/...` 242 MB / 1460 文件（`Saved/` 已被 git 忽略）。唯一警告 `LogEOSShared: ProductName=我的项目 contains invalid characters`（EOS 在线服务不用于本作局域网，可忽略）。
5. **自动化回归（改动后复测）**：相机交互链路 23/23；三关全流程 193/193；新增辣椒箱拾取测试 10/10（4 个实体存在、初始空手、相机前向对准 (80,−150) 按 E → `HeldKind=Chili`、`HeldLabel=辣椒`、`HeldCutNeed=2`）。测试用 `m3_debug_on.py` 临时注入调试变量，测完用 `m3_debug_off.py` 移除，已确认生产蓝图无 `Debug*` 变量、无脏包。
6. **打包目录保护**：`Config/DefaultGame.ini` 加 `DirectoriesToAlwaysCook=/Game/Canteen` 与 `bUseZenStore=False`，降低按字符串路径引用资产在打包后缺失的风险。
7. **菜谱/食材规则数据表化（2026-12-26 续）**：
   - 新建 `/Game/Canteen/Data/S_CanteenRecipeRow`、`S_CanteenIngredientRow`（UDS）与 `DT_Recipes`（行 `"0"`～`"5"`，字段 DishName/ReqA/ReqACount/ReqB/ReqBCount/DishPrice = 12/16/10/20/12/9）、`DT_Ingredients`（行 Tomato/Egg/Celery/Meat/Potato/Cauliflower/GreenBean/Chili，字段 Label/CutNeed = 西红柿3/鸡蛋2/芹菜2/肉3/土豆3/菜花2/豆角2/辣椒2）。UDS 初始默认 `MemberVar_0` 布尔字段无法移除，忽略即可；字段类型名用 `int` 而非 `Integer`。
   - `StartRound` 改为查 `DT_Recipes`（`RecipeIndex → Conv_IntToString → Conv_StringToName → |GetDataTableRow → break`）；`DoInteract` 料箱分支改为 `HeldKind=Station`、`HeldLabel/HeldCutNeed` 查 `DT_Ingredients`，生成器 `gm_action_dsl.py` 已同步。
   - 新测试 `m5_dt_test.py`：菜谱 6 项 + 西红柿/放回/辣椒 7 项 = **13/13**；回归相机链路 23/23、三关全流程 193/193 全过；临时探针函数 `ProbeDT` 与调试变量已移除，蓝图落盘 dirty=0。
8. **数值配置数据表化（2026-12-26 再续）**：
   - 新建 `S_CanteenBalanceRow` + `DT_Balance`（行 `Default`，18 字段：PrepTime 70 / CookTime 60 / ServeTime 110 / SettleTime 8 / DaySettleTime 8 / ArrivalInterval 12 / FirstArrivalDelay 4 / TossWindow 0.4 / TossStep 25 / PackPrice 3 / Rent 30 / SmallServePenalty 2 / SmallServeRatio 0.5 / ShakeDropPenalty 1 / MaxWaiting 3 / MaxDays 7 / StudentsPerRound 8 / PortionsPerPot 8）。
   - GM 新增 14 个变量；`ReceiveBeginPlay` 首行查 `DT_Balance` 并写回全部配置；`StartRound/StartCook/StartServe/StartSettle/FinishDay/Tick/DoInteract/DoSecondary` 中的时长、到达节奏、等待上限、打包价、租金、小份比例与罚款、抖勺罚款、颠勺窗口/步长改为读变量；`gm_tick_v2.py` 与 `gm_action_dsl.py` 已同步。提示文案中“4 次/每下 +25%”仍为固定文本，改 `TossStep` 需同步改文案。
   - 运行时验证：PIE 启动后 GM 18 个配置值全部等于表值；新测试 `m5_all_recipes_test.py` 通过 9 次阶段超时推进 3 天 × 3 关，校验 6 道菜（含第 2/3 天红烧肉/土豆炖豆角/清炒菜花与前 3 道回绕）名称/用料/价格共 **82/82** 通过；回归 `m5_dt_test` 13/13、`m2_pc_path` 23/23、`m2_play_e2e` 193/193 全过；调试变量已移除，dirty=0。Cook 复测：**Packages Cooked 690 / Total 697，0 error，1 warning（EOS 中文工程名），退出码 0**。

## 五、尚未解决 / 后续待办

- `StationOf` 工位坐标/半径仍为代码内常量（按冻结契约未迁表）；如后续要做关卡换皮/多店铺，可再迁移到配置表。
- `DT_Balance` 目前是占位默认值（70/60/110s、8 人等）；A4 要求的具体数值仍待团建/实测后只改表即可，无需改蓝图。
- P0 动作/模型重建与 UMG 替换（建模与美术侧按《建模与美术落地执行步骤.md》推进；逻辑侧保持挂点、坐标、`HeldKind` 枚举不变）。
- 完整 `BuildCookRun` / Stage（编译可执行文件并生成发布目录）未执行：Cook 已通过，但生成游戏 exe 需要本机具备对应工程工具链；发布前在打包机补一次。
- 多人（M3/M4）状态分层与联机（`GameState`/`PlayerState` 迁移、RPC、双客户端实测）；M0 遗留（微信语音、表情/文字 UMG、ack 回滚）。
