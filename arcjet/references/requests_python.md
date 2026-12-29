# Python request protection

## What request protection is

Request protection inspects HTTP requests – headers, IP, body – to enforce security rules on API routes and form handlers. Works with FastAPI (async) and Flask (sync).

**Version compatibility:**

- **Python:** ≥ 3.11 for `arcjet` **1.7.0** (`requires-python` in `pyproject.toml`). On Python 3.10, pip installs **1.5.0**. Older than 3.10 fails to install – warn the user and stop.
- **FastAPI / Flask:** no formal peer dependency – the SDK adapts to whatever request shape is passed (ASGI scope dict, Flask/Werkzeug `Request`, Django `HttpRequest`, or a pre-built `RequestContext`). The SDK's own tests run against `fastapi==0.135.1` and `flask==3.1.3`; very old releases of either may not expose the expected request attributes. FastAPI form fields need `python-multipart` or the app fails at startup.
- **`libgcc`:** needed by the bundled WebAssembly runtime. Most Linux distributions include this by default, but Alpine Linux does not – run `apk add libgcc` first, otherwise `import arcjet` fails with `OSError: Error loading shared library libgcc_s.so.1`.

> _Published PyPI release last verified: `arcjet` **v1.7.0** (Python ≥ 3.11). Nested metadata, Rampart, `ip_details.threat`, `with_rule()`, `protect_signup()`, required HTTP `mode=`, `set_rate_limit_headers`, local Protect priority, and the 2000 ms Decide timeout ship in 1.0.0+. Web Bot Auth (`SIGNED_BOT:` and signed catalog names) needs **1.5.0**. `CATEGORY:AI_AGENT` and `is_ai_agent` need **1.6.0**. `detect_prompt_injection(threshold=...)` is a `TypeError`. Check `requires-python` in [`pyproject.toml`](https://github.com/arcjet/arcjet-py/blob/main/pyproject.toml)._

## Installation

Install with whichever package manager the project already uses (`pip install`, `uv add`, or `poetry add`) – don't hand-edit `requirements.txt` with a guessed version. Current PyPI line is `1.x`.

```bash
pip install arcjet
```

Read the installed package's types and docstrings for the full API surface.

## Architecture: why things go where they do

### Clients at module scope

Create one `arcjet()` / `arcjet_sync()` client at module scope with the shared base rules. For route-specific extras, call `with_rule(...)` – `Arcjet.with_rule()` / `ArcjetSync.with_rule()` return a client with the extra rules appended. The clone shares this instance's `DecisionCache`, key, characteristics, and transport. The original client is unchanged.

Prefer a base client plus `with_rule(...)` over constructing a second `arcjet()` / `arcjet_sync()` with overlapping rules. Sibling constructors each get their own cache, so the same fingerprint pays a second Decide call. Use a new constructor only when the rule set is wholly different.

`with_rule()` accepts a single rule or a sequence. Stored order is declaration order. Local evaluation still re-sorts (Sensitive Info first).

`with_rule()` ships in **1.0.0**.

```python
import os
from arcjet import BotCategory, Mode, arcjet, detect_bot, shield, sliding_window

aj = arcjet(
    key=os.environ["ARCJET_KEY"],
    rules=[
        shield(mode=Mode.LIVE),
        detect_bot(mode=Mode.LIVE, allow=[BotCategory.SEARCH_ENGINE]),
    ],
)

# Read endpoints: extra lenient limit; shares aj's DecisionCache
aj_read = aj.with_rule(sliding_window(mode=Mode.LIVE, interval=60, max=100))

# Write endpoints: extra stricter limit; same shared cache
aj_write = aj.with_rule(sliding_window(mode=Mode.LIVE, interval=60, max=15))
```

Each HTTP factory requires `mode=` – `shield()`, `detect_bot()`, `sliding_window()`, and `detect_prompt_injection(*, mode=)` have no LIVE default. Guard `DetectPromptInjection` still defaults to LIVE.

For projects with multiple route files, put these clients in a separate `lib/arcjet.py` and import them. For single-file apps, define at the top of the file. Use `arcjet()` for async (FastAPI) and `arcjet_sync()` for sync (Flask). Create clients at module scope only – never inside a handler.

`arcjet()` / `arcjet_sync()` default to a 2000 ms Decide timeout for every `protect()` rule – same in production and development. Pass `timeout_ms` to override.

If you only need one rule set across the whole app, a single client is fine.

### Call `protect()` in route handlers

Call `protect()` inside each route handler, once per request. Pass the framework's request object directly.

## Choose rules

For rule selection and rate-limiting strategy comparisons, see [Choose protections](choosing_protections.md). Key framework-specific notes:

In **1.0.0**, `shield`, `detect_bot`, `token_bucket`, `fixed_window`, `sliding_window`, `validate_email`, `detect_prompt_injection(*, mode=)`, `detect_sensitive_info`, and `filter_request` require `mode=Mode.LIVE` or `mode=Mode.DRY_RUN`. Omitting `mode` raises `TypeError` – they do not default to LIVE, and they do not silently default to DRY_RUN (the JS HTTP default). Nested mappings passed to `protect_signup` must include `mode` because they forward to those factories. Guard `DetectPromptInjection` still defaults to LIVE.

- **`shield`** – always include. Requires `mode=Mode.LIVE` or `mode=Mode.DRY_RUN`.
- **`detect_bot`** – pass exactly one of `allow` or `deny`. Neither or both raises `ValueError` – the factory no longer treats an omitted list as empty. Empty `allow=[]` is valid and means "block every detected bot", including `CURL`. Temporarily `allow=["CURL"]` when you need curl to reach later rules, then drop it. The usual starting point is `allow=[BotCategory.SEARCH_ENGINE]`. `BotCategory.AI_AGENT` (1.6.0+) is the on-demand AI-agent slice of `BotCategory.AI` — denying `AI` also blocks agents; allow `AI_AGENT` when crawlers should be blocked but agents should pass. Check a LIVE result with `is_ai_agent`.
- **Signed bots (Web Bot Auth, 1.5.0)** – no new option. Put signed catalog names (`CHATGPT_AGENT`, `BROWSERBASE`, `GOOGLE_AGENT`, …) or `"SIGNED_BOT:https://<host>/.well-known/http-message-signatures-directory"` in the same `allow` / `deny` list; Arcjet Cloud verifies the signature. An allow list that omits a signer now **denies** it, so `allow=[BotCategory.SEARCH_ENGINE]` blocks verified browser agents that used to pass – add the signers you want. Forward `Signature`, `Signature-Input`, `Signature-Agent` unchanged. Signatures covering `@path` need the raw path: ASGI `scope["raw_path"]`, WSGI `RAW_URI` / `REQUEST_URI`, or `RequestContext(raw_path=...)`. A signature is identity, not authorization – keep rate limits on. The first request from an uncached signer is unverified; test in `DRY_RUN` and check a later request.
- **Rate limits** – use `characteristics` to key by something other than IP.
- **`validate_email`** – for signup/login forms. Same XOR contract as `detect_bot`: exactly one of `allow` or `deny`. Typical signup config is `deny=[EmailType.DISPOSABLE, EmailType.INVALID]`. Empty `allow=[]` allows no email types. `validate_email()` with no lists raises the same `ValueError`.
- **`protect_signup`** – signup/login helper: sliding-window rate limit + bot detection + email validation. Returns a tuple – unpack with `*protect_signup(...)` into `arcjet(..., rules=...)` / `arcjet_sync(...)`. It is **not** a single composite rule like JS `protectSignup`. Keyword-only mappings `rate_limit`, `bots`, and `email` are forwarded to those factories. Nested `bots` / `email` still need exactly one of `allow` or `deny` (`allow=[]` is valid). Ships in **1.0.0**.
- **`detect_sensitive_info`** – blocks PII in request bodies. Install `arcjet[sensitive-info-rampart]` and always pass `backend=rampart()` (from `arcjet_sensitive_info_rampart`), including for `EMAIL` / `CREDIT_CARD_NUMBER`. Pass `sensitive_info_value=...` to every `protect()` or the rule is silently skipped. Details: [Sensitive info on Rampart](#sensitive-info-on-rampart).
- **`detect_prompt_injection`** – for AI endpoints receiving user prompts. Do not pass `threshold` – it is a `TypeError`. HTTP `detect_prompt_injection(*, mode=)` is required; omitting `mode` is also a `TypeError`. New configs are `detect_prompt_injection(mode=Mode.LIVE)`. Guard `DetectPromptInjection` still defaults to LIVE.
- **`filter_request`** – block by IP metadata (VPN, Tor, country).

For a signup/login form, unpack the helper into `rules` rather than listing the three factories as the only path:

```python
import os
from arcjet import EmailType, Mode, arcjet, protect_signup, shield

aj_signup = arcjet(
    key=os.environ["ARCJET_KEY"],
    rules=[
        shield(mode=Mode.LIVE),
        *protect_signup(
            rate_limit={"mode": Mode.LIVE, "max": 5, "interval": 600},
            bots={"mode": Mode.LIVE, "allow": ["CURL"]},  # drop CURL after testing
            email={
                "mode": Mode.LIVE,
                "deny": [
                    EmailType.DISPOSABLE,
                    EmailType.INVALID,
                    EmailType.NO_MX_RECORDS,
                ],
            },
        ),
    ],
)
```

### Local evaluation order

Local Protect evaluation sorts by the JS priority table (same ranks as Go), not the order of `rules=[...]`. The first LIVE DENY short-circuits, so declaration order does not control which LIVE DENY is reported. Do not reorder the list to pick a winner.

| Rank | Local Protect rule |
| ---- | ------------------ |
| 1 | Sensitive Info (`detect_sensitive_info`) |
| 2 | Filter (`filter_request`) |
| 3 | Shield (`shield`) |
| 4 | Rate limit (`token_bucket` / `fixed_window` / `sliding_window`) |
| 5 | Bot (`detect_bot`) |
| 6 | Email (`validate_email`) |
| 7 | Prompt Injection (`detect_prompt_injection`) |
| 100 | Unmapped types (sort last) |

Same-priority rules keep declaration order – the three rate-limit factories share rank 4. A local sensitive-info denial stops the request before a remote scanner can receive the text. If text must stay on-device until it passes screening, run the local sensitive-info check separately and handle errors before sending text to a remote scanner.

Rank 7 is listed for JS/Go parity only. `PromptInjectionDetection` is **not** evaluated locally today – Python does not run prompt injection in WASM on `protect()`. Do not assume a local PI deny.

## Framework-specific `protect()` calls

### FastAPI (async)

```python
from fastapi import Request, HTTPException

@app.get("/api/items")
async def list_items(request: Request):
    decision = await aj.protect(request)
    if decision.is_denied():
        if decision.reason_v2.type == "RATE_LIMIT":
            raise HTTPException(status_code=429, detail="Too many requests")
        raise HTTPException(status_code=403, detail="Forbidden")
    # proceed...
```

A FastAPI form field needs `python-multipart` or the app fails at startup. `curl -I` is HEAD – a GET-only route answers 405, not the documented 403. Test with `curl` (GET) or the method the route actually accepts.

### Flask (sync)

```python
from flask import request, jsonify

@app.get("/api/items")
def list_items():
    decision = aj.protect(request)
    if decision.is_denied():
        if decision.reason_v2.type == "RATE_LIMIT":
            return jsonify(error="Too many requests"), 429
        return jsonify(error="Forbidden"), 403
    # proceed...
```

## Decision handling

`decision.is_denied()` means a LIVE rule triggered a denial. Map `decision.reason_v2.type` to HTTP status codes, but **only branch on reasons that produce a different response** – skip arms that would just return the same status as the default 403:

- `"RATE_LIMIT"` → 429
- `"EMAIL"` → 400
- `"SENSITIVE_INFO"` → 400 (generic message; never echo the matched text)
- `"PROMPT_INJECTION"` → 400
- everything else → catch-all `if decision.is_denied():` 403

Order: reason-specific arms → **catch-all `is_denied()` → 403** → `is_error()`. The catch-all is required: remote rules and unknown reasons only reach it. Code that only checks `reason_v2.type == "BOT"` lets a remote-rule denial through.

`decision.is_error()` means a check could not complete. On an error decision, both `is_allowed()` and `is_denied()` are false. With `fail_open=False`, transport failures raise `ArcjetTransportError`; you still need to check `is_error()` for rule failures. On routes that send text to a model or screen PII (`detect_prompt_injection`, `detect_sensitive_info`), **fail closed**: log and return 503. On Shield / bot / rate-limit routes, logging and allowing is acceptable.

```python
if decision.is_denied():
    if decision.reason_v2.type == "SENSITIVE_INFO":
        return JSONResponse({"error": "Remove sensitive information from your message"}, status_code=400)
    return JSONResponse({"error": "Forbidden"}, status_code=403)
if decision.is_error():
    logging.error("arcjet error: %s", decision.reason_v2)
    return JSONResponse({"error": "Service unavailable"}, status_code=503)
```

In 1.7.0, a failed live sensitive-info scan can turn an otherwise allowed request into an error decision. A known denial still blocks, including a prohibited finding from a partial scan. Dry-run failures are recorded without changing the conclusion.

### Sensitive info on Rampart

```python
import os
from arcjet import Mode, arcjet, detect_sensitive_info, shield
from arcjet_sensitive_info_rampart import rampart

aj = arcjet(
    key=os.environ["ARCJET_KEY"],
    rules=[shield(mode=Mode.LIVE),
           detect_sensitive_info(mode=Mode.LIVE, deny=["CREDIT_CARD_NUMBER", "EMAIL"], backend=rampart())],
)
decision = await aj.protect(request, sensitive_info_value=body["message"])
```

- `rampart(RampartOptions(...))`: `threshold` (0.5), `max_input_chars`, `providers` (`("CPUExecutionProvider",)`), `recognizers`, `model_path`. `rampart_entities` lists every type the model detects.
- Custom detection: `RampartOptions(recognizers=(*default_recognizers, my_fn))`; a recognizer returns `DetectedSpan`s (code-point offsets) and wins over the model where they overlap. `recognizers=()` disables optional recognizers. Native card detection still runs in 1.7.0+; `credit_card_recognizer` is deprecated and has been removed from `default_recognizers`. The `detect=` / `context_window_size=` arguments are ignored by Rampart.
- **Length limit:** Rampart denies input over `max_input_chars` (default 100,000 code points) **without scanning any of it** – it never scans a prefix and lets the rest through. The denial has an ERROR reason: `decision.is_denied()` and `reason_v2.type == "ERROR"` are true, the sensitive-info reason is false, so an arm that checks only the sensitive-info reason lets it through – keep the catch-all deny. Optionally answer 413. `DRY_RUN` logs a warning and doesn't deny. The limit must be a positive integer; there is no unlimited setting. For longer text or PHI, use the server-side detector (`SERVER` input, ~100 KB per value). Don't add your own length pre-check. A custom backend declares its own limit with a `max_input_chars` attribute. Calling the backend's `detect()` directly still scans only the prefix – treat that as incomplete.
- Inference runs synchronously and blocks the request, even in async `arcjet()`. The first call loads the model and is slow.
- On-device detection covers the version-1 entity types only. PHI types (`MEDICAL_RECORD_NUMBER`, `HEALTH_PLAN_BENEFICIARY_NUMBER`, …) need the server-side detector in a Guard policy.
- The SDK sends Arcjet each finding's entity type and position, not the matched text.

Starting in 1.7.0, sensitive-info configuration rejects unknown names unless you provide a custom detector or backend. Names that resemble built-in entities are rejected even with custom detection. Use the exact built-in names. The built-in email detector requires a domain with a dot or a bracketed address literal. Match addresses like `user@localhost` with custom detection if the app accepts them.

### Correlation IDs

Available from **`arcjet` 0.9.0**: pass `correlation_id` to `protect()` when the Arcjet decision must be correlated with a guard call, workflow run, or agent trace. It is a dedicated field, not `extra` or `metadata`, and it does not affect fingerprinting or the decision cache key.

```python
decision = await aj.protect(request, correlation_id=request_id)
```

### Explicit client IP

If the application has already determined the client IP from a trusted source, disable automatic detection when creating the client and pass `ip_src` to every `protect()` call:

```python
aj = arcjet(key=os.environ["ARCJET_KEY"], rules=[...], disable_automatic_ip_detection=True)
decision = await aj.protect(request, ip_src=get_client_ip_from_trusted_source(request))
```

When automatic detection is disabled, omitting `ip_src` or passing `""` raises `ArcjetMisconfiguration`. Passing a non-empty `ip_src` while automatic detection is enabled also raises. Malformed IPv4/IPv6 values also raise. Syntax validation does not establish provenance – do not pass a client-controlled header. This option cannot be combined with `proxies`.

### Client IP provenance and proxy configuration

When the framework does not expose a usable public client IP, automatic
detection may fall back to common forwarding headers so protection can still
run. A directly connected client can spoof those headers unless trusted ingress
overwrites or safely appends them. The SDK logs `client_ip_provenance` at debug
level and produces one warning for the lifetime of each SDK client instance
when the source is `unverified-header`.

Configure every trusted proxy IP/CIDR in `proxies` and ensure the application is
reachable only through that ingress. Malformed entries are rejected;
`0.0.0.0/0` and `::/0` warn because they trust every peer.

Before shipping, call `aj.client_ip_details(request)` on representative staging
requests and inspect `ip`, `provenance`, `verified`, and `header`. This method
does not log or consume the once-per-client warning. If and only if the client
was constructed with `disable_automatic_ip_detection=True`, pass the same
independently trusted `ip_src` explicitly to both `client_ip_details()` and
every `protect()` call. Never make an `unverified-header` warning disappear by
copying the same header into `ip_src`; that relabels untrusted input as manual.

### Metadata

`protect()` accepts `metadata` – nested JSON, not a flat string map. It is attached to the decision for analytics and does not affect fingerprinting or the cache key. Do not put secrets or PII in it. `protect()` has no warnings channel; keys the SDK cannot encode are logged at `WARNING`.

### IP threat intelligence

When present, `decision.ip_details.threat` is optional threat metadata (`risk_level`, `confidence`, `reputation`, `is_safe`, `activities`, …). Always check before reading – it is omitted when unavailable.

### Outbound HTTP proxy

Available from **`arcjet` 0.9.0**: the SDK honors standard `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` environment variables for outbound Arcjet API calls. Because Arcjet is contacted over HTTPS, `HTTPS_PROXY` is the relevant variable for most deployments. Do not log proxy URLs because they may contain credentials.

### Inspect helpers

When the handler needs to treat a verified crawler, a missing `User-Agent`, or a spoofed bot differently from a plain `is_denied()`, import the helpers from `arcjet` – there is no Python `@arcjet/inspect` package. Parsing `reason_v2` by hand recreates the same checks and usually misses the `DRY_RUN` filter.

`is_verified_bot`, `is_missing_user_agent`, and `is_spoofed_bot` ship in **1.0.0**. All three ignore `DRY_RUN`. Read the installed package before importing.

```python
from arcjet import is_missing_user_agent, is_spoofed_bot, is_verified_bot

if decision.is_denied():
    raise HTTPException(status_code=403, detail="Forbidden")

# Check is_denied() first: a verified signer missing from `allow` is denied.
if any(is_verified_bot(r) for r in decision.results):
    return {"message": "Hello bot"}

# Missing User-Agent is a strong non-browser signal (RFC 9110 recommends the header)
if any(is_missing_user_agent(r) for r in decision.results):
    raise HTTPException(status_code=400, detail="User-Agent required")

# Client claimed to be a known crawler from an unverified IP
if any(is_spoofed_bot(r) for r in decision.results):
    raise HTTPException(status_code=403, detail="Spoofed bot")
```

- `is_verified_bot(result)` – a live bot rule verified the client by IP range, reverse DNS, or a Web Bot Auth signature.
- `is_missing_user_agent(result)` – a live bot rule failed because `User-Agent` was missing (a verified signer may omit it).
- `is_spoofed_bot(result)` – a live bot rule found a spoofed user agent.

All three ignore `DRY_RUN` results (same as JS `isActive`) so an observation-only rule cannot drive the response ([arcjet-py#216](https://github.com/arcjet/arcjet-py/pull/216) aligned `is_spoofed_bot`). They return `False` for dry-run and non-bot results – Python is `bool`, not JS's `boolean | undefined`.

### Rate-limit headers

When a rate-limit rule is in play and the client needs to see remaining budget, call `set_rate_limit_headers` from `arcjet` instead of formatting IETF headers by hand. JS uses a separate `@arcjet/decorate` package; Python exports the same writer from `arcjet`. Ships in **1.0.0** ([arcjet-py#214](https://github.com/arcjet/arcjet-py/pull/214)).

```python
from arcjet import set_rate_limit_headers

decision = await aj.protect(request)
headers: dict[str, str] = {}
set_rate_limit_headers(headers, decision)
# RateLimit: limit=100, remaining=3, reset=9
# RateLimit-Policy: 100;w=60
if decision.is_denied():
    status = 429 if decision.reason_v2.type == "RATE_LIMIT" else 403
    # FastAPI drops headers set on an injected `response` when you raise.
    raise HTTPException(status_code=status, detail="Denied", headers=headers)
response.headers.update(headers)
```

Call it after `protect()` on the response you will return – including allowed requests. The target can be a FastAPI / Starlette / Flask `response` (uses `.headers`), a Fetch-style Headers object, a Node-style `setHeader` response, or a mutable mapping.

When several rate-limit results are present, the tightest remaining budget is advertised (`remaining`, then `reset`, then `max`). Two policies that share the same `max` abort – no headers are written, because the IETF field cannot disambiguate them. Don't give two rate-limit rules the same `max` if you want these headers. No rate-limit results, or an unrecognized target, is a no-op.

## Deprecations

As of `arcjet` 1.0.0, the request-based SDK still carries a few deprecated bits. Don't use them in new code; migrate existing uses when convenient.

- **`decision.reason` / `result.reason` → use `decision.reason_v2` / `result.reason_v2`.** The legacy `reason` accessor returns a tagged-union helper (`reason.is_rate_limit()`) and is marked `@deprecated`. `reason_v2` returns a typed discriminated union – branch on `reason_v2.type` (`"RATE_LIMIT"`, `"BOT"`) and read typed fields directly (`reason_v2.remaining`, `reason_v2.spoofed`). A TODO in the SDK notes the name `reason_v2` is itself transitional and is planned to fold back into `reason` in a later major; until then `reason_v2` is the right call.
- **`PromptInjectionReason.score`** – the `score` field on the reason returned for prompt-injection denials is no longer populated meaningfully and will be removed. Don't read it; rely on `reason_v2.type == "PROMPT_INJECTION"` instead.
- **`arcjet._decision.Reason`** – internal type; use `arcjet._dataclasses.Reason` (re-exported as `arcjet.Reason`) if you need the type annotation. Most callers won't touch this directly.

In **1.0.0**, `detect_prompt_injection(threshold=...)` is **removed**, not deprecated. Passing `threshold` raises `TypeError`. The server never honored it. New configs are `detect_prompt_injection(mode=Mode.LIVE)` – `mode` is required; omitting it is a `TypeError`. Drop leftover `threshold` from existing configs; unlike older JS cores that ignored leftover `threshold`, Python throws.

> _Deprecations last verified against the published `arcjet` v1.7.0. Before relying on these items, grep the installed package for `@deprecated` markers – see [`src/arcjet/_decision.py`](https://github.com/arcjet/arcjet-py/blob/main/src/arcjet/_decision.py), [`src/arcjet/_dataclasses.py`](https://github.com/arcjet/arcjet-py/blob/main/src/arcjet/_dataclasses.py), and [`src/arcjet/_rules.py`](https://github.com/arcjet/arcjet-py/blob/main/src/arcjet/_rules.py)._

## Key patterns

- `detect_bot` and `validate_email` each take exactly one of `allow` or `deny`. Passing neither (or both) raises `ValueError`. `allow=[]` is the explicit "block every bot" / "allow no email types" config – do not omit the list.
- Local Protect evaluation follows the JS priority table, not `rules=[...]` order. The first LIVE DENY short-circuits. Do not reorder the list to pick which deny is reported. Prompt injection is in that table for parity only – it is not evaluated locally today ([arcjet-py#213](https://github.com/arcjet/arcjet-py/pull/213)).
- Rules that need extra input at protect() time: `token_bucket` needs `requested=N`, `validate_email` / `protect_signup` needs `email="..."`, `detect_sensitive_info` needs `sensitive_info_value="..."`, `detect_prompt_injection` needs `detect_prompt_injection_message="..."`.
- Signup/login: import `protect_signup` from `arcjet` and unpack with `*protect_signup(...)` into `rules`. It is three rules, not one – do not pass the helper as a single list item. Nested mappings must include `mode`. `protect(..., email=...)` is unchanged.
- HTTP rule factories require `mode=Mode.LIVE` or `mode=Mode.DRY_RUN`. Omitting `mode` raises `TypeError` – not a LIVE default, and not a silent DRY_RUN default (JS HTTP). That includes HTTP `detect_prompt_injection(*, mode=)`. Nested mappings passed to `protect_signup` must include `mode` because they forward to those factories. Start with DRY_RUN to verify rules match expected traffic. Guard constructors – including `DetectPromptInjection` – still default to LIVE.
- For existing projects, check for an existing Arcjet client before creating a new one. Prefer `with_rule(...)` for route-specific extras so clones share `DecisionCache`. A second `arcjet()` / `arcjet_sync()` with overlapping rules does not share cache and pays a second Decide call for the same fingerprint. Use a new constructor only for a wholly different rule set.
- Inspect bot results with `is_verified_bot` / `is_missing_user_agent` / `is_spoofed_bot` from `arcjet` (not a separate package). All three ignore `DRY_RUN`. Write IETF `RateLimit` / `RateLimit-Policy` with `set_rate_limit_headers(response, decision)` – tightest remaining budget; two policies with the same `max` abort.
