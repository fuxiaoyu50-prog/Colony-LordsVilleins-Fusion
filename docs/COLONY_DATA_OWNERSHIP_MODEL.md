# Colony 数据所有权模型

**文档状态：设计稿 + P0 修复后的实现对照（未实现部分仍标注）**
**最后更新：2027-01-02（P0 第二轮，对应提交 `52a95b4`）**

> 证据标记：`[代码]` / `[日志]` / `[设计]` / `[未实现]` / `[未验证]`。
> 本文的目标是把"谁拥有什么"讲清楚，因为 L&V 的核心不是数值，而是**产权**。

---

## 1. 六个核心实体

| 实体 | 载体（现状） | 现存位置 | 状态 |
|---|---|---|---|
| **Pawn（居民）** | RimWorld `Pawn` | 原版 | `[代码]` |
| **Household（户）** | 自定义 `IExposable` | `Economy/Household.cs` | `[代码]` |
| **Land（土地）** | 自定义 `Zone_Household` | `Property/Zone_Household.cs` | `[代码]` |
| **Building（建筑）** | RimWorld `Building` | 原版（无户归属） | 部分 `[代码]` |
| **Stockpile（堆放/库存）** | 原版 `Zone_Stockpile` + 地图散落物 | 原版 | `[代码]` |
| **Enterprise（经营权）** | —— | —— | `[未实现]` |
| **Account（账户）** | 户账本 / `municipalitySilver` / `clergySilver` | `Household` + `ColonyHouseholdComponent` | `[代码]` |
| **Ledger（流水/记录）** | `silverHistory`(30) / `purchases`(20) / `PriceState.history`(30) | 同上 | 部分 `[代码]` |

---

## 2. 实体关系图

```mermaid
erDiagram
    HOUSEHOLD ||--o{ PAWN : "成员 memberIds"
    HOUSEHOLD ||--o| ZONE_HOUSEHOLD : "住宅 homeZoneId"
    HOUSEHOLD ||--|| ACCOUNT : "户账本 silver+gold"
    ACCOUNT ||--o{ LEDGER : "silverHistory 30天"
    HOUSEHOLD ||--o{ THOUGHT : "欠债/体面/住房"
    ZONE_HOUSEHOLD ||--o{ THING : "区内财产 PropertyWealth"
    ZONE_HOUSEHOLD ||--o{ COIN : "户仓实物货币"
    HOUSEHOLD }o--|| TENURE : "租佃 tenureDefName"
    MUNICIPALITY ||--o{ HOUSEHOLD : "工资/补贴/税"
    CLERGY ||--o{ MUNICIPALITY : "什一税分账"
    ENTERPRISE }o--|| HOUSEHOLD : "经营权（未实现）"
    ENTERPRISE }o--|| BUILDING : "附着于建筑（未实现）"
    PAWN }o--o{ ENTERPRISE : "劳动者（未实现）"
```

### ASCII 简图

```
                    ┌──────────────┐
                    │  Municipality│◄──── 税（PayTaxes）
                    │  municipality│────► 工资 / 补贴
                    └──────┬───────┘
                    什一税 │
                    ┌──────▼───────┐
                    │    Clergy    │
                    │ clergySilver │
                    └──────────────┘

   ┌──────────┐  成员   ┌────────┐  住房   ┌────────────────┐
   │   Pawn   │◄───────►│Household│◄──────►│ Zone_Household │
   │ (劳动者) │         │ (户)    │ 归属   │ (土地所有权)    │
   └────┬─────┘         └───┬────┘         └───────┬────────┘
        │                   │ 账本                 │ 区内实物
        │  劳动(未实现)      │                      │
   ┌────▼─────┐         ┌───▼────┐          ┌──────▼──────┐
   │Enterprise│         │Account │          │  Thing / 钱 │
   │(经营权)  │         │silver  │          │ (财产/户仓) │
   └────┬─────┘         │+ gold  │          └─────────────┘
        │附着           └────────┘
   ┌────▼─────┐
   │ Building │  ← 目前没有"归哪户"的字段
   └──────────┘
```

---

## 3. 四权分离（本模型的核心主张）

L&V 的产权之所以好玩，是因为它把四件事拆开了。Colony 必须照拆 `[设计]`：

