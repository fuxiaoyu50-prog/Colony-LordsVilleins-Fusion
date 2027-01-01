# Colony —— 把《Lords and Villeins》的经济与产权体系移植进 RimWorld

> 非官方、个人研究向项目。仓库内只有文字资料（开发日志、系统分析、设计笔记），**不包含任何游戏本体文件、DLL 或美术资源**。

## 这个项目在做什么

把 RimWorld（本地副本 1.7）改造成一个**独立运行的游戏「Colony」**（不是模组：独立目录、独立 exe、独立用户数据目录），
然后把《Lords and Villeins》最核心的三件事搬进去：

1. **家庭（户）是经济主体** —— 每个家庭有自己的钱袋、资产、税负、住房；
2. **私有权** —— 家庭有自己的地块（住户区）、私产、私房钱，别人拿不走；
3. **自由市场** —— 价格随供需浮动，居民自己买卖，商队来收购，税与工资构成财政循环。

## 仓库内容

| 文件 | 内容 |
|---|---|
| [开发日志.md](开发日志.md) | 从「独立副本」到「真实搬钱」的完整实施记录：每个系统的设计取舍、实现位置、踩过的坑、实机日志证据、已知缺陷与下一步路线 |
| [游戏分析-Lords与RimWorld.md](游戏分析-Lords与RimWorld.md) | 两款游戏的功能 / 玩法 / 特点拆解，各自的经济与 AI 结构，以及「融合」时的可行边界与风险 |
| [文件位置清单.md](文件位置清单.md) | 源码、Defs、产物、日志、备份的实际路径与常用命令 |

## 待讨论（Issues）

设计上最需要外部意见的 5 个问题已开成 Issue，欢迎直接在那里讨论：

1. [#1 户账本 + 户仓对账模型会不会长期漂移？](https://github.com/fuxiaoyu50-prog/Colony-LordsVilleins-Fusion/issues/1)
2. [#2 多个自定义 JobGiver 插入 ThinkTree 后，如何避免挤掉原版需求？](https://github.com/fuxiaoyu50-prog/Colony-LordsVilleins-Fusion/issues/2)
3. [#3 私产拦截挂在 ForbidUtility.IsForbidden 上是否覆盖足够？](https://github.com/fuxiaoyu50-prog/Colony-LordsVilleins-Fusion/issues/3)
4. [#4 通胀控制：缺口 + 上限 + 价格因子反噬够不够？](https://github.com/fuxiaoyu50-prog/Colony-LordsVilleins-Fusion/issues/4)
5. [#5 是否允许玩家锁定某户的住宅，避免自动分配打乱布局？](https://github.com/fuxiaoyu50-prog/Colony-LordsVilleins-Fusion/issues/5)
6. [#6 缺陷：记账约定不一致 / 税率倍率死参数 / 工资双来源（架构审计发现）](https://github.com/fuxiaoyu50-prog/Colony-LordsVilleins-Fusion/issues/6)

> 每个 Issue 都已附上 V1.0 架构审计的补充结论（注释），可直接对照代码复核。

## 一句话现状
已落地：每日供需价格、户账本与租佃税、缴税 / 采购 / 卖盈余三条跑腿循环、商队向居民收购、金银双币结算、
工资与房产税、住户区（玩家划区 + NPC 自主认领 + 搬家）、私产取用拦截、户仓实物对账、缴税与买货的「真实搬钱」。

未落地：卖货收钱与商队付款的物理化、工分制工资、工作台/商铺的家庭经营权、法律与阶层（L&V 的政体层）。

## 设计文档（V1.0）

> 均为**设计稿**：未实现部分已逐条标注（`[代码]` / `[日志]` / `[设计]` / `[未实现]` / `[未验证]`），
> 「编译通过」不作为「玩法闭环」的证据。

| 文档 | 内容 |
|---|---|
| [COLONY_MASTER_DESIGN_V1.md](docs/COLONY_MASTER_DESIGN_V1.md) | 总体设计：定位、玩法循环、五层系统、与 L&V 及《边境新村》的对应、领主化身、设计红线、引擎约束 |
| [COLONY_SYSTEM_DEPENDENCY_MAP.md](docs/COLONY_SYSTEM_DEPENDENCY_MAP.md) | 系统依赖图：硬依赖 / 软依赖 / 可并行组 / 开发先后 / 依赖反模式 |
| [COLONY_DATA_OWNERSHIP_MODEL.md](docs/COLONY_DATA_OWNERSHIP_MODEL.md) | 数据所有权：土地 / 建筑 / 经营权 / 劳动者四权分离，以及当前实现的五个所有权漏洞 |
| [COLONY_ECONOMY_FLOW_MODEL.md](docs/COLONY_ECONOMY_FLOW_MODEL.md) | 经济流：全部货币生成点与回收点的代码位置、四条重复生成货币的路径、通胀监控指标与阈值 |
| [COLONY_AI_SCHEDULING_MODEL.md](docs/COLONY_AI_SCHEDULING_MODEL.md) | AI 调度：原版生存 AI 与 4 个经济 JobGiver 的协作现状，以及「家庭级任务调度器」设计 |
| [COLONY_MIGRATION_ROADMAP.md](docs/COLONY_MIGRATION_ROADMAP.md) | 路线图：真实搬钱收尾 → 可观测性/调度器 → 工分制 → 家庭经营 → 阶层与法律 → 王朝 / 征召 |
