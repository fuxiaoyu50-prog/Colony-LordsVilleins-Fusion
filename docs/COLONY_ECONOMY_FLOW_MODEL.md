# Colony 经济流模型（资金来源、去向、通胀监控）

**文档状态：设计稿，未实现部分已标注**
**最后更新：2027-01-01**

> 证据标记：`[代码]` / `[日志]` / `[设计]` / `[未实现]` / `[未验证]`。
> 本文的每一处"生成/回收"都标了代码位置，方便后续审计时逐条核对。

---

## 1. 钱一共有几个副本

| 副本 | 载体 | 是否实物 | 一致性 | 状态 |
|---|---|---|---|---|
| 户账本 | `Household.silver`（银）+ `gold`（金币枚数） | 否 | 每日与户仓对账 | `[代码]` |
| 户仓实物 | 住户区格子上真实存在的 `Silver` / `Gold` Thing | 是（`SetForbidden(true)`） | 同上 | `[代码]` |
| 地图散钱 | 公共仓、商队随身钱、掉落钱 | 是 | **无人对账** | `[代码]`（原版） |
| 市政账户 | `ColonyHouseholdComponent.municipalitySilver` | 否 | **无实物对应** | `[代码]` |
| 教会账户 | `ColonyHouseholdComponent.clergySilver` | 否 | 无实物、**无出口** | `[代码]`+`[未实现]` |
| 待分卖货款 | `pendingSaleProceeds` | 否 | 日结算清空 | `[代码]` |

> **关键认知**：户账本与户仓实物是**同一笔钱的两种表现**，因此算货币总量时**不能相加**。
> 面板 `MainTabWindow_ColonyMarket` 现在同时显示"市政/教会"和"现钱 X 银 + Y 金" `[代码]`，玩家容易误读。

---

## 2. 资金全流程图

```mermaid
flowchart TD
    subgraph SRC["货币生成（净增）"]
        M1["保底收入<br/>dailyWelfarePerColonist"]
        M2["租佃日薪<br/>tenure.dailySalaryPerColonist"]
        M3["新分户家底<br/>startingHouseholdSilver"]
        M4["原版交易卖出的 85%<br/>DistributeSaleProceeds"]
        M5["商队收购货款<br/>DistributeSaleProceedsDirect"]
        M6["户仓铸币<br/>HouseholdTreasury.GiveCoins"]
        M7["交易台卖单<br/>ColonyTradeDeskComp.GiveSilver"]
    end
    subgraph ACC["账户"]
        H["户账本（Household）"]
        T["户仓实物货币"]
        MU["市政 municipalitySilver"]
        CL["教会 clergySilver"]
        MAP["地图散钱"]
    end
    subgraph SNK["货币回收（净减）"]
        K1["家庭生活成本<br/>dailyFoodCostPerColonist"]
        K2["缴税销毁现钱<br/>ConsumeFromInventory"]
        K3["户仓收走多余实物<br/>HouseholdTreasury.TakeCoins"]
        K4["交易台买单<br/>ColonyTradeDeskComp.TakeSilver"]
        K5["买货销毁现钱<br/>ConsumeFromInventory"]
    end
    M1 --> H
    M2 --> H
    M3 --> H
    M4 --> H
    M5 --> H
    H -->|"每日对账 Sync"| T
    H -->|"房产税/人头税（记账）"| MU
    MU -->|"什一税 clergyFeeShare"| CL
    MU -->|"工资 dailyWagePerWorker"| H
    MU -->|"补贴 Subsidize"| H
    H -->|"奢侈消费 Spend"| MU
    H -->|"超上限 maxHouseholdSilver"| MU
    T -->|"取现钱 WithdrawFromZone"| H
    M6 --> T
    M7 --> MAP
    MAP -->|"巡逻/搬运/原版交易"| MAP
    H --> K1
    T --> K2
    K2 --> MU
    T --> K3
    MAP --> K4
    MAP --> K5
    MU -->|"无出口时持续累积"| MU
    CL -->|"没有出口"| CL
```

### ASCII 简图

```
 生成 ──► 户账本 ──(每日对账)──► 户仓实物 ──(取现)──► 背包现钱 ──(付税/买货)──► 销毁
   ▲         │                                                              
   │         ├──(房产税/人头税)──► 市政 ──(工资/补贴)──► 户账本
   │         ├──(什一税)────────► 教会 ──► ✗ 没有出口
   │         └──(奢侈/超额)─────► 市政
   │
   └── 外部接口：原版交易 85% / 商队收购 / 交易台卖单  ──► 也是生成点
```

