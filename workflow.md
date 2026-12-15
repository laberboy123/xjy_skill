# 工作流（8 段闭环）

```
需求(spec) → 点亮+驱动(driver) → 设计+应用(app) → 审计(audit) → 测试(test) → 交付(release) → 复盘(retro)
                     ↑__________________ 退回 __________________|
```

## 阶段与门禁

| 阶段 | 技能 | 入口 | 出口产物 | 门禁 | 不通过退回 |
|---|---|---|---|---|---|
| 需求 | `spec` | 客户文件/口头需求 | `docs/spec.md` + 假设台账 + 冲突/缺口表 | 验收可判定；客户确认；冲突/缺口语义收敛 | 访谈 / 补抽 |
| 点亮+驱动 | `driver` | 板子可用 | `.embedded/bringup-log.md`；设备表（写入 README 项目画像） | L0–L6 出口全过；ID 可复现；异常可恢复；1h 无丢帧 | 留在本层 |
| 设计+应用 | `app` | spec 确认 + 点亮通过 | `docs/design.md`；应用代码 + T0 用例 | 预算/优先级/接口三表齐全；T0 可跑 | 回 `driver` 接口层 |
| 审计 | `audit` | 代码可编译 | `docs/audit-report.md` | 告警清零；P0/P1 有结论；优先级/加锁/栈水位三表有实测 | 退回实现 |
| 测试 | `test` | 审计通过 | `docs/test-plan.md` + 报告 | T0/T1 全绿；T2 自动出报告；T3 对齐 spec 第 1 段 | 退回应用/驱动 |
| 交付 | `release` | 回归通过 | 交付包 + 发布清单 + 回滚演练记录 | 版本可追溯；回读确认；回滚已演练；分批阈值已定 | 退回测试 |
| 复盘 | `retro` | 项目收尾 / 卡点解决 / 会话结束 | 经验卡 + 规则 + 简历条目 + `.embedded/validation-log.md` 一行 | 至少一条可复用规则；日志已记 | 当场重填 |

## 文档落盘

```
docs/                     交付物，进仓库
  spec.md                 spec 技能
  design.md               app 技能
  INDEX.md                索引层地图
  audit-report.md         audit 技能
  test-plan.md            test 技能
  host-protocol.md        test 技能
  release-checklist-v*.md release 技能
  field/<日期>-<问题>.md   release 技能（现场）
  change-requests/        spec 技能
.embedded/                本机工作区，不进仓库
  bringup-log.md          driver 技能
  validation-log.md       回溯/学习日志（一行事件流）
  inbox.md                待办收件箱
  resume.md               10 行状态快照（新会话续接）
  evidence/{waveforms,regs,logs}
```

规则：技能目录里的文件是**模板，只读**；要用就复制到上面位置再填。

## 交接（只保留关键接口）

| 上游产物 | 下游消费者 | 用在哪 |
|---|---|---|
| spec 第 1 段（验收） | `test` T3 | 客户用例 |
| spec 第 8 段（异常） | `app` D5、`release` 现场 | 失败模式、降级 |
| driver 设备表 | `app` 接口/`README` 项目画像 | 器件型号、协议、地址 |
| `app` D2 优先级表、D3 接口、D4 协议 | `audit` A2/A4、`test` 打桩 | 核查与 mock |
| `audit` P0/P1 | `test` / 交付评审 | 合入门禁 |
| `test` 报告 | `release` 清单 | 发布门禁 |
| `release` 信息包 | `retro` / `curator` | 回流判据 |

## 会话收尾（必须）

1. 追加一行到 `.embedded/validation-log.md`：

   `YYYY-MM-DD HH:MM | 技能 | 层/阶段 | 类型 | 一句话 | 证据或建议`

   类型：`stuck` / `wrong` / `miss` / `route` / `good` / `skip`

2. 覆盖写 `.embedded/resume.md`（≤10 行）：阶段 / 本轮 / 下一步 / 未决 / 决策 / 坑 / 指针。
3. 日志压缩：`.embedded/validation-log.md` 超过 200 行或 8KB → 归档到 `.embedded/archive/`，留最近 20 行 + 3 行摘要。

> `good` 也要记：只记问题会让判据越改越严，且失去“该退役哪些”的对照组。
