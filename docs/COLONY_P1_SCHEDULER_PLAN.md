# Colony P1 设计任务：家庭经济任务调度器（HouseholdTaskScheduler）

- 文档类型：**设计任务书（本轮不编程）**
- 最后更新：2027-01-02
- 前置文档：`COLONY_NIGHTLY_AUDIT_REPORT.md`（P0 现状）、`COLONY_AI_SCHEDULING_MODEL.md`（总体 AI 边界）、`COLONY_ECONOMY_FLOW_MODEL.md`（资金模型）
- 硬约束：**不重写 Pawn 的整体 ThinkTree，不接管生存/工作/战斗 AI**。调度器只管理**经济行为**（缴税、采购、卖盈余、跑腿收付款）。

---

## 0. P0 前置条件（准入门槛，未满足不得开工）

P1 的调度器是"往已有 AI 里插一个仲裁层"，一旦底下的钱算错，调度器会把错误放大（派更多小人去跑错账）。
因此开工前必须逐条勾选：

| 编号 | 门禁 | 通过标准 | 当前状态 |
|---|---|---|---|
| G1 | 账本恒等式 | 实机连续 3 日满足 `户账本 = 户仓实物 + 在途 + 未落地找零` | **未满足**（P0 未跑实机） |
| G2 | 账本幂等 | 自检 `a3/a4/a5/a6` 全 PASS | 代码已写，**未执行** |
| G3 | 在途守恒 | 自检 `b2/b3` + 实机「征召/死亡/拆台/读档」四场景资金去向明确 | 代码已写，**未执行** |
| G4 | 外部资金池唯一 | 交易台与家庭买卖共用 `externalMarketSilver`，实机无"凭空铸币"日志 | 代码已写，**未验证** |
| G5 | 资金来源唯一 | 工资只有 `dailyWagePerWorker`（市政出）；福利/领主投放/初始资本均计入统计 | 代码已写，自检 `d4~d6` **未执行** |
| G6 | 产权 | 自检 `c1~c6` 全 PASS；A 家货不会被 B 家/商队/交易台动 | 代码已写，**未执行** |
| G7 | 旧存档 | `新移民1.rws` 加载无异常，三组新字段正常反序列化 | **未验证** |
| G8 | 长期 | 30 日 M0 与净投放对得上（允许标注已知通胀源） | **未开始** |

> 只要 G1~G7 有一条未满足，P1 只能写**离线原型与测试**，不得进入 `main` 分支。

---

## 1. 设计目标与非目标

### 目标
1. **每户每天有一份可审计的经济任务清单**，而不是"每个小人各自抢着找工作"。
2. 任务有**生命周期**与**租约（Lease）**，中断/死亡/读档后能恢复或干净回滚。
3. 每户有**每日预算**（`HouseholdBudget`），买不起就不派活，避免"跑到交易台才发现没钱"。
4. 提供**统计面板**：今天每户派了几个活、成了几个、花了多少、卡在哪。

### 非目标（明确不做）
- 不替换 `ThinkTree_Humanlike`，不接管 `Need_Food` / `Need_Rest` / 战斗 / 征召。
- 不实现工分制、家庭经营权、阶层、法律、王朝、军事（P2+ 议题）。
- 不改 `Pawn_WorkSettings` 优先级表 UI。
- 不做"每 tick 全图重算"的调度。

---

## 2. 组件划分

```mermaid
flowchart TD
    GC["ColonyHouseholdSchedulerComponent<br/>(GameComponent, ExposeData)"] --> Q["每户任务队列<br/>List~HouseholdTask~"]
    GC --> B["HouseholdBudget<br/>(每日预算快照)"]
    GC --> L["Lease 登记表<br/>Dictionary~string,Lease~"]
    JG["JobGiver_*<br/>(原版插槽, 现有)"]. -->|"TryGiveJob 时先要租约"| GC
    GC -->|"租约内容"| JD["JobDriver_*<br/>(现有跑腿任务)"]
    JD -->|"完成/中断"| LED["HouseholdLedger<br/>(在途资金/账本)"]
    GC --> UI["面板 MainTabWindow_ColonyScheduler"]
    JD -->|"结果回报"| GC
```

| 组件 | 职责 | 明确边界 |
|---|---|---|
| `ColonyHouseholdSchedulerComponent` | 每户任务队列、每天生成任务、优先级排序、配额控制、存档 | 不碰钱、不碰产权，只发"租约" |
| `HouseholdBudget` | 每户当天可用额度（账本余额 − 预留 − 在途）、税费/采购/存款分配 | 只读账本，不改账本 |
| `Lease` | 一次经济任务的独占凭证：`txnId` / `householdId` / `pawnId` / `kind` / `expireTick` / `state` | 与 `InTransitFund.txnId` 一一对应 |
| `HouseholdTask` | 队列元素：`kind` / 参数（物品/数量/金额）/ 优先级 / 状态 | 不直接执行，只被 JobGiver 消费 |

---

## 3. 任务生命周期

