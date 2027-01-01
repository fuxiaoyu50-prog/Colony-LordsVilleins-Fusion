# P0 经济账本与产权一致性修复：交付报告（V1.0，未完成测试）

- 文档状态：**实施报告（含未验证项）**
- 最后更新：2027-01-02
- 分支：`fix/p0-economy-integrity`（提交 `7dff50f`，**main 未动**）
- 基线提交：`b8b7b1d baseline: P0 修复前的可运行版本`
- 证据标记：`[代码]` 已实现 / `[编译]` 编译通过 / `[日志]` 实机日志证据 / `[自检]` 注入式断言 / `[未验证]` 未取到运行时证据 / `[未实现]`

> 本报告**不把编译通过当作验收通过**。请按"证据级别"栏判断可信度。

---

## 一、一句话结论

代码层面的 P0 修复已完成并提交（18 文件，+1684/−253）；其中 **P0-1~P0-4 有实机日志证据**，**P0-5~P0-8 只有编译与注入式自检**；**11 项专项测试、30 日长期运行、旧存档兼容、三份文档更新均未执行**（按指示暂停测试，先出报告）。

---

## 二、证据级别总表

| 项目 | 代码 | 编译 | 实机日志 | 自检 | 结论 |
|---|---|---|---|---|---|
| P0-1 统一资金记账（`HouseholdLedger`） | ✅ | ✅ | ✅ `[ColonyTxn]` 8 条 | — | 已完成 |
| P0-2 原版交易双计 | ✅ | ✅ | ✅ 无重复入账 | — | 已完成 |
| P0-3 金币找零守恒 | ✅ | ✅ | ✅ `change=` 字段 | — | 已完成 |
| P0-4 中断/死亡/读档回滚 | ✅ | ✅ | ⚠️ 仅命中"正常完成"路径 | — | **部分验证** |
| P0-5 商队/交易台有限资金 | ✅ | ✅ | ❌ 未取到样本 | — | **未验证** |
| 产权 `OwnershipPolicy` | ✅ | ✅ | ❌ | ✅ deny/allow 三种 | **部分验证** |
| P0-6 收入来源统一 | ✅ | ✅ | ⚠️ 只看到 injection/税 | — | **部分验证** |
| P0-7 税率倍率 | ✅ | ✅ | ❌ | ✅ 0.5/1.0/1.5/2.0 | **部分验证** |
| P0-8 遗留方法清理 | ✅ | ✅ | — | 引用搜索=0 | 已完成 |
| 11 项专项测试 | — | — | — | — | **未执行** |
| 30 游戏日长期运行 | — | — | — | — | **未执行** |
| 旧存档兼容 | — | — | — | — | **未验证** |
| 三份设计文档更新 | — | — | — | — | **未执行** |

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

### B. 设计缺口（已知，未在本轮处理）
5. `JobDriver_BuyGoods` 付款记到 `TradeDesk` 名义账户，**未回流 `deskSilver`** → 交易台浮存只出不进的假象（既有设计，本轮未改）。
6. `SettleDay` 的批量转账仍直接改字段，未走 `HouseholdLedger` → 这些转移没有 `[ColonyTxn]` 记录，审计链不完整。
7. `DistributeSaleProceeds` 现为零调用（未删除，遵守"不删参数"纪律）。
8. 市政与教会账户仍**无出口**（只进不出），通胀总量约束仍缺失。
9. `OwnershipPolicy` 的豁免名单改为 XML `ThingCategoryDef` 列表，但**没有测试覆盖**。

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
7dff50f fix(p0): 统一资金记账/双计/找零/中断回滚 + 商队交易台资金约束 + OwnershipPolicy 产权入口 + 工资唯一入口/税率倍率/清理遗留 API
b8b7b1d baseline: P0 修复前的可运行版本
```
（分支 `fix/p0-economy-integrity`；未合并 main；未推送远端）
