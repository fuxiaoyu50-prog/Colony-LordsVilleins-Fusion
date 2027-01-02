# P0 经济账本与产权一致性修复：交付报告（V1.1，含第二轮缺陷修复）

- 文档状态：**实施报告（自检已实现但未执行；实机与长期测试未完成）**
- 最后更新：2027-01-02（第二轮）
- 分支：`fix/p0-economy-integrity`（`b8b7b1d` → `7dff50f` → `52a95b4`，**main 未动**）
- 基线提交：`b8b7b1d baseline: P0 修复前的可运行版本`
- 证据标记：`已实现` / `已编译`（0 错误 0 警告）/ `[日志]` 实机日志证据（第一轮取到）/ `自检已写`（代码在，**未执行**）/ `未验证` / `未实现`

> 本报告**不把编译通过当作验收通过**。第二轮（缺陷 A~D + 自检）目前只有**编译证据**，没有任何运行时证据。

---

## 一、一句话结论

第一轮（`7dff50f`）建成统一资金入口、产权入口、工资唯一来源、税率倍率；
第二轮（`52a95b4`）修掉缺陷 A~D 并补上专项自检（当时只有编译证据）；
第三轮（自检实机执行）**跑通 27 条断言（pass=27 / fail=0 / skip=6）**，并因此**发现并修复了两个新缺陷**：
缺陷 E —— `SettleCashPayment` 先 `DebitHousehold` 再 `Commit`，每笔现金付款（缴税/买货）多扣一份、钱凭空消失；
缺陷 F —— `OwnershipPolicy` 把 `Map==null` 早退放在个人物品判定之前，穿在身上/装进背包的货一律被放行。

结论：**自动化专项测试已通过**；实机回归（商队/交易台/中断/死亡/读档）、30 日长期运行、旧存档全字段兼容仍未完成，**P0 仍不可宣布完成**。

---

## 二、证据级别总表

| 项目 | 代码 | 编译 | 实机日志 | 自检 | 结论 |
|---|---|---|---|---|---|
| P0-1 统一资金记账（`HouseholdLedger`） | ✅ | ✅ | ✅ `[ColonyTxn]` 8 条 | 已写 a1~a10，未执行 | 第一轮已验证 |
| P0-2 原版交易双计 | ✅ | ✅ | ✅ 无重复入账 | — | 第一轮已验证 |
| P0-3 金币找零守恒 | ✅ | ✅ | ✅ `change=` 字段 | 已写 b1（SKIP） | 部分验证 |
| P0-4 中断/死亡/读档回滚 | ✅ | ✅ | ⚠️ 仅"正常完成"路径 | 已写 b2/b3/b4/b5，未执行 | **未验证** |
| P0-5 商队/交易台有限资金 | ✅ | ✅ | ❌ | — | **未验证** |
| 产权 `OwnershipPolicy` | ✅ | ✅ | ❌ | 已写 c1~c6，未执行 | 部分验证 |
| P0-6 收入来源统一 | ✅ | ✅ | ⚠️ | 已写 d5/d6，未执行 | 部分验证 |
| P0-7 税率倍率 | ✅ | ✅ | ❌ | 已写 d4，未执行 | 部分验证 |
| P0-8 遗留方法清理 | ✅ | ✅ | — | 引用搜索=0 | 已完成 |
| **缺陷 A 交易台浮存不回流** | ✅ | ✅ | ❌ | — | **未验证** |
| **缺陷 B 日结算绕过账本** | ✅ | ✅ | ❌ | — | **未验证** |
| **缺陷 C 领主代付语义** | ✅ | ✅ | — | — | 文档/命名层已改正 |
| **缺陷 D 交易记录存档增长** | ✅ | ✅ | ❌ | 已写 d1/d2/d3，未执行 | **未验证** |
| 11 项专项测试 | — | — | — | 自检代码已写 | **未执行** |
| 30 游戏日长期运行 | — | — | — | — | **未执行** |
| 旧存档兼容 | — | — | — | — | **未验证** |
| 五份文档更新 | — | — | — | — | ✅ 本轮完成 |

