# 新会话续接提示词（上下文满 / 重开对话）

> 上下文快满时，先让当前 agent 做完下面这句再开新会话：
>
> ```text
> 上下文快满了。请先更新 .embedded/resume.md（10 行），提交已完成的代码，然后结束。
> ```
>
> 如果没来得及更新，新会话用下面的提示词重建。

```text
继续这个项目。先不要写代码，按顺序：

1. 读 {{SKILL_DIR}}/CORE.md 一次（稳定前缀，本轮不再重复读）。
2. 读 .embedded/resume.md（没有就直说，从代码、spec 和 git 重建）。
3. 读 docs/spec.md 第 1 段和第 3 段。
4. 读 docs/INDEX.md（只看相关部分）。
5. 读 .embedded/validation-log.md 最后 10 行；若超过 200 行或 8KB，先让旧内容归档到
   .embedded/archive/validation-log-YYYY-MM.md，只留最近 20 行 + 3 行摘要。
6. 跑 git status 和 git log -5 --oneline，核对代码实际状态。
7. 用五句话说清并等我确认：
   - 当前阶段与阶段内进度
   - 上一轮做了什么、做到哪
   - 下一步（具体到文件/函数/spec 条目号）
   - 未决问题
   - 与 resume.md 对不上的地方

对不上时：状态以代码和 git 为准，需求以 spec 为准，resume.md 只是索引。
如果发现项目还是旧技能结构，或没有 docs/spec.md：
先按 validation/onboard-prompt.md 对接，不要直接改代码。
确认后再动手。若 resume.md 缺失或明显过期，先用 10 行重建它。
之后每轮只追加动态内容（diff、命令输出、日志），不重贴 CORE / spec 全文。
```

## resume.md 模板（覆盖写，≤10 行）

```markdown
更新: 2026-12-15 17:50
阶段: 点亮 → 已过 L2，卡在 L3
本轮: 实现 F3（I2C 重试）已加超时，异常注入还没跑
下一步: 补 F3 的 NACK 注入用例，然后跑 T1
未决: 客户没说报警是声光还是上报（影响 F4）
决策: 重试 3 次退避 10/50/200ms（沿用旧项目，客户未要求）
坑: L3 寄存器 0x1F 回读总少一位，怀疑 SPI 读位序，未解
指针: docs/spec.md · docs/design.md · .embedded/bringup-log.md
```

规则：覆盖写不追加；未决单独一行；先提交代码再写快照。
