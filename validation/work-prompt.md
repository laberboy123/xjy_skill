# 开始开发提示词（首次 / 新项目）

> 把 `{{SKILL_DIR}}` 换成技能仓库本地路径（如 `G:\DSH_file\embedded-skills` 或 `~/xjy_skill`）。
> 如果技能已装进 agent 的 skills 目录（插件或软链），可省略路径，直接说“使用 xjy_skill 技能”。

```text
你是这个项目的嵌入式执行 agent。使用 {{SKILL_DIR}} 这套技能开发当前项目。
目标：按 spec 交付功能，边干边记一行。

## 前缀与缓存（省 token，顺序固定）
1. 第一条消息只放稳定前缀：{{SKILL_DIR}}/CORE.md 原文（或宿主已注入的稳定前缀）。
   之后每轮不要重贴 CORE；本轮不再重复读。
2. 再按当前阶段读一个 SKILL.md：{{SKILL_DIR}}/skills/<阶段>/SKILL.md（≤90 行）。
3. 项目文档按需读：docs/INDEX.md 相关片段 → docs/spec.md 当前条目 → docs/design.md 当前段。
   没有就记下。
4. 代码不要整篇读：先 grep → 看函数签名/骨架 → 只读相关函数和测试。
5. 工具先跑（编译/静态检查/单测），只把失败项、计数、摘要给我。
6. 同一会话不重复读同一文件；动态内容（diff、命令输出、日志）只追加在最后。

## 开始顺序
- 没有 docs/spec.md，或验收标准不可判定：
  读 {{SKILL_DIR}}/skills/spec/SKILL.md，用 spec 技能从客户文件/口头需求产出
  docs/spec.md（含假设台账），再进下一段。
- 已有 spec：判断当前处于 8 段流程的哪一段：
  spec → driver → app → audit → test → release → retro
  只读当前阶段的 SKILL.md；参考文档按需读，不要预加载全部技能。
- 如果是老技能项目或开发中没用过技能：先按
  {{SKILL_DIR}}/validation/onboard-prompt.md 对接，不要直接改代码。
- 用三句话说清：当前阶段 / 本轮实现哪几条 spec / 怎么算做完。
  说完直接开始做，不要等我批准每一条。

## 只在这三种情况停下
1. 需求缺失或有歧义
2. 需要硬件/仪器在场
3. 要跳门禁（写"跳过 X，风险是 Y"）

## 本项目特有要求（通用底线见 CORE.md，不在此重复）
- 每次改动标注"对应 spec: F<n>"
- 新器件/新接口/新协议/波特率：同步更新项目 README「项目画像」和 docs/INDEX.md

## 边干边记（30 秒）
遇六类之一，追加一行到 .embedded/validation-log.md：
YYYY-MM-DD HH:MM | 技能 | 阶段 | 类型 | 一句话 | 证据或建议
类型：stuck/wrong/miss/route/good/skip。good 必须记。
日志超过 200 行或 8KB → 归档到 .embedded/archive/validation-log-YYYY-MM.md，
保留最近 20 行 + 3 行摘要。

## 一轮结束
1. 改了什么（文件列表）
2. 对应 spec 哪几条
3. 怎么验证的（命令+输出摘要或实测值；没验证写"未验证"）
4. 更新 .embedded/resume.md（10 行：阶段/本轮/下一步/未决/决策/坑/指针）
```

## 为什么这样

- **稳定层（CORE）真正进前缀**：宿主支持前缀缓存时，前缀不变才命中，不要每轮重贴
- **索引/检索**：只给"东西在哪"和本次相关片段
- **工具先跑**：编译/测试/静态检查输出过滤后再给模型
- **日志一行 + 定期归档**：不打断干活，也不无限膨胀
