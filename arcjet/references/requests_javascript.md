# JavaScript/TypeScript request protection

## Contents

- [What request protection is](#what-request-protection-is)
- [Installation](#installation)
- [Architecture: why things go where they do](#architecture-why-things-go-where-they-do)
- [Framework-specific setup](#framework-specific-setup)
- [Choose rules](#choose-rules)
- [Framework-specific `protect()` calls](#framework-specific-protect-calls)
- [Decision handling](#decision-handling)
- [Deprecations](#deprecations-and-removals)
- [Key patterns](#key-patterns)

## What request protection is

Request protection inspects HTTP requests – headers, IP, body – to enforce security rules on API routes, form handlers, and server-rendered pages. Each web framework has a dedicated Arcjet adapter that knows how to extract the request metadata.

## Installation

Pick the adapter for the project's framework, then install it with whichever package manager the project already uses (`npm install`, `pnpm add`, `yarn add`, `bun add`). Don't hand-edit `package.json` – a typed version is usually stale, and the lockfile won't update. Read the installed package's types and doc comments for the full API surface.

**Runtime baseline:** **Node.js `>=22.21.0 <23 || >=24.5.0`**, **Bun ≥ 1.3.0**, **Deno** `stable` / `lts`. Node 20 is end-of-life and is no longer supported by the SDK. If the project is below any of these, the install will fail or runtime behavior will misbehave – bump the runtime first.

> _Version info last verified against the published `@arcjet/*` **v1.17.0**. The Decide timeout defaults to 2000 ms (every adapter, same as Guard). Prompt-injection `threshold` / `score` are **removed**. Numbers in the following table may drift – before relying on them, check the `package.json` of the relevant `@arcjet/*` package at https://github.com/arcjet/arcjet-js (or the published release at https://github.com/arcjet/arcjet-js/releases). Minimums tend to creep upward over time._

| Framework         | Package                                                   | Min framework version                                |
| ----------------- | --------------------------------------------------------- | ---------------------------------------------------- |
| Next.js           | `@arcjet/next`                                            | Next.js 15 or 16 (supported target; SDK peer range is broader) |
| Express / Node.js | `@arcjet/node`                                            | Node `>=22.21.0 <23 \|\| >=24.5.0` (no framework peer). Install `express` yourself if the app uses it – `@arcjet/node` does not. |
| Fastify           | `@arcjet/fastify`                                         | Fastify ≥ 5                                          |
| NestJS            | `@arcjet/nest`                                            | `@nestjs/common` ^10 \|\| ^11                        |
| SvelteKit         | `@arcjet/sveltekit`                                       | Svelte ^3.54 \|\| ^4 \|\| ^5                         |
| Remix             | `@arcjet/remix`                                           | Remix v2 (v3 was renamed to React Router 7 – use `@arcjet/react-router`) |
| React Router      | `@arcjet/react-router`                                    | react-router ≥ 7                                     |
| Astro             | `@arcjet/astro`                                           | Astro ^5.9.3 \|\| ^6 \|\| ^7                         |
| Nuxt              | `@arcjet/nuxt`                                            | `@nuxt/kit` ≥ 4, `@nuxt/schema` ≥ 4                  |
| Bun               | `@arcjet/bun`                                             | Bun ≥ 1.3.0                                          |
| Deno              | `@arcjet/node` (install with `deno add npm:@arcjet/node`; run a `node:http` server – Deno's Node compat layer). `@arcjet/deno` was **removed** after 1.17.0. | Deno `stable` / `lts`                                |
| Hono              | `@arcjet/node` (on Node) or `@arcjet/bun` (on Bun)        | runtime-dependent (see Node/Bun rows)                |

If the project is below a listed minimum, warn the user and stop – installing anyway produces confusing errors.

**Some frameworks don't fit the generic patterns.** Check [Framework-specific setup](#framework-specific-setup) first:

- **Astro, Nuxt, NestJS** – replace the "shared client file" pattern entirely (Astro integration / Nuxt module / NestJS DI).
- **Bun, Hono on Node** – use the shared client file, but with a runtime quirk (`aj.handler()` wrapping for Bun; `HttpBindings` type for Hono on Node).
- **Deno** – use `@arcjet/node` with a `node:http` server. `@arcjet/deno` was removed after 1.17.0.

Everything else (Next.js, Express/Node, Fastify, SvelteKit, Remix, React Router, Hono on Bun) follows the generic patterns directly.

## Architecture: why things go where they do

### Shared client file (standard pattern)

Create a **separate file** (for example `src/lib/arcjet.ts` or `lib/arcjet.ts`) that exports the Arcjet instance. Do not define the client inline in route handlers – it must be importable from any route.

Always include `shield({ mode: "LIVE" })` as a base rule, even when using combined rules like `protectSignup()`. Omitted `mode` is `DRY_RUN` (log only) – Shield does not enforce unless you pass `LIVE`. Shield helps against common attacks (SQLi, XSS) and costs nothing to add.

```typescript
// src/lib/arcjet.ts
import arcjet, { shield } from "@arcjet/next"; // or @arcjet/node, etc.

export const aj = arcjet({
  key: process.env.ARCJET_KEY!,
  rules: [shield({ mode: "LIVE" })],
});
```

A missing key does not throw: every request is allowed with an error decision. In SvelteKit use `import { env } from "$env/dynamic/private"` and `key: env.ARCJET_KEY!`, because Vite does not load `.env` into `process.env`. With plain Node, start with `node --env-file .env.local`.

JS adapters default the Decide API timeout to 2000 ms (1.11.0) – same as Guard, same in production and development. An explicit `timeout` on `createRemoteClient()` still wins.

### Use `withRule()` for per-route rules

Use `withRule()` to add route-specific rules without modifying the shared instance. Clones share the parent decision cache. Sibling `arcjet()` constructors do not – prefer `withRule()` for route extras. This keeps the base protection (`shield`) everywhere while layering additional rules per endpoint. A client can hold at most **10 rules**, counting those added by `withRule()` (`protectSignup()` counts as three). Over 10, **no rule runs** and the request is allowed with an error decision.

```typescript
import { aj } from "@/lib/arcjet";
import { slidingWindow } from "@arcjet/next";

const protect = aj.withRule(slidingWindow({ mode: "LIVE", interval: 60, max: 100 }));
```

### Call `protect()` once per request

Route handlers are the default because they let you apply different rules per route. If you call `protect()` in middleware, scope it to the routes you intend to protect. Skip a second call in those handlers to avoid double-counting traffic.

## Framework-specific setup

Five frameworks don't fit the "shared client file" pattern. Use the following structure for the affected framework, then read the installed package's types and README for the full API.

### Astro

Astro registers Arcjet as a build-time **integration** in `astro.config.mjs`. The configured client is exposed as the virtual module `arcjet:client` – there is no `lib/arcjet.ts` file. Base rules go in the integration; add per-route rules with `aj.withRule(...)` in the route. A rule that takes a runtime object (`sensitiveInfo` with `backend: rampart()`) must go per-route: `astro.config.mjs` cannot hold it. Import that `sensitiveInfo` from the core `arcjet` package (`npm install arcjet @arcjet/sensitive-info-rampart`). Protected routes must render on demand, which needs an Astro server adapter.

If an existing config still has `detectPromptInjection({ threshold })`, drop `threshold`. `@arcjet/astro` validates with Zod `.strict()`, so leftover `threshold` throws at startup. Core adapters ignore leftover `threshold`; Astro does not.

```typescript
// astro.config.mjs
import arcjet, { shield } from "@arcjet/astro";
import { defineConfig } from "astro/config";

export default defineConfig({
  integrations: [arcjet({ rules: [shield({ mode: "LIVE" })] })],
});

// src/pages/api/hello.ts
import aj from "arcjet:client";
import type { APIRoute } from "astro";

export const prerender = false; // protect() throws in prerendered routes

export const GET: APIRoute = async ({ request }) => {
  const decision = await aj.protect(request);
  // ...
};
```

### Nuxt

Nuxt registers Arcjet as a Nuxt **module**. The key goes in `nuxt.config.ts`, not in the `arcjet()` call, and the SDK is imported from the auto-generated alias `#arcjet`. Each `arcjet()` call is its own client and cache – put a shared client in one server module and import it, rather than constructing a new client in every route file.

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  modules: ["@arcjet/nuxt"],
  arcjet: { key: process.env.ARCJET_KEY },
});

// server/routes/hello.get.ts
import arcjet, { shield } from "#arcjet";

const aj = arcjet({ rules: [shield({ mode: "LIVE" })] }); // no `key` – module provides it

export default defineEventHandler(async (event) => {
  const decision = await aj.protect(event);
  // ...
});
```

### NestJS

NestJS uses dependency injection. Register `ArcjetModule.forRoot()` in your app module, then inject the client in controllers with `@Inject(ARCJET)`.

```typescript
// app.module.ts
import { ArcjetModule, shield } from "@arcjet/nest";

@Module({
  imports: [
    ArcjetModule.forRoot({
      isGlobal: true,
      key: process.env.ARCJET_KEY!,
      rules: [shield({ mode: "LIVE" })],
    }),
  ],
})
export class AppModule {}

// app.controller.ts
import { Inject } from "@nestjs/common";
import { ARCJET, type ArcjetNest } from "@arcjet/nest";

@Controller()
export class AppController {
  constructor(@Inject(ARCJET) private readonly arcjet: ArcjetNest) {}

  @Get("/")
  async index(@Req() req: Request) {
    const decision = await this.arcjet.protect(req);
    // ...
  }
}
```

### Bun

`@arcjet/bun` exposes `aj.handler()` to wrap the server's fetch handler. Wrapping is for accurate client IP detection – `protect()` still needs to be called inside. Env comes from `import { env } from "bun"` rather than `process.env`.

```typescript
import arcjet, { shield } from "@arcjet/bun";
import { env } from "bun";

const aj = arcjet({ key: env.ARCJET_KEY!, rules: [shield({ mode: "LIVE" })] });

Bun.serve({
  port: 3000,
  fetch: aj.handler(async (req) => {
    const decision = await aj.protect(req);
    // ...
    return new Response("ok");
  }),
});
```

### Deno

`@arcjet/deno` was **removed** after 1.17.0 (last release). On Deno, use `@arcjet/node` with a `node:http` server (Deno's Node.js compatibility layer).

### Hono

Hono on **Bun** is straightforward – install `@arcjet/bun`, create the client per the standard pattern, and pass `c.req.raw` to `protect()`.

Hono on **Node.js** needs the type-bindings dance so the underlying `IncomingMessage` is reachable. Install `@arcjet/node` and type the app with `HttpBindings` from `@hono/node-server`:

```typescript
import arcjet, { shield } from "@arcjet/node";
import { serve, type HttpBindings } from "@hono/node-server";
import { Hono } from "hono";

const aj = arcjet({ key: process.env.ARCJET_KEY!, rules: [shield({ mode: "LIVE" })] });
const app = new Hono<{ Bindings: HttpBindings }>();

app.get("/", async (c) => {
  const decision = await aj.protect(c.env.incoming);
  // ...
});
```

Without the `Bindings` type, `c.env.incoming` won't typecheck.

## Choose rules

For rule selection and rate-limiting strategy comparisons, see [Choose protections](choosing_protections.md). Key framework-specific notes:

- **`shield`** – always include, and pass `mode: "LIVE"` to enforce. Omitted `mode` is `DRY_RUN`.
- **`detectBot`** – pass exactly one of `allow` or `deny`. Neither or both throws. Empty `allow: []` blocks every detected bot, including `CURL`. Temporarily `allow: ["CURL"]` when you need curl to reach later rules (email, rate limit), then drop it. `CATEGORY:AI_AGENT` (1.16.0+) is the on-demand AI-agent slice of `CATEGORY:AI` — denying `CATEGORY:AI` also blocks agents; allow `CATEGORY:AI_AGENT` when crawlers should be blocked but agents should pass. Check a LIVE result with `decision.results.some(isAiAgent)` from `@arcjet/inspect`. **Spoofing:** only the main search crawlers are denied automatically when faked; any other faked `User-Agent` on an `allow` list passes, so also return 403 when `decision.results.some(isSpoofedBot)` (`@arcjet/inspect`). Signed agents (Web Bot Auth) – see [below](#signed-bots-web-bot-auth).
- **Rate limits** – use `characteristics: ["userId"]` to key by something other than IP, and pass the value on each call: `protect(req, { userId })`. For signed-out users use a separate `withRule()` client keyed by IP; an undefined `userId` puts them all in one bucket.
- **`validateEmail`** – for signup/login forms.
- **`protectSignup`** – combined bot + email + rate limit, purpose-built for registration flows. Pass its result directly to `rules` or `withRule()`. It counts as three rules, and `rateLimit`, `bots`, and `email` each need their own `mode: "LIVE"`.
- **`sensitiveInfo`** – blocks PII in the text you pass as `sensitiveInfoValue`. Always pass it: TypeScript doesn't require it, and omitting it falls back to a deprecated body read. Pass exactly one of `allow` or `deny`; neither or both throws. Install `@arcjet/sensitive-info-rampart` and always pass `backend: rampart()` (on-device NER; text never leaves the process). The built-in detector covers `EMAIL`, `PHONE_NUMBER`, `IP_ADDRESS`, and `CREDIT_CARD_NUMBER`. Use Rampart for its wider entity catalog or supply `detect` for custom patterns. `rampartEntities` lists every type Rampart detects. Custom patterns: `rampart({ recognizers: [...defaultRecognizers, myRecognizer] })` – a recognizer returns `{ start, end, type }` spans (UTF-16 offsets); An empty recognizer list disables optional recognizers. Native card detection still runs in 1.17.0+. The old `creditCardRecognizer` is deprecated and has been removed from `defaultRecognizers`. PHI types (medical record number and so on) are detected only server-side, in a remote Guard policy – not by `sensitiveInfo`.
  - Next.js: add `"@arcjet/sensitive-info-rampart"`, `"@huggingface/transformers"`, `"onnxruntime-node"` to `serverExternalPackages` and keep the route on `runtime = "nodejs"`. Not Edge.
  - **Length limit:** Rampart denies input over `rampart({ maxInputChars })` (default 100,000 UTF-16 code units) **without scanning any of it** – it never scans a prefix and lets the rest through. The denial has an ERROR reason: `decision.isDenied()` and `decision.reason.isError()` are true, `isSensitiveInfo()` is false, so an arm that checks only the sensitive-info reason lets it through – keep the catch-all deny. Optionally answer 413. `DRY_RUN` logs a warning and doesn't deny. The limit must be a positive integer; there is no unlimited setting. For longer text or PHI, use the server-side detector (`SERVER` input, ~100 KB per value). Don't add your own length pre-check. A custom backend declares its own limit with a `maxInputChars` property.
- **`detectPromptInjection`** – for AI endpoints receiving user prompts. The only option is `mode`; do not pass `threshold`. Text over 128 KiB is denied in LIVE (error in DRY_RUN). A missing or empty `detectPromptInjectionMessage` returns an ERROR result, which fails open – so a forgotten message silently allows.
- **`filter`** – block by IP metadata (VPN, Tor, country, IP range).

### Signed bots (Web Bot Auth)

From `@arcjet/*` **1.15.0**. No new options: put signers in the existing `allow` / `deny` lists, either by catalog name (`CHATGPT_AGENT`, `BROWSERBASE`, `MANUS_BOT`, …) or as `"SIGNED_BOT:https://<host>/.well-known/http-message-signatures-directory"` (public HTTPS host, that exact path, no port/IP/query). Arcjet Cloud verifies the signature.

- Check `decision.isDenied()` first, then `decision.results.some(isVerifiedBot)` (`@arcjet/inspect`). A verified signer missing from an `allow` list is denied.
- An existing allow list such as `["CATEGORY:SEARCH_ENGINE"]` now denies verified browser agents that used to pass as browsers. Add the signers you want.
- Signatures covering `@path` verify only on `@arcjet/node` (Express, and `node:http` on Deno), `@arcjet/fastify`, `@arcjet/nest`, Next.js Pages API routes, and since 1.16.0 SvelteKit with `adapter-node` and Nuxt with the Node.js preset. On App Router, middleware, Bun, Remix, React Router, and Astro they never verify.
- The first request from an uncached signer is unverified. Don't make a signature the only way a request can succeed; test in `DRY_RUN` and check a later request.
- A signature is identity, not authorization. Keep rate limits on.
- A proxy that strips `Signature`, `Signature-Input`, or `Signature-Agent`, or rewrites `Host` or the path, breaks verification.

## Framework-specific `protect()` calls

The request object to pass differs by framework:

| Framework                           | What to pass to `protect()`                                       |
| ----------------------------------- | ----------------------------------------------------------------- |
| Express / Node.js                   | `req` (IncomingMessage)                                           |
| Next.js App Router                  | `req` (Request)                                                   |
| Next.js Server Components / actions | `await request()` from `@arcjet/next`                             |
| Fastify                             | `request` (Fastify request, not raw Node)                         |
| NestJS                              | `req` (`@Req() req: Request`)                                     |
| SvelteKit                           | `event`                                                           |
| Remix / React Router                | `args` (the loader/action args)                                   |
| Nuxt                                | `event` (H3 event)                                                |
| Astro                               | `request` (the Web `Request`)                                     |
| Hono on Node.js                     | `c.env.incoming` (requires `Hono<{ Bindings: HttpBindings }>`)    |
| Hono on Bun                         | `c.req.raw`                                                       |
| Bun                                 | `request` (Web `Request`), wrap `fetch` with `aj.handler()`       |
| Deno (via `@arcjet/node`)           | `req` (`IncomingMessage` from `node:http`)                        |

`aj.handler()` on Bun wraps the user's fetch handler so Arcjet has access to the underlying socket / connection info for accurate IP detection – Bun doesn't expose that on the `Request` object alone. The wrapping is for IP detection only; you still need to call `aj.protect(request)` yourself inside the handler.

## Decision handling

Check `decision.isDenied()` first. An allowed decision carries a reason too, so `decision.reason.isRateLimit()` can be true on a request that passed; never test the reason outside the denied branch.

1. **Reason-specific denials** (inside `if (decision.isDenied())`) – only where the response differs from 403:
   - `decision.reason.isRateLimit()` → 429
   - `decision.reason.isEmail()` → 400
   - `decision.reason.isSensitiveInfo()` → 400 ("remove it and try again"; never echo the matched text)
   - `decision.reason.isPromptInjection()` → 400 or 403 (`injectionDetected` is the verdict; there is no `score`)
2. **Default 403 at the end of the denied branch.** Required. Remote rules and other denials only land here; code that checks just `reason.isBot()` / `isShield()` lets them through. Don't add a separate `isShield()` arm that also returns 403.
3. **`decision.isErrored()`** – a check could not complete. In JavaScript, `isAllowed()` can also be true on an error decision, so check `isErrored()` explicitly. On routes that send text to a model or screen PII (prompt injection, sensitive info), deny with 503 unless the app can accept unchecked text. Elsewhere (Shield, bot, rate limit) log it and allow.

```typescript
if (decision.isDenied()) {
  if (decision.reason.isSensitiveInfo()) {
    return Response.json({ error: "Remove personal information and try again" }, { status: 400 });
  }
  return Response.json({ error: "Forbidden" }, { status: 403 });
}
if (decision.isErrored()) {
  console.error("Arcjet error", decision.reason.message);
  return Response.json({ error: "Service unavailable" }, { status: 503 }); // AI / PII routes only
}
```

Since 1.15.0, `protect()` returns an ERROR decision (fails open) instead of throwing when `key` is missing or empty, or when `characteristics` is not an array of strings. Check `isErrored()` in development so a missing `ARCJET_KEY` is visible.

Since 1.16.0, a live sensitive-info scan that cannot complete can turn an otherwise allowed request into an error decision. If text must stay on-device until it passes screening, run the local sensitive-info check separately before submitting that text to a remote scanner. A known live denial still blocks; a partial scan can deny when it finds prohibited data (1.17.0+). A dry-run scan error appears in the rule results without changing the overall conclusion.

Starting in 1.17.0, sensitive-info configuration rejects unknown names unless you provide a custom detector or backend. Names that resemble built-in entities are rejected even with custom detection. Use the exact built-in names. The built-in email detector requires a domain with a dot or a bracketed address literal. Match addresses like `user@localhost` with custom detection if the app accepts them.

### Correlation IDs

Available from **`@arcjet/*` 1.6.0**: pass `correlationId` to `protect()` when the Arcjet decision must be correlated with another request, guard call, workflow run, or agent trace. It is a dedicated field, not `extra` or `metadata`, and it does not affect fingerprinting or the decision cache key. The `@arcjet/astro` and `@arcjet/nuxt` types don't declare it as of 1.17.0, so it fails type checking there.

```typescript
const decision = await aj.protect(request, {
  correlationId: requestId,
});
```

### Explicit client IP

Available from **`@arcjet/*` 1.10.0**: if the application has already determined the client IP from a trusted source, pass it as `ipSrc` on `protect()`. A non-empty value takes precedence over automatic detection, including the development-only `x-arcjet-ip` header. An empty string falls through to automatic detection.

```typescript
const decision = await aj.protect(request, {
  ipSrc: getClientIpFromTrustedSource(request),
});
```

A non-empty malformed `ipSrc` makes `protect()` throw; an empty `ipSrc` is
treated as omitted. Syntax validation does not establish provenance:
do not pass `X-Forwarded-For` or another client-controlled header. The value
must come from an independently trusted framework or infrastructure source.

### Client IP provenance and proxy configuration

When a framework or platform does not expose a usable client IP, adapters may
fall back to common forwarding headers so protection can still run. A directly
connected client can spoof those headers unless trusted ingress overwrites or
safely appends them. The SDK logs the selection at debug level with
`client_ip_provenance`; an `unverified-header` source produces one warning for
the lifetime of each SDK client instance.

Configure every trusted proxy IP/CIDR in `proxies`, or use a proxy-service
helper such as `cloudflare()`. Ensure the application is reachable only through
that ingress. Malformed entries are rejected; `0.0.0.0/0` and `::/0` warn
because they trust every peer.

Before shipping, inspect real staging requests. `@arcjet/node` exposes
`aj.clientIpDetails(request)`. Other adapters can use `findIpDetails()` or
`resolveClientIp()` from `@arcjet/ip`. Check `ip`, `provenance`, `verified`, and
`header`. These diagnostics do not log or consume the once-per-client warning.
Never make an `unverified-header` warning disappear by copying the same header
into `ipSrc`; that relabels untrusted input as manual.

### Metadata

Available from **`@arcjet/*` 1.10.0**: `protect()` accepts `metadata` – nested JSON, not a flat string map. It is attached to the decision for analytics and does not affect fingerprinting or the cache key. Do not put secrets or PII in it.

### IP threat intelligence

When present, `decision.ip.threat` is optional threat metadata (`riskLevel`, `confidence`, `reputation`, `isSafe`, `activities`, …). Older responses and IPs without an assessment omit it – always check before reading.

### Outbound HTTP proxy

Available from **`@arcjet/*` 1.6.0**: SDK transports honor standard `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` environment variables. Node.js proxy support depends on the Node runtime baseline in the installation table. Prefer env vars over custom code; do not log proxy URLs because they may include credentials. Advanced Node deployments can set `proxyHttpVersion: "2"` on lower-level transport options; most app integrations don't need it.

## Deprecations and removals

Don't use these in new code:

- **`@arcjet/deno`** – **removed** after 1.17.0. On Deno use `@arcjet/node` with a `node:http` server. No how-to for the old package.
- **`@arcjet/redact`** / **`@arcjet/redact-wasm`** – **removed** after 1.17.0. Do not add them to new projects; no how-to here.
- **`experimental_detectPromptInjection`** – deprecated alias; import `detectPromptInjection` directly from `@arcjet/node` / `@arcjet/next` or the adapter in use.
- **`ArcjetEdgeRuleReason`** – unused; ignore it in reason-handling switches.

In `@arcjet/*` **1.11.0**, `detectPromptInjection({ threshold })` and `PromptInjectionReason.score` are **removed**. Only `mode` remains. Do not pass `threshold` in new code, and drop it from existing configs when you see it – especially Astro, where leftover `threshold` throws (see [Astro](#astro)). Don't read `score`; branch on `decision.reason.isPromptInjection()` / `injectionDetected`.

> _Removals last verified against published `@arcjet/*` **1.17.0** on **December 11, 2026** (packages removed from `main` after that cut). Grep installed packages for `@deprecated` markers before relying on leftovers._

## Key patterns

- Rules that need extra input at `protect()` time: `tokenBucket` needs `{ requested: N }`, `validateEmail`/`protectSignup` needs `{ email }`, `sensitiveInfo` needs `{ sensitiveInfoValue }`, `detectPromptInjection` needs `{ detectPromptInjectionMessage }`.
- Every rule accepts `mode: "LIVE" | "DRY_RUN"`. **Omitted `mode` is `DRY_RUN`** – the request is allowed and the match is logged. Pass `mode: "LIVE"` to enforce. Start with `DRY_RUN` to verify rules match expected traffic before enforcing.
- `detectBot` requires exactly one of `allow` or `deny`.
- For projects that already have an Arcjet client file, extend it with `withRule()` instead of constructing a second `arcjet()`. Clones share the decision cache; sibling constructors do not.
