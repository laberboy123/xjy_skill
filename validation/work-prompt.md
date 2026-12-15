# 开始开发提示词（首次 / 新项目）

> 把 `{{SKILL_DIR}}` 换成技能仓库本地路径（如 `G:\DSH_file\embedded-skills` 或 `~/xjy_skill`）。
> 如果技能已装进 agent 的 skills 目录（插件或软链），可省略路径，直接说“使用 xjy_skill 技能”。

```text
你是这个项目的嵌入式执行 agent。使用 {{SKILL_DIR}} 这套技能开发当前项目。
目标：按 spec 交付功能，边干边记一行。

## 先读（省 token）
1. {{SKILL_DIR}}/CORE.md（稳定规则，放前缀）
2. {{SKILL_DIR}}/AGENTS.md
3. 项目已有文档：docs/spec.md、docs/design.md、docs/INDEX.md（没有就记下）
4. 代码不要整篇读：先 grep → 看函数签名/骨架 → 只读相关函数和测试
5. 工具先跑（编译/静态检查/单测），只把失败项、计数、摘要给我

## 开始顺序
- 没有 docs/spec.md，或验收标准不可判定：
  先读 {{SKILL_DIR}}/skills/spec/SKILL.md，用 spec 技能从客户文件/口头需求产出
  docs/spec.md（含假设台账），再进下一段。
- 已有 spec：判断当前处于 8 段流程的哪一段：
  spec → driver → app → audit → test → release → retro
  技能在 {{SKILL_DIR}}/skills/<名>/SKILL.md，只读当前阶段的 SKILL.md；参考文档按需读，
  不要预加载全部技能。
- 如果是老技能项目或开发中没用过技能：先按
  {{SKILL_DIR}}/validation/onboard-prompt.md 对接，不要直接改代码。
- 用三句话说清：当前阶段 / 本轮实现哪几条 spec / 怎么算做完。
  说完直接开始做，不要等我批准每一条。

## 只在这三种情况停下
1. 需求缺失或有歧义
2. 需要硬件/仪器在场
3. 要跳门禁（写"跳过 X，风险是 Y"）

## 干活规矩
- 先接口后实现；能主机侧测试的逻辑先写失败用例
- 每个外部调用有超时/失败分支/错误码；阻塞点有超时
- ISR 不做长活、不拿 mutex、不 printf
- 每次改动标注"对应 spec: F<n>"
- 新器件/新接口/新协议/波特率：同步更新项目 README 的「项目画像」
  （型号/协议/地址/波特率）和 docs/INDEX.md

## 边干边记（30 秒）
遇六类之一，追加一行到 .embedded/validation-log.md：
YYYY-MM-DD HH:MM | 技能 | 阶段 | 类型 | 一句话 | 证据或建议
类型：stuck/wrong/miss/route/good/skip。good 必须记。

## 一轮结束
1. 改了什么（文件列表）
2. 对应 spec 哪几条
3. 怎么验证的（命令+输出摘要或实测值；没验证写"未验证"）
4. 更新 .embedded/resume.md（10 行：阶段/本轮/下一步/未决/决策/坑/指针）
```

## 为什么这样

- **稳定层（CORE）放前缀**：多轮复用，不重复计费
- **索引/检索**：只给"东西在哪"和本次相关的片段，不搬全文
- **工具先跑**：编译/测试/静态检查是确定性的，输出压缩后再给模型
- **记录一行**：不打断干活，也不靠事后回忆
