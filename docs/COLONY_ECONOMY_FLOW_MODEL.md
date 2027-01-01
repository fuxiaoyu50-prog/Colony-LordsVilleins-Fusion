# Colony 经济流模型（资金来源、去向、通胀监控）

**文档状态：反映 P0 修复后的实际代码（含未验证项）**
**最后更新：2027-01-02（P0 修复第二轮）**
**对应代码提交：`52a95b4`（分支 `fix/p0-economy-integrity`）**

> 证据标记：`已实现` 代码已写入 / `已编译` 0 错误 0 警告 / `未验证` 无运行时证据 / `未实现` / `设计`。
> 本轮的硬约束：**只修「钱从哪来、到哪去、会不会重复」**，没有新增玩法，也没有提高任何价格参数。

---

## 1. 钱一共有几个副本

| 副本 | 载体 | 是否实物 | 一致性 | 状态 |
|---|---|---|---|---|
| 户账本 | `Household.silver` + `Household.gold`（枚） | 否 | 每日 `SyncTreasury` 与户仓对账 | `已实现` |
| 户仓实物 | 住户区格子上真实的 `Silver` / `Gold` | 是 | 同上 | `已实现` |
| 在途资金 | `ColonyHouseholdComponent.inTransitFunds`（`InTransitFund`） | 否（钱在小人背包里） | 取现登记 / 付款或回滚注销 | `已实现` |
| 地图散钱 | 公共仓、商队随身钱、掉落钱 | 是 | 无对账（原版行为，保留） | `已实现` |
| 市政账户 | `municipalitySilver` | 否 | 无实物对应，只有账本流水 | `已实现` |
| 教会账户 | `clergySilver` | 否 | 无实物、**无出口**（P1 议题） | `已实现` + `未实现`（出口） |
| **外部市场浮存** | `ColonyMarketComponent.externalMarketSilver` | 否 | **全殖民地唯一对外资金池**，随存档 | `已实现` |
| 商队钱包 | `ColonyCaravanTradeComponent` 的 `CaravanFund.balance` | 否 | 来访商人随身资金，付完为止 | `已实现` |
| 待分卖货款 | `pendingSaleProceeds` | 否 | 日结算清空（先落市政再转账本） | `已实现` |

> **关键恒等式（P0 之后必须始终成立）**
> ① 户账本 = 户仓实物 + 在途资金 + 尚未落地的找零（次日 `Sync` 抹平）；
> ② 外部市场浮存 + 殖民地内货币 = 常数（在没有外部注入的情况下）；
> ③ **计算 M0 时账本与实物不能相加**——它们是同一笔钱的两种表现。

---

## 2. 资金全流程图

```mermaid
flowchart TD
    subgraph SRC["净增（货币投放 / 外部流入）"]
        M1["福利投放<br/>dailyWelfarePerColonist"]
        M2["领主财政投放<br/>tenure.dailySalaryPerColonist"]
        M3["新分户家底<br/>startingHouseholdSilver"]
        M5["商队收购（商队钱包付款）"]
        M7["交易台卖单（外部市场浮存付款）"]
    end
    subgraph ACC["账户"]
        H["户账本 Household"]
        T["户仓实物货币"]
        IT["在途资金 InTransit"]
        MU["市政 municipalitySilver"]
        CL["教会 clergySilver"]
        EXT["外部市场浮存 externalMarketSilver"]
        CAR["商队钱包 CaravanFund"]
        MAP["地图散钱"]
    end
    subgraph SNK["净减（销毁 / 流出）"]
        K1["生活成本 food_cost"]
        K4["交易台/家庭买单付款 → 外部市场"]
        K5["买货付现销毁"]
    end
    M1 -->|"Unclaimed → Household"| H
    M2 -->|"Unclaimed → Household"| H
    M3 -->|"Unclaimed → Household"| H
    M5 -->|"Caravan → Household / Municipality"| H
    M7 -->|"浮存扣减后铸币"| MAP
    EXT --> M7
    CAR --> M5
    H -->|"取现（不动账本）"| IT
    IT -->|"付款：销毁实物 + 账本扣实付"| MU
    H -->|"每日 Sync"| T
    T -->|"取现"| IT
    H -->|"sale_share / luxury_spend / cap_sweep"| MU
    MU -->|"wage（唯一工资入口）"| H
    MU -->|"subsidy"| H
    MU -->|"tax_tithe"| CL
    H -->|"food_cost（户 → 灭失）"| K1
    H -->|"买单付款"| EXT
    EXT -->|"卖货收入（有上限）"| H
```