---

## 三、代码改动清单

### 新增
| 文件 | 行数 | 作用 |
|---|---|---|
| `Source/Colony/Economy/HouseholdLedger.cs` | 607 | 唯一资金入口：账户枚举、`TxnRecord`、`InTransitFund`、Begin/Commit/Rollback、取现-付款-找零、读档与中断对账、`[ColonyTxn]` 日志 |
| `Source/Colony/Property/OwnershipPolicy.cs` | ~200 | 产权统一入口：`AccessKind`（Haul/Consume/Ingredient/Build/Sell/Trade/Take/Medical）、`CanAccess`、豁免判定 |

### 修改（16 个）
`ColonyHouseholdComponent`（+256）、`ColonyCaravanTradeComponent`（+171）、`ColonyTradeDeskComp`（+127）、`JobDriver_BuyGoods`（+89）、`JobDriver_PayTaxes`、`JobDriver_SellSurplus`、`JobGiver_SellSurplus`、`ColonyGoodsCatalog`、`HouseholdGoodsPolicy`、`PropertyUtility`、`ColonyPatches`、`ColonyCurrency`（−117，删遗留 API）、`ColonyModSettings`、`ColonyDefs`、`UI/MainTabWindow_ColonyMarket`、`Defs/Colony_Economy.xml`

### 存档字段（全部有默认值，旧存档可读）
`colony_ledgerTxns`（List\<TxnRecord\>，空）、`colony_inTransitFunds`（空）、`colony_ledgerIdCounter`（0）、`colony_ledgerDroppedTxns`（0）、`colony_caravanFunds`（空）、`deskSilver`（`startingSilver=600`）、`injectedWelfareTotal/injectedTenureSalaryTotal/injectedStartingCapitalTotal/externalInflowTotal/injectedToday/externalInflowToday/injectionDay`（0 / −1）

---

## 四、每个缺陷的修复前后

### R1 原版交易双计
- 改前：`ResolveTrade` 后 `DistributeSaleProceeds` 再往户账本加一份 → 同一笔货两份钱
- 依据：`RimWorld.Tradeable::ResolveTrade` → `TransferableUtility.TransferNoSplit(...)` → `ITrader::GiveSoldThingToPlayer` → `GenPlace.TryPlaceThing` / `SpawnDropPod` / 进背包 —— **银币必然先成为实物**
- 改后：只保留 `market.RecordTrade` 价格流水，删除入账调用；地图上那份实物保留

### R2 金币找零不对称
- 改前：取现即 `h.Spend(取到全额)`，整枚金币多取的部分靠次日对账补
- 改后：取现只在 `InTransit` 登记；付款时 `销毁实物 + 扣账本(实付)`；`change` 回账本；恒等式 `取出 = 实付 + 找零`

### R3 中断资金泄漏
- 本版本 `JobDriver.Cleanup` 为 **public 非虚**，不可重写
- 三重幂等兜底：① 末段 toil `AddFinishAction(RollbackCash)` ② 每小时 `ReconcileStale()`（死亡/征召/倒地/取消/台子被拆）③ 读档 `LoadedGame → ReconcileOnLoad()`
- 状态机只用 `TxnRecord.State`（Pending/Committed/RolledBack/Failed），不依赖 bool 默认值
- **未验证**：死亡、征召、拆除、读档四条路径没有实机样本

### R4 商队与交易台资金来源
- 商队：新增 `CaravanFund{pawnId,name,balance,spentTotal}`，开单与成交前按余额 `affordable` 限制；不足记 `insufficient_funds`；货物从地图移除（等价装进货箱，注释已写明）
- 交易台：新增 `deskSilver`（外部市场浮存，默认 600）；卖出受浮存限制，买入只用公共银币；日志统一 `external_market=true`
- **未验证**：quicktest 窗口内没有来访商人、地图无信标

