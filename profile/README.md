# Ansible Ops MCP Suite

面向生产运维场景的 **AI + Human-in-the-Loop（人机协同审批）** 自动化运维平台：通过 MCP 协议赋能大模型执行只读巡检与变更提单，所有高危写变更由独立管理端双因素人工审批后下发至 AWX 执行，全链路留痕审计。

## 整体架构

```mermaid
flowchart LR
    AI["AI Client / LLM"] -->|MCP Protocol| MCP["ansible-ops-mcp<br/>(AI 接入与策略执行)"]
    Admin["运维管理员浏览器"] -->|HTTPS| WEB["ansible-ops-mcp-admin-web<br/>(Vue 3 + Element Plus)"]
    WEB -->|/api/**| API["ansible-ops-mcp-admin<br/>(Spring Boot 4 + Java 21)"]
    MCP <-->|Redis 策略热同步 & Kafka 事件| API
    MCP --> PG[(PostgreSQL)]
    API --> PG
    MCP -->|L0 只读直通| AWX["AWX / Ansible"]
    API -->|L1~L3 审批后触发| AWX
```

## 核心仓库导航

| 仓库 | 定位 | 技术栈 |
| :--- | :--- | :--- |
| [`ansible-ops-mcp`](https://github.com/<ORG>/ansible-ops-mcp) | AI MCP 服务端：L0 只读巡检直通、L1～L3 写操作提单与参数加密、Redis 策略毫秒级热刷新 | Java 21, Spring Boot, MCP, Redis, Kafka |
| [`ansible-ops-mcp-admin`](https://github.com/<ORG>/ansible-ops-mcp-admin) | 管理端纯 REST API 后端：变更审批工作台、策略规则管理、全链路审计、AOP 操作日志、后台账号认证 | Java 21, Spring Boot 4.2, MyBatis, Flyway, Redisson, Kafka |
| [`ansible-ops-mcp-admin-web`](https://github.com/<ORG>/ansible-ops-mcp-admin-web) | 管理端独立前端控制台：审批确认、AWX 任务日志查看、规则可视化编辑与 YAML 导入导出 | Vue 3, TypeScript, Vite, Element Plus, Pinia |

## 推荐部署顺序（K3s / Docker）

1. **`ansible-ops-mcp-admin`**：先启动管理端后端，自动完成 Flyway 建表、导入初始策略模板、发布 Redis 快照与创建 Kafka Topic；
2. **`ansible-ops-mcp-admin-web`**：部署前端控制台并配置 Traefik 同域分流 Ingress（`/api` → 后端，`/` → 前端）；
3. **`ansible-ops-mcp`**：最后启动 MCP 服务接入 AI 客户端，共享同一 `OPS_PLAN_ENCRYPTION_KEY` 与 `OPS_APPROVAL_PUBLIC_BASE_URL`。
