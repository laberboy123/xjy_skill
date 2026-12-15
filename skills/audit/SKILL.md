---
name: audit
description: 嵌入式 C 代码审计。当驱动或应用代码要合入、出现 HardFault/随机死机、改动栈/优先级/互斥锁/内存或交付前体检时使用。检查内存申请、栈溢出、线程优先级、互斥锁、非法地址、阻塞与泄漏。
---

# 代码审计（A0–A7）

## 先跑机器，再人眼（顺序固定）

1. 编译告警清零（`-Wall -Wextra -Wshadow -Wconversion`）
2. 静态分析：`cppcheck`、`clang --analyze` / `-fanalyzer`
3. grep 高危 API：`malloc|free|memcpy|strcpy|sprintf|alloca|TODO`
4. 才人工读逻辑

命令与 grep 清单见 `commands.md`。

## A0–A7 逐层判据

| 层 | 查什么 | 通过判据 |
|---|---|---|
| **A0 内存** | 动态申请生命周期 | 运行期不申请；每处判空；free 后置 NULL；ISR 不申请；DMA 对齐+cache 处理 |
| **A1 栈** | 溢出 | 实测峰值 ≤ 配置 70%；不计入 printf 峰值 = 不合格 |
| **A2 优先级** | 分布 | 先有优先级表；唯一；截止期越短越高；CPU 占用实测；configMAX_SYSCALL_INTERRUPT_PRIORITY 匹配 |
| **A3 锁** | 互斥配置 | 先对选型；ISR 不能 take mutex；有加锁顺序表；持锁不阻塞；关中断实测（建议 <20µs） |
| **A4 非法地址** | 指针 | 外部输入进指针前校验；memcpy 带长度；判空；对齐；寄存器 volatile |
| **A5 时序** | 阻塞 | 每个阻塞点有超时；无忙等；ISR 无 delay/printf/长循环 |
| **A6 错误/资源** | 失败路径 | 每条失败路径有处理；fd close；状态机 default；assert release 行为明确 |
| **A7 可观测** | 诊断 | 错误计数、复位原因、栈/堆水位有出口 |

## 报告规则

- 每条必须有**位置（文件:行）**和**触发条件**；写不出触发条件降为 P3 或删掉
- 严重度只有 P0–P3（见 `audit-report.md`）
- 不写“建议加强”这类不可执行的句子

## 产物

`docs/audit-report.md`（模板 `audit-report.md`，含优先级表、栈水位表、加锁顺序表）

## 参考（按需读）

- `commands.md`：编译参数、静态分析、grep 高危、FreeRTOS/RT-Thread/裸机栈与 CPU 测量、HardFault 现场（CFSR/HFSR/MMFAR/addr2line）

## 出口

- 告警清零；P0/P1 每条有结论（修复/接受/延期+责任人）
- 三张表有实测数字
- 新问题记一行到 `.embedded/validation-log.md`