### ASCII 简图

```
 投放(福利/领主/初始) ──► 户账本 ──(每日 Sync)──► 户仓实物 ──(取现)──► 在途 ──(付款)──► 市政/外部市场
                          ▲   │
                          │   ├──(sale_share/luxury/cap_sweep)──► 市政 ──(wage/subsidy)──► 户
                          │   ├──(tax_tithe)──► 教会 ──► ✗ 无出口
                          │   └──(food_cost)──► 灭失
                          │
     外部市场浮存 ◄──(买货付款)   └──(卖货付款)──► 户/地图  ※ 浮存不足则少卖，绝不凭空铸币
```

---

## 3. 货币生成点（净增）——代码位置清单

| 编号 | 生成源 | 代码位置 | 量级控制 | 状态 |
|---|---|---|---|---|
| M1 | 福利投放 | `SettleDay` → `PostDayTransfer("injection_welfare", Unclaimed → Household)` + `RecordInjection("welfare")` | 每户每人每天，计入 `injectedWelfareTotal` | `已实现` `已编译` / 运行时 `未验证` |
| M2 | 领主财政投放 | `SettleDay` → `PostDayTransfer("injection_lord_grant", Unclaimed → Household)` + `RecordInjection("tenure_lord")` | 同上 | `已实现` `已编译` / `未验证` |
| M3 | 新分户家底 | `EnsureHouseholds` → `PostTransfer(Unclaimed → Household, kind=starting_capital)` | 每新户一次，`injectedStartingCapitalTotal` 留痕 | `已实现` `已编译` / `未验证` |
| M5 | 商队收购 | `ColonyCaravanTradeComponent.TryFulfil` → `DistributeSaleProceedsDirect` → `Caravan → Household / Municipality` | 受 `CaravanFund.balance` 限制 | `已实现` `已编译` / `未验证` |
| M7 | 交易台卖单 | `ColonyTradeDeskComp`：先 `TakeExternalMarket(earned)`，再按**实付** `GiveSilver(map, paidOut)` | 受唯一浮存限制，浮存为 0 就一单都不卖 | `已实现` `已编译` / `未验证` |
| — | 外部市场开户 | `ColonyMarketComponent.EnsureSeeded()`（`startingSilver`，默认 600） | 只开一次，`externalMarketSeeded` 守卫 | `已实现` `已编译` / `未验证` |
| — | 通用铸币工具 | `ColonyCurrency.Give/GiveRaw/TryPay` | 已在 P0-8 删除 | 已清理 |

**结论**：现在只有 5 个净增点，每一个都有唯一 txnId（`kind` 见上表），且都计入
`injectedWelfareTotal / injectedTenureSalaryTotal / injectedStartingCapitalTotal / externalInflowTotal`。

---

## 4. 货币回收点（净减）——代码位置清单

| 编号 | 回收源 | 代码位置 | 说明 | 状态 |
|---|---|---|---|---|
| K1 | 家庭生活成本 | `SettleDay` → `PostDayTransfer("food_cost", Household → Unclaimed)` | **纯销毁**，付不出的部分转 `debt`（与旧行为一致） | `已实现` `已编译` / `未验证` |
| K2 | 缴税销毁现钱 | `JobDriver_PayTaxes` → `HouseholdLedger.SettleCashPayment` | 销毁实物 + 账本**只扣一次**（`Begin/Commit`），净效果是转账；自检 `b1` 验证 `100→70`、市政 `0→30` | `已实现` `已编译` `[自检 PASS]` |
| K3 | 户仓收走多余实物 | `HouseholdTreasury.TakeCoins` | 账本 < 实物时回收 | `已实现` |
| K4 | 买单付款出殖民地 | `ColonyTradeDeskComp` / `JobDriver_BuyGoods` → `GiveExternalMarket(paid)` | 钱离开殖民地进外部市场浮存，**不再凭空消失** | `已实现` `已编译` / `未验证` |
| K5 | 买货销毁现钱 | `JobDriver_BuyGoods` → `ConsumeFromInventory` | 与账本扣减配对 | `已实现` `已编译` `[日志]`(P0 第一轮) |
| T1 | 转账 | `wage / subsidy / sale_share / tax_tithe` 全部走 `HouseholdLedger` | 只是换口袋，每笔有 txnId | `已实现` `已编译` |
| T2 | 上限截流 | `PostDayTransfer("cap_sweep", Household → Municipality)` | 换口袋，有流水 | `已实现` `已编译` |
| T3 | 改善型消费 | `PostDayTransfer("luxury_spend", Household → Municipality)` | 换口袋，有流水 | `已实现` `已编译` |
| T4 | 在途资金灭失 | `HouseholdLedger.RollbackCash` → `kind=cash_leak`（Household → Unclaimed） | 小人死亡/离图时收不回来的现钱从账本扣掉，避免次日 Sync 重复铸币 | `已实现` `已编译` / `未验证` |

