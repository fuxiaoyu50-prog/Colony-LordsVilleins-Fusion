# Colony 总体设计 V1

**文档状态：设计稿，未实现部分已标注**
**最后更新：2027-01-01**

> 本文是 Colony 项目的顶层设计。所有结论都带证据级别标记：
> `[代码]` 已在 `Colony/Source/Colony/` 中实现；`[日志]` 有实机运行日志支撑；`[设计]` 仅为本文设计，代码里没有；
> `[未实现]` 明确还没做；`[未验证]` 已写但没在实机跑出闭环证据。
> 遵循项目硬约束：**编译通过 ≠ 玩法闭环**，只有日志才算证据。

---

## 0. 阅读约定

| 标记 | 含义 | 判据 |
|---|---|---|
| `[代码]` | 仓库里存在对应实现 | 能在 `Colony\Source\Colony\` 指出文件与函数 |
| `[日志]` | 有 `%USERPROFILE%\AppData\LocalLow\Colony Project\Colony\Logs\Player.log` 中的 `[Colony]` 输出 | 见《开发日志.md》第 5 节 |
| `[设计]` | 本文提出的设计，尚未落到代码 | 无 |
| `[未实现]` | 目标明确但代码里没有 | 无 |
| `[未验证]` | 代码存在，但没有足够实机证据证明玩法闭环 | 只有编译或单点自检 |

---

## 1. 一句话定位

**Colony 是一款"领主制定规则、家庭自主经营"的中世纪领地经济模拟**：玩家控制领主本人，不做逐人调度；
居民以「户」为单位自己赚钱、交税、买房、买卖、搬家；玩家通过划地、定税、开市、立法来影响他们。

它与原版 RimWorld 的关系**不是模组，而是独立产品**：独立目录、独立 exe、独立用户数据目录 `[代码]`
（宿主 `Colony.exe`、内核 `ColonyCore.dll`、用户数据 `AppData\LocalLow\Colony Project\Colony`，见《开发日志.md》第 1 节）。

---

## 2. 现状快照（写文档时必须诚实呈现）

| 能力 | 状态 | 证据 |
|---|---|---|
| 独立化 / 品牌化 / Harmony 3.0 | 已落地 | `[代码]`+`[日志]` |
| 每日供需 → 价格因子（不改 MarketValue） | 已落地、运行 | `[代码]` `Market/ColonyMarketComponent.cs` |
| 户账本（成员/钱袋/收支/欠债/30 天曲线） | 已落地、运行 | `[代码]` `Economy/Household.cs` |
| 租佃类型（4 种 tenure）+ 人头税 + 什一税 | 已落地（什一税只有账户，无玩法载体）`[日志]` | `[代码]` `Colony_Economy.xml` |
| 缴税跑腿（真实搬钱） | 已落地、有日志 | `[日志]` `Birne 从家里取了 1 金 0 银 带去交税` → `缴纳了 6 银` |
| 采购跑腿（真实搬钱） | 已落地、有日志 | `[日志]` `Burke 买到 simple meal × 4，付 6 金 6 银` |
| 卖盈余跑腿 | 已落地，**收钱仍记账、不搬钱** | `[日志]` 有成交日志；`[未实现]` 实体回款 |
| 商队向居民收购 | 已落地，**付款记账、不搬钱** | `[日志]` `商队收购 packaged survival meal × 34，支付 93 金 8 银` |
| 住户区（划区 → 认领 → 搬家 → 私产） | 已落地、有自检日志 | `[日志]` `床 (125,0,125) → (129,0,129)，判定在区内 True` |
| 私产拦截 | 已落地（只覆盖小人取用路径） | `[代码]` `Patches/ColonyPatches.cs` |
| 户仓实物对账 | 已落地、有自检日志 | `[日志]` `户仓：0 → 120 → 40` |
| 住房等级税（5 档） | 已落地、未观测闭环 | `[代码]`+`[未验证]` |
| 工分制 / 经营权 / 阶层 / 法律 / 王朝 | **完全没有** | `[未实现]` |

---

## 3. 核心玩法循环

### 3.1 三层循环（设计）

- **日循环（玩家每分钟都在做）**：看面板 → 发现哪户缺粮/欠税/太挤 → 划一块地、批一笔补贴、开一张订单。
- **季循环（几十天）**：某户变富 → 装修升级住房（税更高、心情更好）→ 或破产欠税 → 被拍卖/降级 → 换户入住。
- **代际循环（数十年）**：领主衰老 → 继承 → 领地负债或繁荣被继承 → 新领主面对旧账。`[设计]`

### 3.2 循环图

```mermaid
flowchart TD
    A["玩家：划地 / 定税 / 开市 / 立法"] --> B["户：领受土地与住房"]
    B --> C["户：自主生产与买卖（JobGiver 跑腿）"]
    C --> D["市场：供需变化 → 价格因子漂移"]
    D --> E["户：收入与支出变化"]
    E --> F["日结算：工资 / 房产税 / 生活成本 / 奢侈消费"]
    F --> G["市政账户：税入 → 工资 / 补贴"]
    G --> A
    E --> H["住房等级 / 欠债 / 破产"]
    H --> I["心情与行为改变（Thought）"]
    I --> C
    H --> J["叙事事件：破产、降级、商队拒收"]
    J --> A