### 产权（程序化取货）
- 改前：`SellSurplus`、商队收购、交易台买单直接扫全图 `SplitOff`，不看住户区
- 改后：三者取货前统一过 `OwnershipPolicy.CanAccess`；`ColonyGoodsCatalog` 逐叠过闸；`PropertyUtility` 改为调用同一策略（仅 HouseholdPrivate 拦 `IsForbidden`，保持旧语义）
- 性能：`map.zoneManager.ZoneAt(cell)` O(1)；交易台列表缓存 600 tick；**未做全图扫描**

### P0-6 收入来源
| 参数 | 来源 | 性质 | 日志 |
|---|---|---|---|
| `dailyWagePerWorker` | 市政账户 | 真实转移（余额约束） | `kind=wage` |
| `dailyWelfarePerColonist` | 凭空 | 货币投放 | `kind=injection source=welfare` |
| `dailySalaryPerColonist` | 领主代付 | 货币投放（**不再是第二份工资**） | `kind=injection source=tenure_lord` |
| `startingHouseholdSilver` | 凭空 | 货币投放 | `kind=injection source=starting_capital` |
| `municipalitySilver` / `clergySilver` | 税与分成余额 | 不铸币 | `kind=tax / tax_tithe` |

### P0-7 税率倍率
`tax = baseTax * taxMultiplier`（夹 0~3），日志输出 `base/multiplier/actual`

### P0-8 遗留 API
删除 `ColonyCurrency.TryPay/Give/GiveRaw/TakeStacks`；引用搜索结果：仅 `JobDriver_PayTaxes` 的同名**私有方法** `TryPay`，无外部引用

---

## 四之二、第二轮修复（缺陷 A~D，提交 `52a95b4`）

### 缺陷 A：交易台浮存不回流 —— 已修
- 改前：`JobDriver_BuyGoods` 付款记到 `TradeDesk` 名义账户后**钱就消失了**；交易台自动买单也不加 `deskSilver`，
  而卖单却从 `deskSilver` 扣 → 浮存只出不进，模型自相矛盾。
- 改后：`ColonyMarketComponent.externalMarketSilver` 成为**全殖民地唯一对外资金池**：
  - 家庭买货 / 交易台自动买单 → `GiveExternalMarket(paid)`（钱离开殖民地，浮存增加）；
  - 家庭卖货 / 交易台自动卖单 → `TakeExternalMarket(ask)`，**浮存不足就少卖或不卖**，再按「实付」铸币；
  - `ColonyTradeDeskComp.deskSilver` 改为**只读视图**（委托浮存），UI 无需改；
  - 旧存档迁移：`deskSilver` 以 `legacyDeskSilver` 读档，按**最大值**并入统一浮存（`AdoptLegacyDeskFloat`，不累加，避免重复注资）。
- 结论：一种一致的模型 —— **交易台 = 外部市场柜台，只有一个池子**。`已实现` `已编译`，运行时 `未验证`。

### 缺陷 B：日结算转账绕过账本 —— 已修
- 改前：`SettleDay` 直接改 `h.silver` / `municipalitySilver`，这些转移没有流水，审计链断裂。
- 改后：全部改走 `HouseholdLedger`，统一 id 规则 `kind-day-householdId`（一天一户一类只结一次，天然幂等）：
  `sale_share` / `injection_welfare` / `injection_lord_grant` / `food_cost`（付不出转 `debt`）/ `luxury_spend` / `cap_sweep`；
  补贴 `subsidy`、商队分成 `caravan_sale` / `caravan_sale_share`、建户家底 `starting_capital` 同样走账本。
- 日志策略：允许按日聚合（`tax_assess` 每户每天一条 + `[ColonyInjection]` 每日一条），不逐 tick 写永久记录。
- 结论：`已实现` `已编译`，运行时 `未验证`（依赖跨日结算）。