---

## 3. 货币生成点（净增）——代码位置清单

| 编号 | 生成源 | 代码位置 | 量级控制 | 状态 |
|---|---|---|---|---|
| M1 | 保底收入 | `Economy/ColonyHouseholdComponent.cs` `SettleDay`：`income += n * p.dailyWelfarePerColonist`（默认 0.6 银/人/天） | 无上限、无对手方 | `[代码]` |
| M2 | 租佃日薪 | 同文件：`income += n * tenure.dailySalaryPerColonist`（`Colony_Tenure_Stewardry` = 1.2，`Frankalmoinage` = 0.3） | 无上限、不从市政扣 | `[代码]` |
| M3 | 新分户家底 | 同文件 `EnsureHouseholds`：`startingHouseholdSilver`（默认 120，一半银一半金） | 每新户一次 | `[代码]` |
| M4 | 原版交易卖出分成 | `Patches/ColonyPatches.cs` `Patch_Tradeable_ResolveTrade.Postfix` → `DistributeSaleProceeds`（`householdSaleShare` = 0.85 进户池，余进市政） | 有 share，但**双计**（见 R1） | `[代码]` |
| M5 | 商队收购货款 | `Trade/ColonyCaravanTradeComponent.cs` `TryFulfil` → `DistributeSaleProceedsDirect`（按人头即时分账） | `keepStockFraction` 0.4 / `maxPerDemand` 75 | `[代码]`+`[日志]` |
| M6 | 户仓铸币 | `Property/HouseholdTreasury.cs` `Sync` → `GiveCoins`（账本比实物多 >1 银就补钱） | 差额自然驱动 | `[代码]`+`[日志]` |
| M7 | 交易台卖单 | `Trade/ColonyTradeDeskComp.cs` `GiveSilver`（在地图中心 `GenPlace` 出新银币） | 玩家订单的 `maxPerRun` / `targetStock` | `[代码]` |
| — | 通用铸币工具 | `Economy/ColonyCurrency.cs` `Give` / `GiveRaw` / `TryPay` | —— | `[代码]` 但**当前零调用点**（读码确认），不是活跃路径 |

---

## 4. 货币回收点（净减）——代码位置清单

| 编号 | 回收源 | 代码位置 | 说明 | 状态 |
|---|---|---|---|---|
| K1 | 家庭生活成本 | `ColonyHouseholdComponent.SettleDay`：`h.silver += income - expense`，`expense = n * p.dailyFoodCostPerColonist`（默认 2.5 银/人/天） | **纯销毁**（没有对手方入账），是当前最主要的回收阀 | `[代码]` |
| K2 | 缴税销毁现钱 | `Economy/JobDriver_PayTaxes.cs` `TryPay` → `HouseholdTreasury.ConsumeFromInventory` | 真实销毁背包现钱；**净效果是转账**（同一笔钱在账本上扣减、进市政），物理销毁只是表现形式 | `[代码]`+`[日志]` |
| K3 | 户仓收走多余实物 | `HouseholdTreasury.TakeCoins`（先银后金，`SplitOff` 后 `Destroy`） | 账本 < 实物时回收 | `[代码]` |
| K4 | 交易台买单 | `ColonyTradeDeskComp.TakeSilver`（销毁地图银币） | 是唯一"不会印钱"的安全阀 | `[代码]` |
| K5 | 买货销毁现钱 | `Economy/JobDriver_BuyGoods.cs` `TryBuy` → `ConsumeFromInventory` | 与账本扣减配合 | `[代码]`+`[日志]` |
| T1 | 转账（非销毁） | `PayTaxes` → `municipalitySilver` / `clergySilver`；`Subsidize` 反向 | 只是换口袋 | `[代码]` |
| T2 | 上限截流（非销毁） | `SettleDay`：`h.silver > maxHouseholdSilver`（5000）→ 溢出进市政 | 换口袋 | `[代码]` |
| T3 | 奢侈消费（非销毁） | `SettleDay`：家底 > `prosperitySilverThreshold`（300）→ 每人 0.8 银 → 市政 | 换口袋 | `[代码]` |

**回收结构评价 `[设计]`**：
真正的"销毁阀"只有 K1（生活成本）、K4（交易台买单）以及 K2/K5（付现钱时的实物销毁，但这部分与账本扣减配对，不构成净回收）。
**市政与教会没有任何出口**（工资/补贴只是把钱还给户），因此"回收"实际上全靠 K1 一个参数撑着。这是当前最大的通胀隐患。

