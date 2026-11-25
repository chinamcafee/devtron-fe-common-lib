# AGENTS.md — devtron-fe-common-lib（前端公共组件库）

> 本文件是本仓库的 AI 入口与硬约束；详细说明在 Develop 书 `repo-fe-common-lib`、`backend-error-codes`。

## 1. 定位与分支

- dashboard 依赖的 npm 组件库（表格、表单、Toast、弹窗、类型定义等）。
- 定制只落 **`rexyn-dev`**；基线 `7fab7bcc`（2026-10-28，上游 `develop`）。
- `origin` = `github.com/chinamcafee/devtron-fe-common-lib`；`upstream` 只读。

## 与 RexynOpsProjects 的关系

本项目不是独立的 Devtron 发行版，而是 **RexynOps 的执行层**。`DevtronProjects` 下所有仓库 fork 自上游 Devtron 并做深度二次开发，目的只有一个：把 Devtron 的应用交付与 K8s 集群资源能力，接进 `RexynOpsProjects` 这个"AI 全自主的公有云运维 Agent"。

```text
RexynDesktop（运维工作台 / HITL）
RexynControlPlane（编排 / 策略 / 审批 / 跨云 Provider）
        │  REST API / Webhook / GitOps
Devtron fork（k3s/k8s 应用交付控制平面）   ← 本项目
        │  Argo CD / Helm / K8s API
目标 k3s / k8s 集群
```

- **上游**：保持与 Devtron 官方仓库可同步；定制只落 `rexyn-dev`，不向上游提 PR。
- **下游**：RexynOps 通过 Devtron API（`/orchestrator/...`）、Webhook 与 GitOps 仓库获取事实、触发部署/回滚；RexynDesktop 可将 Devtron Dashboard 作为受管 Web 控制台打开（内置浏览器 / Browser Use），RexynControlPlane 则直接调用 API。
- **分工**：AI 推理、策略与审批、跨云采购、证据与审计在 RexynOps 侧；本项目只做**确定性执行与事实回传**，不内置 RexynOps 的模型与策略，也不替代 Argo CD。
- **契约**：跨边界以 Devtron HTTP API 与 `contracts/error-codes.yaml`（`businessCode`/`params`）为准；RexynOps 不直连 Devtron 数据库。
- **文档**：本仓库的定制与部署细节写在 `RexynDevtron-Develop-Book`；RexynOps 侧的系统设计写在 `RexynOpsProjects/docs/RexynOps-DevDocs`。

**本仓库的角色**：Dashboard 的组件与类型契约；RexynOps 不直接依赖它，跨端契约以 Devtron API 与错误码 YAML 为准。

## 2. 与 i18n 的关系（重要）

- **本库目前没有内置 i18n**：组件内部的英文文案由 dashboard 的运行时 DOM 兜底层（`AutoTranslate`）翻译。
- 因此本库不要新增"写死的中文"，也不要假设自己能被 `tx()` 包裹（本库是编译后的 npm 包，dashboard 的构建期插件管不到）。
- `ServerError` 的 `code: number` 是历史类型错配（后端实际返回字符串）；**不要改它的类型**，新增字段用 `businessCode`/`params`。
- `showError` 直接展示 `errors[].userMessage`；dashboard 已在 fetch 层完成本地化，本库无需感知语言。

## 3. 改动与发布

1. 改完先本地构建：`yarn build`（产物在 `dist/`）。
2. dashboard 通过 npm 包版本消费；联调时可临时 `yarn link` 或改 `package.json` 指向本地路径，**不要提交这类临时改动**。
3. 发版遵循语义化版本；破坏性改动必须同步 dashboard 的类型检查与构建。

## 4. 硬规则

- 不改 dashboard 正在使用的公共类型字段语义（只增不减）。
- 不在组件里硬编码中文；新增文案保持英文，由 dashboard 词典覆盖。
- 不引入与 React 19 / Vite 8 不兼容的依赖。
- 不改 `dist/` 产物（构建生成）。

## 5. 验证

```bash
yarn build
cd ../dashboard && npx tsc --noEmit && yarn build
```

## 6. 文档映射

| 主题 | 章节 |
| --- | --- |
| 组件库结构 | `repo-fe-common-lib` |
| 错误类型与展示链路 | `backend-error-codes` |