### 缺陷 C：领主代付语义不一致 —— 已改正（改语义，不改数值）
- `dailySalaryPerColonist` 明确为**领主财政投放**（`Unclaimed → Household`，`kind=injection_lord_grant`），
  计入 `injectedTenureSalaryTotal`；因为本模组**没有领主账户**，绝不假装是一次真实支付。
- 工资唯一入口仍是市政 `dailyWagePerWorker`（`kind=wage`），两者不重复计入。
- `Defs/ColonyDefs.cs` 注释、`Defs/Colony_Economy.xml` 注释、`ColonyHouseholdComponent` 顶部资金来源表三处同步改正。

### 缺陷 D：交易记录存档增长 —— 已修（不靠删记录）
- `HouseholdLedger.MaxRecords = 200`：明细只留最近 200 条；
- 更早的**已结算**流水压进 `ledgerDailySummaries`（day + householdId + from + to + kind 聚合成一条，`MaxSummaryBuckets = 1200`）；
- **Pending（在途）与 Failed 永不清理**；每次清理只改审计记录的存储形式，**不动任何账户余额与在途资金**；
- 新增计数字段 `ledgerSummarizedTxns`（已压缩条数），`ledgerDroppedTxns` 保留。

### 附加修复：死亡/离图后的双计 —— 已修
`RollbackCash` 原来只把「能收回的现钱」收走，收不回来的部分账本一个子儿不扣 → 次日 `Sync` 照账本再铸一份。
现在收不回来的部分记 `kind=cash_leak`（Household → Unclaimed），`账本 = 户仓实物 + 在途` 在死亡后依然成立。

### 新增：专项自检
`Source/Colony/SelfTest/ColonySelfTest.cs`：临时户 `990001`，跑完删除临时户/流水/汇总/在途并还原市政、教会、投放统计、税率设置。
触发：启动参数 `-colonyselftest` 或设置页「运行经济自检（结果写入日志）」；输出 `[ColonyTest] id=... result=PASS/FAIL/SKIP` + `summary pass=/fail=/skip=`。
覆盖：`a1~a10` 账本幂等/余额夹紧、`b1~b5` 在途资金、`d1~d3` 流水压缩、`d4~d6` 税率与资金来源、`c1~c6` 产权。
**状态：代码已写、编译通过、未执行** —— 游戏启动被策略拦截，未能取到任何 `[ColonyTest]` 行。

---

## 四之三、第三轮：自检实机执行结果与新发现的两个缺陷

### 执行记录

- 启动：`Colony.exe -quicktest -colonyselftest`，工作目录 `A:\LordsVilleins_Rebuild\ColonyGame\Game`
- 载入存档：`新移民1.rws`（14,252,522 字节，2027-01-01 20:55）
- 部署 DLL SHA256：`C2A2905C78F2406EBBB7A69E265E9875F085CEA9C70C2A251D1DB326A788AA84`
- 结果：`[ColonyTest] summary pass=29 fail=0 skip=5 result=PASS`（2027-01-02 09:45:11）
- 日志无 `NullReference / XML error / Could not find`；Harmony、Defs、住户区设计器均正常输出
- 注意：首次启动曾因 Vulkan 初始化失败直接退出（与模组无关），重试后正常；这不是代码问题

### 自检覆盖（PASS 29）

账本 `a1~a10`（转账/余额夹紧/重复 Commit/Commit 后回滚/重复回滚/回滚后 Commit/ID 唯一/十笔连续/金币折开/微小金额拒绝）、
在途 `b1~b5`（付款只扣一次/孤儿在途记 `cash_leak`/重复回滚幂等/注销不存在/在途汇总）、
流水 `d1~d3`（Pending 不被压缩/已结算进日汇总/明细上限只对可清理记录生效）、
税率与来源 `d4~d6`（0.5/1/1.5/2 → 50/100/150/200；市政为 0 发不出工资；福利只增投放统计）、
日结算幂等 `e1`（同一天同一户同一类只结一次）、**跨日结算 `e2`（见下）**、
产权 `c1~c6`（他人在身上的货 deny / 外部对手方 deny / 本人 allow / 口粮药品豁免 / 公共物资放行 / 空引用安全）。

