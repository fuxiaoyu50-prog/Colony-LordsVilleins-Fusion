# Colony AI 调度模型（原版生存 AI × 家庭经济行为）

**文档状态：设计稿 + P0 后的实现边界（未实现部分仍标注）**
**最后更新：2027-01-02（P0 第二轮，对应提交 `52a95b4`；本文仍是 P1 设计稿，代码未动）**

> 证据标记：`[代码]` / `[日志]` / `[设计]` / `[未实现]` / `[未验证]`。
> 本文的核心主张：**不替换原版生存 AI**，只在它之上加一层"经济任务仲裁"。

---

## 1. 原版 AI 的三层结构（事实）

| 层 | 机制 | Colony 是否使用 |
|---|---|---|
| 需求层 | `Need_Food` / `Need_Rest` / 心情 → `ThinkNode_ConditionalNeed` 等 | **完全交还原版** `[代码]` |
| 工作层 | `WorkGiver` + 工作优先级表（`Pawn_WorkSettings`） | 交还原版；`CountWorkers` 只读 `workSettings.EverWork` 判断"是否有工可做" `[代码]` |
| 战斗层 | `Drafted` / `Lord` / 征召 | 交还原版；自定义 JobGiver 遇到 `Drafted` 或 `DangerRating != None` 直接返回 null `[代码]` |

Colony 只占用了一个**新插槽**：ThinkTree 的 `Humanlike_PostDuty` 锚点 `[代码]`。

---

## 2. 自定义行为的接入点（现状）

```mermaid
flowchart TD
    R["ThinkTreeDef[Humanlike].thinkRoot"] --> A["精神状态 / 排队任务 / 征召 / Lord"]
    A --> B["锚点 li[insertTag=Humanlike_PostDuty]"]
    B --> C["ThinkNode_ConditionalColonist"]
    C --> D1["JobGiver_PayTaxes"]
    C --> D2["JobGiver_BuyGoods"]
    C --> D3["JobGiver_SellSurplus"]
    C --> D4["JobGiver_MoveToHome"]
    B --> E["原版：工作 WorkGiver"]
    E --> F["原版：需求（吃饭/睡觉）"]
    D1 --> G["JobDriver_PayTaxes"]
    D2 --> H["JobDriver_BuyGoods"]
    D3 --> I["JobDriver_SellSurplus"]
    D4 --> J["JobDriver_MoveBed"]
    K["ColonyCaravanTradeComponent<br/>（组件 tick，不需要小人）"] -.->|"直接成交"| L["户账本"]
```

### ASCII 简图

```
            Humanlike ThinkTree
                    │
    ┌───────────────┼────────────────────────────┐
    │               │                            │
 精神状态        经济插槽                    原版工作/需求
 排队任务    (PostDuty Append)              (WorkGiver / Need)
 征召/Lord         │                            │
              ┌─────┴─────┐                      │
              │ 4 个 Giver │              吃饭/睡觉/救火
              └─────┬─────┘
     ┌───────┬──────┴──────┬────────┐
  缴税Job  采购Job      卖货Job   搬家Job
     │       │             │         │
     └───────┴─────────────┴─────────┘
              全部让路给：需求 < 0.3~0.35 / 危险 / 征召 / 精神崩溃
```

**注意一个措辞更正**：自定义行为是 **4 个 JobGiver** + **1 个组件驱动的自动成交**，不是 5 个 JobGiver。
商队收购（`Trade/ColonyCaravanTradeComponent.cs`）每 2500 tick 扫图，不经任何 pawn，`[代码]` 确认。

---

## 3. 现状参数表（全部硬编码在 C# 里）

| 行为 | JobGiver | 需求阈值 | 冷却（tick） | 其它门槛 | 代码 |
|---|---|---|---|---|---|
| 缴税 | `JobGiver_PayTaxes` | 0.3 | 1250 | `taxDue > 0.5` | `Economy/JobGiver_PayTaxes.cs` |
| 采购 | `JobGiver_BuyGoods` | 0.35 | 5000 | 钱袋 ≥ 20、无欠税、因子 ≤ 1.6、只花家底 60%、单笔 ≤ 25 | `Economy/JobGiver_BuyGoods.cs` |
| 卖盈余 | `JobGiver_SellSurplus` | 0.35 | 7500 | 无欠税、因子 ≥ 0.95、富余 ≥ 5 件、单笔 ≤ 40 | `Economy/JobGiver_SellSurplus.cs` |
| 搬家 | `JobGiver_MoveToHome` | 无 | 10000 | 有住户区但床不在区内 | `Property/BedRelocation.cs` |
| 商队收购 | 组件 | 无 | 每 2500 tick 扫一次，每商人每天最多一单 | 富余 ≥ 5、保留 40%、单量 ≤ 75 | `Trade/ColonyCaravanTradeComponent.cs` |

