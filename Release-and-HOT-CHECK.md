# Release and HOT-CHECK · 发布与验证

[Installation center](https://pillars-infra.github.io/network-gitops/) · [中文入口](https://pillars-infra.github.io/network-gitops/zh.html) · [Discussions](https://github.com/pillars-infra/network-gitops/discussions)

## Which event does what? 哪些事件会触发操作？

| Event / 事件 | Result / 结果 |
| --- | --- |
| Version tag / 版本标签 | Starts the component release workflow. A tag alone is not an installation receipt. 启动组件发布，不能据此认定已安装。 |
| Verified release / 通过验证的版本 | Select an immutable digest for a customer plan. 选择不可变摘要，生成客户升级计划。 |
| Customer request / 客户请求 | Verify the active writer, grant, digest and rollback target before applying. 执行前核对写入方、授权、摘要和回滚版本。 |
| Schedule / 定时检查 | Read accepted state and runtime observations only. 只读已接受版本与运行状态。 |
| Delivery completed / 交付完成 | Collect a fresh receipt and verify real traffic independently. 收集回执并单独验证真实流量。 |

Use the active customer installer for adopted resources. Never resume a retired writer to work around a failed check. A release notification is a prompt to evaluate customer policy. Automatic installation requires an enrolled customer and a verified version. This page describes the decision rules, not an assertion that automatic installation is enabled.

原生产品已接管的资源继续由原生安装器管理。版本通知只触发策略判断。只有已授权自动升级的客户才应进入安装流程。请分别核对发布、安装和功能验收状态。

## Public evidence · 公开证据

[PublicEdge v0.8.19](https://github.com/pillars-infra/public-edge-manager/releases/tag/v0.8.19) · [Build and verification](https://github.com/pillars-infra/public-edge-manager/actions/runs/49042438391)

| Check / 检查 | Required evidence / 验收依据 |
| --- | --- |
| PublicEdge | Parent and child NS agreement plus authoritative SOA on UDP and TCP. 父子区一致性和双协议权威应答。 |
| Among | Peer authorization, authenticated session and a response from the intended service. 对端授权、认证会话和目标服务应答。 |
| Advanced Fabric | Policy revision observed, datapath action and correlated flow. 策略版本、数据面执行与流量关联。 |
| HOT-CHECK | Dedicated subject, unique resources, negative isolation check, cleanup and readback. 独立主体、独占资源、隔离检查、清理与回读。 |

Publish only version, coarse result, scope and a public evidence link. Keep operational traces, identity mappings and private records with the customer. Reuse deterministic results only when dependencies and data match. Never reuse a historical result as a fresh live observation.

公开内容只包含版本、检查范围、粗粒度结论和公开证据链接。原始记录由客户保管。依赖和数据相同的确定性测试可以复用，实时检查必须重新取证。
