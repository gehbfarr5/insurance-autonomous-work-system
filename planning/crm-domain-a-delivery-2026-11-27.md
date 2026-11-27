# 领域 A「个人自建客户库（insurance-crm）」交付与版本记录

- **记录时间**：2026-11-27 18:45 CST
- **关联框架**：[项目总体框架 v0.2](../docs/02-project-framework-v0.2.md)（领域 A：客户经营）
- **独立代码仓库**：<https://github.com/gehbfarr5/insurance-crm>
- **当前发布版本**：`v1.0.0`（SemVer + Annotated Git Tag + `CHANGELOG.md`）

## 1. 交付定位与边界

按照总体框架对领域 A 的定位——「个人自建客户库被选作日常客户经营入口；公司『科技个险』仍用于公司侧客户管理与活动等安排，必要时按需录入，两者不要求机械镜像」——`insurance-crm` 承担个人侧客户主库、筛客外呼工作台、iPhone 双向同步与多 Agent MCP 中枢职责：

1. **个人客户主库（PostgreSQL 16，11 表）**：统一承载客户基础资料、保单汇总、仅追加沟通时间轴（`interactions`）与人工体感标签（`rapport_tag`）；身份证采用应用层 `AES-256-GCM` 加密存储与 `HMAC-SHA256` 查重。
2. **多端筛客外呼台（Desktop + Mobile）**：支持性别、年龄、总保费、地址、外呼防重呼状态筛选与排序；支持 `tel:` 一键直拨与挂断返回速记、一键复制完整 MUSE 信息卡，以及无确认弹窗的底部 Top-Layer 5 秒「撤销」Toast（覆盖快捷外呼、客户软删除与沟通记录删除）。
3. **MUSE / iCloud 双向同步复用**：复用 Reminders 路由规范与 CardDAV 原生分组/幂等备注格式，通过 `BASE` 快照 + `expected_etag` 执行 3-Way Diff 冲突仲裁，并严格隔离身份证/保费/保单等敏感字段不写入 iCloud。
4. **科技个险单账号核验与回写优先队列（Writeback-First）**：提供单账号会话状态胶囊与图形/短信验证码核验，所有回写任务经 `field_diff` 预览、人工批准、L0 OTA 指纹门禁及写后强制回读核验闭环。
5. **多 Agent Streamable HTTP MCP（`/crm-mcp`）**：按独立 Bearer Key 隔离身份与审计日志，暴露 16 个结构化业务工具。

## 2. 版本管理约定

- `insurance-crm` 仓库独立维护 `package.json` 版本号、`CHANGELOG.md` 及 `vX.Y.Z` Git Annotated Tag；
- 每次主版本或重要里程碑上线后，同步更新本仓库 `README.md` 与本交付记录索引，确保全生命周期项目文档与线上代码版本一致。
- 公开仓库严禁写入任何真实客户信息、访问令牌、Apple ID 或生产内网地址。