共同前置条件（4 个 JobGiver 都写了一遍）`[代码]`：
`Spawned` / 非死亡 / 非倒地 / `IsColonistPlayerControlled` / 非 `Drafted` / 非 `InMentalState` / `DangerRating == None`。

JobDriver 侧的执行节奏 `[代码]`：取现钱停顿 60 tick、台前成交停顿 120 tick、搬家打包 120 tick、到达判定半径 4 格。

---

## 4. 现状的仲裁机制（隐式，三套）

1. **需求让路**：需求 < 阈值就不出 Job —— 保证不抢吃饭睡觉。
2. **户级冷却**：`nextPayAttemptTick` / `nextBuyAttemptTick` / `nextSellAttemptTick` / `nextMoveAttemptTick` 存在 `Household` 上 `[代码]`。冷却记在**户**而不是人上，因此同一类任务在冷却期内每户只能发一次。
   > 注意：《开发日志.md》里"每户限一人"是**近似说法**，代码里没有"每户并发计数"这种东西。实际行为是：`taxDue > 0.5` 会阻塞采购与卖盈余（`[代码]`），所以"税 + 买/卖"不会并行；但**搬家不受欠税门槛约束**，可能与其它经济任务同时进行。
3. **门槛互斥**：有欠税时采购/卖盈余直接返回 null `[代码]` —— 事实上的优先级 = 税 > 买/卖。

这三套能用，但**不可观测、不可调参、不可扩展**。

---

## 5. 现状存在的问题

| 编号 | 问题 | 证据 | 后果 |
|---|---|---|---|
| S-1 | 阈值全部硬编码 | `const float MinNeedLevel` 等 `[代码]` | 玩家无法调"居民多勤快" |
| S-2 | 优先级是隐式的 | 靠 `taxDue > 0.5` 互斥 `[代码]` | 加第 5 个经济行为就要再写一遍互斥 |
| S-3 | 没有配额 | 只有冷却 | 一天内某户可以反复跑腿，另一户永远不动 |
| S-4 | 没有完成率统计 | 无 | 无法回答"经济行为有没有饿死"（Issue #2 的核心问题） |
| S-5 | 就业者选择是"谁先想谁去" | JobGiver 由每个 pawn 各自调用 `[代码]` | 可能派最远/最弱的人去；同户两人可能各领一单 |
| S-6 | 中断后状态泄漏 | `JobDriver_BuyGoods.TryWithdraw` 已从账本扣钱、钱在背包；若中途被打断，背包钱留在小人身上，而账本已减 → 次日 `Sync` 补铸 `[代码]`、`[未验证]` | 隐形印钞（见经济流 R2/R3） |
| S-7 | 每次 Think 都跑全量计算 | `TryChooseOrder` 遍历 `ColonyGoodsCatalog.Candidates()`（全 ThingDef 筛后全表扫）`[代码]` | 物品多的 Mod 环境 CPU 偏高（已用 250 tick 食物缓存缓解） |
| S-8 | 玩家不能干预 | 无 UI | 玩家无法说"这户今天别去买东西" |

---

## 6. 家庭级任务调度器（设计）

### 6.1 目标与非目标

**要做 `[设计]`**：
1. 所有经济行为统一向调度器**申请**，由调度器决定"这户现在该做哪件、派谁去、配额还剩多少"。
2. 配额、优先级、冷却**集中在一处**，可 XML 调参。
3. 统计发出/完成/失败/超时，量化"饿死"。
4. 中断与恢复规范化，消除 S-6。

**不做**：
- 不替换原版 `WorkGiver`/需求/战斗。
- 不接管 `Pawn.jobs` 的排队（`queuedJobs`）——只在 `TryGiveJob` 里返回 `null` 或一个 Job。
- 不做全局最优调度（NP 难），只做"户内简单优先级 + 配额"。

### 6.2 结构

```mermaid
classDiagram
    class HouseholdTaskScheduler {
        Dictionary~int,HouseholdBudget~ budgets
        int lastResetDay
        Request(pawn, taskKind) Lease
        OnJobEnded(householdId, taskKind, result)
        ResetDaily()
    }
    class HouseholdBudget {
        int householdId
        int issuedToday
        float pointsToday
        int lastIssueTick
        Dictionary~string,int~ failCount
    }
    class Lease {
        bool granted
        string reason
        int taskKind
        int priority
    }
    class Household {
        int id
        int nextPayAttemptTick
        string pendingBuyDefName
        int pendingBuyCount
    }
    HouseholdTaskScheduler --> HouseholdBudget
    HouseholdTaskScheduler --> Household
```

### 6.3 决策流程

