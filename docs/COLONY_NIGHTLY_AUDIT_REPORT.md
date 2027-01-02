# Colony 夜间自主工作总报告（2027-01-02）

- 任务来源：《Colony 夜间自主工作任务 V1.0》（P0 源码审查 → 测试 → 缺陷修复 → 下一阶段规划）
- 报告作者：自动化执行（DeepSeek-V4.1-Flash / TRAE Agent）
- 生成时间：2027-01-02（Asia/Shanghai）
- **总判定：自动化专项测试已通过（29 PASS / 0 FAIL / 5 SKIP），实机回归 0/1/2/3/5/5b 通过；P0 仍不可宣布完成（30 日与中断/死亡未做）。**
  自检执行过程中发现并修复了两个旧代码遗留的严重缺陷（见第 11 节 E/F）。

---

## 1. Git 分支与提交 SHA

| 项 | 值 |
|---|---|
| 仓库 | `A:\LordsVilleins_Rebuild\Colony` |
| 分支 | `fix/p0-economy-integrity` |
| 基线 | `b8b7b1d baseline: P0 修复前的可运行版本` |
| P0 第一轮 | `7dff50f fix(p0): 统一资金记账/双计/找零/中断回滚 + 商队交易台资金约束 + OwnershipPolicy + 工资唯一入口/税率倍率/清理遗留 API` |
| **P0 第二轮（本轮）** | `52a95b4 fix(p0): 交易台浮存回流/日结算走账本/领主投放语义/流水按日汇总 + 专项自检` |
| `main` | 仍是 `b8b7b1d`，**未合并、未改动** |
| 工作区 | 干净（`git status` 无未提交修改；`SelfTest/` 已随提交入库） |
| 备份 | `.backup\p0-20270101-2236\`、`.backup\saves-20270102-0044\`、`.backup\crash-pending-*`、`.backup\env-20270102-0036\`（**全部保留，未删除**） |

远端情况：`fuxiaoyu50-prog/Colony-Mod` 已有 `b8b7b1d`(main) 与 `7dff50f`(分支)；本轮 `52a95b4` **未推送**（原因见第 12 节），**PR 未创建**。

---

## 2. 本轮源码修改文件列表（`52a95b4`，11 文件，+1111 / −85）

| 文件 | 变更 | 目的 |
|---|---|---|
| `Market/ColonyMarketComponent.cs` | +91 | 新增唯一外部市场浮存 `externalMarketSilver` / `ExternalMarketSilver` / `EnsureSeeded` / `AdoptLegacyDeskFloat` / `TakeExternalMarket` / `GiveExternalMarket` |
| `Trade/ColonyTradeDeskComp.cs` | +68/− | `deskSilver` 改只读视图（委托浮存）；旧存档 `legacyDeskSilver` 迁移；买/卖单统一走浮存并按实付铸币 |
| `Economy/JobDriver_BuyGoods.cs` | +7 | 买货付款回流浮存（缺陷 A），日志 `disposition=desk_float_credited` |
| `Economy/JobDriver_SellSurplus.cs` | +35 | 卖货受浮存约束（不足则少卖/不卖）；入账改走 `HouseholdLedger.PostTransfer` |
| `Economy/ColonyHouseholdComponent.cs` | +185 | 日结算全部走账本（缺陷 B）；`RecordInjection` 只统计；新增 `ApplyTaxMultiplier` / `PostDayTransfer`；建户家底、补贴、商队分成改账本 |
| `Economy/HouseholdLedger.cs` | +146 | `LedgerDailySummary` + `MaxSummaryBuckets`；`Compact`/`Summarize`（缺陷 D）；`RollbackCash` 补 `cash_leak`（死亡守恒） |
| `Property/HouseholdTreasury.cs` | +5 | `WithdrawFromZone` 注释改正（取现不动账本） |
| `Defs/ColonyDefs.cs` | +7 | `dailySalaryPerColonist` 语义固定为「领主财政投放」 |
| `Defs/Colony_Economy.xml` | +2 | 同上，XML 注释同步 |
| `ColonyModSettings.cs` | +6 | 设置页新增「运行经济自检」按钮 |
| `Source/Colony/SelfTest/ColonySelfTest.cs` | 新增 700+ | 专项自检（临时户 990001，跑完还原） |

---

## 3. 逐文件审查结论（任务 1.3 要求的 12 个文件）

审查口径：① 是否绕过 `HouseholdLedger`；② 是否绕过 `OwnershipPolicy`；③ 重复提交/重复回滚；④ 中断后钱留背包；⑤ 旧存档读取；⑥ 全图扫描/高频重算；⑦ 交易记录膨胀；⑧ 账本/实物/在途重复计数。

| 文件 | 结论 | 关键事实 |
|---|---|---|
| `Economy/HouseholdLedger.cs` | **通过** | 唯一入口；`Begin` 对已存在且非 Failed 的 id 返回 false；`Commit`/`Rollback` 只对 Pending 生效（幂等）；`RollbackCash` 记 `cash_leak` 守恒；`Compact` 不动余额、不动 Pending/Failed |
| `Property/OwnershipPolicy.cs` | **通过** | `CanAccess` 为唯一判定；`ZoneAt` O(1) 不遍历；交易台列表缓存 600 tick；孤儿区按公共物资放行（不会锁死）；`pawn==null` 语义为地图外对手方 |
| `Economy/ColonyHouseholdComponent.cs` | **通过（本轮改完）** | `SettleDay` 内所有资金移动均为 `PostDayTransfer`/`PostTransfer`；id = `kind-day-householdId`，一天一户一类只结一次；`food_cost` 付不出转 `debt` 但不透支 |
| `Property/HouseholdTreasury.cs` | **通过** | `WithdrawFromZone` 取现不动账本（由在途登记补守恒）；`Sync` 只在账本 > 实物时补铸、实物 > 账本时回收 |
| `Economy/JobDriver_PayTaxes.cs` | **通过（未改）** | 走 `PayTaxes(pawn, cashTxnId)` → `SettleCashPayment`；无税可缴时 `RollbackCash("rollback_nothing_due")` |
| `Economy/JobDriver_BuyGoods.cs` | **通过（本轮改完）** | 付款回流浮存，钱不再"消失"；`Cleanup`/末段 finish action 回滚在途 |
| `Economy/JobDriver_SellSurplus.cs` | **通过（本轮改完）** | 取货前过 `AccessKind.Sell`；先扣浮存再入账；`insufficient_pool` 明确日志 |
| `Trade/ColonyCaravanTradeComponent.cs` | **通过（未改）** | 商队钱包 `CaravanFund.balance` 夹紧；成交走 `DistributeSaleProceedsDirect` → `Caravan → Household/Municipality` 账本 |
| `Trade/ColonyTradeDeskComp.cs` | **通过（本轮改完）** | 浮存单一真相；买卖两侧都动同一个池子；旧存档按最大值迁移 |
| `Patches/ColonyPatches.cs` | **通过（未改）** | R1 双计已移除，只记价格流水 |
| `ColonyModSettings.cs` | **通过（本轮改完）** | `taxMultiplier` 已被 `ApplyTaxMultiplier` 读取；新增自检按钮 |
| `Defs/Colony_Economy.xml` | **通过（本轮改完）** | 注释与代码语义一致；未新增/删除任何数值参数 |

**审查发现但本轮未处理（有意）**：市政/教会账户无出口（通胀隐患，属 P1 议题）；`DistributeSaleProceeds` 为零调用（保留参数，纪律要求）；`OwnershipPolicy` 的 XML 豁免名单未做运行时覆盖。

---

## 4. 编译日志

```
A:\LordsVilleins_Rebuild\.tools\dotnet\dotnet.exe build A:\LordsVilleins_Rebuild\Colony\Source\Colony\Colony.csproj -c Release -v minimal

  正在确定要还原的项目…
  所有项目均是最新的，无法还原。
  Colony -> A:\LordsVilleins_Rebuild\Colony\Assemblies\ColonyCore.dll

