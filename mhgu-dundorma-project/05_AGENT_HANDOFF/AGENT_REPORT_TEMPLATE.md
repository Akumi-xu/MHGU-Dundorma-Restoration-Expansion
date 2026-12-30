# Agent 工作交接报告模板（AGENT_REPORT_TEMPLATE）

> 以后所有 Agent 完成任何开发、逆向或测试任务时，**必须**按以下 14 项完整提交，不得省略。

```markdown
# Agent Task Report — <TASK-XXXX>

1. **本次任务编号**：`TASK-XXXX`（关联问题：`BUG-XXXX`）
2. **本次目标**：一句话说明本次要达成且可验证的目标。
3. **修改文件**：列出新增/修改/备份的完整路径（严禁修改原版游戏与原版存档）。
4. **实际修改内容**：逐项描述关键代码/数据/偏移改动与原因（附函数名/字节偏移/断言）。
5. **新发现问题**：列出新发现问题并分配新 `BUG-XXXX` 编号（没有则写“无”）。
6. **已解决问题**：列出确实已解决的 `BUG-XXXX` 及证据；未实机验证不得关闭。
7. **未解决问题**：如实列出仍未解决、延期或 `UNKNOWN` 的事项。
8. **构建结果**：Win64 `.dll` 与 Android ARM64 `.so` 编译输出（warning/error 计数）、包路径、大小、SHA256。
9. **测试结果**：逐项列出执行的测试编号（`TC-XXXX`）与结果（PASS / FAIL / BLOCKED / NOT-TESTED）。
10. **验证等级**：严格按 `L0`–`L6` 填写，严禁将 `L1`–`L4` 冒充为 `L5`/`L6`。
11. **证据位置**：日志路径、截图路径、反汇编报告、SHA256SUMS 路径。
12. **回归结果**：8 项自动化回归结果 + 是否影响原版贝鲁纳村/存档/既有功能。
13. **对其他系统的影响**：说明对 `D01`–`D12` 其他领域的耦合影响。
14. **后续建议**：下一批推荐执行的 `TASK-XXXX` 及解除阻塞所需条件。
```

## 任务完成后强制同步规则

每次任务结束前，执行 Agent **必须**同步更新以下 5 处：
1. `02_TASK_TRACKER/TASK_REGISTER.json` & `.md`
2. `03_ISSUE_TRACKER/BUG_REGISTER.json` & `.md`（以及必要时的 `TECHNICAL_BLOCKERS.md` / `KNOWN_LIMITATIONS.md`）
3. `00_PROJECT_CONTROL/PROJECT_DASHBOARD.md`（重新运行 `python 00_PROJECT_CONTROL/build_and_validate_pcs.py --validate`）
4. `00_PROJECT_CONTROL/CHANGELOG.md`
5. 对应工作领域的证据/阶段报告

## 硬性纪律
- 发现新问题 → 必须新建 `BUG-XXXX`，不得混入旧问题。
- 原问题未解决 → 禁止关闭原 `BUG-XXXX` 或 `TASK-XXXX`。
- 任务被阻塞 → 必须写明**阻塞原因**与**具体解除条件**，状态置为 `BLOCKED`。
- 修改前 → 必须备份上一版本源码与安装树。