```mermaid
flowchart TD
    A["pawn 的 Think 到达经济插槽"] --> B{"硬前置：<br/>危险/征召/崩溃/需求<阈值"}
    B -->|"否"| Z["返回 null（让路）"]
    B -->|"是"| C["取本户 budget"]
    C --> D{"今日配额用完？"}
    D -->|"是"| Z
    D -->|"否"| E["按优先级排序候选任务：<br/>1 缴税 2 采购(缺粮) 3 卖盈余 4 搬家 5 采购(缺料)"]
    E --> F{"任务前置条件满足？"}
    F -->|"否"| G["下一个候选"]
    G --> F
    F -->|"是"| H["选执行者：本户内距离最近 + 相关技能最高 + 当前无经济任务"]
    H --> I{"是不是被选中的那个人？"}
    I -->|"否"| Z
    I -->|"是"| J["发放 Lease：budget.issuedToday++，写 lastIssueTick"]
    J --> K["返回 Job，并把任务状态写入 Household.pending*"]
    K --> L["JobDriver 结束时回调 OnJobEnded(完成/失败/中断)"]
    L --> M["扣/返配额，记录统计"]
```

### 6.4 ASCII 简图

```
 Think 到达经济插槽
        │
   ┌────▼─────┐ 否
   │ 硬前置？  ├──────────────► 返回 null（让路给原版）
   └────┬─────┘
        │ 是
   ┌────▼─────┐ 用完
   │ 今日配额 ├──────────────► 返回 null
   └────┬─────┘
        │ 有余
   ┌────▼──────────────┐
   │ 候选任务按优先级排序 │
   │ 税 > 粮 > 卖 > 搬家  │
   └────┬──────────────┘
        │ 第一个满足条件的
   ┌────▼────────────┐
   │ 户内选执行者(谁近谁去)│──否──► 返回 null（等那个人）
   └────┬────────────┘
        │ 是我
   ┌────▼────────────┐
   │ 发 Lease → 返回 Job │
   └────┬────────────┘
        │
   Driver 结束回调：完成 / 失败 / 中断 → 记统计、返配额
```

### 6.5 优先级与配额（首版建议 `[设计]`）

| 优先级 | 任务 | 触发 | 单户日配额 | 冷却 |
|---|---|---|---|---|
| 1 | 缴税 | `taxDue > 0.5` | 2 | 1250 |
| 2 | 采购（口粮） | `ReserveRatio < 1` | 2 | 5000 |
| 3 | 卖盈余 | 缺钱或严重富余 | 2 | 7500 |
| 4 | 搬家 | 有区无床 | 1 | 10000 |
| 5 | 采购（木料/药品） | 低于储备线 | 1 | 8000 |

- 单户每日经济任务总配额：4 次（可 XML 调）。
- 全局每 tick 经济 Job 发放上限：例如 2 个（防止全殖民地同时跑去交易台、家里没人干活）。
- 配额在每日结算（`SettleDay`）时重置，与现有 `lastSettledDay` 对齐。

### 6.6 中断与恢复

| 场景 | 现状 | 调度器方案 |
|---|---|---|
| 玩家征召正在去交税的人 | `finishAction` 仍会跑，但 `ArriveRadius` 校验挡住误扣 `[代码]` | 保留现有校验；`Lease` 记为"中断"，配额退还 |
| 采购途中被打断（已取现钱） | 背包钱留在小人身上，账本已扣 → 次日补铸（S-6） | `JobDriver.Cleanup` 里把 `carried` 退回账本，或写入 `Household.carriedOnTheWay` |
| 目标交易台被拆 | `TryFindDeskSpot` 下次会重找 `[代码]` | 视为失败，返配额 |
| 户主死亡 | `EnsureHouseholds` 每日清理成员 `[代码]` | 户消失则清空其 budget |
| 存档中途退出 | `pendingBuyDefName` 会存盘 `[代码]` | `Lease` 状态也要 `ExposeData`，加载时按"过期为失败"处理 |

### 6.7 完成率统计（可观测）

```mermaid
flowchart LR
    A["发出 Lease"] --> B{"Driver 结束"}
    B -->|"完成"| C["completed++"]
    B -->|"前置不满足/目标消失"| D["failed++"]
    B -->|"被中断"| E["interrupted++"]
    B -->|"超过 N tick 未结束"| F["expired++"]
    C --> G["完成率 = completed / issued"]
    D --> G
    E --> G
    F --> G
```

