# Python Guard

## Contents

- [What Guard is](#what-guard-is)
- [Installation](#installation)
- [Architecture: why things go where they do](#architecture-why-things-go-where-they-do)
- [Choose a rate limit strategy](#choose-a-rate-limit-strategy)
- [Content scanning rules](#content-scanning-rules)
- [Common mistakes](#common-mistakes)
- [Decision handling](#decision-handling)
- [Async vs sync](#async-vs-sync)
- [Capture and flush](#capture-and-flush)
- [Optional registration](#optional-registration)
- [Framework helpers](#framework-helpers)
- [Key patterns](#key-patterns)

## What Guard is

Guard protects code paths that don't have an HTTP request – tool calls, agent loops, queue consumers, background jobs. It's part of the `arcjet` package (≥ 0.7.0) but uses a different entry point (`arcjet.guard`) from the HTTP request protection (`arcjet`). Capture, registration, Rampart, nested metadata, threat/billing, `ModerateContent`, `guard_action`, and the 2000 ms default request timeout ship in **`arcjet` 1.0.0**. There's no request object to inspect, so you pass explicit context (labels, keys, text to scan) at each call site. Prefer `guard_action` when it fits – see [Framework helpers](#framework-helpers). Official Python agent adapters (LangChain, CrewAI, OpenAI Agents, Claude Agent SDK, Claude Managed Agents, Strands Agents, Google ADK) live in dedicated skills so this file stays shared fundamentals. Do not copy adapter wiring from those skills back into this reference.

**Version compatibility:** PyPI `arcjet` **1.7.0** requires **Python ≥ 3.11** (same as the request SDK – they're shipped together). On Python 3.10, pip installs **1.5.0**, the last 3.10 wheel. If the project is below 3.11 and needs newer features such as fail-closed Guard, warn the user and stop until the runtime is bumped.

Needs `libgcc` for the bundled WebAssembly runtime. Most Linux distributions include this by default, but Alpine Linux does not – run `apk add libgcc` first, otherwise `import arcjet` fails with `OSError: Error loading shared library libgcc_s.so.1`.

> _Published PyPI release last verified: `arcjet` **v1.7.0** (Python ≥ 3.11). Floors: server-side sensitive-info and IP-threat policy results **1.3.0**; uppercase labels, LangChain / CrewAI `rules` callables, and "a failing callable still calls Guard" **1.4.0**; Claude Agent SDK `result_rules` / `tool_results` **1.5.0**; `BotCategory.AI_AGENT` and `is_ai_agent` **1.6.0**. Earlier wheels include `validate_guard_label`, `guard_action`, LangChain (`arcjet[langchain]` / `arcjet[langchain-agents]`), CrewAI (`arcjet.guard.crewai`, no extra), OpenAI Agents (`arcjet[openai-agents]`), Claude Agent SDK (`arcjet[claude-agent-sdk]`, first in 1.1.0), Claude Managed Agents (`arcjet[claude-managed-agents]`, first in 1.1.0), Strands Agents (`arcjet[strands-agents]`, first in 1.1.0), `ModerateContent`, `with_rule()`, `protect_signup()`, required HTTP `mode=`, and typed `server_input` / `local_input`. The extras first available in 1.1.0 are still 1.1.0 floors. `experimental_ModerateContent` remains a deprecated alias. `arcjet[google-adk]` is the published extra for `arcjet.guard.google_adk` (`pip install` / `uv add`) — load [integrate-arcjet-guard-google-adk-py](../../integrate-arcjet-guard-google-adk-py/SKILL.md). Do not pin a git SHA._
>
> _Read the installed package's types before using any of them. Check `requires-python` in [`pyproject.toml`](https://github.com/arcjet/arcjet-py/blob/main/pyproject.toml)._

## Installation

Install with whichever package manager the project already uses (`pip install`, `uv add`, or `poetry add`) – don't hand-edit `requirements.txt` with a guessed version. Current PyPI line is `1.x`:

```bash
pip install arcjet
```

Guard is included in the `arcjet` package – no separate install. `guard_action` needs no extra. Official Python agent adapters install their own extras (or, for CrewAI, no extra — install CrewAI yourself). Load the dedicated skill for that adapter from [Framework helpers](#framework-helpers) instead of repeating install pins here. Read the installed package's types and docstrings for the full API surface.

## Architecture: why things go where they do

### Client at module scope

```python
import os
from arcjet.guard import launch_arcjet

arcjet = launch_arcjet(key=os.environ["ARCJET_KEY"])
```

Use `launch_arcjet` for async code, `launch_arcjet_sync` for sync. The client holds a persistent connection to the Arcjet decision service. Creating it inside a function means a new connection per call.

### Rules at module scope

Rate limit state is tracked server-side by the combination of `bucket` and other configuration properties, so recreating rules per call won't break counting. However, defining rules at module scope is still best practice because:

- It makes the per-rule result accessors (for example `user_limit.denied_result(decision)`) work – you need a stable reference to call methods on.
- It avoids unnecessary object allocation on every invocation.
- It keeps rule configuration visible and centralized.

```python
from arcjet.guard import TokenBucket, DetectPromptInjection

# WORKS but awkward – no stable reference for result inspection
def handle_tool():
    limit = TokenBucket(...)  # hard to call limit.denied_result() later

# BETTER – declare rules at module scope, dynamically choose which to apply
admin_limit = TokenBucket(
    label="admin.tool-calls",
    bucket="admin-tools",
    refill_rate=100,
    interval_seconds=60,
    max_tokens=1000,
)
member_limit = TokenBucket(
    label="member.tool-calls",
    bucket="member-tools",
    refill_rate=10,
    interval_seconds=60,
    max_tokens=100,
)
pi_rule = DetectPromptInjection()

def tool_rules(user_id: str, role: str, text: str):
    limit = admin_limit if role == "admin" else member_limit
    return [
        limit(key=user_id, requested=1),
        pi_rule(text),
    ]
```

### guard() at the operation, with a hardcoded label

Place `guard()` wherever you already know exactly what operation is happening. That's typically inside the specific tool/task function, but the dispatch arm right before calling it works equally well – sometimes it gives cleaner error propagation:

```python
# Option A: guard inside the tool function
async def get_weather(city: str, user_id: str) -> dict:
    decision = await arcjet.guard(
        label="tools.get-weather",
        rules=[tool_call_limit(key=user_id, requested=1)],
        metadata={"user_id": user_id},
    )
    if decision.conclusion != "ALLOW":
        raise Exception(decision.reason)
    # ...do the work

# Option B: guard at the dispatch arm, right before the call
async def dispatch(task):
    if task["type"] == "summarize":
        decision = await arcjet.guard(
            label="queue.summarize",
            rules=[user_task_limit(key=task["user_id"], requested=3)],
            metadata={"user_id": task["user_id"]},
        )
        if decision.conclusion != "ALLOW":
            raise Exception(decision.reason)
        return _summarize(task)

# Avoid: generic dispatcher with interpolated label
async def handle_tool_call(name: str, args: dict, user_id: str):  # 👎
    decision = await arcjet.guard(label=f"tools.{name}", rules=[...])
```

The `label` must be a hardcoded string – `"tools.get-weather"`, not `f"tools.{name}"`. Hardcoded labels stay greppable, and the Console groups by them.

**Label naming rules:** labels are validated as slugs – **ASCII letters of either case, digits, dash (`-`), dot (`.`), and underscore (`_`)**, must start and end with a letter or digit, max 256 bytes. A label is matched case-sensitively, so `Order.looked-up` and `order.looked-up` are different labels. Uppercase letters need **`arcjet` 1.4.0**; earlier versions reject them. Forward slashes and spaces are rejected. Prefer dash/dot in new labels. Check a label you build yourself with `validate_guard_label` — a valid slug with no published policy can return `ALLOW` with policy status `NOT_CONFIGURED`.

Pass `metadata` whenever you have useful auditing context. It is nested JSON, not a flat string map – `{"user": {"id": user_id}, "request_id": ...}` is valid. It shows up in the Console and does not affect the decision. Do not put secrets or PII in it.

## Choose a rate limit strategy

For a comparison of token bucket vs fixed window vs sliding window, see [Choose protections](choosing_protections.md).

Key Guard-specific notes: all rate limit rules require a `key` parameter at call time (user ID, session ID) – without it, limits are global across all callers. They also need a `bucket` name to avoid collisions between different rules.

**Picking a `key` when there's no user:** Some call sites have no per-user context – for example a single-tenant background worker. Don't fake it with an empty string. Use whatever identifier matches the scope (`os.environ.get("HOSTNAME", "default")` or a deployment name) and add a short comment if it's deliberately global.

## Content scanning rules

### Prompt injection detection

Use `DetectPromptInjection()` on any untrusted text before it reaches a model or is used as a tool argument. Also useful on tool call *results* when the tool fetches content from untrusted sources.

### Sensitive information detection

Use `LocalDetectSensitiveInfo()` to block PII from entering or leaving the system (for example users sending credit card numbers, or tool outputs leaking email addresses). The scan runs on-device; the SDK sends a SHA-256 hash of the text plus each finding's type and position, not the text.

**Always pass `allow` or `deny`** (not both – that raises). With neither list the rule blocks nothing. Guard has no `sensitiveInfo` / `detect_sensitive_info` export – those are HTTP `protect()` rules.

Always pass `backend=rampart()` **on the rule** (`pip install "arcjet[sensitive-info-rampart]"`). The rule does not inherit the client's `sensitive_info_backend`; that client option only feeds the SDK-local detector in remote policies. Share one Rampart instance:

```python
from arcjet.guard import LocalDetectSensitiveInfo
from arcjet_sensitive_info_rampart import rampart

sensitive_info_backend = rampart()
sensitive = LocalDetectSensitiveInfo(
    deny=["EMAIL", "CREDIT_CARD_NUMBER", "BANK_ACCOUNT"],
    backend=sensitive_info_backend,
)
```

Rampart's `max_input_chars` defaults to 100,000 code points. Over the limit, the rule returns DENY with no detected entities, without scanning – a `LOCAL` policy input is denied the same way; in `DRY_RUN` the denial is recorded, not enforced. For longer text or PHI, send a `SERVER` input to the server-side detector (~100 KB per value, at most two values over 2 KB per call – split longer text across calls). Inference is synchronous and blocks the event loop; the first call loads the model. Custom detection and options: [requests_python.md](requests_python.md#sensitive-info-on-rampart). PHI types (`MEDICAL_RECORD_NUMBER`, …) are detected only by the server-side detector in a remote policy, never on-device.

### Content moderation

`ModerateContent()` flags unsafe or policy-violating text for Guard call sites (not available on `protect()`). The result is frozen to `detected`, `detected_categories` (`tuple[str, ...]`, default `()`), and optional `billing` (`text_units`). Categories are `SEXUALLY_EXPLICIT`, `MISCONDUCT`, `HATE_SPEECH`, `INSULTS` (plus any future string) in fixed catalogue order; scores and thresholds are never returned. Decide on `detected`: the tuple can be empty even when `detected` is true (older server). The category field ships in **1.7.0**. Graduated in **1.0.0**; `experimental_ModerateContent` remains a deprecated alias. `decision.reason` is `"MODERATE_CONTENT"` on deny.

```python
from arcjet.guard import ModerateContent

moderate = ModerateContent()

decision = await arcjet.guard(
    label="llm.output",
    rules=[moderate(text)],
)
```

### Text limits and content-scan failures

- For prompt injection and moderation, proceed only on `ALLOW`. A failed scan can return reason `ERROR` instead of the scanner's usual denial reason.
- Prompt injection and moderation accept up to **128 KiB** of text per call; more is a LIVE deny (`AJ1131` / `AJ1141`). Both evaluate only about the **first 60 KB** and add a warning (`AJ1132` / `AJ1142`) – the rest is not screened. Split long text across calls.
- Empty text in a **policy input** is allowed unscreened (`AJ1062`). Empty text to an SDK prompt-injection or moderation rule is an error (`AJ1130` / `AJ1140`), so a live rule returns `DENY` with reason `ERROR`.
- A `guard()` call evaluates at most **50 rules**. The rest are `NOT_RUN` (`AJ1003`), and in 1.7.0 an unevaluated LIVE rule makes the call `DENY` with reason `ERROR`.

### Common mistakes

These produce code that runs without error and enforces nothing. Full list: https://docs.arcjet.com/llms.txt.

- Always pass `allow` or `deny` and `backend=rampart()` on `LocalDetectSensitiveInfo`.
- Every Python adapter accepts typed `inputs` (`server_input` / `local_input`). Resolver arity varies: `guard_tool` gets the arguments mapping; CrewAI hooks get `(arguments, ctx)`; LangChain `guard_tool` gets `(arguments, config)`; Google ADK helpers get the tool-call envelope (args plus `tool_name`). Since 1.4.0 LangChain / CrewAI `guard_tool` `rules=` also take a callable with the same arity as `inputs=`. Take `actor` from authenticated server context, never from a model-produced tool argument.
- A `rules` / `metadata` / `action` / `actor` / `inputs` callable that raises or returns an unusable value does not skip Guard (1.4.0+): Guard is still called without it (no local rules, default `{tool_name}.invoked` label), a remote DENY stands, and `on_guard_error` decides the rest (`"deny"` → blocked, `unavailable`).
- A remote policy whose **required** input is missing or the wrong kind/size reports `AJP1003` (missing required actor: `AJP1002`); evaluation is `INCOMPLETE`, so Guard returns `DENY` with reason `ERROR` when required live evaluation cannot complete. An undeclared input is dropped with warning `AJ1060`. Limits: 64 inputs per call, ~100 KB per server string, 256 items / ~100 KB per list. Generate input names from the policy (Console "Generate the SDK call"), don't guess them.
- Server-side sensitive-info detector values over 2 KB can take up to 3 s; the client default is 2 s, so set `launch_arcjet(timeout_ms=...)` above 3000 or the client can time out before the detector finishes.
- Warnings (`AJ1060`, `AJ1062`, `AJ1132`, `AJ1142`, `AJ1003`) are returned only to the SDK – the Console does not show them. Log `decision.warnings`.
- A missing decision is not a denial. Verify in Console/CLI.
- Guarding one tool only helps if it is the only path. Claude Agent SDK needs `setting_sources=[]` **and** `strict_mcp_config=True`.
- Claude Agent SDK `session_id` must be a caller-owned UUID, created once (`resume` later). Pass the same value to `guard_tool` / `guard_hooks`; identity goes in `actor=`.
- Claude Managed Agents: `guard_events` has no `inbound=` – `action` and `rules` sit at the top level, it takes `send=`, and the returned callable replaces `send`. Correlate on a caller-owned id; the helper drops Anthropic `sesn_…` / `sevt_…`.

## Decision handling

`decision.conclusion` is either `"ALLOW"` or `"DENY"`. Always check before proceeding.

For useful error messages, branch on **which rule** denied – not just on `DENY`. Each rule defined at module scope exposes a `.denied_result(decision)` accessor that returns rule-specific info (for example `reset_at_unix_seconds` for rate limits). Use this to give the caller something actionable:

```python
if decision.conclusion == "DENY":
    rate_limited = user_task_limit.denied_result(decision)
    if rate_limited:
        raise Exception(f"rate limited – retry after unix {rate_limited.reset_at_unix_seconds}")
    if decision.reason == "ERROR":
        logging.warning("Guard check unavailable: %s", [result.code for result in decision.error_results()])
        raise RuntimeError("Guard check unavailable")
    if decision.reason == "PROMPT_INJECTION":
        raise Exception("input flagged as prompt injection")
    raise Exception("blocked")
```

`decision.reason` is a flat string – one of `"RATE_LIMIT"`, `"PROMPT_INJECTION"`, `"MODERATE_CONTENT"`, `"SENSITIVE_INFO"`, `"INPUT_CONSTRAINT"`, `"CUSTOM"`, `"POLICY_EXPRESSION"`, `"IP_THREAT"`, `"ERROR"`, `"NOT_RUN"`, `"UNKNOWN"`. Branch on the ones you handle and keep a catch-all for DENY. Remote policy results arrive in `decision.policy_results` (policy, revision, rule, mode, execution `SDK`/`SERVER`); `decision.policy_evaluation.status` is `NOT_CONFIGURED` (no published policy for the label), `APPLIED`, `INCOMPLETE`, `UNAVAILABLE`, or `UNKNOWN`. Prompt-injection and content-moderation results may include optional `billing` (`unit` / `count`). Prompt injection uses `tokens`; moderation uses `text_units`. The moderation result is `detected`, `detected_categories`, and optional `billing` – decide on `detected`. Read the types on the decision object for the full structure.

### Errors, warnings, and required checks

Starting in Python 1.7.0, a timeout or another failure that leaves a required `LIVE` check incomplete returns `DENY` with reason `ERROR`. Guard can still evaluate independent checks. A completed live-rule denial still blocks, and a dry-run failure by itself does not block the call. A misconfigured rule raises `ArcjetError`. An invalid label on `guard()` does not raise: it returns `DENY` with reason `ERROR` and warning `AJ1023`. `validate_guard_label` and framework helpers raise `ArcjetInvalidLabelError`.

Treat `ALLOW` as the only conclusion that permits the operation. Never proceed because `reason == "ERROR"`: during an outage a known local denial looks identical to clean text. Use `guard_action(..., on_guard_error="allow")` to keep running through an outage; it still blocks known denials. For older SDKs or custom clients that can return a legacy failed-open `ALLOW`, also reject decisions where `has_failed_open()` is true. That method only detects failed-open allows and is false on an error denial.

Read `decision.error_results()` for error codes and messages. For a specific rule, use `rule.error_result(decision)`. Log warnings separately. They describe conditions such as discarded metadata or unscreened empty text and do not change the conclusion. When the operation relies on a published remote policy, require a non-`None` `decision.policy_evaluation` with status `"APPLIED"` in addition to `ALLOW`. A valid label with no matching policy can be allowed with `NOT_CONFIGURED`.

For wrappers, choose the availability policy per operation. The default blocks when a required check cannot finish. Explicitly setting `on_guard_error="allow"` can let an eligible availability failure through. Service denials and completed live-rule denials still block.

### Correlation IDs

Available from **`arcjet` 0.9.0**: pass `correlation_id` to `.guard()` to correlate a guard decision with a request, workflow run, or agent trace. It is a dedicated field, not metadata, and it does not affect the decision. A Sequence is the **capture events** sharing a correlation ID – decisions alone don't form one. `arcjet_sequence` sets the id for `guard_action`, adapters, and free `capture()` only; pass `correlation_id=` yourself to `guard()` and `aj.capture()`. Framework adapters each have their own caller-owned reader — load the dedicated skill for that adapter. Never mint a new id per turn.

### Outbound HTTP proxy

Available from **`arcjet` 0.9.0**: standard `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` environment variables are honored for outbound Arcjet API calls. Do not log proxy URLs because they may contain credentials.

## Async vs sync

The package provides both variants:
- `launch_arcjet` / `await arcjet.guard(...)` – async, use in `async def` functions
- `launch_arcjet_sync` / `arcjet.guard(...)` – sync, use in regular `def` functions

**Pick the variant that matches the function you're protecting.** A FastAPI handler or an `AsyncOpenAI` agent loop is async – use `launch_arcjet`. A Celery task, a queue poller defined with `def`, or anything wrapped by a sync framework is sync – use `launch_arcjet_sync`. Mixing them produces "coroutine was never awaited" warnings or blocking calls inside an event loop. Both variants provide the same protection.

## Capture and flush

`capture()` records that an action happened. It is not a security decision – it never denies and is not awaited, even on the async client.

```python
aj.capture(
    action="refund.issued",
    correlation_id=workflow_id,
    decision_id=decision.id,
    metadata={"amount_cents": 4999, "invoice": {"id": "inv_123"}},
)
```

Call `await aj.flush()` (async) or `aj.flush()` (sync) on shutdown. Default deadline is 1000 ms. There is no `close()`.

### Helper capture outcomes

`guard_action`, LangChain `guard_tool`, and `ArcjetMiddleware` write `metadata.outcome` themselves. This is capture telemetry on those helpers ([arcjet-py#225](https://github.com/arcjet/arcjet-py/pull/225), in 1.0.0) – not a Decision field, not a conclusion, and not a new `on_guard_error` value. The helper applies `outcome` last, so a caller metadata key of the same name cannot overwrite it. A raw `aj.capture()` does not write these values. CrewAI `register_arcjet_hooks` writes the same values from **1.4.0**; before that it recorded `success` on every proceed.

`success` is not "the action ran." It means the action ran **and** policy judged all of it.

| `metadata.outcome` | What it means |
| --- | --- |
| `success` | The action ran and policy judged all of it. |
| `degraded` | The action ran only because `on_guard_error="allow"` and policy did not judge it fully. |
| `error` | The action ran, then threw. Wins over `degraded` – do not count these in a degraded tally. |
| `denied` | Policy denied; the action did not run. |
| `unavailable` | Policy could not fully judge the action and the default `on_guard_error="deny"` blocked it. |

`degraded` is recorded when the helper proceeds under `"allow"` because the guard call failed, its answer could not be read, the SDK identified an eligible availability failure, or something the decision needed could not be resolved. The same conditions still block under the default `"deny"` and record `unavailable`.

A `degraded` event still carries `decision_id` when one exists: `degraded` + id means policy judged the action in part; `degraded` without an id means policy judged none of it.

After an incident, filter `degraded` (ran without a full judgement) and `unavailable` (blocked without a full judgement). Those are the calls a `success` / `denied` tally used to hide. In 1.7.0, CrewAI hooks and the Claude, Managed Agents, OpenAI, Strands, and ADK adapters record an outage block as `denied`, not `unavailable`, so also check the decision's reason for `ERROR`.

## Optional registration

`launch_arcjet()` never touches global state. `register_arcjet(aj)` is a separate, explicit call for code too deep to receive a client.

`capture()` is one free function for both client flavors. `guard` / `flush` come in pairs: `await guard(...)` / `await flush()` for `launch_arcjet()`, and `guard_sync(...)` / `flush_sync()` for `launch_arcjet_sync()`. A Guard call with the wrong client flavor returns `DENY` with reason `ERROR` and reports `AJ3007`.

Free `guard()` / `guard_sync()` return `DENY` with reason `ERROR` if nothing is registered. Free `capture()` drops silently. A second `register_arcjet` does not displace the first. `unregister_arcjet()` clears whatever is there – libraries must not call it. Registration is a module-level global, not a `ContextVar`, so it is visible from WSGI worker threads.

For tests, `from arcjet.guard.testing import register_test_client` and use `with register_test_client() as arcjet:`. Its `guard()` / `guard_sync()` record the call and return a failed-open **`ALLOW`** with reason `ERROR` (`has_failed_open()` is true; no rules run). Helpers still block it by default; pass `on_guard_error="allow"` when the test should proceed. It verifies wiring, not enforcement.

## Framework helpers

`guard_action` is core Guard — no extra. Official Python agent adapters
live in dedicated skills so this reference stays shared fundamentals.
Pick the helper that matches what you hold. Do not hand-wrap every tool
with raw `guard()`.

| You have | Use | Load |
| --- | --- | --- |
| Any Python callable (worker, MCP handler, job) | `guard_action` / `guard_action_sync` | this file |
| LangChain `BaseTool` / `create_agent` / capture | `arcjet.guard.langchain` | [integrate-arcjet-guard-langchain-py](../../integrate-arcjet-guard-langchain-py/SKILL.md) |
| Official CrewAI crew / LiteAgent / standalone `BaseTool` | `arcjet.guard.crewai` | [integrate-arcjet-guard-crewai](../../integrate-arcjet-guard-crewai/SKILL.md) |
| Official Python OpenAI Agents `FunctionTool` | `arcjet.guard.openai_agents` | [integrate-arcjet-guard-openai-agents-py](../../integrate-arcjet-guard-openai-agents-py/SKILL.md) |
| Official Python Claude Agent SDK `@tool` / unwrapped built-ins | `arcjet.guard.claude_agent_sdk` | [integrate-arcjet-guard-claude-agent-sdk-py](../../integrate-arcjet-guard-claude-agent-sdk-py/SKILL.md) |
| Claude Managed Agents custom tools / inbound events | `arcjet.guard.claude_managed_agents` | [integrate-arcjet-guard-claude-managed-agents-py](../../integrate-arcjet-guard-claude-managed-agents-py/SKILL.md) |
| Official Python Strands Agents `@tool` / Agent | `arcjet.guard.strands_agents` | [integrate-arcjet-guard-strands-agents-py](../../integrate-arcjet-guard-strands-agents-py/SKILL.md) |
| Official Python Google ADK `LlmAgent` / `Runner` | `arcjet.guard.google_adk` | [integrate-arcjet-guard-google-adk-py](../../integrate-arcjet-guard-google-adk-py/SKILL.md) |

Do not mix adapters. Importing one adapter module does not load another.
Python LangChain (docs https://docs.arcjet.com/guards/langchain/) is not JS `createAgent` — that ships on the same page via `@arcjet/guard/langchain/v1`. It is not LangGraph JS (docs https://docs.arcjet.com/guards/langgraph/). Python OpenAI Agents, Claude Agent SDK, Claude Managed Agents, Strands Agents, and Google ADK are not their JS `@arcjet/guard/...` counterparts. There is no `guard_crew`. There is no `arcjet[crewai]` extra (older supported CrewAI releases require `chromadb`, CVE-2026-45829). Extras, denial envelopes, HITL traps, and `actor` / `inputs` wiring live in the dedicated skill — do not restate them here.

### Shared helper rules

- **Fail closed.** Framework wrappers default to `on_guard_error="deny"`. See [Errors, warnings, and required checks](#errors-warnings-and-required-checks) for the override. `guard_action`, LangChain `guard_tool`, and `ArcjetMiddleware` write `metadata.outcome` — see [Helper capture outcomes](#helper-capture-outcomes). CrewAI `register_arcjet_hooks` follows it from 1.4.0.
- **One Sequence per conversation.** Use `with arcjet_sequence(correlation_id=session.id):` for helpers and free `capture()`; pass `correlation_id=session.id` to raw `guard()`. Framework adapters each have a caller-owned reader in their skill. Do not mint a new id per turn.
- **HITL is not a policy gate.** CrewAI `human_input`, Strands `event.interrupt()`, Claude Agent SDK `can_use_tool`, OpenAI Agents `needs_approval`, Claude Managed Agents `always_ask` + `user.tool_confirmation`, and Google ADK `require_confirmation` are human-in-the-loop. Same trap as JS `humanInTheLoopMiddleware` and LangGraph `interrupt()`.

### Any callable – `guard_action`

```python
from arcjet.guard import launch_arcjet, TokenBucket, guard_action

aj = launch_arcjet(key=os.environ["ARCJET_KEY"])
job_limit = TokenBucket(
    label="queue.process-job",
    bucket="jobs",
    refill_rate=10,
    interval_seconds=60,
    max_tokens=10,
)

result = await guard_action(
    lambda: process_job(job),
    action="queue.process-job",
    guard=aj,
    rules=[job_limit(key=user_id, requested=1)],
    on_guard_error="deny",
)
```

`fn` takes no arguments – close over what you need. Sync code uses `guard_action_sync`. Raises `ArcjetDeniedError` on DENY, `ArcjetUnavailableError` when evaluation failed and `on_guard_error="deny"`. Guard `TokenBucket` takes `refill_rate` / `interval_seconds` / `max_tokens` (and optional `label` / `bucket`); that is not the request helper `token_bucket` (`interval` / `capacity`).

## Key patterns

- An empty `rules` list still calls `guard()` / the Decide API. `rules=[]` is a real decision, not a no-op skip.
- Use `metadata` for analytics/auditing context – nested JSON, not a flat string map. It appears in the Console and does not affect the decision. Do not put secrets or PII in it.
- The `label` string must identify the operation (`"tools.get-weather"`, `"queue.process-job"`) – it appears in the Console and groups which operations are being limited or blocked.