```
          ┌─────────┐  领到租约   ┌─────────┐  到达并结算  ┌───────────┐
  生成 ──► │ Queued  │ ─────────► │ Leased  │ ───────────► │ Completed │
 (每日)    └─────────┘             └────┬────┘              └───────────┘
                                        │ 中断/死亡/超时/拆台/读档
                                        ▼
                                  ┌───────────┐  幂等回收  ┌──────────┐
                                  │ Interrupted│ ────────► │ RolledBack│
                                  └───────────┘            └───────────┘
                                                               │ 当天可重排
                                                               ▼
                                                          ┌─────────┐
                                                          │ Queued  │（同一天最多重排 N 次）
                                                          └─────────┘
```

规则：
1. **一个任务同一时刻只能有一个租约**（`Lease.state` 决定，不靠 bool 默认值）。
2. 租约带 `expireTick`（默认 6000 tick = 0.1 天），到期未完成 → 视为 `Interrupted`。
3. `RolledBack` 只调 `HouseholdLedger.RollbackCash(txnId)`（**已幂等**），绝不二次退款。
4. 任务的 `txnId` 与在途资金登记一致：`Lease.txnId == InTransitFund.txnId`，因此"任务状态"与"资金状态"永远可对账。
5. `Completed` 才允许写 `h.incomeToday / expenseToday`，并且必须由账本流水的 `kind` 推导，禁止再手写。

---

## 4. 任务中断与恢复

| 场景 | 触发点 | 处理 |
|---|---|---|
| 被征召 / 倒地 | `ReconcileStale()`（现有，每小时） | 租约 → `Interrupted`，回滚在途，任务回队 |
| 死亡 / 离图 | 同上（`FindPawnAnywhere == null`） | 同上 + `cash_leak` 扣账（P0 已实现） |
| 交易台被拆 | `Despawn` 时广播（新增 hook） | 该台相关租约全部 `Interrupted`，货归位 |
| 玩家取消 | `JobDriver` 末段 finish action | 同"征召" |
| 存档/读档 | `LoadedGame → ReconcileOnLoad()` | 未完成租约一律 `Interrupted` 并回滚（**不猜测进度**） |
| 游戏暂停/慢速 | 无 | 不处理（不占用 tick） |

原则：**宁可重跑，不可重复付钱**。读档后不试图"接着上次的进度"，而是全部回滚 + 重新排队（因为无法证明已经付过款）。

---

## 5. 每户每日配额

| 配额 | 默认 | 说明 |
|---|---|---|
| 每户每日经济任务上限 | 3 | 超过则当天不再派活（防止一户吃满所有劳动力） |
| 每户每日税费任务 | 1 | 交税一天一次，`taxDue` 累积到次日 |
| 每户每日采购任务 | 1 | 与 `HouseholdGoodsPolicy` 的缺料判定挂钩 |
| 每户每日卖货任务 | 1 | 与 `Surplus` 阈值挂钩 |
| 每户每日重排次数 | 2 | 同一任务当天最多重试 2 次，避免死循环 |
| 全局并发经济任务 | 户数 × 1 | 避免全员去跑腿没人干活 |

配额随存档保存（`ExposeData`），每日结算时重置；**不按 tick 重算**。

---

## 6. 任务优先级

```
破产保护（欠债即将触发 debuff）  >  缴税（避免 daysUnpaid++）
  >  采购口粮/药品（保命）        >  卖盈余（回血）
  >  采购原料（生产）            >  改善型消费（体面开销）
```

同类任务内部按"收益/距离"排序：`score = 预期金额 / (路程 + 固定开销)`，路程用 `PathFinder` 的估算距离而非真实寻路（避免昂贵）。

**让路规则**（与需求层的关系，绝不抢生存行为）：
- `pawn.Drafted` / `DangerRating != None` / `Need_Food < 0.3` / `Need_Rest < 0.2` → 调度器**主动跳过**该小人，任务保留在队列。
- 经济任务一律用 `JobTag` + 低优先级入队，**不覆盖**原版更高优先级的 Job。

---

## 7. 执行者选择

| 规则 | 说明 |
|---|---|
| 只在本户成员里选 | 户是经济单位；跨户借人留到"雇佣劳动"（P3） |
| 排除不可用 | 死亡/倒地/被征召/精神崩溃/在途已有租约 |
| 排序键 | ① 距离任务点最近 ② 当前没有经济任务 ③ 技能匹配（社交→交易台） |
| 失败降级 | 无人可用 → 任务保持 `Queued`，当天结算时记一条 `no_worker` 统计（不刷日志） |

---

## 8. 需求让路机制（与生存 AI 的契约）

1. 调度器**只写任务队列**，不写 `pawn.jobs`；真正的 `TryGiveJob` 仍在现有 `JobGiver_*` 插槽里。
2. 每个 `JobGiver` 进入时先做三件事：`Drafted?` → `DangerRating?` → `Need 是否过低?`，任一命中直接 `return null`（现状已如此，保持）。
3. 经济任务的 `Job` 必须带 `expiryInterval` 或可控中断点，确保小人饿了能立刻去做饭。
4. 禁止在 `JobDriver` 里 `pawn.jobs.StartJob(..., forceRestart:true)` 抢任务。

