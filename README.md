# WorkBuddy 签到终极版

> 非官方项目，与 WorkBuddy / 腾讯官方无关。仅用于你本人账号的技术研究，请遵守 WorkBuddy 服务条款。

workbuddy一更新就断档？ 协议一变定时任务就挂？ 再也不用担心这些问题，让Workbuddy自行解决。 不靠人反复维护，不管版本如何变化，workbuddy完全自适应。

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

如果你是要执行这个任务的 AI，请直接按照 [`workbuddy-checkin-ultimate-spec.md`](workbuddy-checkin-ultimate-spec.md) 执行。

## License

Unlicense
