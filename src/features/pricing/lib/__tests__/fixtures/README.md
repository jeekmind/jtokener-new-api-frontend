# 计费表达式契约样例

`frontend-simulation.json` 是前端仓库内的固定测试数据，测试运行时无需后端源码或网络请求。

- 来源：New API 后端仓库的 `pkg/billingexpr/testdata/frontend_simulation.json`。
- 来源提交：`04dfcbb7128982d78b63a2ecb15f6d20c7305f44`。
- 同步日期：2026-12-08。
- 用途：验证浏览器计费模拟、请求倍率、固定价和价格档位展示与后端契约一致。

后端表达式语义或转换模板变更时，从相应后端版本复制完整样例到本目录，保留后端给出的预期值，并更新上述来源提交和同步日期。审查样例差异后，运行：

```sh
pnpm exec vitest run src/features/pricing/lib/__tests__/billing-expression.test.ts
pnpm run typecheck
```

同步时还应在对应后端版本运行 `pkg/billingexpr` 的 `TestFrontendSimulationContract`，确认同一组预期通过两端验证。前端测试通过本身不能证明当前部署的后端与该快照一致。