```

```
        ┌──────────────── 玩家政策（划地/税/市场/法律） ────────────────┐
        │                                                              │
        ▼                                                              │
   ┌─────────┐   土地住房   ┌─────────┐  跑腿买卖  ┌─────────┐         │
   │ 市政账户 │ ──────────► │   户    │ ─────────► │  市场   │         │
   │ (税/工资)│ ◄────────── │ (账本)  │ ◄───────── │ (价格)  │         │
   └─────────┘   税/消费    └─────────┘   收入     └─────────┘         │
        ▲                        │                                    │
        │                        ├──► 住房等级 ──► 心情 ──► 行为       │
        └──── 破产/欠债事件 ◄────┘                                    │
                                    └────────── 叙事 ────────────────┘
```

---

## 4. 五层系统

### 4.1 空间层（土地与建筑）

- **已有 `[代码]`**：`Property/Zone_Household.cs`（自定义 Zone，带 `householdId`）；`Property/Designator_ZoneAdd_Household.cs`（注册进 `DesignationCategoryDef[Zone]`）；`Property/BedRelocation.cs`（`JobGiver_MoveToHome` + `JobDriver_MoveBed`，把床搬进区内）；`ColonyHouseholdComponent.AutoAssignHousing`（每 2500 tick 自动认领空置区）。
- **口径**：住户区是**土地所有权**载体；区内物品与建筑是**财产**；房产税按 `zone.PropertyWealth()` 抽。
- **缺口 `[未实现]`**：没有"建筑所有权"到户（房屋属于谁只能靠"在谁的区里"推断）；没有房间级/店铺级产权；没有地租与地契转移。
- **引擎约束**：RimWorld 的 `Zone` 只保留**可通行格**，建筑占地格会被剔除（《开发日志.md》踩坑 4），所以"是否在区内"必须用"床占格 + 四邻格"判定（`BedRelocation.BedInZone`）`[代码]`。任何"格级精确产权"的设计都要先解决这个语义。

### 4.2 经济层（户账本 + 市场 + 财政）

- **已有 `[代码]`**：户账本（`Household.silver` + `gold`，金银双币，银当量记账）、日结算（`SettleDay`）、市政账户 `municipalitySilver`、教会账户 `clergySilver`、市场 `ColonyMarketComponent`（L&V 的 `PriceMarketData` 公式）、交易台 `Trade/ColonyTradeDeskComp.cs`（挂在 `OrbitalTradeBeacon` 上）、商队收购 `Trade/ColonyCaravanTradeComponent.cs`。
- **口径**：户是经济主体；工资与房产税构成财政；价格只影响成交价，**绝不改 `MarketValue`**，因此 `WealthWatcher` 与袭击点数保持原版 `[代码]`。
- **缺口**：工分制（工资只看"能否工作"，`CountWorkers`）`[未实现]`；卖货收钱与商队付款的物理化 `[未实现]`；货币回收机制不完整（详见《COLONY_ECONOMY_FLOW_MODEL.md》）。

### 4.3 社会层（家庭、阶层、心情）

- **已有 `[代码]`**：`Household` 成员按"同卧室 / 配偶 / 亲子"归户（`SameHouseholdCandidate`）；4 种租佃 Def；4 个自定义 `ThoughtDef`（欠债 −4 / 体面 +3 / 住得体面 +2 / 太挤 −2）；住房 5 档影响税倍率与心情。
- **缺口 `[未实现]`**：社会阶层（农奴/自由民/士绅）、职业身份、婚姻与继承规则、犯罪与名声。

### 4.4 政治层（领主治理）

- **已有**：无。`municipalitySilver` / `clergySilver` 只是两个数字账户 `[代码]`。
- **目标 `[设计]`**：领主化身（玩家唯一直接控制的 pawn）、政令（税率、市场开放度、征兵）、法庭与罚金、行会与议会、外交声望。
- **红线**：政治层**不重写派系系统**。L&V 的政治层与 RimWorld 的 `Faction`/`Lord` 冲突较大（《游戏分析》第 4 节判断），本项目的做法是"在派系之上叠一层领地内政"，而不是替换。

### 4.5 叙事层

- **已有 `[代码]`**：`Messages`（住房分配、商队收购、补贴）+ `ThoughtDef` + 详细日志开关。
- **目标 `[设计]`**：把经济事件做成叙事源（破产、欠税拍卖、商队拒收、领主巡视、节日），**不自建叙事者**，而是挂到原版 `IncidentDef` / `Letter` 上。
- **风险**：RimWorld 的故事来自"意外 + 个体"，L&V 的故事来自"制度运转"。混不好会两边都不像（《游戏分析》风险 4）。

---

## 5. 与 Lords and Villeins 的对应关系

| L&V 机制 | Colony 对应物 | 状态 |
|---|---|---|
| Family / BaseOrganization | `Household` + `ColonyHouseholdComponent` | `[代码]` |
| 划地给家庭 | `Zone_Household` + 设计器 + 自动认领 | `[代码]` |
| 家庭自主买卖 | 缴税/采购/卖盈余 JobGiver + 商队组件 | `[代码]`（卖/商队付款未物理化） |
| PriceMarketData 供需公式 | `ColonyMarketComponent.SettleDay` + `PriceState` | `[代码]` |
| 商队进出口 | `ColonyCaravanTradeComponent`（自动收购，不开界面） | `[代码]`（抽象化：货物被销毁，商队不真拿走） |
| 税制 / tenure | `ColonyTenureDef` ×4 + 房产税 + 住房倍率 | `[代码]` |
| 教会与什一税 | `clergySilver` + `clergyFeeShare` | 半成品 `[未验证]` |
| 仓库存货自动买卖 | `ColonyTradeDeskComp` 订单（无小人跑腿） | `[代码]` |
| 阶层 / 法律 / 议会 | —— | `[未实现]` |
| 声望 / 外交 / 节日 | —— | `[未实现]` |

**结论**：L&V 的第 1~3 层（家庭、市场、财政）可以高质量搬进 RimWorld；第 4 层（社会）只能做骨架；第 5 层（政治）必须重新设计而不是移植 `[设计]`（与《游戏分析》结论一致）。

---

## 6. 与《边境新村》的对应关系

> 说明：《边境新村》是业主旧项目，其设计仅以口述要点形式进入本项目（仓库内无该项目的代码或文档），因此本节全部为 `[设计]`。

| 《边境新村》要素 | Colony 落点 | 状态 |
|---|---|---|
| 领主治理（玩家是领主，不是调度员） | 领主化身 pawn + 政令面板 + 税率/市场/征兵开关 | `[未实现]` |
| 居民自主生活（居民自己过日子） | 户账本 + 自主买卖 + 自主认领住房 | 部分 `[代码]` |
| 王朝继承（领主会老、会死、会被继承） | 继承规则 + 遗嘱/债务传递 + 头衔传递 | `[未实现]` |
| 边境感（外部世界威胁与机会） | 商队、袭击、外部价格差 | 商队 `[代码]`，其余 `[未实现]` |

关键差别：**《边境新村》给的是"谁在治理"，L&V 给的是"经济怎么转"**。Colony 的野心是把两者叠起来——领主负责"外部与制度"，家庭负责"内部与生产" `[设计]`。

---

## 7. 玩家角色：直接控制领主化身

**定位 `[设计]`**：

- 玩家操控**一位领主 pawn**（可移动、可战斗、可谈判），而不是逐个指挥居民。
- 居民的行为由"制度 + 自主 AI"驱动；玩家对居民的影响全部通过**规则**（税率、地租、市场准入、征兵、法庭判决）实现。
- 领主本人**不进入户经济**：不领工资、不交税、不占住户区（否则会与 `EnsureHouseholds` 的归户逻辑打架）。

**引擎可行性 `[设计]`**：

| 需求 | 做法 | 代价 |
|---|---|---|
| 领主可控制 | 一个 `IsColonistPlayerControlled` 的 pawn + 专属 `PawnKindDef` | 低 |
| 领主不能被户经济卷进去 | `EnsureHouseholds` 里按 `pawn.kindDef` 跳过 | 低（需改 `[未实现]`） |
| 政令面板 | 现成的 `MainTabWindow_ColonyMarket` 上加页签，或新增 `MainButtonDef` | 低 |
| 领主死亡 → 继承 | 需要一个"头衔"对象 + 继承事件 | 中（依赖王朝系统） |
| 玩家不能直接给居民下工作命令 | 需要屏蔽原版工作优先级表 / 或保留但降权 | **高**（与原版 UI 深度耦合） |

> **最大技术风险**：RimWorld 整套 UI 与操作范式都是"点谁谁干活"。要真正实现"不逐人操控"，要么（a）保留原版操作但用"自主行为覆盖玩家命令"，要么（b）重写工作分配 UI。前者成本低但玩家困惑，后者成本极高。V1 建议选 (a)，并在设置里提供"居民完全自主"开关 `[设计]`。

---

## 8. 设计红线

1. **不做过度复杂的社会模拟**。阶层只做"影响税率/可拥有物/可任职"的三条线；不做逐人心理模型、不做氏族谱系图。
2. **不改 `MarketValue`**。价格因子只作用于成交价，否则 `WealthWatcher` 与袭击点数会失控（现状已如此 `[代码]`）。
3. **不替换原版生存 AI**。自定义行为只能是"经济任务"，插在 `Humanlike_PostDuty` 之后，且必须让路给吃饭/睡觉/战斗 `[代码]`。
4. **不为了"整洁"重写已跑通的系统**。户账本、户仓对账、住户区、私产拦截都已跑通，后续只在上面加层。
5. **任何"经济动作"都要能被看见或被解释**。看不见的行为必须至少有日志与面板数字。
6. **文档不许把"设计"写成"已实现"**。

---

## 9. 技术底座与引擎约束

| 项 | 事实 | 证据 |
|---|---|---|
| 引擎 | RimWorld 1.7 本地副本（`ColonyGame\Game`） | `[代码]` `About.xml` `supportedVersions=1.7` |
| 补丁 | Harmony **3.0**（2.x 在 CoreCLR 10 抛 `PlatformNotSupportedException`） | `[日志]` 踩坑 2 |
| 数据扩展 | XML Def（`ColonyMarketParamsDef` / `ColonyHouseholdParamsDef` / `ColonyTenureDef` / `ColonyCaravanParamsDef` / 4 个 ThoughtDef / 4 个 JobDef） | `[代码]` `Colony\Defs\*.xml` |
| 状态保存 | `GameComponent`（市场/家庭/商队各一个）+ `IExposable`（Household/PriceState） | `[代码]` |
| 行为注入 | `ThinkTreeDef[Humanlike]/thinkRoot/subNodes/li[insertTag="Humanlike_PostDuty"]` + `PatchOperationInsert order=Append` | `[代码]` `Colony_Patches.xml` |
| 交易挂钩 | `Tradeable.GetPriceFor`（Postfix 乘因子）/ `Tradeable.ResolveTrade`（Prefix 抓量 + Postfix 记账） | `[代码]` `Patches/ColonyPatches.cs` |
| 取用拦截 | `ForbidUtility.IsForbidden(Thing, Pawn)`（**扩展方法**，两个重载必须显式写 `new Type[]{typeof(Thing), typeof(Pawn)}`） | `[代码]`+`[日志]` 踩坑 3 |
| 界面 | `MainButtonDef` `ColonyEconomy`（order 62）→ `MainTabWindow_ColonyMarket` | `[代码]` `Colony_UI.xml` |

**引擎代价分级（重要）**：

| 目标 | 代价 | 原因 |
|---|---|---|
| 再加一个"经济跑腿" JobGiver | **低** | 现有模式已跑通，照抄即可 |
| 户级任务仲裁器（调度层） | **中** | 纯 C#，但要想清楚中断/恢复，见《COLONY_AI_SCHEDULING_MODEL.md》 |
| 建筑/工作台的户级经营权 | **中高** | 需要给 `Building` 加 `ThingComp` 存 `householdId`，且所有"谁能用这台机器"的判定都要挂 Harmony |
| 真实搬货（扛着货走） | **中** | 现有 JobDriver 只搬钱进背包，搬货要处理负重、掉落、被袭击 |
| 逐人工作地统计（真实通勤距离） | **中高** | 需要长时间采样坐标并持久化，内存与存档体积上升 |
| 重写工作优先级 UI（玩家不能逐人指挥） | **极高** | 与原版 UI 深度耦合，不建议 |
| 领地外的世界层（多聚落经济） | **极高** | 等于重写 `WorldGrid` 与商队系统 |

---

## 10. 术语表

| 术语 | 定义 | 实现位置 |
|---|---|---|
| 户 / Household | 经济主体，成员共享一个钱袋 | `Economy/Household.cs` |
| 户账本 | 户的"银当量"账面金额（`silver` + `gold`） | 同上 |
| 户仓 | 住户区里看得见的实物货币 | `Property/HouseholdTreasury.cs` |
| 住户区 | 划给某户的土地区域 | `Property/Zone_Household.cs` |
| 租佃 tenure | 决定日税、日薪、什一税比例、免税 | `ColonyTenureDef` |
| 价格因子 factor | 成交价 = 原版价 × factor | `Market/ColonyMarketComponent.FactorFor` |
| 市政账户 | 税收进口袋、发工资、发补贴 | `ColonyHouseholdComponent.municipalitySilver` |
| 交易台 | 挂 `ColonyTradeDeskComp` 的轨道交易信标 | `Trade/ColonyTradeDeskComp.cs` |

---

## 11. 文档地图

| 文档 | 回答什么问题 |
|---|---|
| [COLONY_SYSTEM_DEPENDENCY_MAP.md](COLONY_SYSTEM_DEPENDENCY_MAP.md) | 谁依赖谁、先做什么 |
| [COLONY_DATA_OWNERSHIP_MODEL.md](COLONY_DATA_OWNERSHIP_MODEL.md) | 土地/建筑/经营权/劳动者四权怎么分 |
| [COLONY_ECONOMY_FLOW_MODEL.md](COLONY_ECONOMY_FLOW_MODEL.md) | 钱从哪来、到哪去、哪里会凭空印钱 |
| [COLONY_AI_SCHEDULING_MODEL.md](COLONY_AI_SCHEDULING_MODEL.md) | 自主行为怎么不挤掉原版生存 AI |
| [COLONY_MIGRATION_ROADMAP.md](COLONY_MIGRATION_ROADMAP.md) | 分几个阶段、每阶段验收标准 |

---

## 12. 本版设计后的三个最大架构风险（结论前置）

1. **货币主权不清**：钱包有三处（户账本、户仓实物、地图散落货币），加上市政/教会/交易台四个"半账户"，目前只靠"每日对账 + 差额 <1 银不动"维持一致。任何绕过账本的取钱路径都会变成隐形印钞（详见《COLONY_ECONOMY_FLOW_MODEL.md》风险清单）。
2. **私产拦截的覆盖面被高估**：`IsForbidden` 只挡住"小人取用"，挡不住程序化取货（卖盈余 `TakeGoods`、商队 `TakeGoods`、交易台 `TakeSilver` 都会直接扫地图）（详见《COLONY_DATA_OWNERSHIP_MODEL.md》）。
3. **经济行为与原版 AI 的仲裁是隐式的**：现在是"4 个 JobGiver 各自判阈值 + 借 `Household` 上的冷却字段互斥"，机制正确但不可观测、不可调参，规模一上来就会出现"某户永远不去交税"（详见《COLONY_AI_SCHEDULING_MODEL.md》）。
