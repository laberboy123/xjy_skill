# INDEX（索引层地图）

> 只回答“东西在哪”，不写全文。新增/删除文件、修改接口时更新。控制在 ≤100 行。
> 随代码变化更新，不进 prompt 缓存前缀（缓存层只缓存 `CORE.md`）。

## 模块图

```
app/      业务逻辑、状态机
  └─ services/  设备管理、协议、存储
        └─ drivers/  寄存器操作（不依赖业务）
tests/    主机侧单测
docs/     交付文档
```

## 依赖方向

- app → services → drivers → HAL / bus_ops
- drivers 不 `#include` 业务头文件
- 业务层不直接访问寄存器

## 关键接口签名

```c
struct bus_ops {
    int (*read)(void *ctx, uint8_t reg, uint8_t *buf, size_t len);
    int (*write)(void *ctx, uint8_t reg, const uint8_t *buf, size_t len);
    void *ctx;
};
```

| 接口/函数 | 文件 | 说明 |
|---|---|---|
| | | |

## 符号索引

| 符号 | 文件 | 用途 |
|---|---|---|
| | | |

## 测试入口

| 命令 | 覆盖 |
|---|---|
| `make test` | T0/T1 |

## 文档索引

| 文档 | 内容 |
|---|---|
| `docs/spec.md` | 需求规格 |
| `docs/design.md` | 预算/优先级/接口/协议 |
| `docs/test-plan.md` | 测试计划 |
| `docs/audit-report.md` | 审计 |
| `README.md` | 项目画像（功能/外设/协议/波特率） |
