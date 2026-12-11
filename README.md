# backend-cloud-labs

当前成果、验证与局限见 [现状与边界](docs/status.md)。

方案文档：[工程完善方案](<docs/engineering-plan.md>)（保留原方案署名的编辑版）。

后端服务与云原生实验集合。每项实验独立实现和验证，并记录负载、结果和适用边界。

**状态：E1–E4本地自动验收通过；E5未开工**（2026-10-09，Codex本次更新）

| 实验 | 目录 | 状态 |
|---|---|---|
| E1 导购服务 + 缓存一致性 | [`experiments/e1-shopping-guide`](experiments/e1-shopping-guide) | 真实 Redis 竞态/降级/恢复；推荐去重排序；strict/cache-first 对照完成 |
| E2 房间状态同步 | [`experiments/e2-room-sync`](experiments/e2-room-sync) | TCP/帧/重连；每连接输入队列与断线身份过期回收 |
| E3 表达式引擎 | [experiments/e3-rule-engine](experiments/e3-rule-engine) | AST/枚举求值与批量过滤通过；千至十万文档对照测量 |
| E4 调度器 | [experiments/e4-scheduler](experiments/e4-scheduler) | W10打分/装箱/抢占对比与race/vet通过 |
| E5 CMDB | — | 未开工 |

## 实验拆分

| 实验 | 验证重点 |
|---|---|
| 导购服务 + 缓存一致性 | 数据一致性、接口设计、降级 |
| 房间状态同步服务 | 长连接、状态同步、帧驱动 |
| 规则表达式求值引擎 | AST/字节码、性能、benchmark |
| 简化版调度器（打分、装箱、抢占）| 资源调度算法 |
| 配置项模型 + 关系图 + 变更审计 | 数据建模、图查询、变更管理 |

**重要边界**：这些实验共用基础组件（容器化、可观测、测试方法）能节省时间，但**共用组件不等于五个方向的专项能力都已覆盖**。每个实验的实际覆盖范围在其各自目录的 README 中说明，不做笼统声称。

## 技术栈

按实验而异：Go（E1、E2、E4、E5）和 C++（E3）。具体选型在各实验目录内说明。


第二轮评审代码与测试已提交 [2e69dbe](https://github.com/luckyrichor/backend-cloud-labs/commit/2e69dbe435b2daaf9ecac47627e3cf8870bea295)，对应 [来源与验证记录](docs/measurements/2026-10-08-review-followup.json)。历史报告的工作树描述保留测量时状态，已逐项核对其后对应的Git提交；不代表当前代码未提交。


2026-10-09第三轮：E1统一snake_case、注入时钟与本地缓存失败补偿；E2加IP准入和connected快照；E3加schema绑定数组slot及转换成本测量；E4加三场景对照。35个Go测试race与vet、真实Redis通过，Release/ASan/UBSan CTest3/3。边界与实际源码摘要见 [第三轮证据](docs/measurements/2026-10-09-third-review.json)，不得沿用旧报告为新接口/性能背书。

## E5 CMDB

[配置项、关系图和审计回溯](experiments/e5-cmdb/README.md)已实现；原计划五个实验均有独立验收入口。

当前开发交付：[P0 报告 v2（技术检查完成，CP1 待确认）](docs/P0交付报告-v2-2026-10-20.md)；[容器与复现命令](deploy/README.md)。