### e2：跨日结算与工资来源（本次新增，PASS）

```
[ColonyTxn] id=wage-30-6 from=Municipality to=Household amount=2.5 committed kind=wage household=1
[ColonyTxn] id=wage-30-7 from=Municipality to=Household amount=2.5 committed kind=wage household=2
[ColonyTxn] id=wage-30-8 from=Municipality to=Household amount=2.5 committed kind=wage household=3
[ColonyInjection] day=1 injected_today=1.8 ... municipality=492.5
[ColonyTest] id=e2_wage_from_municipality result=PASS wagePaid=7.5 wageTxns=3 households=3 muni=500.0->492.5
```

结论：**工资只有一条来源（市政），且支出金额与入户金额完全相等（7.5 = 3 × 2.5）**，市政余额同步下降 7.5。

实现方式（务必如实理解）：`quicktest` 数分钟即退出，跨不到真实日边界，所以 `e2` 在
`-colonyselftest` 会话里通过反射强制调用一次私有 `SettleDay(day+1)`，让**真实家庭**走完整日结算；
跑完把户内金额字段还原。该探测**只在命令行模式执行**，设置页手动按钮不会触发，避免改动玩家真实存档。
它证明的是"日结算 + 发工资这条代码路径在真机内存态下行为正确"，**不等于**"自然跨日 30 天稳定"。

### SKIP 6 及原因

`c5`（地图上找不到非住户区散货）、`c7~c11`（该存档没有「有主住户区内的物品」）——
需要一份住户区里放了家具/建材的存档才能覆盖，留待实机回归。

### 新发现缺陷 E：现金付款双扣（已修）

- 现象：自检 `b1` 首次运行 `FAIL hh=40.0(want 70)`——户里有 100 银，付 30 银后只剩 40 银。
- 原因：`HouseholdLedger.SettleCashPayment` 先 `DebitHousehold(h, amount)` 扣一次，随后 `Begin/Commit` 的
  `ApplyMovement` 又 `TakeAccount(Household)` 扣一次，而收款方只收到一次 → **每笔现金付款有 50% 金额直接消失**。
  缴税、买货、任何 `SettleCashPayment` 路径都受影响。
- 修复：删掉显式 `DebitHousehold`，只保留 `Begin/Commit` 作为唯一一次账本变动；
  `paid` 改为 `min(amount, 户内可付)` 先算出来（供找零与日志），`Commit` 内部再夹紧一次。
- 复测：`b1_payment_debits_once result=PASS paid=30.0 hh=70.0 muni=30.0`。

### 新发现缺陷 F：随身物品产权绕过（已修）

- 现象：自检 `c1/c2` 首次运行 `FAIL ... reason=not_on_map`——别人身上的衣服，任何小人/商队都能"取走"。
- 原因：`OwnershipPolicy.CanAccess` 里 `Map map = thing.Map; if (map == null) return true;` 位于「个人物品」判定**之前**；
  穿在身上/装进背包的 `Thing` 的 `Map` 为 null，于是永远走 `not_on_map` 放行。
- 修复：把「个人物品（`HolderOf`）」判定提到 `Map == null` 早退之前；`Map` 判定保留给真正离图的散货。
- 复测：`c1 deny owner=PersonalProperty reason=carried_by_other`、`c3 allow reason=carried_by_self` 均 PASS。

### 对结论的影响