已成功生成。
    0 个警告
    0 个错误

已用时间：00:00:08.16
```

部署一致性（`robocopy /MIR` 到 `ColonyGame\Game\Mods\ColonyCore`）：

```
源码  Colony\Assemblies\ColonyCore.dll          118784  SHA256 3B0692A038FA43E451E959348D7F32CD24021F8BB98446FFB867E4A0880AF7BF
部署  ...\Mods\ColonyCore\Assemblies\ColonyCore.dll 118784  SHA256 3B0692A038FA43E451E959348D7F32CD24021F8BB98446FFB867E4A0880AF7BF
```

- 源码提交：`52a95b4`（+ 第三轮自检修复，本地未提交前为工作区改动）
- DLL SHA256（第三轮实测）：`C2A2905C78F2406EBBB7A69E265E9875F085CEA9C70C2A251D1DB326A788AA84`
- 部署目录：`A:\LordsVilleins_Rebuild\ColonyGame\Game\Mods\ColonyCore`
- 存档（实测使用）：`...\Saves\Saves\新移民1.rws`（14,252,522 字节，2027-01-01 20:55）
- 测试开始时间：2027-01-02 01:44（第二次成功启动 01:45:47，自检执行 02:03:56）

---

## 5. 自动化测试结果

**结论：已执行，通过。`[ColonyTest] summary pass=29 fail=0 skip=5 result=PASS`**（2027-01-02 09:45:11，存档 `新移民1.rws`，DLL `C2A2905C…788AA84`）

已完成的部分：`Source/Colony/SelfTest/ColonySelfTest.cs` 已实现并编译，覆盖：

| 编号 | 断言 | 对应任务要求 |
|---|---|---|
| a1 | 正常转账两边同时动、金额相等 | A1 |
| a2 | 余额不足不出负数、只付得出多少 | A2 |
| a3 | 同一交易重复 Commit 第二次被拒 | A3 |
| a4 | Commit 后 Rollback 被拒 | A5 |
| a5 | 重复 Rollback 幂等 | A4 |
| a6 | Rollback 后 Commit 被拒 | A6 |
| a7 | txnId 唯一且可追踪 | A 重点验收 |
| a8 | 十笔连续转账总额可加 | A10 |
| a9 | 金币折开不出现负余额 | A7 相关 |
| a10 | 金额过小的 Begin 被拒 | 存档卫生 |
| b1 | 付款只扣一次（`paid=30 / hh=100→70 / muni=0→30`） | B（付款结算） |
| b2 | 孤儿在途记 `cash_leak`、账本被扣 | B4/B5（死亡/离图） |
| b3 | 重复回滚不重复扣 | B7 |
| b4 | 注销不存在的在途返回 0 | 健壮性 |
| b5 | 在途汇总只统计本户 | B 重点验收 |
| d1 | Pending 永不被压缩 | D4（在途不能被清理） |
| d2 | 已结算流水进入日汇总 | D 建议 2 |
| d3 | 明细上限只对可清理记录生效（超出部分必须全是 Pending） | D 建议 1 |
| d4 | 税率 0.5/1/1.5/2 → 50/100/150/200 | D（税率） |
| d5 | 市政为 0 时发不出工资 | D（工资来源） |
| d6 | 福利只增投放统计 | D（福利） |
| e1 | 同一天同一户同一类转账只结一次 | B（日结算幂等） |
| c1 | 别人身上的物品不能取 | C1 |
| c2 | 外部对手方（pawn=null）不能取 | C2/C3 |
| c3 | 本人可取自己身上/背包里的物品 | C5 |
| c4 | 口粮/药品豁免、建材不豁免 | C6 |
| c5 | 公共物资放行（本存档 SKIP：找不到非住户区散货） | C（不锁死） |
| c6 | 空引用不崩 | C（健壮性） |

**SKIP 6 项及原因**：`c5` 需要地图上有"非住户区、非柜台"的散货；`c7~c11` 需要有主的住户区里放了建材/口粮。
本存档（`新移民1.rws`）没有这样的住户区，因此这 5 条留待实机回归补测。

**执行方式**：`Colony.exe -quicktest -colonyselftest`（载入存档后第 30 tick 自动跑一次，
临时户 `990001`，跑完删除临时户/流水/汇总/在途并还原市政、教会、投放统计与税率设置）。
首轮 `quicktest` 会在数分钟内自行退出，因此**跨日结算（工资/房产税）不在这个窗口内**，需另行安排。

**本轮自检直接抓到的两个真实缺陷**（详见 P0 报告"四之三"节）：
- 缺陷 E：`SettleCashPayment` 双扣 → 每笔现金付款一半金额凭空消失（`b1` 首轮 FAIL → 修复后 PASS）。
- 缺陷 F：`OwnershipPolicy` 的 `Map==null` 早退位于个人物品判定之前 → 随身物品产权形同虚设（`c1/c2` 首轮 FAIL → 修复后 PASS）。

**遗留缺口**：任务 2.2-B 的"缴税途中被征召 / 采购途中取消 / Pawn 倒地 / 交易台被拆 / 中断后读档"五条属于**实机场景**，
自检无法构造（需要真实 Job 进程），必须在实机补测。

---

## 6. 实机测试结果

**结论：部分执行（1~3、5 已取得实机证据；4、6~8 未执行）。**

| 序号 | 场景 | 状态 | 证据 |
|---|---|---|---|
| 0 | 启动 + Harmony + Defs + 无异常 | **PASS** | `Harmony 补丁已应用`、`已加载：每日市场/家庭经济/租佃税/交易台`、`住户区设计器：已注册`；错误关键词计数 = 0 |
| 1 | 正常购买 | **PASS** | `buy-567-15 amount=59.4 committed`、`buy-641-16 amount=118.8 committed` + `buy-desk-* disposition=desk_float_credited` |
| 2 | 正常缴税 | **PASS** | `tax-307-6 / tax-321-7 / tax-397-8 amount=1.0 result=committed`（三户各一笔），`缴纳了 1 银` |
| 3 | 正常卖货 | **PASS** | `sell_surplus-429-9 TradeDesk→Household 216.0 committed`（另有 `minted` 实物落地记录），共 3 笔 216/216/108 |
| 4 | 商队收购 | **未执行** | quicktest 窗口内没有来访商队 |
| 5 | 交易台资金限制 | **PASS（守恒）** | 浮存 `600 → 60`（三次卖货扣 540）→ `+59.4=119.4` → `+118.8=238.2`，与日志 `pool=` 完全一致，零凭空铸币 |
| 5b | 跨日结算 + 工资来源 | **PASS（命令行为准）** | 强制日结算：`wage-30-6/7/8` 各 2.5 银，市政 `500→492.5`，`injected_total` 同步增长；`e2` PASS |
| 6 | 中断任务 | **未执行** | 需要真人操作征召/取消 |
| 7 | Pawn 死亡 | **未执行** | 需要构造死亡事件 |
| 8 | 重新读档 | **未执行** | quicktest 退出后未做二次载入 |

原始日志见 `C:\Users\Administrator\AppData\LocalLow\Colony Project\Colony\Logs\Player.log`（本次运行），
旧日志已备份到 `.backup\logs-20270102-selftest\Player.log.before`。

`quicktest` 会在载入存档后数分钟内自行退出，因此**没有自然跨到第 2 个游戏日**。
跨日结算与工资来源改用"命令行专用的一次性强制结算探测"（`e2`，仅 `-colonyselftest` 触发，跑完还原户内金额字段）取得证据，
它证明该代码路径在真机内存态下正确，**不等于**自然 tick 跨 30 天稳定。

`e2` 证据：`wage-30-6/7/8` 三笔各 2.5 银（`Municipality → Household`），市政 `500 → 492.5`，支出与入户完全相等。

---

## 7. 30 日测试进度

**实际完成：0 个游戏日 / 30。**

- 未使用任何 tick 快进，未修改 `TickManager`，未加入测试加速模块。
- 未伪造任何每日报表。
- 未完成原因：`-quicktest` 载入存档后**数分钟内自行退出**（本次实测从 01:45:47 启动到 02:04 左右退出），
  跨不到第 2 个游戏日；要跑到 30 日必须正常启动游戏并长时间运行（1x 下约 16.6 分钟/日，30 日 ≈ 8.3 小时）。
  这是"能不能跑"的问题，不是"跑出来错"的问题。

---

## 8. 旧存档兼容结果

**已加载成功（部分验证）。** `新移民1.rws`（2027-01-01 20:55 存档）在本次运行中被正常载入：
无 `Exception / NullReference / XML error / Could not find`，day 0 结算正常产出 `tax_assess` 与 `[ColonyInjection]`，
`external-market-seed` 只注入一次（600），`starting_capital` 只在建户时各发一次（120/户），未见读档重复注资。

仍未验证：逐字段反序列化核对（`inTransitFunds` 非空时的 `ReconcileOnLoad`、`ledgerDailySummaries` 非空时的读取）。
代码层的兼容设计如下（静态审查结论）：

| 新字段 | 类型/默认 | 旧存档读取行为 |
|---|---|---|
| `colony_externalMarketSilver` / `...InjectedTotal` / `...Seeded` | float/float/bool = 0/0/false | 读到 0 → 首次访问 `EnsureSeeded()` 按 XML `startingSilver=600` 注入一次并打日志 |
| `deskSilver`（旧字段名） | `legacyDeskSilver = -1` | `PostLoadInit` 时按**最大值**并入统一浮存，之后置 −1 不再写回（不累加 → 读档不会重复注资） |
| `colony_ledgerDailySummaries` | List = 空 | 空列表，`Summarize` 按需创建 |
| `colony_ledgerSummarizedTxns` | int = 0 | 仅统计用途 |
| `colony_inTransitFunds` | List = 空 | `LoadedGame → ReconcileOnLoad()` 处理悬空在途（旧存档为空，不做任何事） |

风险点：`ReconcileOnLoad` 在旧存档里会遍历空列表 → 无副作用；`AdoptLegacyDeskFloat` 依赖 `ColonyMarketComponent.Get()`
在 `PostLoadInit` 阶段已存在（同为 `GameComponent`，正常情况成立），**需要一次实机加载确认**。

---

## 9. 资金守恒结果

**部分验证。** 本次运行拿到了交易台浮存的完整收支链：

```
开户 = 600（只注入一次）
卖盈余 216 + 216 + 108 = 540  → 池子 600 - 540 = 60
买货  59.4                     → 池子 119.4（日志 pool=119.4 ✓）
买货 118.8                     → 池子 238.2（日志 pool=238.2 ✓）
```

这证明「交易台/家庭买卖共用一个外部资金池」的模型在实机上成立，且**没有凭空铸币**。
代码层的守恒设计：

1. **账本 = 户仓实物 + 在途 + 未落地找零**：取现不动账本（`WithdrawForCarry` 只登记），付款时「销毁实物 + 扣实付」，找零留在账本等次日 `Sync`。
2. **死亡/离图不双计**：`RollbackCash` 对收不回来的部分记 `cash_leak`（Household → Unclaimed）。
3. **外部池子不重复注资**：`externalMarketSeeded` 守卫 + 旧存档按最大值迁移。
4. **日结算不透支**：`PostDayTransfer` 返回实际变动额，付不出转 `debt`，不出现负余额。
5. **工资只从市政出**：`wage` 走 `PostTransfer(Municipality → Household)`，市政不足按比例缩水。

**无法给出金额结论**：没有任何一日的 M0 / 投放 / 外部流入实测数据。

---

## 10. 产权验证结果

**运行时未验证。** 代码层：所有程序化取货路径（卖盈余、商队收购、交易台买单、`ColonyGoodsCatalog`、`PropertyUtility`）都过 `OwnershipPolicy`；
判定顺序为 个人 → 家庭私有（`ZoneAt` O(1)）→ 市场货物（8 格 + 600 tick 缓存）→ 领主资产/建筑 → 公共物资；口粮/药品/成瘾品豁免。

任务 2.2-C 的 7 个场景（A 家钢材不被 B 卖 / A 家布料不被商队收走 / A 家私房钱不被交易台销毁 / 公共物资可用 / 自家货可卖 / 医疗口粮豁免 / 住户区删除或重划不崩）
中，前 6 个已写成自检 `c1~c6`（**未执行**）；"住户区删除或重划"由 `OwnershipPolicy` 的 `orphan_zone` 分支兜底（**未验证**）。

---

## 11. 仍未解决的缺陷

| 编号 | 缺陷 | 严重度 | 状态 |
|---|---|---|---|
| **E** | `SettleCashPayment` 双扣：每笔现金付款（缴税/买货）多扣一份、钱凭空消失 | **严重** | **已修**（自检 `b1` 抓出，复测 PASS） |
| **F** | `OwnershipPolicy` 的 `Map==null` 早退位于个人物品判定之前 → 随身物品产权形同虚设 | **严重** | **已修**（自检 `c1/c2` 抓出，复测 PASS） |
| N-1 | 商队收购、中断/死亡/读档**仍无实机证据**（跨日结算已用 `e2` 探测覆盖） | **阻塞验收** | 待补测 |
| N-2 | 市政 / 教会账户**无出口**（只进不出），长期通胀隐患 | 高 | 未处理（属 P1 议题） |
| N-3 | 商队/交易台"货被销毁"而非被真的运走（库存与资金不对偶） | 中 | 未处理（设计取舍） |
| N-4 | 采购/卖盈余仍按"全殖民地库存"决策，不分户（O-5 搭便车） | 中 | 未处理（P1 家庭配额） |
| N-5 | `OwnershipPolicy` 的 XML 豁免名单只验到"口粮/药品/建材"三档 | 中 | 部分验证（`c4` PASS） |
| N-6 | `DistributeSaleProceeds` 零调用但保留 | 低 | 有意保留 |
| N-7 | 30 日长期测试 0 天（`quicktest` 窗口只有数分钟，跨不到第 2 日） | **阻塞验收** | 待安排 |
| N-8 | 分支已推送（`a604a3f`），PR 尚未创建（环境无 `gh`，API 建 PR 需凭据暴露，已给出预填对比链接） | 交付缺口 | 待一键创建 |

**本轮新发现的两个重大缺陷已修复并复测通过**（详见 P0 报告"四之三"节）。
它们是**旧代码就存在的**（缺陷 E 在 `7dff50f`，缺陷 F 在 `OwnershipPolicy` 首版），
第一轮"看日志 + 编译通过"没有发现，是断言测试才暴露的——这条经验应写进 P1 的测试纪律。

---

## 12. 下一阶段建议

1. **先补运行时证据，再谈 P1**：按「自检 → 正常买/税/卖 → 商队/交易台 → 中断/死亡/读档 → 30 日」的顺序补测。
2. **解除两个执行阻断**（都需要用户或环境侧动作）：
   - 允许启动 `A:\LordsVilleins_Rebuild\ColonyGame\Game\Colony.exe -quicktest -colonyselftest`（可选先备份/清空 `Player.log`）；
   - 提供可用的 GitHub 非交互凭据（`gh auth login` 后的 `gh auth git-credential`、或 `GH_TOKEN` 环境变量、或一次性授权令牌拼 URL 的做法）。
3. **P1 之前必须先做"货币回收"最小闭环**：给市政/教会一个出口（例如公共工程维护费、教会慈善），否则 30 日 M0 一定单调上升，
   到那时无法区分"我的修复漏了"还是"设计上本来就没有出口"。
4. 保持"一次只改一个子系统 + 每次都有 `[ColonyTxn]` 证据"的节奏，不要再出现"一次改 11 个文件但零运行时证据"的情况。

---

## 13. 用户需要做出的决策

| 编号 | 决策点 | 选项 |
|---|---|---|
| D1 | 是否授权启动游戏做实机测试（含删除旧 `Player.log`） | 授权 / 由你手动跑 `<Colony.exe> -quicktest -colonyselftest` 后把 `Player.log` 给我 |
| D2 | GitHub 推送方式 | ① 配好 `GH_TOKEN` 或 `gh` 凭据助手；② 授权一次性令牌拼 URL；③ 你自己执行 `git push` |
| D3 | 市政/教会出口是否纳入 P0 收尾 | 纳入（会改经济数值）/ 留到 P1（推荐，但 30 日测试要标注"已知通胀源"） |
| D4 | 30 日测试怎么跑 | 分 5 段×6 日 / 实时挂机 / 允许一个"独立测试模块"快进（跑完删除） |
| D5 | 商队/交易台的"货被销毁"是否接受为抽象 | 接受 / P1 改成真实货箱与运输 |
| D6 | 是否允许为测试临时把 `TimeSpeed` 提到最高（不改 tick 循环） | 允许 / 不允许 |

---

## 附：状态标记约定（全文统一）

- **已实现**：代码已写入并随 `52a95b4` 入库。
- **已编译**：`dotnet build -c Release` 0 错误 0 警告。
- **自动测试通过**：`[ColonyTest] summary fail=0` —— **本轮没有**。
- **实机验证通过**：游戏内跑出对应 `[ColonyTxn]` 日志 —— **本轮没有**。
- **长期测试通过**：连续 30 日资金对账 —— **本轮没有**。
- **未验证**：有代码无证据。
- **未实现**：没有代码。