| 指标 | 定义 | 健康值 | 说明 |
|---|---|---|---|
| 完成率（按任务类型） | `completed / issued` | 税 > 0.8；买/卖 > 0.5 | 低于阈值说明前置条件太严或路径不通 |
| 饿死率 | 某户连续 N 天 `issued == 0` 且有需求 | 0 | 这就是 Issue #2 要回答的"经济行为有没有饿死" |
| 配额用尽率 | `issued / quota` | 0.2~0.8 | 接近 1 说明配额太松或需求过高 |
| 平均往返 tick | Driver 起止差 | 无硬标准，用于发现"交易台太远" | 交易台选址的量化依据 |
| 中断率 | `interrupted / issued` | < 0.2 | 过高说明经济行为总在危险/征召期发起 |
| 原版需求达成率 | 吃饭/睡觉的平均等待时长 | 与未装本模组时对比不应显著变差 | **这是"不抢原版需求"的唯一硬指标** |

### 6.8 验收方式

| 验收项 | 方法 | 通过标准 |
|---|---|---|
| 不饿死经济 | 跑 20 游戏日，统计每户 `issued` | 每户每天至少 1 次经济任务或"无需求" `[未验证]` |
| 不挤需求 | 同一存档对比开/关本模组的小人平均饥饿时长 | 差异 < 10% `[未验证]` |
| 优先级生效 | 构造"既欠税又缺粮"的户 | 先交税（日志顺序）`[未验证]` |
| 中断可恢复 | 缴税途中征召，再放开 | 次日账本与户仓无差额 `[未实现]` |
| 配额生效 | 把配额设为 1，观察日志 | 每户每天最多 1 次 `[未实现]` |
| 统计可读 | 面板显示完成率/饥饿率 | 有数字且与日志一致 `[未实现]` |

---

## 7. 引擎约束与代价评估

| 方案 | 做法 | 代价 | 判断 |
|---|---|---|---|
| A. 主推：调度器 + 保留 JobGiver 插槽 | JobGiver 里先问调度器要 `Lease` | **中**（纯 C#，无 XML 结构改动） | **推荐** |
| B. 改成 WorkGiver + 工作类型 | 建 `WorkTypeDef` / `WorkGiverDef`，玩家在优先级表里调 | 中，但玩家需要理解"经济工作是工作" | 可选，作为 A 的 UI 层补充 |
| C. 用 `ThinkNode_ChancePerHour` 代替手写冷却 | 减少 C# 代码 | 低 | 可局部采用，但不好统计 |
| D. 完全接管 Pawn 工作分配 | 重写 `Pawn_JobTracker` 决策 | **极高**，与 UI 深度耦合 | **不做** |
| E. 给每个居民一个常驻行为树 | 自建 `ThinkTree` | 高，且与存档兼容性差 | **不做** |

其它约束：

- `JobGiver` 每次 Think 会被所有符合条件的小人各调用一次，**必须保持廉价**：不要在 `TryGiveJob` 里做全图遍历（现状已用 250 tick 缓存缓解 `[代码]`）。
- `JobDriver` 的 `AddFinishAction` 在**打断时也会执行**，因此所有"扣钱/扣货"动作必须自带"是否真的到达"校验（现状已如此 `[代码]`）。
- `Cleanup` 是唯一可靠的中断出口，S-6 的修复必须放在这里。
- 调度器状态要 `ExposeData`，否则读档后配额/冷却会重置导致刷任务。

---

## 8. P0 修复对调度模型的影响（2027-01-02）

P0 **没有**改动 ThinkTree、JobGiver 结构或工作优先级，因此本文的架构结论全部有效。
改动只发生在"钱怎么走"这一层，对调度器设计有三条硬约束：

| 约束 | 原因（P0 之后的事实） | 对 P1 的影响 |
|---|---|---|
| 经济任务必须"先登记在途、再出门" | 取现**不动账本**，只在 `inTransitFunds` 登记（`HouseholdLedger.WithdrawForCarry`） | 调度器发 `Lease` 时要带上 `txnId`，中断后由 `RollbackCash` 幂等回收 |
| 中断/死亡必须能在没有 JobDriver 回调时兜底 | `JobDriver.Cleanup` 非虚，只能靠末段 `AddFinishAction` + 每小时 `ReconcileStale()` + 读档 `ReconcileOnLoad()` | 调度器的"任务生命周期"必须以**账本状态**（Pending/Committed/RolledBack）为准，而不是内存 bool |
| 外部资金有限，任务可能"白跑" | 外部市场浮存 / 商队钱包不足时卖不出去（`insufficient_pool` / `insufficient_funds`） | 派活前应先问一次"对手方有没有钱"，避免小人跑一趟空手而归 |

自检入口（`-colonyselftest`）里已预留 `b1_withdraw_carry` 为 SKIP——它需要"真实小人 + 真实住户区"，
正是调度器上线后应该由 P1 测试补上的第一项。

P1 的完整设计见 `COLONY_P1_SCHEDULER_PLAN.md`（含前置条件与验收标准）。
