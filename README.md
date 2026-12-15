# xjy_skill · 嵌入式工程技能库

给嵌入式 C 工程师的 agent 技能库：Linux / RT-Thread / FreeRTOS / 裸机。

核心是 8 段闭环：**需求 → 点亮 → 驱动实现 → 应用实现 → 审计 → 测试 → 交付 → 复盘沉淀**。
外围能力（现场支持、自动沉淀、技能维护）合并为薄参考或低频技能，避免臃肿。

## 核心流程

| 阶段 | 技能 | 产物 |
|---|---|---|
| 需求 | `spec` | `docs/spec.md` + 假设台账 + 冲突/缺口 |
| 点亮 + 驱动实现 | `driver` | `.embedded/bringup-log.md`、问题定位证据 |
| 设计 + 应用实现 | `app` | `docs/design.md`（预算/优先级/接口/协议） |
| 审计 | `audit` | `docs/audit-report.md` |
| 测试 | `test` | `docs/test-plan.md` |
| 交付（含现场） | `release` | `docs/release-checklist-v*.md`、`docs/field/*.md` |
| 复盘沉淀 | `retro` | 经验卡、`.embedded/inbox.md`、学习日志 |
| 维护（低频） | `curator` | `learnings` 提案，日常不加载 |

完整门禁与交接见 [workflow.md](workflow.md)。

## 信息架构（降 token 的关键）

不是“全量文档化”，而是**按任务动态组装**。详见 [context.md](context.md)：

| 层 | 放什么 | 怎么用 |
|---|---|---|
| **稳定层** | 工程规则、安全底线、审查清单、工具定义 | `CORE.md`，放 prompt 前缀并缓存 |
| **索引层** | 模块图、依赖图、接口签名、符号索引 | `docs/INDEX.md`，只回答“东西在哪” |
| **检索层** | 按 diff/调用链/影响子图取相关文件与函数 | AST 骨架、摘要、diff 代替全文 |
| **验证层** | 静态检查、单测、类型检查、依赖扫描 | 先跑工具；输出压缩后再给 LLM |
| **缓存层** | 稳定内容在前、动态内容在后 | 多轮与多 Agent 复用公共前缀 |

### 文档瘦身规则

- `SKILL.md` ≤ 90 行；细节在同目录参考文档，**按需读，不预加载**
- 一个事实只写一处；用表格，不重复长段“合理化”
- 不整篇读代码：先 grep / AST 骨架，再只读相关函数
- 工具输出先过滤：只回传失败项、计数、摘要
- 新会话先读 `.embedded/resume.md`，再按需读 `spec`/`INDEX`
- 日志定期压缩：`.embedded/validation-log.md` 超过 200 行或 8KB → 归档旧内容，留最近 20 行 + 摘要

## 文档落盘位置

```
<项目根>/
├─ docs/                     交付物，进仓库
│  ├─ spec.md                需求规格（十段）
│  ├─ design.md              预算 / 优先级 / 接口 / 协议
│  ├─ INDEX.md               索引层地图
│  ├─ audit-report.md
│  ├─ test-plan.md
│  ├─ host-protocol.md
│  ├─ release-checklist-v<版本>.md
│  ├─ field/<日期>-<问题>.md
│  └─ change-requests/
└─ .embedded/                本机工作区，不进仓库
   ├─ bringup-log.md
   ├─ validation-log.md      一行事件流
   ├─ inbox.md
   ├─ resume.md              10 行状态快照
   └─ evidence/{waveforms,regs,logs}
```

## 项目 README 必须包含「项目画像」

从**需求文档**（`docs/spec.md`）和**实际开发/点亮记录**（`.embedded/bringup-log.md`、`docs/design.md`）提炼，不要凭空写。新增器件、改协议、改波特率时更新。

| 项 | 内容 |
|---|---|
| 主要功能 | 一句话 + 3–5 条要点 |
| 外设 / 模组（型号） | 每个器件写：型号、用途、数量、是否已验证 |
| 接口与协议 | I2C / SPI / UART / USB / BLE / Wi-Fi 等，写地址/片选/引脚 |
| 串口波特率 | 每个串口写：波特率、数据位/校验/停止位、用途 |
| 关键引脚 | 复位、BOOT、中断、使能、供电 |
| 构建与烧录 | 工具链、命令、固件产物 |
| 已知限制 | 未实现项、验收缺失项 |

模板见 [templates/project-readme.md](templates/project-readme.md)。

示例：

```markdown
## 项目画像
- 主要功能：智能陪伴玩具控制板；8 轴动作、4 区触摸、声音/视觉基础识别
- 外设：
  | 型号 | 用途 | 总线/协议 | 地址/引脚 | 速率 |
  |---|---|---|---|---|
  | ESP32-S3 | 实时控制/通信 | UART | — | 115200 8N1 |
  | BMI270 | 六轴 IMU | I2C | 0x68 | 400 kHz |
  | SHT40 | 温湿度 | I2C | 0x44 | 400 kHz |
- 串口：调试口 UART1 115200 8N1；主控通信 UART0 460800 8N1
```

## 安装

| 方式 | 命令 | 说明 |
|---|---|---|
| skills CLI | `npx skills@latest add laberboy123/xjy_skill` | 70+ 宿主，复制文件，手动更新 |
| Claude Code 插件 | `/plugin marketplace add laberboy123/xjy_skill`<br>`/plugin install embedded-skills@embedded-skills` | 仅 Claude Code，自动更新 |
| clone + 软链 | `git clone git@github.com:laberboy123/xjy_skill.git ~/xjy_skill` | 所有宿主，`git pull` 即更新 |

## 提示词

- 两段式提需求（稳定前缀 + 每轮动态）：[validation/request-template.md](validation/request-template.md)
- 开始开发：[validation/work-prompt.md](validation/work-prompt.md)
- 上下文满后续接：[validation/resume-prompt.md](validation/resume-prompt.md)
- 老项目 / 无技能项目对接：[validation/onboard-prompt.md](validation/onboard-prompt.md)
- 稳定层前缀：[CORE.md](CORE.md)

## 与开源仓库的关系

结构借 addyosmani/agent-skills，证据纪律借 pstack，追问与共享词典借 mattpocock/skills；领域判据来自实际项目，经 `retro` 沉淀。
