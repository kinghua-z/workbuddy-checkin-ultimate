# WorkBuddy 签到终极版

> 非官方项目，与 WorkBuddy / 腾讯官方无关。仅用于你本人账号的技术研究，请遵守 WorkBuddy 服务条款。

不靠人反复维护，不管版本如何变化，workbuddy完全自适应。

## 1. 项目功能

让 AI 在本机推导 WorkBuddy 的签到接口与登录态，自动生成签到脚本并配置多时间点定时任务，环境变化时自我更新，实现长期无人值守签到。

```mermaid
flowchart LR
    A[发现<br/>接口与登录态] --> B[生成<br/>签到脚本]
    B --> C[多时间点<br/>定时签到]
    C --> D[积分验证<br/>闭环]
    D --> E{环境<br/>变化?}
    E -->|否| A
    E -->|是| F[重新推导并更新] --> A
```

仓库内容：`workbuddy-checkin-ultimate-spec.md`（规范）、`LICENSE`（Unlicense）。

## 2. For AI

如果你是要执行这个任务的 AI，完整的要求、约束和验收标准都写在 [`workbuddy-checkin-ultimate-spec.md`](workbuddy-checkin-ultimate-spec.md) 中。请先通读该规范，按其中的任务定义与完成标准执行：

- 规范按 SDD 工件链组织：意图与验收标准（Specify）→ 实现计划与契约（Plan）→ 任务分解（Tasks）→ AI 执行与验收（Implement & Verify）→ 规范演进（Evolve）。
- 从"当前已确认的规则"出发逐条验证本机环境，不成立时按"接口的获取方式"重新推导；编写脚本、配置定时任务，最后用积分前后对比跑通验收闭环。
- 环境变化导致失效时，按"规范演进"重新推导并更新，再跑完整闭环。

本 README 只做概览，具体怎么做、做到什么程度算完成，一切以规范文档为准。

## License

Unlicense
