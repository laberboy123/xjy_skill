# 变更记录

## v0.8.3 — 2026-12-15

新增两段式提需求模板 `validation/request-template.md`：

- 稳定前缀（启动一次放缓存）：只放 `CORE.md` + `AGENTS.md`；`spec/design/INDEX` 只读相关片段，不进缓存前缀（避免文档变化导致前缀失效）。
- 每轮动态：当前阶段 / 本轮目标 / 输入 / 约束 / 完成定义；只发这一条，不重贴稳定前缀。
- 修正：停止条件优先于"直接执行"；提示词不再复述 CORE 里的通用工程底线；日志阈值写死（200 行或 8KB 归档，留 20 行 + 摘要）；固定四项输出。
- README 提示词入口更新。
## v0.8.2 — 2026-12-15

按“省 token”三项要求调整提示词与规则：

- **稳定内容真正进前缀**：`work-prompt.md` 明确第一条消息只放 `CORE.md` 稳定前缀，之后每轮不再重贴/重读；`context.md` 新增「前缀缓存的真实条件」（前缀不变才命中；动态内容只追加在末尾）。
- **通用工程常识归 CORE.md**：`work-prompt.md` 删除与 `CORE.md` 重复的通用底线（接口/超时/ISR 等），只保留本项目特有要求。
- **日志定期压缩归档**：`validation-log.md` 超过 200 行或 8KB → 归档到 `.embedded/archive/validation-log-YYYY-MM.md`，保留最近 20 行 + 3 行摘要；同步写入 `context.md`、`AGENTS.md`、`retro`、`workflow.md`、`resume-prompt.md`。
- `resume-prompt.md` 增加：先读一次 CORE；日志先检查是否需归档；每轮只追加动态内容。
## v0.8.1 — 2026-12-15

补充三类提示词，并更新技能流程入口：

- `validation/work-prompt.md`：首次开始开发版。明确没有 spec 时先用 `spec` 技能；老项目/无技能项目先走 `onboard-prompt.md`。
- `validation/resume-prompt.md`：上下文满后重开对话版。新增 `git status` / `git log` 核对；发现旧结构/缺 spec 时先走 onboarding。
- 新增 `validation/onboard-prompt.md`：老项目（v0.1–v0.7 旧技能）或开发中未用技能的项目如何对接 v0.8：只读盘点 → 旧技能/文档映射 → 只补缺文档 → 输出清单等确认；旧验证日志块另存 archive 并转一行格式。
- README 提示词入口更新。
## v0.8.0 — 2026-12-15

精简重构（解决臃肿与 token 消耗）：

- **合并 11 个技能为 7 个核心 + 1 个低频维护**：
  - `requirement-intake` + `customer-spec` → `spec`
  - `sensor-bringup` → `driver`（点亮 + 驱动实现）
  - `design-budget` → `app`（设计 + 应用实现）
  - `field-support` → 并入 `release`（交付 + 现场）
  - `experience-retro` + `capture-learnings` → `retro`
  - `skill-curator` → `curator`（低频，日常不加载）
- **新增信息架构** `context.md`：稳定层 `CORE.md` / 索引层 `templates/INDEX.md` / 检索层 / 验证层 / 缓存层。
- **新增** `CORE.md`（稳定层规则前缀，可缓存）、`templates/project-readme.md`（含项目画像）。
- **README 增加「项目画像」**：主要功能、外设/模组型号、接口协议、串口波特率，从 spec 与 bringup-log 提炼并随开发更新。
- **提示词精简**：`validation/work-prompt.md`、`validation/resume-prompt.md`；工作提示词加入按信息架构读取与日志/快照要求。移除旧的 `kickoff-prompt.md`、`feedback-format.md`（旧版在 git 历史中）。
- 各 `SKILL.md` 压到约 40–70 行，细节放同目录参考文档，按需读。
- `evals/cases.md` 精简为 16 条；清单版本 0.8.0。

> 更早版本（v0.1–v0.7）见 git 历史。