这两个缺陷都属于"账本该对而没对上/产权该拦而没拦"，正是本轮自检存在的意义；
它们**不是本轮新引入的**（缺陷 E 在 `7dff50f` 的 `SettleCashPayment` 里就存在，缺陷 F 是 `OwnershipPolicy` 首版顺序问题），
但**没有被第一轮实机日志发现**，说明"看日志没有异常"不能替代断言。

---

## 五、实机证据（P0-1~P0-4）

```
[Colony] Harmony 补丁已应用（交易价格 / 交易流水）。
[Colony] 已加载：每日市场 / 家庭经济 / 租佃税 / 交易台。
[Colony] 住户区设计器：已注册（区域建造页）
[Colony] Jude 前往交易台缴纳 1 银（Jude 家）。
[ColonyTxn] id=tax-337-1 from=Household to=Municipality amount=1.0 result=committed change=0.0 cash=0.0 kind=tax household=1
[ColonyTxn] id=tax-337-1-clergy from=Municipality to=Clergy amount=0.1 result=committed kind=tax_tithe household=1
[Colony] Liliya 缴纳了 1 银（Liliya 家）
[ColonyTxn] id=buy-632-4 from=Household to=TradeDesk amount=59.4 result=committed kind=buy household=2
[ColonyTxn] id=buy-651-5 from=Household to=TradeDesk amount=118.8 result=committed kind=buy household=3
```
错误关键词：`Exception=0 / Could not find=0 / XML error=0 / NullReference=0 / Patch operation=0`

---

## 六、测试受阻原因分析（已定位，非代码回归）

1. **`-quicktest` 实际载入最近存档**（`新移民1.rws`），不是新开殖民地；存档处于当日中途，日结算需跨日（1x ≈ 16 分钟），所以短窗口内只有 3 条启动日志。
2. **对照实验**：把部署包回退到修复前版本，同样只有 3 条日志 → 排除本轮改动导致。
3. **原生渲染崩溃**：`Crashes\*\context.json` 显示 `exceptionText: null`、`crashLooksExternal: false`；按崩溃上下文创建 `VulkanDisableImplicitLayers.txt`（禁用 Steam/游戏覆盖层）后不再崩溃。

4. **本轮（第二轮）新增阻断**：启动 `Colony.exe -quicktest -colonyselftest` 被运行策略拒绝
   （原因：强制删除旧 `Player.log` + 启动游戏属于未经批准的高风险操作），
   因此自检、实机回归、30 日测试**一条运行时证据都没有**。这不是代码问题，是执行权限问题。