| 权利 | 含义 | 现实现状 | 目标载体 |
|---|---|---|---|
| **土地所有权** | 这块地归谁（谁交地税、谁的地上东西受保护） | 已有：`Zone_Household.householdId` `[代码]` | 不变 |
| **建筑所有权** | 这栋房子/这台机器归谁（谁能拆、谁能继承、谁承担维修） | **没有**（只能靠"在谁区里"推断） | `ThingComp` 上存 `ownerHouseholdId` `[未实现]` |
| **经营权** | 谁可以靠这台机器/这个摊位赚钱（谁拿走产出） | **没有**（产出直接落到地图，谁都能拿） | `Enterprise` 对象 + 关联 Building + 户 `[未实现]` |
| **劳动者** | 谁在里面出工、拿工分、拿工资 | **没有工分**（工资只看 `workSettings.EverWork`）`[代码]` | 工分记录 + 户内成员映射 `[未实现]` |

**为什么必须四权分离（判断）**：

- 只有"土地所有权"时，会出现"地是我的、房子不是我的"这种荒唐局面——但恰恰是封建制的真实写照（佃农的房 vs 领主的地），可以做成玩法。
- 只有"建筑所有权"而没有"经营权"，工作台就是公共设施，家庭无法通过经营致富，`[未实现]` 的经济飞轮转不起来。
- 只有"经营权"而没有"劳动者"，会出现"户主经营、外人干活却不分钱"的剥削结构——这正是**阶层系统的天然入口** `[设计]`。

---

## 4. 现状实现细节（代码事实）

### 4.1 户（Household）

- 成员映射：`memberIds`（`thingIDNumber` 列表）`[代码]`。
- 归户规则：同卧室（`OwnedBed.GetRoom()` 相同）或 配偶/父母/子女（`PawnRelationDefOf`）`[代码]` `SameHouseholdCandidate`。
- 新分户给 120 银家底（`startingHouseholdSilver`，一半银一半金）`[代码]`。
- 一户只能有一处住户区：`Zone_Household.CycleHousehold` 指派新户时会清掉旧区 `[代码]`。

### 4.2 土地（Zone_Household）

- `householdId = -1` 表示空置；`AutoAssignHousing` 每 2500 tick 替没房的户认领"离工作台质心最近 + 搬家成本最低"的空置区 `[代码]`。
- 财产口径：`PropertyWealth()` 累加区内所有 `Thing` 的 `MarketValue × stackCount`，**但跳过银币与金币**（避免"越存钱税越高"）`[代码]`。
- 区域只保留可通行格，建筑占地格会被剔除 → 判定"在区内"要用"占格 + 四邻格" `[代码]` + `[日志]` 踩坑 4。

### 4.3 户仓（实物货币）

- `HouseholdTreasury.Sync(zone, ledgerSilver)`：账本 > 实物 → 铸币落地（`SetForbidden(true)` 防搬走）；实物 > 账本 → 收走销毁；差额 < 1 银不动 `[代码]`。
- `WithdrawFromZone`：从区内钱堆取钱进背包（金按 `GoldValue = ThingDefOf.Gold.BaseMarketValue`，兜底 10）`[代码]`。
- `ConsumeFromInventory`：真的销毁背包里的钱 `[代码]`。

### 4.4 账户（Account）

| 账户 | 字段 | 有无实物对应 | 状态 |
|---|---|---|---|
| 户账本 | `Household.silver` + `gold` | 有（户仓，对账周期 1 天） | `[代码]` |
| 市政 | `municipalitySilver` | **无**（纯数字） | `[代码]` |
| 教会 | `clergySilver` | **无**，且无任何出口（只进不出） | `[代码]`+`[未实现]` |
| 待分卖货款 | `pendingSaleProceeds` | 无 | `[代码]` |

### 4.5 流水（Ledger）

| 流水 | 载体 | 容量 | 用途 |
|---|---|---|---|
| 户余额曲线 | `Household.silverHistory` | 30 天 | 面板趋势（当前 UI 未画） |
| 价格历史 | `PriceState.history` | 30 天 | 面板趋势（当前 UI 未画） |
| 商队成交 | `ColonyCaravanTradeComponent.purchases` | 20 条 | 面板 + 日志 |
| 累计卖出/买入 | `ColonyMarketComponent.totalSoldValue/totalBoughtValue` | 永不重置 | 面板汇总 |
| 累计税收/补贴 | `totalTaxCollected` / `totalSubsidyPaid` | 永不重置 | 面板（未显示） |

