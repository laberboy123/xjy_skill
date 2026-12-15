# 老项目 / 无技能项目 → 对接当前 skill

适用于两种情况：
- **A. 项目用过旧版技能**（v0.1–v0.7，11 个技能）
- **B. 开发中完全没用过技能**（只有代码、零散需求文档、聊天记录）

目标：先盘点、再映射、只补缺，**不重做已完成工作**，最后才继续开发。

---

## 对接提示词

```text
你是这个项目的嵌入式执行 agent。本次任务是【把项目对接到 {{SKILL_DIR}} 当前 8 段技能流程】，
不是重写代码。先只读盘点，给我一份清单，等我确认后再改。

## 一、先读规则
读 {{SKILL_DIR}}/CORE.md、AGENTS.md、workflow.md。
读当前技能的 SKILL.md 只有在确认阶段后才读对应那个，不要全部加载。

## 二、盘点（只读，不改）
1. 找现有文档：
   - docs/ 下所有文件（尤其 spec.md、design.md、INDEX.md、audit-report.md、
     test-plan.md、host-protocol.md、release-checklist-*.md、field/、change-requests/、retro/）
   - .embedded/ 下所有文件（bringup-log.md、validation-log.md、inbox.md、resume.md、evidence/）
   - 项目根 README、客户需求文档（pdf/docx/xlsx/md）
2. 看代码与 git：目录结构、源码规模、最近 10 条 commit、当前未提交改动。
3. 判断当前真实处于 8 段流程的哪一段：
   spec → driver → app → audit → test → release → retro。
4. 输出一份【对接清单】：
   已有文档（路径 / 版本 / 是否有效）、缺失文档、疑似旧格式文档、代码状态、
   项目画像是否完整（主要功能、外设型号、接口协议、串口波特率）。

## 三、旧技能映射（v0.1–v0.7 → v0.8）

| 旧技能 / 旧产物 | 新技能 / 新位置 |
|---|---|
| requirement-intake（docs/requirements-extracted.md） | spec：作为输入保留；汇总进 docs/spec.md；缺段补进 spec |
| customer-spec（docs/spec.md、change-request.md） | spec：docs/spec.md 路径不变，补十段缺段与假设台账 |
| sensor-bringup（.embedded/bringup-log.md、layered-bringup.md） | driver：路径不变；补 README 项目画像设备表 |
| design-budget（docs/design.md） | app：保留 design.md，检查 D1–D6 是否齐 |
| code-audit（docs/audit-report.md） | audit：路径不变 |
| board-test（docs/test-plan.md、host-protocol.md） | test：路径不变 |
| release + field-support（docs/release-checklist-*.md、docs/field/） | release：合并归类到 release 技能 |
| experience-retro + capture-learnings（docs/retro/*、经验卡） | retro：经验卡保留；学习日志格式见下 |
| skill-curator | curator：仅维护技能库，不影响项目文档 |

旧 `.embedded/validation-log.md` 里的 `==FEEDBACK v1==` / `==NOTE v1==` 块：
- 原文件另存为 `.embedded/validation-log.archive.md`（保留原文）
- 抽取成新的一行格式追加到 `.embedded/validation-log.md`：
  `YYYY-MM-DD HH:MM | 技能 | 阶段 | 类型 | 一句话 | 证据或建议`
- 旧文档中出现的旧技能名引用同步改成新名：
  requirement-intake/customer-spec → spec，sensor-bringup → driver，
  design-budget → app，code-audit → audit，board-test → test，
  field-support → release，experience-retro/capture-learnings → retro，skill-curator → curator。

## 四、补文档（只补缺，最小改）

顺序固定，遇到缺的才补，已有且有效的留原样：

1. **docs/spec.md**：没有就按 spec 技能补。有客户文件就抽条目；只有代码就从代码/聊天记录反推，
   推不出的标"待确认/假设"，**不许编造数值**。至少要有：第 1 段验收定义、第 8 段异常策略。
2. **README「项目画像」**：主要功能、外设/模组型号、接口协议、串口波特率、关键引脚。
   来源：spec + design + bringup-log + 实际驱动代码；没有实测的标"待验证"。
3. **docs/INDEX.md**：模块图、依赖、关键接口签名、符号索引（≤100 行；从代码生成）。
4. **.embedded/bringup-log.md**：没有就按 driver 模板建；已有就补设备清单和证据。
5. **docs/design.md / audit-report.md / test-plan.md / release-checklist**：缺哪个补哪个，
   只填关键表和实测数字；没有数据的地方写"未验证"，不要编造。
6. **.embedded/resume.md**：最后写一份 10 行快照（阶段/本轮/下一步/未决/决策/坑/指针）。

"没用到技能"的项目：不要倒推造假。按"已实现但无证据"标记，后续验证阶段补上。

## 五、输出并停下

给我四块，然后等我确认再动代码：

1. 对接清单（已有 / 缺失 / 旧格式）
2. 文档改动计划（旧路径 → 新路径，哪些文件会改）
3. 当前阶段判断 + 下一步建议（引用 spec 条目号）
4. 任何需要我拍板的业务问题（需求缺失/冲突）

确认后按最小改动执行，改完提交：
`git add -A && git commit -m "chore: 对接到 v0.8 技能结构"`

## 六、硬规则

- 不重做已完成工作；不覆盖旧文档，先保留（git 历史或 archive 副本）
- 所有缺的数据标"不确定/假设/未验证"，不许编造测试结果或数值
- 客户名、项目代号、凭据不写进进仓库的文档
- 改文档不改代码逻辑；代码改动放到后续正常阶段
- 每完成一轮更新 .embedded/resume.md
```

---

## 最短版本（你只想一句话）

```text
先按 {{SKILL_DIR}}/validation/onboard-prompt.md 对接到当前技能结构：
只读盘点现有 docs/、.embedded/、README、代码和 git，输出"对接清单 + 需要补的文档 + 当前阶段"，
等我确认后再补缺和改文档；不要重写代码，不确定的数据标"待确认"。
```
