# Choose protections

Map the user's problem to the right Arcjet rules. Load this file when you need to pick rules for a specific concern – bot abuse, cost explosion, or prompt injection. The main `SKILL.md` only points here.

## Automated traffic and bot abuse

Automated clients – scrapers, data harvesters, and script-based attackers – treat AI features as free compute. Without bot protection, every request from a bot reaches your AI provider and inflates your costs.

Arcjet bot detection runs inside the application, before the AI call, so denied requests never reach your provider. It classifies 800+ known bots across 24 categories and verifies legitimate bots by IP, reverse DNS, or Web Bot Auth signature.

You configure bot rules in application code – not at the CDN layer – so you can apply different strategies per route and make decisions based on full application context (identity, subscription level, session state).

**Rules:** `detectBot` (request-based only). Pass exactly one of `allow` or `deny`. Both is an error. Neither is an error in JS and Python; in Go it blocks every detected bot. `allow` is a safelist (everything else is denied); `deny` blocks listed categories. Empty `allow=[]` blocks every detected bot. Combine with rate limiting for traffic control. Only the main search crawlers are denied automatically when spoofed: with an `allow` list, also deny when a result is spoofed (JS `isSpoofedBot`, Python `is_spoofed_bot`).

**`CATEGORY:AI_AGENT` (JS 1.16.0, Python 1.6.0, Go v1.4.0):** the part of `CATEGORY:AI` that fetches a page on demand for a person (ChatGPT-User, Claude-User, coding agents, …). Every AI agent is also in `CATEGORY:AI`, so `deny: ["CATEGORY:AI"]` blocks agents too. To block AI crawlers but allow agents, use an `allow` list that includes `CATEGORY:AI_AGENT` instead of denying `CATEGORY:AI`. Check a LIVE result with `decision.results.some(isAiAgent)` from `@arcjet/inspect` (JS), `is_ai_agent` (Python), or `decision.IsAIAgent()` (Go) — identity is not authorization; read `evidence` when strength matters.

**Signed agents (Web Bot Auth; JS 1.15.0+, Python 1.5.0+, Go v1.3.0+):** list signers in the same `allow` / `deny` by catalog name (`CHATGPT_AGENT`, `BROWSERBASE`, …) or as `SIGNED_BOT:https://<host>/.well-known/http-message-signatures-directory`. Arcjet Cloud verifies the signature.

- An existing allow list such as `CATEGORY:SEARCH_ENGINE` now **denies** verified browser agents that used to pass as browsers. Add the signers you want.
- Check `isDenied()` before `isVerifiedBot` – a verified signer missing from `allow` is denied.
- A signature is identity, not authorization. Keep rate limits on, and don't make a signature the only way a request succeeds: the first request from an uncached signer is unverified.
- Signatures covering `@path` verify only where the adapter forwards the original path (`@arcjet/node`/Express, Fastify, Nest, Next.js Pages API routes; SvelteKit `adapter-node` and Nuxt Node.js preset from 1.16.0; Python ASGI servers that supply `raw_path`; Go `Protect`). A proxy that strips `Signature*` headers or rewrites `Host` or the path breaks verification.

Bot rules can also be configured as remote rules via the CLI or MCP server – applied site-wide with no code changes or redeployment. Useful for blocking a newly-spotted bot category during an incident.

## Cost explosion and budget control

Automated traffic, user abuse, and prompt attacks inflate token and tool spend. Rate limiting enforces per-user token quotas to prevent cost explosions.

**Rules:** `tokenBucket`, `fixedWindow`, `slidingWindow` (request-based and guard).

Use token bucket for AI workloads where operations have variable cost – set `requested` per call to consume proportional tokens (1 for a lookup, 10 for an expensive generation). Fixed window gives a hard cap that resets at period boundaries. Sliding window provides smooth rate limiting without boundary bursts.

For request-based protection, rate limits default to keying by IP. Use `characteristics: ["userId"]` to key by something else. For Guard protection, always pass an explicit `key` (user ID or session ID) and a `bucket` name to avoid collisions.

## Prompt injection attacks

