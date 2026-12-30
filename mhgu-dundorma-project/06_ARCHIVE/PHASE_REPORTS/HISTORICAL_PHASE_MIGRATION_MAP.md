# 历史 Phase 报告迁移与追踪映射表（HISTORICAL_PHASE_MIGRATION_MAP）

> 更新日期：`2026-12-30` | **零删除政策**：全部历史报告保留原位，仅在此建立统一追踪映射。

| 历史报告路径 | 核心成果与技术发现 | 失败 / 阻塞 / 遗留 | 映射到当前 TASK / BUG / 状态 |
|---|---|---|---|
| `docs/phase0_inventory.md` | 早期工作区、MH4U 与 GU 资源盘点 | 后续已演进为 Relink 主线，Forge 路线停止 | `SUPERSEDED`（基线迁入 `MASTER_PLAN.md`） |
| `docs/dundorma_npc_matrix.md` | 初版 NPC 职能与商店候选偏移 `0x55E4F8` | 部分旧地址与偏移后经 `phase92` 复核 | `TASK-0022` (`VERIFIED`, L1) / `TASK-0019` (`BLOCKED`) |
| `phase09/PHASE09_FINAL_REPORT.md` | 137 槽位初步审计、大长老殿离线转换产物 `elder_hall`、Mock 存档框架 | 无模拟器运行验证 | `TASK-0032` (`BACKLOG`), `TASK-0035` (`BACKLOG`), `BUG-0020` (`DEFERRED`) |
| `phase10/PHASE10_FINAL_REPORT.md` | `SCD→XFS` 转换器初版、`em_create` 反汇编、Relink DLL 初版 | 初版 XFS 含非原生 SCDX 尾部 | `SUPERSEDED` by `phase12` (`TASK-0008`), `TASK-0034` |
| `phase11/PHASE11_FINAL_REPORT.md` | ABI v17 DLL `ctypes` 测试、独立 XFS 验证器 | 发现 3/3 转换 XFS 含非原生尾部 | `SUPERSEDED` by `phase12` (`TASK-0008`) & `phase16` |
| `phase12/PHASE12_FINAL_REPORT.md` | 移除 SCDX 尾部实现严格原生 XFS；确认 137 怪物槽全占 (53 caller) | 无实机消费验证 | `TASK-0008` (`VERIFIED`, L2), `BUG-0020` (`DEFERRED`) |
| `phase13/PHASE13_FINAL_REPORT.md` | Relink 源码审计、DLL 加载流、`SpeciesActor::register` 扩容路径确认 | 仅源码级，未实机验证 | `TASK-0034` (`DEFERRED`, L1), `TASK-0036` (`DEFERRED`) |
| `phase14/PHASE14_FINAL_REPORT.md` | `0.29.0-preview` 阶段历史验证与 ABI 审计 | 后续宿主升级至 `0.30.0-preview` | `SUPERSEDED` by `phase15_rebaseline` |
| `phase15_rebaseline/BASELINE_030_REPORT.md` | 正式切换唯一目标宿主为 `MHGUXX-Relink 0.30.0-preview` (ABI v17) | — | 已纳入 `MASTER_PLAN.md` 固定基线 |
| `phase16/PHASE16_FINAL_REPORT.md` | Windows 真实 Relink DLL 加载 + `uPlayer::getLocalPlayer` 连续 3 帧只读调用 | — | `TASK-0037` (`VERIFIED`), 后续 `v6`–`v9.4` 继承 |
| `phase17/PHASE17_FINAL_REPORT.md` | 东多尔玛/大长老殿/XFS/G5 `10050001` POC 部署包 | 当时标记 `BLOCKED(Runtime)` | 东多尔玛主体 `SUPERSEDED` by `v6`–`v9.4`; `10050001` → `TASK-0033` |
| `phase18/PHASE18_FINAL_REPORT.md` | 人工实机验证基线与 `SpeciesActor` 预检 | `10050001` 与扩容未实机闭环 | `TASK-0033` (`BLOCKED`), `TASK-0034` (`DEFERRED`) |
| `phase18/PHASE18_SPECIESACTOR_PRECHECK.md` | `SpeciesActor::register` 静态预检 | 未做宿主 Actor 创建 | `TASK-0034` (`DEFERRED`, L1) |
| `phase182/PHASE182_FINAL_REPORT.md` | 4U BFGE 全解构 41/41 PASS；证实 GU 内含未激活 `v05` 遗留地图；127 NPC 无静态坐标；A/F/I 实证 | B1-B5 阻塞、欧版 `ja=0`、1 张 BC7 不支持 | `TASK-0007` (`CLOSED`), `TASK-0005`/`0010`/`0021`/`0030` (`DEFERRED`), `TASK-0019` (`BLOCKED`), `BUG-0013`/`0014` |
| `phase91a/PHASE91A_*.md` | 定位 P0-03 就座相机旧锚 `+0x5C0/+0x5D0` 并出包 `v9.1.0`；发现 `npc002 +0x104=180.002` | P0-01/02 当时 `BLOCKED`；过场相机仍沉地底 | `TASK-0026` (`REVIEW`), `TASK-0018` (`BLOCKED`), `BUG-0011` (`REOPENED`), `BUG-0012` |
| `phase92/NPC_IDENTITY_AND_LMT_EVIDENCE.md` | 发现 `com.arc:npcID` `lmt=102` 即 `com_0`，修复 `npc002` 错拼 `cct_1[61..65]` | 仍保留 `npc091/090/006/023` 候选 | `TASK-0017` (`VERIFIED`, L2), `TASK-0019` (`BLOCKED`) |
| `phase92/SHOP_DISPATCH_EVIDENCE.md` | 反汇编 `0x55E4F8`（`fid 2..36`，16 xref）与 `uNpc` 分发器 `0x6CEFA0..0x6CF140` | 实机 `fid` 对应与商店闭环待测 | `TASK-0022` (`VERIFIED`, L1), `TASK-0023` (`READY`) |
| `phase92/PHASE92_REPORT.md` | 交付 `v9.2.0` 双端包并 Windows 启动存活 | 随后在 `v9.3`/`v9.4` 继续演进 | `SUPERSEDED` by `v9.4.0` (`TASK-0037`) |
| `phase92/PHASE92_AGENT_HANDOFF.md` | 记录 Phase 9.2 中断前纪律、事实与阻塞 | — | 已整合进本总控系统与 `AGENT_REPORT_TEMPLATE.md` |
| `phase94/cutscene_bluebox_handoff.md` | 证实 4U 吃饭过场内置于 `v05a00_demo{,01,02}.arc`；GU 蓝箱缩小至 `a01/a03/a06/a11` | 过场未解包转换；蓝箱未唯一钉死 | `TASK-0009` (`READY`), `TASK-0024` (`BLOCKED`), `TASK-0004` (`BLOCKED`), `BUG-0008`, `BUG-0015` |