**回收结构评价 `设计`**：真正的销毁阀仍是 K1（生活成本）+ K4（买单离开殖民地）。
K4 修好之后，"买"与"卖"终于共用同一个浮存，因此贸易差额会自动收敛（浮存见底 → 卖不出去）。
**市政与教会依然没有出口**——这是 P1 之前必须面对的隐性通胀源，本轮不动它（不新增玩法）。

---

## 5. 四条重复生成货币的路径（P0 修复状态）

### R1 原版交易双计 —— 已修复
- 改前：`ResolveTrade` 后 `DistributeSaleProceeds` 再记一份 85% → 同一笔成交两份钱。
- 改后：`Patch_Tradeable_ResolveTrade.Postfix` **只记价格流水**，不再分钱；地图上那份实物就是唯一收入。
- 状态：`已实现` `已编译`；`[日志]` 第一轮实机确认无重复入账；本轮未再跑实机 `未验证`。

### R2 金币找零不对称 —— 已修复
- 改后：取现**不动账本**（只登记 `InTransitFund`）；付款时「销毁实物 + 账本扣实付 + `change` 留账本」。
- 恒等式：`取出 = 实付 + 找零`，`账本变动 = 实付`。次日 `Sync` 只在账本 > 实物时补铸，因此不会掩盖误差。
- 状态：`已实现` `已编译`；`[日志]` 第一轮 `change=` 字段已出现 `未完整验证`。

### R3 携带现钱途中的中断 / 死亡 / 掉落 —— 已修复（三重幂等）
- ① `JobDriver` 末段 `AddFinishAction(RollbackCash)`；② 每小时 `ReconcileStale()`；③ 读档 `ReconcileOnLoad()`。
- 本轮补上**死亡/离图守恒**：钱收不回来时记 `cash_leak` 扣账本，避免「尸体上的钱 + 户仓补铸」双计。
- 状态：`已实现` `已编译`；死亡/征召/拆除/读档四条路径运行时 `未验证`（见夜间审计报告）。

### R4 外部部门（商队 / 交易台）的无上限净铸币 —— 已修复
- 商队：`CaravanFund{pawnId,name,balance,spentTotal}`，开单与成交按余额夹紧，不足记 `insufficient_funds`。
- 交易台/家庭：统一到 `externalMarketSilver` 单一浮存；卖单先扣浮存再按实付铸币；买单付款计回浮存。
- 旧存档：每台交易台的 `deskSilver` 读档时按**最大值**并入统一浮存（不累加，避免读档重复注资）。
- 状态：`已实现` `已编译`；运行时（来访商队 + 交易台成交）`未验证`。

---

## 6. 通胀监控指标与阈值建议