> **附带发现 `[代码]`**：设置页的「税率倍率」（`ColonyModSettings.taxMultiplier`，0~3 滑杆）在当前代码里**没有任何读取点**——
> 房产税与租佃人头税只读 `ColonyHouseholdParamsDef.propertyTaxRatePerDay` 与 `ColonyTenureDef.dailyFeePerColonist`。
> 玩家调这个滑杆不会改变任何税率，属于**死参数**，需要在 V1 收尾时接线或摘掉。

---

## 5. 四条重复生成货币的路径（风险清单）

### R1 原版交易双计 —— 最严重

- 路径：玩家在交易界面卖出货物 → 原版把银币放进地图 → `Patch_Tradeable_ResolveTrade.Postfix` 又把成交额 × 85% 记进 `pendingSaleProceeds` → 次日结算进户账本 → 户仓 `Sync` 为这笔账本**铸出实物银币**。
- 结果：同一笔成交产生了两份钱（地图上的一份 + 户仓新铸的一份）。
- 代码：`Patches/ColonyPatches.cs:104` + `ColonyHouseholdComponent.cs:126` + `HouseholdTreasury.cs:58`。
- 现状：`[代码]` 确认存在，`[未验证]` 是否在实机上造成可见通胀（没有长期存档数据）。
- 修法建议：`ResolveTrade` 只记"市场流水"，不再分钱；或在货物流水里标明"这笔钱已在地图上"，让 `Sync` 跳过。

### R2 买货的金币找零不对称

- 路径：`JobDriver_BuyGoods.TryWithdraw` 取现钱 `got`（可能因金币整枚而 > 实际花费 `cost`），并 `h.Spend(got)`；成交时 `ConsumeFromInventory(pawn, cost)` 只销毁 `cost`；剩余 `got-cost` 又被 `ConsumeFromInventory` 销毁并 `ReceivePayment` 回账本。
- 净效果：账本只减少 `cost`，但户仓实物流失 `got` → 次日 `Sync` 为差额**补铸**（最多 1 枚金币 − 1 银 ≈ 9 银/次）。
- 代码：`JobDriver_BuyGoods.cs` `TryWithdraw`（`h.Spend(got)`）→ `TryBuy`（`ConsumeFromInventory` + `ReceivePayment(back)`）。
- 现状：`[代码]` 确认；`[未验证]` 量级（取决于金币使用频率）。
- 修法建议：取现钱时按 `cost` 精确拆分（`WithdrawFromZone` 已按 `ceil(need/unitValue)` 取，但仍会多取），或让 `Spend(got)` 改为记录"临时在途"而不直接扣账本。

### R3 携带现钱途中的中断 / 死亡 / 掉落

- 路径：缴税走"取现钱**不动账本**"约定（`JobDriver_PayTaxes.TakeCash` 只调 `WithdrawFromZone`，不扣账本）→ 若小人在途中被征召、崩溃、死亡、或任务被玩家取消，背包里的钱会掉到地上或随尸体存在。
- 净效果：账本仍claim 这笔钱 → 次日 `Sync` 在户仓**补铸**；掉落的钱还在地图上 → 双重存在。
- 代码：`JobDriver_PayTaxes.cs:100`（取钱）+ `ColonyHouseholdComponent.cs` `SyncTreasury`。
- 现状：`[代码]` 确认存在；`[未验证]` 实机频率（打断缴税很常见）。
- 修法建议：`Notify_PassedPawn`/`Cleanup` 里把背包现钱"退回账本"；或改用"在途账户"字段 `carriedOnTheWay`，由 `Sync` 时先减去。

### R4 外部部门（商队 / 交易台）的无上限净铸币

- 路径：
  - 商队收购：货物被 `TakeGoods` **销毁**（不是被商队拿走），货款 `DistributeSaleProceedsDirect` 凭空进户账本 `[代码]`+`[日志]`。
  - 交易台：卖单 `GiveSilver` 在地图中心凭空生成银币；买单 `TakeSilver` 销毁银币。二者是否平衡**完全取决于玩家怎么配订单**。
- 结果：出口收入是"印出来的"，进口支出是"烧掉的"，贸易差额不会自动收敛。
- 现状：`[代码]` 确认；`[未验证]` 长期影响。
- 修法建议：给商队一个"商队钱包"（`float caravanSilver`），付完就没了；交易台改为必须与地图上已有银币对冲。

> 附加（不属于"重复"，但是**净生成**）：M1 保底收入、M2 租佃日薪、M3 初始家底都是**无对手方生成**。它们目前靠 K1（生活成本）平衡，属于"设计内的央行投放"，必须纳入监控。

