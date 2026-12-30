# PROJECT_CONTROL_SYSTEM_INITIALIZATION_REPORT

> 生成时间：`2026-12-30` | 项目根目录：`F:\MHGUMOD\MHGU_G5_G10\`  
> 自动化校验：`00_PROJECT_CONTROL/build_and_validate_pcs.py --validate` → **9/9 PASS（0 errors）**  
> 本次任务性质：仅建立总控管理体系，**未修改**任何游戏代码、资源或历史报告，完成后立即暂停等待项目负责人确认。

---

## 1. 项目当前实际处于什么阶段？
- 项目处于 **S3：东多尔玛主城实机精修与总控落地阶段**。
- **基线差异（已如实记录）**：任务指令声明的开发基线为 `v9.0.0`（`47,487,326 B`）；实际工作区最新已构建安装的正式包为 **`v9.4.0`**（`dist/MHGU_Relink_Dundorma_v9.4.0.zip`，`47,527,095 B`，SHA256 `6354c7cf57bacb53747123e381737be05c54363feab8434402f12ceadfc188bd`）。
- 目标宿主固定为 **`MHGUXX-Relink 0.30.0-preview`**（Native ABI **`17`**），目标游戏 MHGU Switch `v1.4.0`。

## 2. 目前已经真正完成哪些功能？
- **已达 `VERIFIED` / `CLOSED` 共 10 项（38 项中）**，但严格按 `L0`–`L6` 区分验证等级：
  - **`L6`（完整实机验收及回归）**：`TASK-0001`（4 栋 4U 核心建筑合并主城）、`TASK-0002`（`lod=255` 与 144B 世界空间视锥防消失）。
  - **`L5`（局部实机验证）**：`TASK-0003`（餐桌吃前隐藏静态食物）、`TASK-0031`（世界地图双向切换卡片 ⑨↔①）。

## 3. 哪些功能只有源码、静态解析或构建验证？
- **`L1`（源码/反汇编）**：`TASK-0022`（`0x55E4F8` 设施分发器与 16 xref）、`TASK-0034`（`SpeciesActor::register` 预检）。
- **`L2`（静态解析/资源解构）**：`TASK-0007`（4U BFGE 全解构 41/41 PASS）、`TASK-0008`（严格原生无私有尾部 XFS 转换器）、`TASK-0017`（7 名 NPC `com_0` 骨骼 ID 精确匹配）、`TASK-0032`（大长老殿离线产物）、`TASK-0038`（总控系统一致性 9/9 PASS）。
- **`L3`（构建验证 + Win 启动存活，待完整实机 L5/L6）**：`TASK-0006`（西门出发口/道具箱触发）、`TASK-0011..0015`（5 项 NPC 外观/贴图/坐姿/朝向修复）、`TASK-0026`（P0-03 就座相机锚重定向）、`TASK-0028`（BGM 恢复无条件 `VA_VILLAGE_RESET`）、`TASK-0037`（`v9.4.0` 双端 8/8 回归 + Win `PID=39608` 启动存活）。
- **`L4`（仅 Mock/离线）**：`TASK-0035`（`DundormaExpansionSave` 数据结构）。

## 4. 哪些功能已经实机验证？
- 主城 4 栋建筑与主广场渲染（`L6`）、近/远距防消失（`L6`）、吃前隐藏静态食物（`L5`）、南街出生点（`L5` 局部）、前 6 名 NPC 中文名牌与基础对话（`L5` 局部）、世界地图进入东多尔玛（`L5`）、Windows Relink 进程加载与 4-GOT FS 拦截安装（`L5` 启动）。
- **Android 真机加载 `v9.4.0`**：`NEEDS_VALIDATION`（`BLOCKED(Runtime)`）。

## 5. 当前最严重的 10 个问题是什么？
1. **`BUG-0006`（P0 / `REOPENED`）**：东多尔玛地板下仍可见残留贝鲁纳 NPC。
2. **`BUG-0011`（P0 / `REOPENED`）**：吃猫饭过场镜头仍会拉至地板下。
3. **`BUG-0010`（P0 / `BLOCKED`）**：跨村切换 BGM 未立即硬切（`sSound::stopBgm` 未知）。
4. **`BUG-0009`（P0 / `REVIEW`）**：`v9.3` 跨村进入东多尔玛 BGM 静音（`FS:1/1/0`，`v9.4` 已修复待重测）。
5. **`BUG-0007`（P0 / `REVIEW`）**：西侧城门无法出发已接取任务（`v9.4` 已移坐标待重测）。
6. **`BUG-0001`（P0 / `REVIEW`）**：`v9.3` 看板娘背身且双手缺失（`v9.4` 已修待重测）。
7. **`BUG-0002`（P0 / `REVIEW`）**：`v9.3` 纳古力村少女白模且偏离炉火（`v9.4` 已修待重测）。
8. **`BUG-0003`（P0 / `REVIEW`）**：`v9.3` 男加工担当 `npc049` 绿框处不可见（`v9.4` 已修待重测）。
9. **`BUG-0004`（P0 / `REVIEW`）**：道具商偏在木桶旁未坐到绿框椅子（`v9.4` 已移坐标待重测）。
10. **`BUG-0008`（P1 / `BLOCKED`）**：西侧城门旁缺少可见 3D 蓝色猎人道具准备箱（候选 `a01/a03/a06/a11` 未最终钉死）。

## 6. 当前最重要的 10 项待办是什么？
1. 实机回归验证 `v9.4.0` 的 7 项 `REVIEW` 修复：`TASK-0006`、`TASK-0011`、`TASK-0012`、`TASK-0013`、`TASK-0014`、`TASK-0015`、`TASK-0028`。
2. `TASK-0016`：debug 构建抓地板下残留 NPC ID 并彻底清除。
3. `TASK-0026`：实机区分“就座菜单相机”与“吃饭过场相机”并修复下沉（`BUG-0011`）。
4. `TASK-0029`：反汇编定位 `sSound::stopBgm(fade=0)` 实现跨村 BGM 硬切。
5. `TASK-0004`：白名单逐个测试 `v01a00-{a03,a01,a06,a11}` 恢复 3D 蓝色道具箱。
6. `TASK-0023`：四大设施（道具屋/武具屋/加工屋/猫饭）端到端实机验收（含确认 `npc007` 是否屏蔽多余菜单）。
7. `TASK-0009`：从 `MH4U.cci` 提取 `v05a00_demo.arc`、`demo01`、`demo02`（吃饭过场）。
8. `TASK-0024`：将 4U 吃饭动作与猫饭模型接入 GU 厨房过场。
9. `TASK-0032`：大长老殿 `v00a01` 单机场景接入。
10. `TASK-0033` + `TASK-0035`：`10050001` 原版迅龙 G5 单机闭环与独立存档读写。

## 7. 哪些事项阻塞后续开发？
- `TASK-0006`（西门出发口）直接阻塞 `TASK-0033`（G5 任务闭环）。
- `BLK-0001`（地下残留 NPC）、`BLK-0003`（BGM 硬切）、`BLK-0004`（过场相机下沉）阻塞主城 `M3` 里程碑收口。
- `BLK-0006`（`v05a00_demo*.arc` 未提取转换）阻塞 `TASK-0024`（4U 吃饭过场）。
- `BUG-0014`（`v05` 遗留地图未激活）与 `BUG-0020`（137 怪物槽位全占）为长期架构阻塞，已如实延期并记录。

## 8. 哪些事项可以并行推进？
- `TASK-0009`（只读提取 `MH4U.cci` 的 3 个 `v05a00_demo*.arc`）
- `TASK-0029`（只读反汇编 `exefs/main` 的 `sSound::stopBgm`）
- `TASK-0018`（定向探针准备抓取 `npc002 +0x104` 写点）
- `TASK-0023`（编写四大设施实机回归核对表）

## 9. 下一阶段建议执行什么任务？
建议分两步推进（待负责人确认）：
1. **先收口 M3 主城稳定版**：用户实机测 `v9.4.0` → 并行解决 `TASK-0016`（地下 NPC）、`BUG-0011`（过场相机）、`TASK-0029`（BGM 硬切）、`TASK-0004`（3D 蓝箱候选）。
2. **再开启 M4**：并行推进 `TASK-0009`/`TASK-0024`（4U 吃饭过场）与 `TASK-0032`（大长老殿单机接入）。

## 10. 项目管理体系是否已经可以持续使用？
**是。** 全部核心文档与单源数据已落盘，后续任何 Agent 无需聊天历史即可通过读取：
- [MASTER_PLAN.md](00_PROJECT_CONTROL/MASTER_PLAN.md)
- [PROJECT_DASHBOARD.md](00_PROJECT_CONTROL/PROJECT_DASHBOARD.md)
- [TASK_REGISTER.md](02_TASK_TRACKER/TASK_REGISTER.md)
- [BUG_REGISTER.md](03_ISSUE_TRACKER/BUG_REGISTER.md)
- [AGENT_REPORT_TEMPLATE.md](05_AGENT_HANDOFF/AGENT_REPORT_TEMPLATE.md)

快速掌握全局状态并接力执行；每次更新 JSON 后运行 `python 00_PROJECT_CONTROL/build_and_validate_pcs.py --validate` 即可刷新仪表盘并完成 9 项一致性校验。