> **P0 之后的流水（缺陷 D）**：
> 现在有了逐笔账务流水 `ColonyHouseholdComponent.ledgerTxns`（`TxnRecord`：id / tick / 户 / 来源账户 / 目标账户 / 金额 / kind / state），
> 明细保留最近 `HouseholdLedger.MaxRecords = 200` 条；更早的**已结算**流水按「日 + 户 + 类型 + 方向」压进
> `ledgerDailySummaries`（`LedgerDailySummary`，上限 `MaxSummaryBuckets = 1200` 桶）；
> **在途（Pending）与异常（Failed）流水永不清理**。
> 因此现在可以回答「某天某户发了多少工资 / 交了多少税 / 投放了多少福利」；代价是逐笔明细只留 200 条。
> 清理只改变审计记录的存储形式，**绝不改动任何账户余额或在途资金**。
> 状态：`已实现` `已编译`；压缩与读取行为 `未验证`（自检 `d1/d2/d3` 未执行）。

---

## 5. 当前实现 vs 目标模型（差距表）

| 维度 | 现在 | 目标 | 差距 | 代价 |
|---|---|---|---|---|
| 土地归属 | `Zone_Household.householdId` | 同上 + 地租 + 地契转移 | 地租/转移 | 低 |
| 建筑归属 | 无 | `Building` 上一户一 id | 需要 `ThingComp` + 所有"能否拆/用"判定挂 Harmony | 中高 |
| 经营权 | 无 | `Enterprise`（工作台/摊位归户，产出归户） | 全新对象 + 产出归属重定向 | 高 |
| 劳动者 | 无 | 工分记录（按 job 类型累计） | 需要统一的任务记录点 | 中 |
| 私有物资隔离 | 只挡小人取用 `[代码]` → **已改为程序化取货统一过 `OwnershipPolicy`** | 所有取货路径都受所有权约束 | 建筑/经营权仍缺（§7 设计稿） | 中 |
| 户仓一致性 | 每日差额对账 → **已改为事件级账本 + 日对账兜底** | 事件级记账 + 对账兜底 | 已完成主要部分 | 中 |
| 教会账户 | 有字段、无出口 | 教堂建筑 + 牧师 + 慈善支出 | 全新玩法 | 中 |
| 户成员变更 | 只按卧室/亲属，成员死亡自动移除 | 婚嫁、分家、继承、收养 | 需要显式事件 | 中 |

---

## 6. 已发现的所有权漏洞（重要）

以下都是**读代码确认**的事实，不是猜测 `[代码]`：

| 编号 | 漏洞 | 位置 | 后果 |
|---|---|---|---|
| O-1 | 私产拦截只挂在 `ForbidUtility.IsForbidden`，只影响**小人取用** | `Patches/ColonyPatches.cs` | 程序化取货完全绕过 |
| O-2 | 卖盈余按物品定义扫全图取货，不看住户区归属 | `ColonyGoodsCatalog.TakeGoods` + `JobDriver_SellSurplus.TrySell` | **可以把别人家的私产卖掉**（仅口粮/药品/成瘾品因豁免而无所谓，但钢材、布料、成品都会被卖） |
| O-3 | 商队收购同样按物品定义扫全图取货 | `ColonyCaravanTradeComponent.TryFulfil` → `TakeGoods` | 同上，且是**自动成交**，玩家来不及反应 |
| O-4 | 交易台买单直接销毁全图银币，不检查 `Forbidden` 与住户区 | `ColonyTradeDeskComp.TakeSilver` | **可能花掉住户的私房钱**（`SetForbidden(true)` 对 `SplitOff` 无效） |
| O-5 | 采购/卖盈余只看"全殖民地库存"，不分户 | `JobGiver_BuyGoods.TryChooseOrder`、`HouseholdGoodsPolicy.Surplus` | 一户买粮，所有户都受益；一户卖粮，卖掉的是公共库存 → "搭便车"与"被搭便车"同时存在 |

> O-2/O-3/O-4 是**私产系统当前最大的可信度风险**：玩家看到"我的钢材在自家院子里被商队收走了"会立刻失去对产权系统的信任。
> 修复成本：O-2/O-3 低（取货时过滤"不在他人住户区内"）；O-4 中（`TakeSilver` 需要跳过 `IsForbidden` 与住户区）。

### 6.1 P0 修复状态（2027-01-02）

