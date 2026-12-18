# CLAUDE.md

Guidance for Claude Code when working in `ak-litellm`.

## Module Overview

`ak-litellm` wraps a LiteLLM gateway and presents the same public API as [`ak-claude`](https://github.com/ak--47/ak-claude) and [`ak-gemini`](https://github.com/ak--47/ak-gemini). It defaults to Mixpanel's deployment at `https://litellm.mixpanel.org`; `LITELLM_BASE_URL` points it elsewhere.

**The one design constraint: it is a drop-in.** An app that imports `ak-claude` or `ak-gemini` must run unchanged after swapping only the import line. Every decision in this package follows from that. Before changing anything, ask whether the change breaks a sibling-package caller.

This package is developed alongside its sibling packages (ak-claude, ak-gemini, ak-gpt, ak-jev) and the private `ak-ai-wrappers` shared-context repo. In a sibling checkout of ak-ai-wrappers, if present, read its `CLAUDE.md` and the design spec at `docs/superpowers/specs/2026-09-08-ak-litellm-design.md` first — the spec holds the raw live-probe results this package is built on. Neither file ships in this repo. Everything you need to work on the package standalone is here.

If a gateway behavior surprises you, check the "Things that will bite you" section below before changing code. Most surprises are upstream facts with a test already asserting them.

---

## Architecture

### File structure

| File | Role |
|---|---|
| `base.js` | `BaseLiteLLM`. Request building, sampling/reasoning gating, usage accounting, cost resolution, history, streaming plumbing. |
| `compat.js` | The drop-in alias layer. `normalizeOptions()` plus the helpers it uses. |
| `models.js` | Generated pricing table, model info, aliases, `resolvePricing`, `computeCost`. |
| `client.js` | Transport. Client construction, header parsing, error mapping, health check. |
| `capabilities.js` | What each model can do. Measured lists that override two wrong gateway flags. |
| `responses.js` | The `/v1/responses` adapter, for OpenAI web search only. |
| `unsupported.js` | `Embedding`, `ImageGenerator`, `AgentQuery` — constructors throw. |
| `transformer.js` | JSON transformation with few-shot, validation, retry. |
| `chat.js` | Multi-turn text. |
| `message.js` | Stateless one-off, structured output, validation retry. |
| `tool-agent.js` | Agent over caller-supplied tools. |
| `code-agent.js` | Six-tool coding agent. |
| `rag-agent.js` | Context-injection Q&A. |
| `json-helpers.js` | `extractJSON`, `attemptJSONRecovery`, `validateSchema`. |
| `index.js` | Public surface. |
| `cli.js` | Interactive chat, `--models`. |
| `types.d.ts` | The full typed surface. |
| `scripts/refresh-pricing.mjs` | Regenerates the `models.js` table from `GET /model/info`. |

Tests: `tests/unit/` (offline) and `tests/live/` (gated).

### Class hierarchy

```
BaseLiteLLM  (also exported as BaseClaude and BaseGemini)
├── Transformer
├── Chat
├── Message
├── ToolAgent
├── CodeAgent
└── RagAgent
```

`BaseClaude` and `BaseGemini` are the *same object* as `BaseLiteLLM`, not subclasses. Sibling code that does `class Foo extends BaseClaude` keeps working. `tests/unit/consumer-fixes.test.js` asserts the identity.

### Key design decisions

1. **Chat completions is the default transport, `/v1/responses` is the exception.** Only OpenAI web search needs the second route, because its tool does not exist on the first. `responses.js` adapts at both edges so nothing between them changes.
2. **The `openai` npm SDK is the HTTP client**, pointed at the gateway. Not raw `fetch`. It brings SSE parsing, retry with backoff, timeouts, and `.withResponse()` — which is the only way to read the cost header.
3. **`compat.js` is idempotent.** `normalizeOptions()` runs in subclass constructors *and* in the base constructor. Running it twice must not double-warn or double-translate.
4. **Warnings, never throws, never silence.** An option the gateway cannot honor warns once per process and is ignored. The only two suppressors are `logLevel: 'none'` and `AK_LITELLM_SILENCE_COMPAT=1`.
5. **Cost comes from the gateway when it can.** The `x-litellm-response-cost` header is authoritative. The pricing table is the fallback, flagged as such.
6. **Never hand-write the pricing table.** Regenerate it.

---

## Things that will bite you

These are verified live, not guesses. Do not "fix" the code that handles them.

### `drop_params` is OFF on this deployment

Most LiteLLM deployments strip parameters the upstream provider rejects. This one forwards them and you get a 400. `compat.samplingSupport()` ANDs two sources, and each can only remove a parameter:

1. **The gateway list.** `MODEL_INFO[id].supportedParams` is the snapshotted `model_info.supported_openai_params`. A missing `temperature` / `top_p` / `top_k` means the gateway rejects it. `null` means "the gateway did not say", not "supports nothing". Refresh it with `npm run refresh-pricing`.
2. **Measured family rules**, because the list is sometimes wrong. It lists `temperature` and `top_p` for `anthropic/claude-haiku-5-5`, which rejects both.

If the gateway changes after a release, `_withSamplingRecovery()` strips a rejected sampling param, retries (once per newly rejected param, at most three times), remembers it per model for the process, and warns once. Any other rejected parameter still throws.

The probe results (2026-11-19):

| Family | `temperature` | `top_p` | `top_k` |
|---|---|---|---|
| every `claude-*` on the gateway (sonnet-5-5, opus-5-5, fable-5-2, haiku-5-5, and the ids that route to them) | reject | reject | reject |
| an Anthropic model outside `CLAUDE5_FAMILY_REGEX` | accept alone | reject with `temperature` | accept |
| any `claude-*` while `reasoning_effort` is set | reject | reject | reject |
| `gpt-*` | reject | reject | reject |
| `gemini-3.8-flash` | reject | reject | reject |
| `gemini-4-*`, `glm-*`, `kimi-*`, `deepseek-*` | accept | accept | accept |

The reasoning row is why `_applySamplingParams()` runs **after** `_applyReasoningParams()` and passes `{ reasoning: !!params.reasoning_effort }` to `samplingSupport()`. Do not reorder them.

### Prompt caching works — but only on four models, and the gateway's flag lies

Changed 2026-09-11 when the key was upgraded. It is now the largest cost lever
in the package: **10x to 29x** on a repeated prefix.

Caches: `claude-sonnet-5`, `claude-opus-5`, `claude-opus-4-7`, `claude-fable-5-1`
(plus `advisor` / `executor`, which route to them).
Does **not** cache: `claude-haiku-4-5`, `gemini-3.8-flash`, every `gpt-*`.

Two traps:

1. **`model_info.supports_prompt_caching` is WRONG.** It reports `true` for all
   six non-caching models. Gate on `capabilities.CACHE_CAPABLE_MODELS`, which is
   measured. Never on the flag, never on a `/^claude-/` prefix — haiku breaks both.
2. **Cache tokens are INCLUDED in `prompt_tokens` here** (Google's convention).
   `computeCost()` subtracts them out and re-bills each bucket. ak-claude does
   the opposite and adds them on top. **Do not unify the two implementations.**

Size floor is ~1024 tokens; below it `cache_control` is accepted and does
nothing. `'auto'` is silent when it declines — that is deliberate, a no-op is
not a caller mistake.

### No cost header on streams

`x-litellm-response-cost` is absent on streaming responses, and the `-input`/`-output` variants read `0.0`. This is the entire reason `costSource` exists. A turn mixing streamed and non-streamed rounds falls back to the table **wholesale** — half-exact is worse than consistently estimated.

### Anthropic reserves the reasoning budget out of `max_tokens`

`maxTokens: 64` with `effort: 'high'` is a 400. `client.mapGatewayError()` catches `thinking.budget_tokens` and explains it. It deliberately does **not** raise `maxTokens` — that would override an explicit caller setting and guess at LiteLLM's effort-to-budget mapping.

### Web search is NOT Anthropic-only

0.1.0 said it was. Wrong. All three vendors search, in three shapes:
Anthropic `web_search_20250305` and Google `{ googleSearch: {} }` on chat
completions; OpenAI `{ type: 'web_search' }` on **`/v1/responses` only** — it is
a hard 400 on chat completions. `capabilities.webSearchStyle()` owns the mapping
and `base._useResponsesTransport()` owns the route switch.

### Assistant prefill has three behaviours, not two

`continue` (prepend your prefix), `restart` (200 but the model re-emits it — do
NOT prepend), `reject` (400). `capabilities.PREFILL_MODES` is the measured
table. Concatenating on a `restart` model yields `["red",["red","blue"]`.
Unknown models default to `restart`, the safe middle.

### Google tool-call ids carry a `thought_signature`

Ids look like `call_1902376__thought__AY89aQxx`. Echo them back verbatim. Never regenerate a tool-call id.

### Exactly one tool response per tool call

A partial set is a 400 on both Anthropic and Google. This is why `stop()` guards *before the next send*, not mid-round.

---

## Key APIs

### BaseLiteLLM (`base.js`)

Public: `init()`, `seed()`, `getHistory()`, `clearHistory()`, `getLastUsage()`, `estimate()`, `estimateCost()`, `listModels()`, `clients`.

Protected, and the ones you will touch:

| Method | Role |
|---|---|
| `_buildRequestParams(opts)` | The single place a request body is assembled. |
| `_buildTools(tools, model)` | Normalizes declarations and prepends the web-search server tool. |
| `_applyReasoningParams(params)` | `effort` → `reasoning_effort`. Runs first. |
| `_applySamplingParams(params, model)` | Gates `temperature`/`top_p`/`top_k`. Runs second. |
| `_call(params)` | The round-trip. Captures headers via `.withResponse()`. |
| `_resetUsage()` | Start of a turn. |
| `_accumulateUsage(response, headers)` | One round-trip's tokens and cost, added to the turn. |
| `_accumulateLastMetadata()` | Same, from `lastResponseMetadata`, for callers that already made the call. |
| `_streamUsage(chunk)` | The final usage chunk of a stream. |
| `_resolveCost()` | Header cost if every round had one, table estimate otherwise. |
| `_captureMetadata(response, headers)` | Builds a fresh `lastResponseMetadata` per round-trip. Identity matters — `transformer.js` compares it. |

`clients` is `{ openai, raw, anthropic: null, vertex: null }`. The two nulls are deliberate: nothing here talks to a provider directly.

### compat.js

`normalizeOptions(raw, className)` is the entry point. Also exported: `warnOnce`, `samplingSupport`, `modelProvider`, `supportsTopK`, `supportsWebSearch`, `normalizeToolDeclarations`, `normalizeToolChoice`, `buildWebSearchTool`, `labelsToMetadata`, `normalizeEffort`, `effortToReasoningEffort`, `_resetWarnings` (test seam).

`warnOnce` writes through pino when the level allows it and falls back to `console.warn` when it does not. That is intentional: `logLevel: 'error'` must not hide a compat warning.

### models.js

`MODEL_PRICING`, `MODEL_PRICING_AS_OF`, `MODEL_INFO`, `MODEL_ALIASES`, `EFFORT_LEVELS`, `DEFAULT_MODEL`, `resolvePricing`, `computeCost`, `budgetTokensToEffort`, `listModels`, `getModelInfo`, `refreshModelInfo`.

Alias resolution here is **silent**. The single warning lives in `compat.resolveModelName()`, to avoid a circular import.

`computeCost` takes two shapes: `computeCost(usageWithRequestedModel)` and `computeCost(usage, modelId)`. Both honor `{ at }` for date-windowed intro rates.

---

## Development commands

Run from this directory, or with `npm --prefix`.

```bash
npm run typecheck        # tsc --noEmit — fast, free, the default check
npm run build:cjs        # esbuild → index.cjs
npm test                 # memory cap check + unit suite, offline, no spend
npm run test:live        # LITELLM_LIVE=1, real spend, under a cent
npm run refresh-pricing  # regenerate the models.js table from GET /model/info
npm run probe-capabilities          # free: roster + routes drift check
npm run probe-capabilities -- --paid # also re-measures caching and prefill
node cli.js --models     # list every model with rates and capability flags
```

**Do not run the sibling packages' test suites.** They make real, paid API calls.

Jest needs the ESM flags. `npm test` already has them. To run one file:

```bash
node --no-warnings --experimental-vm-modules node_modules/jest/bin/jest.js tests/unit/compat.test.js
```

Plain `npx jest` fails on ESM.

---

## Memory

**[MEMORY.md](MEMORY.md)** at the repo root is the running log of
shipped work and decisions. Newest first. Read it before you change
behavior that a past decision set, or when a task refers to earlier
work. Update it every time you ship: what shipped, what was decided,
what broke and how it was fixed. Open `memory-archive/` only when a
task needs history older than the live file.

**MEMORY.md is capped at 5,000 words, and an entry is an index, not a
record** — date, what shipped or was decided, and a link to the spec,
deliverable, or plan carrying the real detail. Every agent that reads
it pays for its size, so a long entry means something didn't get
written into the right file. When the file passes 5,000 words, sweep
it: promote anything durable out of the entries about to leave, then
move whole entries verbatim, oldest first, into
`memory-archive/YYYY-MM.md`. Archived entries are never edited or
rewritten — history moves, it doesn't get summarised.

`scripts/check-memory-cap.mjs` enforces the cap; it runs in `npm test` (`npm run check:memory` alone). `scripts/` is not in the `files` array and is not published.

---

## Environment

| Variable | Purpose |
|---|---|
| `LITELLM_API_KEY` | Required. The gateway bearer key. |
| `LITELLM_BASE_URL` | Optional. Defaults to `https://litellm.mixpanel.org`. |
| `LITELLM_LIVE` | Set to `1` to un-skip the live suite. |
| `AK_LITELLM_SILENCE_COMPAT` | Set to `1` to suppress every compat warning. |
| `NODE_ENV` | Drives the default log level. |

`.env` is gitignored and holds a **live production key with a real budget**. Never commit it, never log it, never put it in a test fixture. The unit harness sets its own fake key before `dotenv` loads.

---

## Testing strategy

**Unit (`tests/unit/`, default `npm test`).** Fully offline. `_harness.js` mocks the `openai` module with `jest.unstable_mockModule`, so no code path can reach the network. Import the harness statically, then `await setup()` to dynamic-import `index.js`.

- `compat.test.js` — the alias layer, warn-once semantics, gating tables
- `pricing.test.js` — table completeness, aliases, intro windows, `computeCost`
- `request-shape.test.js` — what actually goes on the wire
- `consumer-fixes.test.js` — the regression suites ported from `ak-claude` and `ak-gemini`
- `capabilities.test.js` — caching gate and cost math, prefill modes, gating, transports

**Live (`tests/live/`).** Gated on `LITELLM_LIVE=1`. Uses `claude-haiku-4-5` with low caps, tracks its own spend, prints the total, and asserts it stayed under $0.50. Every gateway limitation in this file has a test there, so gateway drift breaks a test rather than a consumer's app.

**Drop-in proofs.** `scratch-dropin-claude.mjs` and `scratch-dropin-gemini.mjs` are sibling-package application code with one changed import each. Run them after any change to `compat.js`, `base.js` or a class constructor. They throw on the first missing field rather than logging a soft warning.

---

## When adding a feature

1. Check whether `ak-claude` or `ak-gemini` already has it, and match their names and result shapes.
2. If the gateway cannot support it, add it to the accepted-and-ignored table in `compat.js` with a reason. Do not throw.
2b. **Measure, do not trust `/model/info`.** Two of its flags are already known
   wrong. If a new feature depends on a capability flag, probe it live across
   the model families first and add the result to `capabilities.js` with the
   date and the numbers.
3. If it needs a provider-specific parameter, probe the model families live before shipping. `drop_params` is off.
4. Add a unit test. Add a live test if it depends on gateway behavior.
5. Run `npm run typecheck`, `npm test`, and both drop-in scripts.