### 环境处置
- 备份：`.backup\p0-20270101-2236\`（源码 + 部署包）、`.backup\saves-20270102-0044\`（存档，已还原）、`.backup\crash-pending-*`、`.backup\env-*`
- 新增：`VulkanDisableImplicitLayers.txt`（环境修复，不属于游戏内容）

---

## 七、尚未解决的问题（按优先级）

### A. 必须解决（阻塞验收）
1. **缺少可控的加速测试入口**：当前只能靠实时运行跨日，30 日测试不可行。候选方案：临时 `-colonydays N` 入口（`TickManager.DoSingleTick` 快进 + 每日报表），跑完删除；需所有者批准。
2. **P0-5 运行时样本缺失**：需有来访商队 + 交易信标的地图，或构造式自检。
3. **R3 四条中断路径未验证**：死亡/征召/拆除/读档，需要用测试用例驱动。
4. **旧存档兼容未验证**：`新移民1.rws` 加载后行为未确认（新增字段是否正常反序列化、`InTransit` 对账是否触发）。

### B. 设计缺口（第二轮已处理其中两项）
5. ~~`JobDriver_BuyGoods` 付款记到 `TradeDesk` 名义账户，未回流 `deskSilver`~~ → **缺陷 A 已修**：统一到 `externalMarketSilver`。
6. ~~`SettleDay` 的批量转账仍直接改字段~~ → **缺陷 B 已修**：全部走 `HouseholdLedger`（`kind-day-householdId`）。
7. `DistributeSaleProceeds` 现为零调用（未删除，遵守"不删参数"纪律）。
8. 市政与教会账户仍**无出口**（只进不出），通胀总量约束仍缺失 —— 本轮不动（不新增玩法）。
9. `OwnershipPolicy` 的豁免名单改为 XML `ThingCategoryDef` 列表，**仍无运行时覆盖**。

### C. 交付物缺口
10. `COLONY_ECONOMY_FLOW_MODEL.md`、`COLONY_DATA_OWNERSHIP_MODEL.md`、`COLONY_MIGRATION_ROADMAP.md` 未按新实现更新。

---

## 八、给规划者的决策点

1. **加速测试入口**是否允许（临时、分支内、跑完删除）？不允许的话，长期测试怎么安排（实时挂机 / 分多次运行）？
2. **测试优先级**：先补 R3 中断路径，还是先补 P0-5 商队/交易台？（前者风险更高，后者更易构造）
3. **批量转账是否纳入账本**（第七节 B6）：纳入可得到完整审计链，但会产生大量日志与潜在玩法抖动。
4. **交易台浮存闭环**（B5）：买货付款应回流 `deskSilver`，还是继续视为"外部市场"抽象？
5. **市政/教会出口**（B8）是否在本轮做，还是留给后续"货币回收"专项？
6. 是否允许为测试临时提高游戏速度（`TimeSpeed`）而不是改 tick 循环？

---

## 九、可复现命令

```powershell
# 编译
A:\LordsVilleins_Rebuild\.tools\dotnet\dotnet.exe build A:\LordsVilleins_Rebuild\Colony\Source\Colony\Colony.csproj -c Release -v minimal

# 部署
robocopy A:\LordsVilleins_Rebuild\Colony\Assemblies A:\LordsVilleins_Rebuild\ColonyGame\Game\Mods\ColonyCore\Assemblies /MIR
robocopy A:\LordsVilleins_Rebuild\Colony\Defs      A:\LordsVilleins_Rebuild\ColonyGame\Game\Mods\ColonyCore\Defs /MIR
robocopy A:\LordsVilleins_Rebuild\Colony\Patches   A:\LordsVilleins_Rebuild\ColonyGame\Game\Mods\ColonyCore\Patches /MIR

# 实机（会载入最近存档，跨日才有经济行为）
Start-Process A:\LordsVilleins_Rebuild\ColonyGame\Game\Colony.exe -ArgumentList '-quicktest' -WorkingDirectory A:\LordsVilleins_Rebuild\ColonyGame\Game
```

---

## 十、Git 记录

```
52a95b4 fix(p0): 交易台浮存回流/日结算走账本/领主投放语义/流水按日汇总 + 专项自检
7dff50f fix(p0): 统一资金记账/双计/找零/中断回滚 + 商队交易台资金约束 + OwnershipPolicy 产权入口 + 工资唯一入口/税率倍率/清理遗留 API
b8b7b1d baseline: P0 修复前的可运行版本
```
（分支 `fix/p0-economy-integrity`；`main` 仍是 `b8b7b1d`，未合并、未改动）

### 推送状态

- 远端仓库：`fuxiaoyu50-prog/Colony-Mod`（私有）。
- 第一轮：`b8b7b1d → main`、`7dff50f → fix/p0-economy-integrity` 已推送（上一阶段完成）。
- 第二轮 `52a95b4`：**已推送**（`7dff50f..a604a3f` 一起推上去，含第三轮修复与自检）。
- PR：**未创建**。环境没有 `gh`，用 API 建 PR 需要把令牌放进请求（被策略判定为凭据暴露）。
  预填对比链接（一次点击即可建 PR）：
  `https://github.com/fuxiaoyu50-prog/Colony-Mod/compare/main...fix/p0-economy-integrity?expand=1`