| 指标 | 定义 | 计算来源 | 健康区间 | 预警阈值 | 状态 |
|---|---|---|---|---|---|
| **M0 净货币** | Σ户账本 + (地图货币 − Σ户仓实物) | `Household.TotalSilverEquivalent` / `ColonyCurrency.Count*` / `HouseholdTreasury.PhysicalValue` | 8~20 天 GDP | > 40 天 | `未实现`（需面板） |
| **对账漂移** | Σ\|账本 − 户仓实物 − 在途\| | `Sync` 前逐户计算 | 单户 < 2 银 | 整体 > 5% M0 | `未实现` |
| **在途资金** | Σ`inTransitFunds.amount` | 组件字段 | 单户 < 1 天收入 | 连续 2 天 > 0 且无对应 Job | `已实现` 字段 / `未实现` 面板 |
| **每日投放** | `injectedToday` | `[ColonyInjection]` 日志 + 组件字段 | 有日志即可核对 | 无日志却有投放 | `已实现` |
| **外部流入** | `externalInflowToday` | 同上 | 与浮存变动一致 | 与浮存变动不一致 | `已实现` |
| **外部市场浮存** | `externalMarketSilver` | `ColonyMarketComponent` | 收支大致平衡 | 单调下降（殖民地失血）/ 单调上升（卖不出去） | `已实现` 字段 / `未实现` 面板 |
| **铸币事件数** | 每日 `GiveCoins` 次数 | 需在 `HouseholdTreasury` 加计数器 | < 户数 × 0.2 | > 户数 × 1 | `未实现` |
| **市政淤积** | `municipalitySilver` ÷ 近 7 日税入 | 市政账户 | < 7 天 | > 30 天 | `已有数据` / `未实现` 展示 |
| **教会死账** | `clergySilver` | 教会账户 | ≈ 0（有出口后） | 单调增长 | `已有数据` / `未实现` 出口 |
| **流水膨胀** | `ledgerTxns.Count` / `ledgerDailySummaries.Count` | 组件字段 | ≤ 200 / ≤ 1200 桶 | 桶数触顶后仍在增长 | `已实现`（缺陷 D） |

**阈值说明 `设计`**：以上数字仍是首版建议值。正确做法是先跑 30 日基线再定死——本轮**没有**完成 30 日测试。

---

## 7. 与 L&V 的对照（钱从哪来）

| L&V 经济流 | Colony 现状（P0 后） | 差距 |
|---|---|---|
| 家庭向他人**店面**购买 | 家庭向「外部市场」购买，付款进统一浮存 | 缺店面与家庭间贸易 |
| 家庭**出售**给店面/商队 | 卖给外部市场，浮存不足则卖不动 | 缺买家实体 |
| 商队进出口 | 商队有自己的钱包（`CaravanFund`），付完为止 | 商队不补充库存（货直接销毁） |
| 税收 = 领主收入 | 税进 `municipalitySilver`，用于工资/补贴 | 玩家没有"把税花出去"的渠道 `未实现` |
| 教会什一税 → 教会建设 | `clergySilver` 只进不出 | 缺教堂与牧师 |

**结论 `设计`**：外部部门现在有「钱包」了（浮存 / 商队基金），这是 P0 的核心成果；
但**市政与教会仍是无底洞**，属于 P1 的「货币回收」议题，不在本轮范围。

---

## 8. 验收方式（可测）

| 验收项 | 方法 | 通过标准 | 状态 |
|---|---|---|---|
| 账本幂等 | 自检 `a3/a4/a5/a6` | 重复 Commit/Rollback 不改余额 | `已实现` `已编译` / **未执行** |
| 不出现负余额 | 自检 `a2/a9` | 余额 ≥ 0，金币折开不超支 | `已实现` `已编译` / **未执行** |
| 在途资金守恒 | 自检 `b2/b3` + 实机中断 | 孤儿在途记 `cash_leak`，重复回滚不重复扣 | `已实现` `已编译` / **未执行** |
| 流水不膨胀 | 自检 `d1/d2/d3` | Pending 不清、已结算进日汇总、明细 ≤ 200 | `已实现` `已编译` / **未执行** |
| 税率倍率有效 | 自检 `d4` + 日志 `tax_assess` | 0.5/1/1.5/2 → 50/100/150/200 | `已实现` `已编译` / **未执行** |
| 工资只从市政出 | 自检 `d5` | 市政为 0 时发不出工资 | `已实现` `已编译` / **未执行** |
| 福利是明账投放 | 自检 `d6` | 只增统计，不伪装转账 | `已实现` `已编译` / **未执行** |
| M0 不重复相加 | 30 日日志 | 每日 M0 与净投放对得上 | `未实现`（30 日测试未跑） |

> 自检入口：启动参数 `-colonyselftest`，或设置页「运行经济自检（结果写入日志）」。
> 结果格式：`[ColonyTest] id=... result=PASS/FAIL/SKIP`，跑完打印 `summary pass=/fail=/skip=`。