统一入口：`Property/OwnershipPolicy.CanAccess(pawn, thing, AccessKind, out AccessResult)`。
判定顺序：① 个人物品（`ParentHolder` 链）→ ② 家庭私有（`map.zoneManager.ZoneAt(cell)`，O(1)）→ ③ 市场货物（交易台 8 格内，列表缓存 600 tick）→ ④ 领主资产/建筑 → ⑤ 公共物资；口粮/药品/成瘾品豁免。
`pawn == null` 表示"地图外的对手方"（商队 / 外部市场），它没有户，因此只能动公共物资——这是 P0 新增的判定语义。

| 编号 | 漏洞 | 现状 | 证据 |
|---|---|---|---|
| O-1 | 私产拦截只挂 `IsForbidden` | `OwnershipPolicy` 成为唯一入口，`ColonyGoodsCatalog` / `PropertyUtility` / 交易台 / 商队全部改为问它；**个人物品判定已提到 `Map==null` 早退之前**（否则随身物品会被 `not_on_map` 放行） | `已实现` `已编译` `[自检 PASS c1~c4/c6]` |
| O-2 | 卖盈余扫全图取货 | `JobDriver_SellSurplus` 取货前过 `AccessKind.Sell`；外部市场浮存不足则少卖/不卖 | `已实现` `已编译`；运行时 `未验证` |
| O-3 | 商队收购扫全图取货 | `ColonyCaravanTradeComponent.TryFulfil` 取货前过 `AccessKind.Trade` | `已实现` `已编译`；运行时 `未验证` |
| O-4 | 交易台买单销毁全图银币 | 交易台买单只动**公共银币/外部市场浮存**，不动住户区私房钱（`OwnershipPolicy` + 浮存模型） | `已实现` `已编译`；运行时 `未验证` |
| O-5 | 采购/卖盈余不分户 | **未修**（属于"家庭级采购配额"，是 P1 议题，本轮不新增玩法） | `未实现` |
| 新增 | 小人死亡/离图后账本与实物双计 | `RollbackCash` 收不回来的部分记 `kind=cash_leak` 扣账本 | `已实现` `已编译`；运行时 `未验证` |

---

## 7. 目标数据模型（设计稿）

```mermaid
classDiagram
    class Household {
        int id
        string name
        List~int~ memberIds
        string tenureDefName
        float silver
        int gold
        float debt
        int homeZoneId
        float propertyWealth
        int housingTier
    }
    class Zone_Household {
        int householdId
        float PropertyWealth()
    }
    class Enterprise {
        int id
        int householdId
        List~int~ buildingIds
        string kind
        float revenueToday
        float wagePaidToday
        float profitToday
    }
    class WorkRecord {
        int householdId
        int pawnId
        string jobDefName
        float points
        int day
    }
    class OwnershipComp {
        int ownerHouseholdId
        int enterpriseId
    }
    Household "1" --> "0..1" Zone_Household
    Household "1" --> "0..*" Enterprise
    Enterprise "1" --> "1..*" OwnershipComp
    Household "1" --> "0..*" WorkRecord
```

设计要点 `[设计]`：

1. `Enterprise` 不新建 `Thing`，而是**引用已有建筑**（`buildingIds`），避免和原版 `Building` 生命周期打架。
2. `WorkRecord` 是**按天聚合**的（不是逐 job），否则存档体积与 tick 开销不可控。
3. `OwnershipComp` 用 `ThingComp` + `PostExposeData` 存，保证建筑被拆/搬家时能跟着走。
4. 所有权的**唯一真相来源**仍是 `Household`，其它都是索引；`Zone_Household` 与 `OwnershipComp` 不一致时以户为准并自动修复（沿用 `AutoAssignHousing` 的"失效即解绑"策略 `[代码]`）。

---

## 8. 引擎约束

| 约束 | 说明 | 影响 |
|---|---|---|
| `Zone` 不保留建筑占地格 | 区域只保留可通行格 | 任何"按格索引所有权"的方案都会漏 |
| `Thing` 没有 `owner` 字段 | 只有 `Faction` 与 `CompAssignableToPawn`（床/工位） | 建筑所有权必须自建 `ThingComp` |
| `CompAssignableToPawn` 只解决"谁用" | 不解决"归谁" | 床归户只能靠"在谁的区里" |
| `TakeGoods`/`TakeSilver` 是直接 `SplitOff` | 不经过 `IsForbidden` | 权限判定必须写在取货函数内部 |
| 孤岛效应 | 地图迁移（`Map` 重建）时自建索引会失效 | 所有引用用 id 不用对象引用（现状已如此 `[代码]`） |