Jailbreaks, role-play escapes, and instruction overrides allow attackers to manipulate AI behavior. Arcjet inspects incoming messages for injection patterns before they reach the model. The rule is a binary detect – there is no `threshold` or `score` (removed in JS 1.11.0 / Python 1.0.0). Text is capped at 128 KiB: larger text is denied in LIVE (Guard `AJ1131`). Bind the text explicitly and validate it when a scan is required. An empty value can be left unscreened. The check sends text to Arcjet, where it is stored with the decision by default. See the [data and privacy reference](https://docs.arcjet.com/privacy/).

**Rules:** `detectPromptInjection` (request-based and Guard). Use on any untrusted text before it reaches a model or tool argument – and on tool-call *results* when the tool fetches content from untrusted sources. For Guard, require an allow and reject legacy failed-open decisions if supporting earlier SDKs. For HTTP Protect, handle SDK errors before sending text to the model.

## Unsafe content moderation

Some AI workflows need to block unsafe, abusive, or policy-violating text even when it is not prompt injection or PII.

**Rules:** Guard content moderation only (not available on `protect()`). JS: `moderateContent` (graduated in 1.11.0; `experimental_moderateContent` is a deprecated alias). Python: `ModerateContent` (graduated in 1.0.0; `experimental_ModerateContent` is a deprecated alias). Go: `GuardModerateContent` (`ExperimentalGuardModerateContent` remains a deprecated alias). The result is `detected` / `Detected`, optional `billing` (`text_units`), and the categories that fired: JS `detectedCategories`, Python `detected_categories`, Go `DetectedCategories` – known values `SEXUALLY_EXPLICIT`, `MISCONDUCT`, `HATE_SPEECH`, `INSULTS` (plus any future string). Scores and thresholds are never returned. Use the overall Guard decision as the gate and `detected` for diagnostics; the category list can be empty even when `detected` is true (older server). Never gate on `reason === "MODERATE_CONTENT"` alone. The category fields ship in JS 1.17.0, Python 1.7.0, and Go v1.5.0. Only the first 60 KB is evaluated (warning `AJ1142`); over 128 KiB is denied (`AJ1141`). Use separate labels for input and output (`chat.input` / `chat.output`). Don't copy the checked text into `metadata`.

## Data loss prevention

Sensitive data leaks into AI model context, logs, third-party tool calls, or model memory through unguarded inputs and outputs.

On-device detection sends the decision plus each finding's entity type and position – never the matched text. For the extended entity catalog, pass the **Rampart** backend on the rule: `@arcjet/sensitive-info-rampart` (`rampart()`), Python `arcjet[sensitive-info-rampart]` (`rampart()`), or Go `github.com/arcjet/arcjet-go/sensitiveinfo/rampart` (`rampart.New(...)`). The built-in detector covers card, email, phone, and IP. Choose a detector or backend that supports all the configured entity names; unknown names and lookalikes of built-in types are rejected. `user@localhost` is not treated as email. The rule does not inherit the client's backend. Rampart needs a server runtime with filesystem access (not edge; on Workers pass your own `classify`). Inference runs synchronously. Input over the backend's `maxInputChars` (100,000 by default in JS, Python, and Go v1.5.0+) is denied without scanning; for longer text or PHI use the server-side detector. Pass an explicit `deny` list; don't rely on defaults. Block on errors when sending data onward requires the scan.

**PHI** (`MEDICAL_RECORD_NUMBER`, `HEALTH_PLAN_BENEFICIARY_NUMBER`, `LICENSE_PLATE_NUMBER`, `VEHICLE_IDENTIFICATION_NUMBER`, `DEVICE_IDENTIFIER`) is detected only by the **server-side** detector in a remote Guard or coding-agent policy reading a `SERVER` input – which sends the text to Arcjet. Require an `ALLOW` decision and policy status `APPLIED` before relying on this check. Detection is not de-identification or HIPAA compliance; a BAA (Enterprise) is required before sending PHI.

**Rules:** `sensitiveInfo` / `localDetectSensitiveInfo` / `LocalDetectSensitiveInfo` / `SensitiveInfo` / `GuardSensitiveInfo` (request-based and guard). Use to block PII from entering the system (users sending credit card numbers) or leaving it (tool outputs leaking email addresses).

## Unauthorized tool invocation

Agents invoke tools in ways they must not – issuing refunds, accessing data, escalating privileges. The prompt can be benign; the tool call is catastrophic.

**Rules:** Guard protection with per-tool rate limits and labels. Each tool call site gets its own `label` and rules, so you can enforce different budgets and detect abuse per operation. Combine with prompt injection detection on tool inputs.

`capture()` is not a protection rule. Use it after an action to record that it happened.

## Common web attacks

SQLi, XSS, and other injection attacks targeting web endpoints.

**Rules:** `shield` (request-based only). No extra options beyond `mode`. Include it on the shared client as a base rule unless the codebase has a different convention. JS and Go HTTP omitted `mode` is dry run – pass `LIVE` / `ModeLive` to enforce. Python HTTP `shield()` requires `mode=`. Cost is none.

Shield analyzes after it returns, so the request that makes a client suspicious is allowed; later requests from the same **fingerprint** are blocked for a period. An IP-only fingerprint blocks everyone behind a shared IP – choose `characteristics` that identify one client. In JS, set them on `arcjet({ characteristics })`; `shield()` has no such option. To test, send `x-arcjet-suspicious: true`: the first five requests pass, the sixth is denied.

## Signup abuse

Credential stuffing, spam registrations, and disposable email abuse on signup/login forms.

**Rules:** `validateEmail` / `validate_email` plus the signup helper (request-based only). Rejects disposable, no-MX, and invalid addresses. JS `protectSignup` returns three rules (rate limiting, bot detection, email validation); pass the result directly to `rules` or `withRule()`. Python `protect_signup()` returns those three factories as a tuple – unpack with `*protect_signup(...)` into `arcjet(..., rules=...)`. Go `ProtectSignup` returns `[]Rule` – assign it to `Config.Rules` or `append` other rules. Same combo, different shape. The Python helper ships in **1.0.0**. Empty bot `allow=[]` denies `CURL` before the email rule can run – temporarily allow `CURL` when testing with curl.

## IP-based filtering

Block traffic by IP metadata – VPN, Tor, country, or specific IP ranges.

**Rules:** `filter` (request-based only). Can also be configured as remote rules via CLI/MCP for immediate response to active attacks without redeployment.

## Coding agents (no application SDK)

Protecting the developer's own coding agent (Claude Code, Copilot, Codex, Cursor, Muse Code) is not `protect()` or `@arcjet/guard`. Publish a coding-agent policy from a Console starter, attached to **Execute on** (Tool call, Prompt, or Model switch), then install the hooks from the vendor's page under https://docs.arcjet.com/coding-agents. See the hooks paragraph in `SKILL.md` Step 3.

## Shadow AI discovery

"Which AI tools do employees use" is Arcjet Discovery: an MDM-deployed endpoint agent with inventory and usage reports in the Console **Discovery** tab and Arcjet MCP. Follow the [deployment guide](https://docs.arcjet.com/shadow-ai/deploy/) for macOS and Windows; get the signed Windows MSI from Arcjet support.