---

## 6. 通胀监控指标与阈值建议

| 指标 | 定义 | 计算来源 | 健康区间 | 预警阈值 | 状态 |
|---|---|---|---|---|---|
| **M0 净货币** | Σ 户账本 + (地图货币 − Σ 户仓实物) | `Household.TotalSilverEquivalent` / `ColonyCurrency.Count*` / `HouseholdTreasury.PhysicalValue` | 相对 GDP 8~20 天 | > 40 天 | `[未实现]`（需新面板） |
| **对账漂移** | Σ \|账本 − 户仓实物\| | 每户 `Sync` 前算 | 单户 < 2 银 | 全体漂移 > 5% M0 | `[未实现]` |
| **铸币事件数** | 每日 `GiveCoins` 触发次数 | 需在 `HouseholdTreasury` 加计数器 | < 户数 × 0.2 | > 户数 × 1 | `[未实现]` |
| **货币/GDP** | M0 ÷ 近 7 日平均 Σ`incomeToday` | 户账本字段 | 8~20 | > 40 或 < 3 | `[未实现]` |
| **价格因子均值** | Σ(factor × basePrice × lastStock) ÷ Σ(basePrice × lastStock) | `ColonyMarketComponent.states` | 0.9~1.1 | > 1.3（供给崩溃）/ < 0.7（倾销） | `[代码]` 有数据、`[未实现]` 聚合 |
| **囤积率** | Σ`h.silver` ÷ Σ`h.incomeTotal` | 户账本 | < 0.3 | > 0.5（钱不流动） | `[代码]` 有数据、`[未实现]` 展示 |
| **市政淤积** | `municipalitySilver` ÷ 近 7 日税入 | 市政账户 | < 7 天 | > 30 天（税钱不回流） | `[代码]` 有数据、`[未实现]` 展示 |
| **教会死账** | `clergySilver` | 教会账户 | ≈ 0（有出口后） | 单调增长即异常 | `[代码]` 存在、`[未实现]` 出口 |
| **卖货落地延迟** | `pendingSaleProceeds` 次日是否归零 | 组件字段 | 每天归零 | 连续 3 天 > 0 | `[代码]` 可观测 |
| **户仓溢出** | `SpawnCoins` 放置失败次数 | 需加计数器（`GenPlace.TryPlaceThing` 失败即 break） | 0 | > 0 | `[未实现]` |

**阈值取值说明 `[设计]`**：上表的数字是**首版建议值**，不是实测结论。正确做法是先用 30 个游戏日的日志跑出一条基线，再定死阈值。

---

## 7. 与 L&V 的对照（钱从哪来）

| L&V 经济流 | Colony 现状 | 差距 |
|---|---|---|
| 家庭向他人**店面**购买 | 家庭向"抽象市场"购买（货由 `ThingMaker` 生成） | 缺店面与家庭间贸易 |
| 家庭**出售**给店面/商队 | 卖给"抽象市场"（货直接销毁） | 缺买家实体 |
| 商队进出口 | 商队收购（货销毁、钱生成） | 缺"商队有自己的钱与库存" |
| 税收 = 领主收入 | 税进 `municipalitySilver`，用来发工资/补贴 | 玩家没有"把税花出去"的渠道 `[未实现]` |
| 教会什一税 → 教会建设 | `clergySilver` 只进不出 | 缺教堂与牧师 |

**结论 `[设计]`**：当前所有"外部部门"（市场、商队、教会）都是**没有钱包的抽象**。这是通胀的根因，也是第二阶段最值得改的一件事——**给每个外部部门一个有限的钱包**。

---

## 8. 验收方式（可测）

| 验收项 | 方法 | 通过标准 |
|---|---|---|
| 对账不漂移 | 连跑 30 游戏日，每日结算后打印 Σ\|账本−实物\| | 单户 < 2 银，全体 < 5% M0 `[未验证]` |
| 无隐形印钞 | 在同一存档里禁用原版交易、禁用商队，只跑生活成本 | M0 单调不增（除 M1/M2）`[未验证]` |
| R1 已修 | 手动做一次卖出交易，检查户仓是否多出钱币 | 户仓无新增铸币 `[未实现]` |
| R3 已修 | 缴税途中把小人征召，再放开 | 账本与实物无差额 `[未实现]` |
| 价格因子有效 | 连续倾销 200 件同类货 | factor 从 ~1.0 降到 < 0.7 并稳定 `[未验证]` |
| 通胀可监控 | 面板能看到 M0 / 囤积率 / 漂移 | 有数字且与日志一致 `[未实现]` |