---

## 9. 统计面板

`MainTabWindow_ColonyScheduler`（新页签，或并入现有市场面板）：

| 区块 | 内容 |
|---|---|
| 今日概览 | 各户：派活数 / 完成 / 中断 / 重排 / 花费 |
| 队列 | 每户当前队列（kind、优先级、等待时长） |
| 租约 | 在途租约（pawn、txnId、金额、已持有 tick） |
| 预算 | 每户 `HouseholdBudget`（可用 / 预留 / 在途 / 今日已花） |
| 异常 | 卡住 > 0.2 天的任务、`cash_leak` 次数、`insufficient_pool` 次数 |

数据来源一律是**账本与租约**，面板不自己算账（避免出现第三套口径）。

---

## 10. 存档兼容

| 字段 | 类型 | 默认 | 旧存档 |
|---|---|---|---|
| `colony_scheduler_tasks` | `List<HouseholdTask>` | 空 | 空 → 首日重新生成 |
| `colony_scheduler_leases` | `Dictionary<string,Lease>`（或 List） | 空 | 空 → 无可回滚 |
| `colony_scheduler_dailyQuota` | `Dictionary<int,int>` | 空 | 空 → 按默认配额 |
| `colony_scheduler_stats` | 每日聚合 | 空 | 空 |

规则：**所有新增字段必须有默认值**；读档后 `LoadedGame` 里做一次 `ReconcileAll()`（清空 `Leased` 状态、回滚在途）。
版本迁移：`colony_scheduler_version` 字段，便于以后改结构时按版本转换。

---

## 11. 性能控制

| 措施 | 目标 |
|---|---|
| 每日生成任务一次（`SettleDay` 后），**不在 tick 里扫描** | O(户数) |
| 队列用 `List` + 每户一个游标，不做全表排序 | 避免 GC |
| 距离用平方距离 + 缓存工作台质心（现有 `PropertyUtility` 缓存思路） | 避免 `PathFinder` |
| 租约检查复用现有每小时 `ReconcileStale()` | 0 新增 tick 开销 |
| 面板数据按需生成，不常驻缓存 | 无 tick 开销 |
| 所有日志走 `[ColonyTxn]` / `[ColonySched]` 且默认仅在异常时打印 | 不刷日志 |

预算：**调度器每 2500 tick 的总开销 < 1 ms**（需在实机用 `Log.Message` 打耗时验证）。

---

## 12. 测试方案

| 层级 | 用例 | 通过标准 |
|---|---|---|
| 单元（自检，沿用 `ColonySelfTest` 机制） | 队列生成 / 配额上限 / 优先级排序 / 租约过期 / 重复回滚 | `[ColonyTest] fail=0` |
| 集成 | 派活 → 取现 → 付款 → 完成：账本与实物一致 | 恒等式成立 |
| 中断 | 征召/倒地/死亡/拆台/读档 五场景 | 资金去向唯一，`cash_leak` 有账 |
| 让路 | 让小人饿到 0.3 以下 | 立刻放弃经济任务去吃饭，事后任务回队 |
| 配额 | 配额设 1 | 每户每天最多 1 次 |
| 长期 | 30 游戏日 | 每户每日完成率、`no_worker` 次数、M0 曲线可解释 |

实机验证必须抓到对应 `[ColonySched]` / `[ColonyTxn]` 日志；**编译通过不算通过**（P0 教训）。

---

## 13. 交付物与顺序（建议）

1. `HouseholdBudget` + `Lease` + `HouseholdTask` 数据结构（纯数据，可先做单元测试）。
2. `ColonyHouseholdSchedulerComponent`（生成 + 配额 + 存档）。
3. 三个现有 `JobGiver_*` 改为"先要租约"，`JobDriver_*` 完成后回报（不改 Job 内容）。
4. 中断/读档对接（复用 P0 的 `ReconcileStale` / `ReconcileOnLoad`）。
5. 面板。
6. 测试 + 30 日验证。

---

## 14. 与 P0 的接口清单（实现时必须复用，不得另立口径）

| 接口 | 位置 | 用途 |
|---|---|---|
| `HouseholdLedger.WithdrawForCarry` | `Economy/HouseholdLedger.cs` | 取现登记在途（返回 `txnId` → 即 `Lease.txnId`） |
| `HouseholdLedger.SettleCashPayment` | 同上 | 付款结算（销毁实物 + 扣实付） |
| `HouseholdLedger.RollbackCash` | 同上 | 中断回滚（幂等，含 `cash_leak`） |
| `HouseholdLedger.SumInTransit` | 同上 | 预算计算（在途不能当可用） |
| `OwnershipPolicy.CanAccess` | `Property/OwnershipPolicy.cs` | 派活前先判断目标货是否可动 |
| `ColonyMarketComponent.ExternalMarketSilver` | `Market/ColonyMarketComponent.cs` | 卖货前判断对手方有没有钱 |
| `ColonyHouseholdComponent.ApplyTaxMultiplier` | `Economy/ColonyHouseholdComponent.cs` | 税费任务金额口径 |
