# AGENTS.md

本仓库是嵌入式工程技能库。先读本文件，再按任务读**一个** `SKILL.md`；参考文档按需读，不要预加载。

## 核心流程

`spec`（需求）→ `driver`（点亮+驱动）→ `app`（设计+应用）→ `audit`（审计）→ `test`（测试）→ `release`（交付+现场）→ `retro`（复盘沉淀）

低频：`curator` 只用于维护技能库，日常任务不要加载。

## 省 token 的读法

1. 先读 `SKILL.md`（≤90 行）；需要细节再读同目录参考文件。
2. 不整篇读代码：`grep` → AST 骨架/前 40 行 → 只读相关函数与测试。
3. 工具先跑再压缩：只把失败项、计数、摘要给模型（如 `... | grep -E "error|warning|FAIL" | head -50`）。
4. 稳定规则（`CORE.md`）放 prompt 前缀用于缓存；动态内容（diff、日志）放后面。
5. 同一会话不重复读同一文件；`.embedded/resume.md` 是跨会话索引。
6. 日志定期压缩：`.embedded/validation-log.md` 超过 200 行或 8KB → 归档旧内容到 `.embedded/archive/`，只留最近 20 行 + 3 行摘要。

## 工作规则

- 先读技能再动手；按层/段推进，不跳层。
- 结论要证据（仪器读数、寄存器回读、日志、命令输出）；无证据必须标“假设”。
- 不改 `SKILL.md` 和模板；发现错了只记一行，走 `curator`。
- 产物写项目目录：`docs/` 交付物进仓库；`.embedded/` 本机不进仓库。
- 不写客户名、项目代号、凭据到任何进仓库的文件。
- 会话收尾按 `retro` 的一行格式记 `.embedded/validation-log.md`，并更新 `.embedded/resume.md`。

## 路径约定

`learnings/` 与 `evals/` 在仓库内；被单独安装时按顺序找：`$EMBEDDED_SKILLS_HOME` → 技能所在仓库根 → `~/.embedded-skills/`。

## 语言

中文；技术术语保留英文原文（WHO_AM_I、ACK、CPOL、DMA）。
