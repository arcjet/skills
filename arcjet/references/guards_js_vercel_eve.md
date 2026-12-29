# JavaScript Guard: Vercel Eve

Load [guards_javascript.md](guards_javascript.md) for the client, rules, labels, decisions, capture, and the shared `ArcjetDenialResult` shape. This file is only the Vercel Eve adapter. Do not also wrap with a sibling adapter.

Docs: https://docs.arcjet.com/guards/vercel-eve/

Imports depend on the installed Eve version. Use `@arcjet/guard/vercel-eve/v1` for Eve 1.x (available in `@arcjet/guard` 1.17.0+) and `@arcjet/guard/vercel-eve/v0` for Eve 0.x. The optional `eve` peer range is `>=0.34.0 <2`. Eve needs Node.js 24 or later.

Both paths export the same `guardTool`, `guardApproval`, `guardInbound`, and `eveAgentContext`. The `arcjetHooks` export is version-specific. The 0.x hooks load only on Eve 0.34–0.83. If you use hooks on Eve 0.84–0.91, upgrade to Eve 1.x and the `/v1` import. Eve 1.x reports tool results as `call.settled`; correlate the `eve.call` ID with the Guard record when you need the tool name.

A connection's tools have no local handler, so use `guardApproval` for enforcement. The request/response form ships in `@arcjet/guard` 1.11.0+.

`guardTool` throws `ArcjetDeniedError` for a policy denial or `ArcjetGuardUnavailableError` for an eligible availability failure that blocks. Eve reports the failure as `call.settled` on 1.x and `action.result` on supported 0.x versions. Opt in to a returned `ArcjetDenialResult` with `onDeny: "result"` so an `outputSchema` is not silently violated. `defineDynamic` / OpenAPI / MCP connections have no local `execute` – use `guardApproval`, not `guardTool`. `guardApproval` never throws; it returns Eve approval objects (`denied` / `rejected` / `allowed`). Eve 0.34+ request/response approval:

- **`approval` is one field.** It can be a function (request-time only) or `{ request, response }`. You cannot compose `guardApproval` with Eve's `always()` / `once()` / `never()`.
- Omit `response` and `guardApproval()` returns Eve's `ApprovalPolicy` function. Set `response` and it returns `{ request, response }` (`ApprovalConfiguration`).
- **`onAllow: "user-approval"`** parks the call for a human after the request-time gate.
- Optional `response` is `GuardApprovalResponsePolicy` against Eve's `ApprovalResponseContext`. Use it to authorize who may approve a parked HITL request (for example key a limit on `ctx.response.principal.principalId`). Eve releases before 0.69 expose the responder as `ctx.responder` instead. From Eve 0.69 the response policy also runs when a responder cancels the request (`ctx.response.decision` is `"approve"` or `"cancel"`), so its rules apply to cancels too: a responder it rejects can neither approve nor cancel. The request-time policy typically keys on `ctx.session.id` – split buckets, don't share one.
- Response-time ALLOW → `{ status: "allowed" }`. If the response policy denies the responder, or Arcjet is unreachable and `onGuardError` is `"deny"` (default), it returns `{ status: "rejected", reason }` and the approval stays pending. A rejection does not deny the tool.
- Request-time denials remain `{ type: "denied", reason }`. HITL clients answer with `cancel`, not `deny`.
- Fail closed by default (`onGuardError: "deny"`).

```typescript
import { launchArcjet, tokenBucket } from "@arcjet/guard";
import { guardApproval } from "@arcjet/guard/vercel-eve/v1";
import { defineOpenAPIConnection } from "eve/connections";

const arcjet = launchArcjet({ key: process.env.ARCJET_KEY! });
const sessionLimit = tokenBucket({
  bucket: "weather-session",
  refillRate: 5,
  intervalSeconds: 60,
  maxTokens: 5,
});
const approverLimit = tokenBucket({
  bucket: "weather-approver",
  refillRate: 5,
  intervalSeconds: 60,
  maxTokens: 5,
});

export default defineOpenAPIConnection({
  description: "Weather API",
  spec: "https://api.example.com/openapi.json",
  approval: guardApproval(arcjet, {
    action: "weather.fetched",
    rules: (ctx) => [sessionLimit({ key: ctx.session.id, requested: 1 })],
    onAllow: "user-approval",
    response: {
      action: "weather.approved",
      rules: (ctx) => [approverLimit({ key: ctx.response.principal.principalId, requested: 1 })],
    },
  }),
  operations: {
    allow: ["GetForecast"],
  },
});
```
