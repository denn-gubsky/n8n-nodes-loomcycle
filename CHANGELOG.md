# Changelog

All notable changes to `n8n-nodes-loomcycle` are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); the project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Dropped three mentions of loomcycle's Bash tool and Bashbox sandbox, which loomcycle v1.172.0 removed: the Volume node's access-mode help, the Agent Def code-agent hint and the README's code-agents section. Text only.

## [4.6.0] — 2026-10-15

**Minor release.** Phase 6, the last phase of the v1.113 catch-up: n8n as the policy behind a loomcycle hook. **37 nodes.**

### Added

- **LoomCycle: Hook Call** trigger — a webhook trigger that a HookDef's http body points at. The workflow decides each call, and its answer goes back as the hook's response: deny or rewrite a tool call, add context, stop a run before it starts, keep an agent working or hold its answer for review, release or drop a channel message.
  - **Signature verification fails closed**, with the LoomCycle Secret API credential, the same one the Credential node stores in loomcycle for the HookDef's signing credential. The scheme is `t=<unix>,v1=<hex HMAC-SHA256(secret, t + "." + raw body)>`.
  - **Replay protection:** a timestamp window (default 300 s), plus each `(delivery_id, t)` accepted once. loomcycle re-signs a legitimate retry with a fresh `t`, so a retry passes and a verbatim replay does not. The unsigned `X-Loomcycle-Delivery` / `-Hook` headers are never trusted.
    - The seen pairs are pruned by **age**, never by count, so a busy hook cannot evict a still-replayable pair.
    - The record is exact within one n8n process. Across concurrent executions or queue-mode workers it is best-effort, and the window is the hard bound.
  - **Only These Hooks** binds the trigger to the signed `hook_name`. The signature covers the body, not the endpoint, so without it a call captured for one hook could be replayed to another trigger that shares the secret.
  - The emitted data is parsed from the **signed bytes**, not from n8n's own parse of the body.
  - **Respond:** with the last node's output (default), through a Respond to Webhook node, or immediately with an allowing `{}` (not n8n's default "Workflow was started" message).
  - **Verified with `node:crypto`, not the adapter's `verifyLoomcycleDelivery`.** The adapter's Web Crypto lookup goes through `globalThis`, which the n8n Cloud scanner bans, so bundling it would fail verification. The built trigger contains no `globalThis`.
- README section **Hook policy in n8n**: the five steps from shared secret to answer.

### Verified against a local loomcycle v1.113.0

- A signed HookDef was attached to a run and delivered to a capture listener. The compiled trigger verified that **real** delivery, and refused it replayed, tampered and with a wrong secret.
- Separately, against the same server, loomcycle's handling of the answers was confirmed: `204` and `{}` allow; `{"decision":"deny","reason":…}` stops the run before it starts; `{"additional_context":…}` reaches the run as a `context` hook decision.

**Not yet verified in a live n8n.** The response path (n8n relaying the last node's output) is n8n's own webhook machinery and was not exercised here.

## [4.5.0] — 2026-10-15

**Minor release.** Phase 5 of the v1.113 catch-up: what triggers a run, held channels, and paging. **Includes one bug fix found live: channel webhooks.**

### Fixed

- **A channel webhook could not be created from the Webhook node.** The node sent the channel without `delivery: "channel"`, and loomcycle reads that as an agent spawn with no agent and refuses it ("delivery=spawn requires agent"). Confirmed against a local v1.113. The node now sends the delivery explicitly. A saved workflow that set only a channel is read as a channel webhook, so it works without editing. The regression test fails on the old code.

### Added

- **Schedule**
  - **Each Fire**: run an agent, publish to a channel (v1.77), or start a team walk with literal variables and an input (v1.104).
  - **Concurrency Policy** (v1.105). It is dropped for a channel schedule, which the server would refuse.
  - **Max Fires**.
  - Runtime ops (v1.113): **List All**, **Get State**, **Run Now**, **Pause**, **Resume**.
  - *Catch-Up Max*'s description is corrected: 0 fires once for all missed slots, it does not skip them.
- **Webhook**
  - **Each Delivery**: agent, channel or team. Team variables are JSONPaths into the body; unlike a schedule's, they are not literals.
  - **Verification**: a stored `$cred:` credential (a literal is refused before sending), a method, a forge **provider** and an **events** filter (v1.113). These merge key by key onto any `auth` in the Advanced Overlay.
- **Channel**: **Hold Messages** and **Release** (v1.77), and **Publish Hooks** (`channel_publish` HookDefs, v1.99). On Update, *Hold Messages* off and an empty hook selection are sent as given, since both are real requests.
- **History**: Search **Match: What Was Said** (v1.80, needs an embedder), and Get **Turn Paging** (v1.98).
- **Path**: List **Page Size** and **Cursor** (v1.76).
- **Memory**: Search **Said After / Said Before / True At** (v1.66).

### Corrected

- **Version claims in Phases 0–4** (4.0.0–4.4.0), checked against the release each feature first shipped in. They are description text only; no behaviour changed.
  - HookDef needs loomcycle ≥ **v1.96**, not v1.97. v1.97 is where the old registration API was removed.
  - Retune and Get Run Config need **v1.83** (per-run model overrides v1.82), and Context Mode needs **v1.70**, not v1.85.
  - A team walk has been a run since **v1.77**, not v1.101. Team variables arrived in **v1.104**, not v1.89.
  - Team Promote / Retire / Verify have been on the adapter since **v1.77**, not v1.113 as 4.2.0 said. Only fork-with-promote and ask-at-cap are v1.113, verifying an unsaved graph is v1.105, and team channels are v1.108.

### Verified against a local loomcycle v1.113.0

Through the compiled nodes:
- **Schedules:** a team schedule with variables, overlap policy and max fires; Get State, Run Now, Pause and Resume; a channel schedule with a stale policy, saved without it.
- **Webhooks:** a channel webhook from **saved-workflow parameters** (refused before this fix); a team webhook with a JSONPath variable; a GitHub-provider webhook with an events filter, all verified via `$cred:`.
- **Channels:** a held channel stored two publishes, Release 1 delivered one, `still_held: 1`.
- **Paging:** Path and History paging.

**Not verified:** content search, since the local server has no embedder. **Not yet verified in a live n8n.**

## [4.4.0] — 2026-10-15

**Minor release.** Phase 4 of the v1.113 catch-up: loomcycle's credential store from n8n. This closes the "env-var mirror" gap the package documented since v1.x: a secret no longer has to be copied by hand into loomcycle's environment. **36 nodes, 2 credential types.**

### Added

- **LoomCycle Credential** node — `Create or Rotate` / `Get` / `List` / `Delete`.
  - The value is read from a **LoomCycle Secret API** credential, never from a node parameter, so it stays out of the workflow JSON and the execution data. Outputs are metadata only, and a test asserts the secret appears in no output, error included.
  - *Send It To* exposes the three meanings of `allowed_urls`: no restriction (or keep on rotate), only these https URLs, and nowhere (compare-only).
  - *Expires At* is sent as RFC 3339; loomcycle enforces it from v1.113.
- **LoomCycle Secret API** credential type: one password field. The Hook Call trigger (a later phase) uses the same credential to verify signed hook deliveries.

### Changed

- The Hook node's *Signing Credential* and the MCP Server node's header notice now point at the Credential node. The signing description also says which credentials can sign.

### Verified against a local loomcycle v1.113.0

Through the compiled nodes:
- An unrestricted credential, an https-restricted one and a compare-only one were created; List shows their URL policies.
- A HookDef was created signing with `$cred:` of the stored credential.
- An expiry in the past was refused, and delete worked.

Two findings are now in the field descriptions:
- **Allowed URLs must be https.**
- **An admin token's HookDef create accepts any signing credential**, so a compare-only or non-covering one shows up only when a call is signed.

**Not yet verified in a live n8n.**

## [4.3.0] — 2026-10-15

**Minor release.** Phase 3 of the v1.113 catch-up: two judgement primitives. **33 → 35 nodes.**

### Added

- **LoomCycle Decision** — `Decide` / `List Models` (RFC EB, loomcycle ≥ v1.107).
  - Ask a decision model typed questions about a JSON state. *Choice*, *Yes / No* and *Score* questions are built from fields, with one option or level per line (`name: what it means`), or given as raw JSON.
  - The output keeps every answer with its probabilities and adds `values`: one plain value per question for an IF / Switch node. A definite no is kept as `0`, never dropped.
  - The model dropdown marks the deployment's default.
- **LoomCycle Evaluation** — `Submit` / `Get` / `List for Run` / `List for Definition` / `Aggregate`. This was the last unbuilt node from the original n8n RFC; loomcycle v1.113 served evaluations over HTTP for it. Score `0` is always sent, since it is a real score. Needs a tenant-level token, and the node says so.

### Fixed

- **A deployment that lacks a feature no longer reads as "backend unavailable".** Some 503s mean the feature is not configured on this deployment: `decision_not_configured`, `vector_unsupported`, `store_unavailable`. These now say what is missing and that retrying will not help.

### Verified against a local loomcycle v1.113.0

Through the compiled nodes: Submit with a score of 0 plus a dimension and rationale, read back by List for Run and Get. Decide on a deployment with no decision models returned the new message (`code: decision_not_configured`, `retryable: false`). **Answers from a real decision model were not exercised.** The local server has none, so the question shapes are covered by unit tests against the adapter types. **Not yet verified in a live n8n.**

## [4.2.0] — 2026-10-15

**Minor release.** Phase 2 of the v1.113 catch-up: the Team node catches up to loomcycle's team arc (v1.89–v1.113).

### Added

- **Version lifecycle:** `Promote`, `Retire` (or un-retire), `List Versions`, and `Verify`, against a hash or against an **unsaved graph**, which returns every problem a save would hit, each with a JSON path. `Create` / `Fork` gain a **Promote** toggle (Create on, Fork off) and Fork a **Parent Def ID**.
  - This closes the README's long-standing gap where a fork could not be put in force from n8n. The in-node notice saying so is gone.
- **A walk is a run:** `Run` can start it detached (*Wait for the Walk to Finish* off) and returns its `run_id`. New ops take that `run_id`: `Cancel Walk`, `List Walk Runs` (the walk plus every member, paged), and `Get` / `Set Breakpoints`. An empty breakpoint set clears them, since the set replaces the armed one.
- **Run options:** **Variables** (the team's declared `${var.*}`; undeclared names are refused), **Hold States for Review**, **Breakpoints**, **Review Time Limit**, **Idempotency Key** (a retried start returns the same walk, `deduplicated: true`), and **Ask a Human at the Iteration Cap**.
- **Team channels from outside the team:** `List Channels` (with message and held counts), `Peek Channel`, `Release Channel`.

### Changed

- `Create` and `Fork` now send `promote` explicitly. Their defaults match the server's, so existing workflows behave the same.

### Verified against a local loomcycle v1.113.0

Verify-draft, create, fork (unpromoted), promote, versions, a synchronous walk with a variable, a detached walk retried with the same key (same `run_id`, `deduplicated`), walk runs, channels, retire, an undeclared variable refused (`tool_refused`, `retryable: false`) and delete, all through the compiled node. Breakpoints answer only for a live walk (404 `no_live_walk` once it ended). **Not yet verified in a live n8n.**

## [4.1.0] — 2026-10-15

**Minor release.** Phase 1 of the v1.113 catch-up: the run controls loomcycle added between v1.82 and v1.113. **32 → 33 nodes.**

### Added

- **Run → Spawn: per-run settings** (*Additional Fields*): Model (dropdown of the deployment's chat aliases), Provider, Tier, Effort, Max Tokens, Max Iterations, **Output Schema** (the parsed answer is returned as `structured`, read from the run once it ends), **Tool Choice** (mode, tool, until), **Hold for Review** + Review Time Limit, **Idempotency Key**, **Max Wall Time**, **Context Mode**, **Max Context Tokens**, **Hooks** and **No Trace**. Untouched fields send nothing, so an existing workflow's request is byte-identical.
  - **Hooks** takes HookDef names and attaches each under the event its definition answers. The server refuses a hook listed under any other event, so the node looks the event up instead of asking you to pair them.
- **Run: ten new operations** — `Get Run`, `List Children`, `Review`, `Retune`, `Get Run Config` (overrides / effective settings with their source / first prompt), `Delete Run Tree`, and drafts: `Create Draft`, `Update Draft`, `Start Draft`, `Delete Draft`. A draft never carries a bearer, credentials, a session or an idempotency key; Start Draft takes the bearer and credentials.
- **LoomCycle: Review Pending** trigger (loomcycle ≥ v1.113) — fires for each run held for review. It re-checks `awaited_state` itself, because an older server ignores the filter and would return every running run. Its dedup state is the set of runs held at the last poll, so a revised answer held again fires again.

### Verified against a local loomcycle v1.113.0

With a deterministic code-js agent, driving the compiled nodes:
- An output schema produced `structured`, and a repeated idempotency key returned `deduplicated: true`.
- A held run was caught by Review Pending, then released as approved by **Retune → Hold for Review off**.
- Reject without feedback ended a run `rejected`, which Run Completed then emitted.
- A draft went through create, update (new prompt), start and delete-tree.
- Retune and Get Run Config (overrides) answer for live runs only; on an ended run they 404. First Prompt works after the end.

**Not yet verified in a live n8n.**

## [4.0.0] — 2026-10-15

**Major release.** Catches the nodes up to loomcycle **v1.113** (`@loomcycle/client` `^1.55.0` → `^1.113.0`). Phase 0 of the v1.113 catch-up: the breaking upstream changes, and two triggers/filters that silently returned nothing.

### Breaking

- **The Hook node now manages hook definitions (HookDef, RFC DK).** loomcycle v1.97 removed global hook registration (`POST /v1/hooks`, `registerHook` / `listHooks` / `deleteHook`) and dropped its table, so the `Register` / `List` / `Delete` operations no longer had anything to call. They are removed. The node's new operations: `Create` / `Fork` / `Get` / `List Names` / `List Versions` / `Promote` / `Retire` / `Verify` / `Delete`. A saved workflow that used a removed operation shows it as an invalid value; pick a new operation and fill its fields.
  - A HookDef fires on nothing by itself: name it in an agent definition's `hooks:` (or a `tools[]` entry), on a team state, or on a run.
  - **Create registers only when the definition changed** (`ensureHookDef`). A HookDef create is not content-addressed, so a workflow that re-ran a plain create would add an identical version every time. Turn off *Only If Changed* to always mint one.
  - **Signing Credential** (loomcycle ≥ v1.113): a webhook body names a stored credential as `$cred:<name>`, and every call carries `X-Loomcycle-Signature`. A literal secret is refused before the request is sent.

### Fixed

- **`LoomCycle: Run Completed` never fired.** The poll listed a user's runs without a status filter, and loomcycle answers that with **running runs only** (true since at least v0.34), so no completed, failed or cancelled run ever matched. It now asks for each selected terminal status by name — one request per status, which works on every loomcycle version. Confirmed against a local v1.113: a failed run is absent from the unfiltered listing and present under `status=failed`. The regression tests model the server's real behaviour and fail on the old code.
- **`Run → List Agents` with Status "All" returned running runs only**, for the same reason. "All" now sends `status=all` (accepted since loomcycle v0.4), including for saved workflows.
- **A token-budget refusal no longer reads as backpressure.** `TokenLimitExceededError` is its own error now, with who hit the budget, usage and limit, and "retrying will not help". Rate limits (`RateLimitedError`) show the server's retry window. Oversized prompts and requests are no longer reported as "snapshot too large".
- **A missing scope is named.** loomcycle v1.113 answers a scope 403 with the scope it wanted (`InsufficientScopeError`); the error now says, for example, *missing the "llm:gateway" scope*. This also covers the **Chat Model**, where an isolated user token without `llm:gateway` used to fail with only "insufficient scope".
- **MCP Server header guidance.** From loomcycle v1.113 a runtime MCP server definition holding `${LOOMCYCLE_*}` is refused when dialed unless an admin saved it. The node, its notice and the README now recommend `$cred:<name>`.

### Added

- **Spawn reports review holds.** A run held for an operator's verdict (`review: true`, or an `agent_stop` hook answering "hold") ends the drain with `awaitingReview: { expiresAt, round, heldBy }` instead of blocking until the hold expires. Approve or reject it from outside the execution.
- **Spawn reports `deduplicated: true`** when an idempotency key was already held (loomcycle ≥ v1.106).
- **Failed runs say whether retrying can help.** The run's `error_info` classification appears in the error description.
- **Continue-on-fail output carries `code` and `retryable`** (and `errorCategory` for a failed run), so a workflow can branch on whether to retry instead of parsing the message.
- `Rejected` and `Configured` statuses on Run Completed and List Agents.

### Verified

Typecheck, lint and 429 tests pass. The compiled nodes were driven against a **locally built loomcycle v1.113.0** (Hook create twice → `changed: false`; a bad fork → `code: tool_refused, retryable: false`; the trigger emitting failed runs, then deduping). **Not yet verified in a live n8n.**

## [3.16.1] — 2026-08-18

**Patch.** Guards against a silent data-orphaning trap found by a real workflow.

### Fixed

- **A Path in `Document ID` is now refused instead of orphaning a chunk.** The substrate accepts `document_id` **verbatim and does not check that the document exists**, so passing a Path-tree path (`/documents/news/tech-news`) where an ID belongs reported success, stored the chunk, and left it **invisible** — no document owned it, so neither the UI nor `query_chunks` could ever render it. Only `get_chunk` by its raw id could reach it.

  Confirmed against a live v1.55: the orphan was retrievable by id with `document_id` set to the literal path, while the real document at that path contained only its root and one other chunk.

  `Document → Create Chunk` / `Update Chunk` and `Fact → Upsert Fact` now fail before the wire call when the field starts with `/`, and the message names the fix — run **Get Document** with that path and use the `document_id` it returns. A leading slash is the reliable tell, since document IDs are hex.

- Both field descriptions now say **ID, not Path**, so the trap is visible while configuring rather than after the run.

- **`Get` / `Delete Document` can now be addressed by Path alone.** `ID` was a single `required: true` field spanning 23 operations, including these two — so n8n demanded an ID even though the substrate accepts either, making the path route unreachable in the UI. That also blocked the documented remedy for the orphan-chunk trap above: "run Get Document with the path" was impossible to actually do.

  The field is now split — optional for `Get` / `Delete Document`, still required for the chunk-level ops and for `Set Path` / `Export` / `Set Remote` / `Sync` / `Diff Remote`, which genuinely take an ID only. The executor refuses the case where both are empty, naming both fields. `Path` is also now offered on `Delete Document`, which the substrate accepts too.

### Why a guard rather than resolving the path automatically

Silently resolving would be worse. `Get Document` by path is a separate call whose failure mode (no such path) matters to the caller, and quietly turning one op into two would hide that. A workflow that means to write into a known document should hold its ID; failing loudly is what turns this from a data-integrity bug into a two-second fix.

## [3.16.0] — 2026-08-18

**Minor release.** Chat history, the first genuinely event-driven trigger, and runtime maintenance. **Phase 5 — the final phase of the v1.55 catch-up.** 30 → 32 nodes.

### Added

- **LoomCycle History node** (10 ops, RFC BE, loomcycle ≥ v1.20) — `List` / `Get` / `Search` / `Related` / `Rename` / `Annotate` / `Pin` / `Archive` / `Recap` / `Resume`. Past chats as first-class objects, with the owner resolved server-side so a caller picks a **scope** (self / user / tenant / global) rather than naming one.
- **LoomCycle: Change Event trigger** (RFC CD Part C, ≥ v1.54) — loomcycle POSTs HMAC-signed batches to this node's webhook URL on every memory / document write. **No polling**, because the runtime pushes.
- **Snapshot node gains 4 runtime-maintenance ops** — `Pause Runtime` / `Resume Runtime` / `Get Runtime State` / `Resolve Probe`. Grouped there because they are what you reach for *around* a snapshot: pause so nothing is admitted mid-capture, capture, deploy or restore, resume.

### Verified against a live loomcycle v1.55 before implementing

The most consequential finding in this phase, and it changes how the node reads:

- **`history` op=search matches the chat TITLE only.** A query of `"agentic memory"` returned **zero** results against a deployment holding a chat whose own summary is entirely about agentic memory architectures. It is a case-insensitive substring on the title, not a content or summary search — the substrate's own docs call it a "metadata MVP". Both the operation description and the Query field now say so explicitly, and point at **Related**.
- **`related` is the real content-aware path** and works: it scored the same chat 0.58 for `"agentic memory architectures"` and returned it. It takes `query` **or** `session_id`, never both, so the node makes that a radio choice rather than two fields an operator could fill in together.
- `format` has a **third** value beyond the documented `markdown`: **`conversation`**, which renders only user and assistant turns — no header, no tool traffic, no runtime payloads. Exposed as its own option, because that is the one to use when feeding a chat to a model.
- `include_internal` exists and defaults off: chats served by loomcycle's own maintenance agents are runtime bookkeeping rather than conversations.
- A listing carries each chat's **rolling summary**, which for a long conversation is many kilobytes. A note on the node warns to page with Offset rather than raising the limit.

### Notable design decisions

- **Signature verification fails closed.** The Change Event trigger verifies HMAC-SHA256 over `req.rawBody` — the exact bytes loomcycle signed — using a constant-time compare. If the raw body is unavailable the node **refuses the request** rather than falling back to re-serialising the parsed body, whose key order and whitespace would not match what was signed. An unsigned, wrongly-signed or unverifiable request is never accepted; the endpoint URL is the only other thing protecting it.
- **Dedupe on `seq`, not arrival.** Delivery is at-least-once and loomcycle resumes from its own persisted cursor across restarts, so a repeated batch is expected rather than exceptional. A replay is acknowledged (so loomcycle advances) but starts no execution; a partially-overlapping batch emits only the new events. An event with no usable `seq` passes through — dropping it would lose data to guard against a duplicate that may not exist.
- **An unrecognised envelope degrades to pass-through.** The extractor accepts `events` / `changes` / `items`, and otherwise treats the whole body as one event, so a future shape change surfaces data rather than silently emitting nothing.
- **`Annotate` omits an empty tag CSV.** The tag set *replaces* the existing one, so sending `[]` would clear a chat's tags as a side effect of editing only its description.
- **`Pin` / `Archive` always send their boolean.** Unlike the list filters, `false` here is the meaningful *unpin* / *unarchive* instruction rather than an absent value.
- **`Get`'s structured default is an omitted `format`**, not an empty string.
- The static-data helpers were widened to accept `IWebhookFunctions`, since a webhook trigger needs the same cursor persistence a polling one does.

### Docs

The README gains a **"Which credential do I need?"** section. The point worth surfacing: since **v1.53.2 (RFC CB)** a non-isolated tenant-member token reaches the tenant's Library, Documents and Memory over HTTP with no new scope and no re-mint — which is what makes the Document, Fact and Memory nodes usable from a delegated per-user credential. An **isolated** token is still confined, and the carve-out is HTTP-only.

## [3.15.0] — 2026-08-17

**Minor release.** The governance and multi-tenancy surface — who is in the deployment, what is held about them, who may act, and what it costs. Phase 4 of the v1.55 catch-up. **26 → 30 nodes.**

### Added

- **LoomCycle Directory node** (3 ops, loomcycle ≥ v1.46) — `List Users` / `Inspect Subject` / `List Tenants`. Read-only by design: a user here is **derived from run activity**, not a stored record, so there is nothing to write.
- **LoomCycle Erasure node** (2 ops, RFC BL P5, ≥ v1.45) — `Report` (read-only, three tiers) and `Execute` (removes tiers 1 and 2). The natural home for a GDPR data-subject-request workflow.
- **LoomCycle User node** (3 ops, RFC BX P2, ≥ v1.50) — `List` / `List Tokens` / `Revoke Token`.
- **LoomCycle Usage node** (3 ops, RFC AV / AW, ≥ v1.10 / v1.11) — `Usage Report` / `List Limits` / `Get Config`.

### Verified against a live loomcycle v1.55 before implementing

- **`directory` op=tenants refuses a tenant-scoped token outright** rather than returning a filtered list — the substrate's own message explains why, so it passes through unaltered.
- **`erasure` op=report is not audit-gated**, and a dry-run `execute` is accepted and deletes nothing, echoing `dry_run: true` plus a `deleted` map of what *would* go.
- The live execute response confirmed its own shape: `retained.usage_ledger` is a prose explanation rather than a count, and `notes` literally states **"THIS RESPONSE IS THE ONLY DURABLE RECORD OF WHAT WAS NOT REACHED"**.
- `inspect` returned `documents: 1` on this SQL-Memory-enabled instance, confirming that an *absent* `documents` key means the plane was not examined rather than empty.

### Notable design decisions

- **Erasure's confirmation is checked locally, before any wire call.** The substrate requires `confirm === subject`; validating first means a typo cannot reach a destructive endpoint at all. `dryRun` is also sent **explicitly** rather than relying on the server default, so a reader of the payload can see which mode the request is in.
- **The Erasure response is returned verbatim, dry run or not** — it is the only durable record of tier-3 residue. A test asserts the whole object survives rather than being summarised.
- **Minting a delegated token is absent from the User node**, exactly as on Operator Token: the substrate returns the bearer plaintext once, and surfacing it would persist a live credential into n8n execution data. Enforced at the op list **and** re-refused in the executor, with tests locking both.
- **Budget writes and identity CRUD are deliberately out of scope — both are operator work.** Setting a ceiling and provisioning a user belong in the loomcycle CLI / Web UI, not in a workflow that might do either as a side effect. `setLimit` makes the point sharply: it is a full-row upsert, so a tier left blank in an n8n form is *cleared to unlimited* rather than left alone, while a literal `0` would be a zero ceiling refusing every run. Neither reading is what a half-filled form intends. Both families are excluded from their op lists **and** refused in the executor, with tests locking the op lists exactly.
- **`Revoke Token` is the one write that stays.** Cutting off a leaked credential is precisely the thing worth automating on an alert, and unlike the others it is narrow, reversible in effect (mint a new one) and cannot silently clear anything.
- **An explicitly empty `tenant` is threaded through, not dropped.** For an admin token `""` selects the default tenant whereas omitting the field makes the server refuse rather than guess — so the two cases must stay distinguishable.
- **`Delete` on a user says what it does *not* do.** Its envelope states that owned data survives and points at the Erasure node, because "delete user" reads like erasure and is not.

### Requires

Erasure needs `LOOMCYCLE_AUDIT_LOG_PATH` set on the deployment (loomcycle ≥ v1.55) or it is disabled entirely. The User node needs a persistent store (503 otherwise). Budget **writes** stay operator-only even for a tenant member (the RFC CB carve-out).

## [3.14.0] — 2026-08-17

**Minor release.** Agent Teams (RFC AP) — the closest analogue loomcycle has to an n8n workflow, now designable and runnable from the canvas. Phase 3 of the v1.55 catch-up. **25 → 26 nodes.**

### Added

- **LoomCycle Team node** (7 ops, RFC AP, loomcycle ≥ v1.17.1):
  - **List** (`listTeams`) — every visible team with its version roll-up. Backs a new `loadTeams` dropdown badged with `latest vN`, the version count, and a warning when the active version is retired.
  - **Get** (`getTeamDef`) — one version's full record including its editable graph.
  - **Create** (`createTeam`) / **Fork** (`forkTeam`) — author a workflow graph: `entry`, `states` (each `{state, handler}` with handler kind **agent** / **parallel** / **consolidator** / **terminal**), `transitions` (`{from, to, on}`), plus optional `max_iterations` and presentation-only `colors`. Validated server-side before any write.
  - **Delete** (`deleteTeam`) — every version plus the active pointer.
  - **Run** (`runTeam`) — walk the graph by name (active version) or by `def_id` (an exact version). Optionally bind a **Document chunk task board**: each transition persists `chunk.status`, so progress is durable and a later Run **resumes** from it.
  - **Render Diagram** (`renderTeamDiagram`) — Mermaid `stateDiagram-v2`, optionally highlighting one state.

### Verified against a live loomcycle v1.55 before implementing

Probing the substrate first this time, rather than after:

- **Handler kinds are `agent` / `parallel` / `consolidator` / `terminal`.** A plausible-looking `single` is refused with `unknown handler kind "single"`. The overlay is operator-authored JSON, so the field description now names the four explicitly.
- **`create` promotes by default; `fork` does NOT** (`promoted: false` in the response). Confirmed the consequence: `render_diagram` by name resolved to v1, the promoted version, while the v2 fork stayed invisible to name addressing.
- Graph validation genuinely runs pre-write, so a bad graph is refused rather than stored.

### Notable design decisions

- **Team does not reuse `buildSubstrateInput`.** Unlike every other Def family, the adapter exposes seven *typed* methods here rather than one op-discriminated call, so the executor calls them directly.
- **`Fork` ships with an in-node notice, not silence.** Because the adapter has no `promote` wrapper, a fork is only reachable by `def_id` — so `Run` gained a **Target By** selector (name → active version, or def_id → an exact version) and the Fork op carries a notice explaining the situation. Shipping Fork without that would have produced versions operators could not use and could not explain.
- **`names` is normalised from `null` to `[]`.** The wire returns a Go nil-slice when empty; normalising once here spares every downstream expression a null check. Both the executor and `loadTeams` handle it, each with a test.
- **`boardScope` is never sent alone.** It qualifies a board chunk, so without one it is meaningless — omitted rather than defaulted.
- **The overlay is parsed strictly.** A JSON typo fails in the node naming itself, instead of arriving as a server-side complaint about a graph the operator never meant to send.
- **`promote` / `retire` / `verify` are absent, not hand-rolled.** They have no adapter method; a local HTTP call would violate the single-wire-egress rule. Recorded in the README's new "Known upstream gaps" section along with `render_diagram`'s overlay preview / `format` and `run`'s `interrupt_on_cap`.

## [3.13.0] — 2026-08-17

**Minor release.** Surfaces loomcycle's chunked-graph **Document** store and the RFC CC **verified-writes fact tier** — the single largest unsurfaced substrate family in the v1.55 catch-up. Phase 2 of the v1.55 catch-up. **22 → 25 nodes.**

`client.document(...)` carries 46 ops. Rather than one unusable operation picker, they are split by **audience**: a Document op edits structure, a Fact op makes or checks a claim about a subject. Both hit the same wire method — what distinguishes a fact on the wire is that it carries `subject` + `type`, which is how the substrate's ontology gate tells them apart.

### Added

- **LoomCycle Document node** (36 ops, RFC AK + BS / BO / CE, loomcycle ≥ v1.4):
  - **Documents** — Create (optionally naming it in the Path tree) / Get (by ID or path) / Documents Summary / Query Documents / Delete / Set Path.
  - **Chunks** — Create / Get / Update / Delete / Move (cycle-guarded) / Reorder.
  - **Edges + discovery (RFC BS)** — Link / Unlink / Get Edges, plus **Backlinks**, **Related** (vector-near) and **Unlinked Mentions**.
  - **Tags (RFC BS)** — Add / Remove / List. Nested with `/`.
  - **Types** — Define Type / List Types.
  - **Query Chunks** — structured filters (document / type / status / tag / tag prefix / `Under Path`) **or** a raw read-only `SELECT` escape hatch, gated by the SQL Memory statement validator.
  - **Per-chunk versions (RFC BS)** — History / Get Version / Diff Revisions (unified diff).
  - **Import / export** — Markdown (round-trippable by default) and **JSON Canvas**, the format Obsidian Canvas uses.
  - **Image assets (RFC BO)** — Set Asset takes an n8n binary property and base64-encodes it with its media type.
  - **Federation (RFC CE)** — Set Remote / Sync (pull or push) / **Diff Remote**, the read-only dry run.
- **LoomCycle Fact node** (10 ops, RFC CC, loomcycle ≥ v1.54) — Remember / Upsert Fact / Supersede Fact / List Facts / Judge Fact / Verbatim Answer / Verification Stats / Graph Recall / Propose Entity / Search.
- **LoomCycle Document Source node** (`documentSourceDef`, RFC CE, loomcycle ≥ v1.54) — Create / Fork / Get / List Versions / Retire. Operator-admin only; reuses the shared op-discriminated `buildSubstrateInput` path.

### Notable design decisions

- **Split by audience, not by transport.** One 46-op node would have been unnavigable, and the two halves have genuinely different users: someone authoring a document tree versus someone recording and auditing claims.
- **Absent is not empty.** The executor assembles each op's payload field by field, because the substrate distinguishes the two in load-bearing places: `tags` omitted means *unchanged* while `[]` means *clear*, and `revision` omitted means *no concurrency guard*. Blanket-sending every parameter would silently clear tags on an update. Tests assert omission as strongly as inclusion.
- **`position: 0` survives; `revision: 0` does not.** Position zero is a legitimate destination (first sibling); revision zero means "no optimistic-concurrency guard". Both are 0 in the UI and must diverge on the wire.
- **`include_metadata: false` is sent explicitly** on Export Markdown — it is meaningful (clean human prose that does *not* round-trip), so dropping it as falsy would silently change the output.
- **Judge Fact refuses locally without a reason.** The substrate requires one; failing in the node names the missing field instead of surfacing an opaque 4xx. And `judged_at` / `judged_by` are deliberately absent from the node — the substrate stamps them and accepts no wire field, because a caller able to set them could launder a machine verdict into an operator one. A test locks their absence.
- **Refuted facts are withheld, not deleted.** *Include Refuted* is off by default so a workflow consumes verified facts; turn it on to audit what failed rather than to treat it as truth.
- **`api_key_env` carries a name, not a secret.** The Document Source overlay references the peer bearer by env-var name, resolved at use time; plaintext never travels this wire path.

### Verified against a live loomcycle v1.55 — three wire shapes corrected

Driving each op through the `document` MCP meta-tool before trusting the typed adapter surface caught three payloads that would have failed on **every** call. `DocumentToolInput` is a loose passthrough with an index signature, so none of them were type errors:

- **`reorder_chunk` is RELATIVE, not absolute.** It takes `direction: up | down`; an absolute `position` is refused with `direction must be "up" or "down"`. The node now exposes a Direction selector.
- **`supersede_chunk` takes TWO ids and no content.** `id` is the **replacement** chunk and `supersedes_id` the retired one — the substrate refuses each in turn if absent. It is a pure link between two existing chunks, so the corrected fact is written first with Upsert Fact. The original single-`id` field also had the semantics backwards.
- **`upsert_chunk` requires `document_id`.** A fact is still a chunk, so it must live in a document; without it the op fails with `create_chunk: missing required field: document_id`. It was documented as optional.

Confirmed correct in the same pass: omitted `tags` leave a chunk's tags **unchanged** (the update returned them intact), a stale `revision` returns `revision conflict (you passed 1, current is 2)`, `include_metadata: false` yields clean prose with no HTML comments, and `judge_fact` refuses a verdict with no reason.

### Bi-temporal surface (closed in this release)

The fact tier tracks **when a fact was true in the world** separately from when it was recorded, and the whole point of that is being able to ask what was true at a past instant. All of it is now exposed:

- **Fact Options** on Upsert Fact / Remember — **Valid At** (backdate a fact you learned late), **Invalid At** (when it stopped being true; empty = still true), **Class** (`derived` vs `evidential`, the latter exempt from age-based pruning), **Confidence**.
- **Recall Options** on List Facts / Graph Recall — **As Of** (answer as of a past instant, *including* facts since corrected, so a report reproduces exactly as it read then) and **Include Retired** (superseded facts; distinct from Include Refuted — retired means *replaced*, refuted means *unsupported*).
- **Graph Options** on Graph Recall — **Hops** (0 / 1 / 2, substrate-capped) and **Seed Chunk IDs**, the alternative entry point when you already know where to start. Query is therefore not required on Graph Recall.

The wire takes unix **nanoseconds**; the node takes n8n `dateTime` pickers and converts (ms × 1e6, exact). An unparseable date fails in the node rather than sending `NaN`, and an empty one is omitted — an absent `valid_at` means *now* and an absent `invalid_at` means *still true*, both sharply different from the epoch.

Also closed from the same gap list: **After Sibling Chunk ID** on Create Chunk, **Document IDs** + **Under Path** on Documents Summary, and **Asset Filename** on Set Asset (falling back to the upstream binary's own filename).

### A fourth wire correction, from verifying the above

**`subject` does not filter List Facts.** It is accepted and silently ignored — a live `list_facts` with `subject` set returned every fact in scope. The filters that work are **`type`** (which *expands subtypes*, reporting `type_expanded_to` when it widened) and **`class`**. The node no longer offers Subject on List Facts and adds a Class Filter instead: an ignored filter reads as a broken one.

### Requires

Every Document and Fact op needs **SQL Memory** on the sidecar (`LOOMCYCLE_SQLMEM_ENABLED=1`) and refuses without it. `scope: tenant` additionally requires the operator to have granted **both** `memory_scopes` and `sql_scopes` with `tenant`.

## [3.12.0] — 2026-08-17

**Minor release.** Catches the nodes up from `@loomcycle/client@^1.4.0` to **`^1.55.0`** and surfaces the first tranche of what landed upstream in between (37 new adapter methods across 51 minor releases). Phase 1 of the v1.55 catch-up. **Node count unchanged at 22** — these are new operations on existing nodes.

### Changed — breaking on the wire, not in your workflows

- **`allowed_tools` → `tools`** (loomcycle v1.13.0). The run body's field was renamed upstream. The n8n **parameter keeps its name** (`Allowed Tools (Comma-Separated)`), so saved workflows keep resolving — only the wire field moved. Covered by a regression test asserting both that `tools` is populated and that `allowedTools` no longer reaches the wire.
- **`Memory op=recall` semantics narrowed upstream** and `MemorySearchEntry.kind` changed from `"memory" | "document"` to **`"fact" | "note" | "document"`** (loomcycle v1.49.0, RFC BW). Relevant to the new Search op below; no existing node consumed the old shape.
- **AgentDef Provider dropdown is now read live** from `GET /v1/config` (loomcycle ≥ v1.38) instead of a hardcoded five-provider list. The unset default and the synthetic **code-js** provider are always offered, and the dropdown degrades to just those two if the config read fails — so authoring a code agent never depends on a successful probe.

### Added

- **Run — 3 new ops:**
  - **Cancel Turn** (`cancelTurn`, RFC BH, loomcycle ≥ v1.22) — stop the in-flight turn of a live interactive run and park it at `awaiting_input`, session and transcript intact. Deliberately distinct from **Cancel**, which terminates the run.
  - **Replay Session** (`replaySession`, RFC BJ P4, loomcycle ≥ v1.25) — replay a session's transcript into a **new** session bound to a different agent, which continues from the same context. Optional **Compress** collapses the carried history to a summary plus a recent tail.
  - **List Runnable Agents** (`runnableAgents`, RFC BY, loomcycle ≥ v1.51) — the agents this credential may actually run, tiered server-side by access mode. Reachable with a delegated per-user token, unlike the operator-scoped Library listing.
- **Run — image / vision input** (RFC AT, loomcycle ≥ v1.7). A new **Image Binary Properties (Comma-Separated)** field on Spawn reads named binary properties off the input item and sends them as `image` content blocks. The node base64-encodes the bytes itself; loomcycle accepts **no URL form** (an explicit SSRF refusal), and the media type is validated locally (PNG / JPEG / GIF / WebP) so an unsupported attachment names the offending property instead of failing the run opaquely. The no-image path emits a byte-identical payload to before.
- **Run — budget crossings surfaced.** The `limit` SSE event (RFC AW, loomcycle ≥ v1.11) is folded into the Spawn result as a `limits[]` array carrying scope / severity / used / limit. Absent entirely when no budget frame arrives, so a workflow can branch on its existence.
- **Memory — 5 new ops:**
  - **Search** (`memorySearch`, RFC BV/BW, loomcycle ≥ v1.47) — one ranked list spanning k/v entries **and** document-chunk bodies, each hit tagged `fact` / `note` / `document`. Optional **Sources** selector; the node refuses the `documents` + one-of-`facts`/`notes` combination locally with an explanatory message rather than surfacing a raw `400 invalid_sources`.
  - **Embed Stats** (`memoryEmbedStats`) — per provider / model / dimension embedding coverage, for spotting a multi-embedder scope before a migration.
  - **Reembed** (`reembedMemory`), **Backfill Embeddings** (`backfillEmbeddings`), **Purge Stale Embeddings** (`purgeStaleEmbeddings`) — the embedding-maintenance trio, all gated behind an explicit **Commit** toggle that defaults to a **dry run**.
- **Interruption — Decline** (`cancelInterrupt`, RFC BH P2, loomcycle ≥ v1.22) — decline a pending `Interruption.ask` without answering it. The agent's waiting Question tool returns a non-error "declined" and the run continues. Distinct from Resolve (supplies an answer) and from cancelling the run.
- **Agent dropdown now works for delegated user tokens.** `loadAgents` falls back to `runnableAgents()` when the operator-scoped Library read fails — a per-user token (RFC BX) is refused on the def-plane but holds `runs:read`, so without this the dropdown was permanently empty for member credentials.

### Notable design decisions

- **Dry-run is the default for every destructive maintenance op.** `dry_run` already defaults true server-side; the node sends **no** `dryRun` key unless Commit is on, so the server's own default governs. Purge Stale Embeddings deletes, so committing has to be an explicit operator act.
- **The `allowedTools` parameter name was kept deliberately.** Renaming it to match the wire would have silently broken every saved workflow that sets it; the mapping lives in one line of `execute.ts` instead.
- **Cancel Turn is a separate operation, not a flag on Cancel.** The two hit different endpoints with sharply different consequences (park vs terminate); a test asserts Cancel Turn never reaches `cancelAgent`.
- **Reembed drops the prefix filter.** Its endpoint accepts no `prefix`, unlike backfill / purge, so a configured prefix is deliberately not forwarded rather than being sent and ignored.

## [3.11.0] — 2026-06-28

**Minor release.** Two new substrate primitives from the loomcycle 1.x line — Filesystem Volumes (RFC AH) and the Path VFS (RFC AL). Phase 2 of the v1.4 catch-up. **20 → 22 nodes** (18 action + 3 trigger + 1 sub-node).

### Added

- **LoomCycle Volume node** (`volumeDef` + `listVolumes` + `listEphemeralVolumes`, RFC AH, loomcycle ≥ v1.1) — 6 ops:
  - **Create** — provision a dynamic volume with a name + **Mode** (ro / rw); the runtime derives the on-disk path inside its `dynamic_root` (callers never supply one).
  - **Get** — fetch a single volume by name.
  - **List** (`listVolumes`) — the persistent universe: the static (yaml) floor + the tenant's dynamic volumes, each badged by source + mode (host paths redacted for non-operator callers).
  - **List Ephemeral** (`listEphemeralVolumes`) — live run-scoped volumes (auto-purged when their run completes).
  - **Delete** — unmap a volume (keeps the files on disk).
  - **Purge** — destructive: unmap **and** remove the directory tree.
  - A `loadVolumes` dropdown backs Get / Delete / Purge.
- **LoomCycle Path node** (`path`, RFC AL, loomcycle ≥ v1.4) — 6 ops over the Unix-like VFS that names Memory entries / Volume mounts / Documents by path: **Resolve** / **List** (ls, with Recursive + Kind Filter) / **Stat** / **Make Directory** / **Move** / **Remove** (Recursive required for non-empty paths). A **Scope** selector (agent / user / tenant) is forwarded as a routing hint; the substrate resolves the authoritative tenant + subject from the bearer.

### Notable design decisions

- **Volumes are modelled flat, not versioned.** A `VolumeDef` points at mutable on-disk state, so there is no fork/promote/retire chain — the node exposes plain CRUD + the two list views, matching the adapter's op set.
- **Delete vs Purge are distinct ops** (not a flag) because the consequences differ sharply: Delete is reversible (files survive), Purge removes the tree. Surfacing them separately makes the destructive path explicit in the operation picker.
- **Path is a naming layer, not storage.** Resources opt into a name elsewhere (Memory.set, VolumeDef.create, Document.create_document); the Path node reads / reorganises that namespace. `mkdir` is exposed for parity though directories are implicit.

## [3.10.0] — 2026-06-28

**Minor release.** Interactive run steering (RFC AI) and the adapter bump to the loomcycle 1.x line. Phase 1 of the v1.4 catch-up. **Node count unchanged at 20** — these are new operations on the existing Run node. Pins `@loomcycle/client@^1.4.0`.

### Added

- **Run → Send Input op** (`sendRunInput`, loomcycle ≥ v1.1.1) — push an operator turn into a live interactive run parked at `end_turn`. Returns `{ run_id, delivered }`; `delivered: false` means no parked run accepted it (already finished, or steering disabled on the substrate).
- **Run → Spawn → Interactive Session field** (`RunOptions.interactive`, loomcycle ≥ v1.1.1) — start a persistent run that parks at `end_turn` for steering. The node returns as soon as the run parks (with its `run_id` and `awaitingInput: true`) instead of blocking for completion; drive it afterwards with **Send Input** and read final output via the **Run Completed** trigger or **Get Status**.

### Changed

- **`@loomcycle/client` pinned `^0.34.0 → ^1.4.0`.** loomcycle 1.5/1.6 added no new wire RPCs (config / UI only), so 1.4.0 captures the full buildable surface. The bundled adapter refreshes on build.

### Notable design decisions

- **Interactive spawns don't drain to completion.** An interactive run's stream stays open awaiting the next operator turn — a normal drain would block forever. The drain helper now breaks on the first `awaiting_input` frame (closing the SSE iterator while the run keeps running on the substrate), so the node returns the `run_id` for later steering.
- **`channelDef` and `register_agent`/`unregister_agent` deliberately not surfaced** — they exist as loomcycle MCP meta-tools but have no typed `@loomcycle/client` method yet (the iron rule: we only consume the adapter). Channels stay on the existing runtime CRUD; agent registration stays `agentDef({op:'create'})`.

## [3.9.0] — 2026-06-13

**Minor release.** Runtime snapshot backup / restore from n8n. Phase 5 (final) of the v0.34 catch-up. **19 → 20 nodes** (16 action + 3 trigger + 1 sub-node).

### Added

- **LoomCycle Snapshot node** (loomcycle ≥ v0.8.17) — 6 ops:
  - **Create** (`createSnapshot`) — label / include-history / max-bytes options.
  - **List** (`listSnapshots`) — limit + label-contains filters; a `loadSnapshots` dropdown backs the id-taking ops.
  - **Get** (`getSnapshot`) — full envelope incl. `json_content`.
  - **Restore** (`restoreSnapshot`) — from a stored snapshot ID **or** an inline envelope JSON (e.g. a Get output), with an optional interaction-history toggle.
  - **Delete** (`deleteSnapshot`) — idempotent.
  - **Export URL** (`exportSnapshotURL`) — synchronous; returns the bearer-authed download URL (no HTTP call).

### Notable design decisions

- **Restore offers a source toggle** (Snapshot ID vs Inline Envelope) so an envelope captured on another instance (or fetched via Get) can be restored directly, matching the adapter's `{snapshotId? | json?}` shape.
- **This completes the loomcycle v0.34 catch-up** (Phases 1–5): the package now covers run control + ensemble channels, human-in-the-loop, the LLM gateway, all eight definition families, and snapshot backup/restore.

## [3.8.0] — 2026-06-13

**Minor release.** Substrate-admin parity for two more definition families. Phase 4 of the v0.34 catch-up. **17 → 19 nodes** (15 action + 3 trigger + 1 sub-node).

### Added

- **LoomCycle Memory Backend node** (`memoryBackendDef`, RFC I, loomcycle ≥ v0.15) — 5 ops (Create / Fork / Get / List Versions / Retire) over pluggable memory backends (in-process or external REST store + ranker); the backend body rides the overlay JSON, same op-discriminated pattern as AgentDef.
- **LoomCycle Operator Token node** (`operatorTokenDef`, RFC L, loomcycle ≥ v0.17) — **Get / List / Retire only**.

### Notable design decisions

- **Operator Token deliberately omits `create` / `rotate`** (CLAUDE.md §6). The substrate returns the token plaintext once on mint/rotate; surfacing that here would persist a live bearer into n8n execution data. The node exposes only the non-secret lifecycle, shows an in-node notice directing mint/rotate to the loomcycle Web UI / CLI, and the executor refuses `create`/`rotate` defence-in-depth (so an injected op value can't reach the wire). A unit test locks the absence of those ops.

## [3.7.0] — 2026-06-13

**Minor release.** Direct LLM-gateway access (loomcycle ≥ v0.11) as a workflow step. Phase 3 of the v0.34 catch-up. **16 → 17 nodes** (13 action + 3 trigger + 1 sub-node).

### Added

- **LoomCycle LLM action node** (2 ops):
  - **Chat** (`llmChat`) — non-streaming completion through the gateway: build a message list (role + content rows), optional routing (`provider` / `model` / `tier`) + sampling (`max_tokens` / `temperature`) + per-user quota (`user_id` / `user_tier`, with credential fallback). Provider routing + auth + retry are handled substrate-side; no agent loop.
  - **Embeddings** (`embeddings`) — OpenAI-compatible vectors via the operator-configured embedder. One vector for the whole Input by default; a **Split Into Lines** toggle batches each non-empty line. Optional `encoding_format` / `dimensions` / `user`.

### Notable design decisions

- **Distinct from the Chat Model cluster sub-node.** The sub-node feeds an n8n AI Agent (LangChain-shaped, `supplyData`); this action node calls the gateway directly so RAG / embedding pipelines can get a completion or a vector as a plain workflow step. It's pure adapter calls — zero new dependencies, Cloud-safe.
- **Embeddings input defaults to a single text** (one vector); the Split-Into-Lines toggle is opt-in so a multi-line document isn't silently split per line.

## [3.6.0] — 2026-06-13

**Minor release.** Human-in-the-loop over loomcycle's `Interruption.ask` (loomcycle ≥ v0.8.16). Phase 2 of the v0.34 catch-up. **14 → 16 nodes** (12 action + 3 trigger + 1 sub-node).

### Added

- **LoomCycle Interruption action node** (3 ops): **List for User** (`listUserInterrupts`), **List for Run** (`listRunInterrupts`), **Resolve** (`resolveInterrupt` — posts a human's answer; validated against the ask's options when present).
- **LoomCycle: Interrupt Pending trigger** — polls `listUserInterrupts(status: 'pending')` for a user and emits each newly-seen ask (deduped by `interrupt_id` in workflow static data). Poll-based, no timers (Cloud-safe).
- **README `Human-in-the-loop` section** documenting the ask → human → resolve loop.

### Notable design decisions

- **The trigger + node form a closed loop** the way n8n excels at: the Interrupt Pending trigger surfaces an agent's question, a human answers it in n8n (Slack / email / form), and Interruption → Resolve unblocks the parked run. Requires loomcycle's consumer-MCP interruption backend to accept an external resolver.
- **Dedup keys off `interrupt_id`** (mirrors the Run Completed trigger's `agent_id` dedup), so an ask emits exactly once even though it stays `pending` across poll ticks until resolved.

## [3.5.0] — 2026-06-13

**Minor release.** Catches the package up to **loomcycle v0.34** (adapter `^0.21.0` → `^0.34.0`) by surfacing the ensemble + run-control surface that shipped across v0.25–v0.33. Phase 1 of a multi-phase catch-up — extends the existing Run + Channel nodes, no new node types.

### Added

- **`Run → Spawn Batch`** (`spawnRunBatch`, loomcycle ≥ v0.33) — fan-out up to 32 runs concurrently from one node; the node blocks until all settle and returns an index-aligned envelope (per-child failures reported in-envelope, never thrown).
- **`Run → Compact`** (`compactRun`, ≥ v0.33) — summarise a parked run's conversation to reclaim context; reports before/after token counts + applied status (live / marker / no-op).
- **`Run → Get Transcript`** (`getTranscript`) — read a session's full event log (system prompt + every turn).
- **`Run → Spawn` Additional Fields: Sampling (JSON)** (`RunOptions.sampling`, ≥ v0.28), **Compaction (JSON)** (`RunOptions.compaction`, ≥ v0.32), **Run Timeout (Seconds)** (`RunOptions.runTimeoutSeconds`, ≥ v0.21) — per-run overrides; each inherits the agent's value when unset.
- **`Channel → Await`** (`awaitChannels`, ≥ v0.25) — fan-in: wait until a predicate (any / all / at-least-N) is met across a set of channels; non-committing.
- **`Channel → Broadcast`** (`broadcastChannels`, ≥ v0.25) — fan-out: publish the same payload to multiple channels atomically.
- **`Channel → Purge`** (`purgeChannel`, ≥ v0.11.5) — clear a channel's buffered messages while keeping its definition + cursors; allowed on yaml channels too.

### Changed

- **Adapter pin bump:** `@loomcycle/client` `^0.21.0` → `^0.34.0`.

### Notable design decisions

- **Sampling / Compaction are JSON-object fields** folded via the shared `parseObjectField` helper (operator-authored JSON; the adapter + substrate validate the shapes), and omitted from the wire when empty — existing Spawn payloads stay byte-identical.
- **Await / Broadcast take a comma-separated channel set** (max 32) distinct from the single-channel message ops, with a shared scope + scope_id; **Purge reuses the `loadChannels` dropdown** (not the runtime-only `channelName`) because it is valid on yaml channels.

## [3.4.0] — 2026-06-02

**Minor release.** Surfaces loomcycle **v0.21** non-secret **metadata channel** — structured context delivered to the agent (a code-js agent reads `input.metadata`; an LLM agent gets a trusted prompt block). Adapter pinned `^0.21.0`.

### Added

- **`Run → Spawn`: a Metadata (JSON) field** (under Additional Fields) → `RunOptions.metadata`. Per-call, trusted, not inherited by continuations.
- **`Schedule → Create` / `Fork`: a Metadata (JSON) field** → `overlay.metadata`. Static, delivered on every fire; override per fork (e.g. a distinct `repo` per tenant).
- **`Webhook → Create` / `Fork`: a Metadata (JSON) field** → `overlay.metadata` (static, **trusted**). Request-sourced metadata is wired via `payload_mapping` `run_metadata.<name>` targets in the Advanced Overlay (projected from the inbound body, delivered **untrusted** + fenced) — documented in the field hints.
- **`Webhook → Create` / `Fork`: Per-Delivery Credentials** (template strings → `overlay.user_credentials`), reaching parity with the Schedule node's per-fire credentials (loomcycle v0.21 WebhookDef creds parity).

### Changed

- **Adapter pin bump:** `@loomcycle/client` `^0.20.0` → `^0.21.0` — consumes `RunOptions.metadata` / `ContinueOptions.metadata`.

### Notable design decisions

- **Metadata is a JSON-object field, not a name/value collection.** loomcycle types it as `Record<string, unknown>` (values may be nested/numbers), so a JSON field is the faithful surface — unlike the credentials maps, whose values are always template strings.
- **Empty `{}` is omitted from the wire**, so existing Run/Schedule/Webhook payloads are byte-identical when the field is untouched. A shared `parseObjectField` helper strict-parses (malformed JSON → clear node error) and drops empty/non-object input.
- **Static vs request-sourced webhook metadata stay distinct.** Static `metadata` is operator-authored and trusted; `run_metadata.*` payload-mapping targets are attacker-influenceable and delivered untrusted — the node keeps the trusted field structured and leaves the untrusted mapping to the Advanced Overlay, mirroring loomcycle's own split.

## [3.3.0] — 2026-06-02

**Minor release.** Surfaces loomcycle **v0.20** MCP dynamic-ingestion behaviour on the MCP Server node. Pairs with the code-js inline work in 3.2.0; both bump the adapter to `^0.20.0`.

### Added

- **`MCP Server → Register` / `Fork`: a "Discover Tools at Registration" toggle** (default on). loomcycle ≥ v0.20 runs the `tools/list` handshake at ingestion and returns a `discovered` count in the node output (best-effort — an unreachable peer still registers and self-heals). Folded to the wire as `discover` only when turned off, so existing Register payloads are unchanged.

### Changed

- **Adapter pin bump:** `@loomcycle/client` `^0.14.1` → `^0.20.0`.
- **Field hints updated for v0.20 create-time behaviour:** the URL host is now allowlist-checked *at registration* (loopback/RFC1918 hosts need the private host allowlist); inner `${LOOMCYCLE_*}` header tokens are *expanded at registration*, so the env vars must exist on the deployment before Register; content-addressed re-registration is a no-op (`deduplicated: true`).

### Notable design decisions

- **`discover` is only sent when turned off.** True is the server default, so omitting it keeps the wire payload byte-identical to pre-v0.20 for the common case and avoids perturbing existing workflows.
- **No `Ensure` operation.** The substrate already dedups create by `content_sha256`, so re-running Register is effectively idempotent; the explicit op-discriminated surface (8 ops) stays uniform rather than adding a parallel `ensureMcpServer` path.
## [3.2.0] — 2026-06-02

**Minor release.** Inline authoring for loomcycle **code-js** agents (RFC J — deterministic JavaScript agents) on the existing Agent Definition node. code-js is a synthetic *provider*, so it rides the existing `agentDef()` + Run lifecycle — no new node.

### Added

- **`Agent Definition → Create` / `Fork`: a Provider dropdown.** Anthropic / Code-JS / DeepSeek / OpenAI / Google Gemini / Ollama, plus a "Set via Overlay JSON" default that preserves the prior behaviour. The selected provider is folded into the definition overlay as `provider` and overrides any `provider` key set in the Overlay JSON.
- **Inline JavaScript Code editor for code-js.** When **Code-JS** is selected, a `jsEditor` field appears; its source is folded into the overlay as `code_body` (loomcycle ≥ v0.20 — inline ingestion, no host filesystem bind). loomcycle compiles + content-hashes the code at registration. Empty editor ⇒ loomcycle falls back to the host `agent_code/<name>/index.js` path (inline wins when both are present). A gate notice reminds operators that the host needs `LOOMCYCLE_CODE_AGENTS_ENABLED=1` and that source is capped at ~256 KB.
- **README `Code-JS agents` section** documenting inline authoring + the filesystem fallback.

### Changed

- **Adapter pin bump:** `@loomcycle/client` `^0.14.1` → `^0.20.0` — consumes the typed `AgentDefOverlay.code_body` surface (v0.19/0.20) and brings the bundled adapter current with v0.17 multi-tenant auth. All previously-consumed methods unchanged.

### Notable design decisions

- **Inline `code_body`, not a filesystem deploy reminder.** loomcycle v0.20 (commit `1c896c2`) added inline `code_body` ingestion via AgentDef — reversing the earlier filesystem-only constraint — so the node now ships a real JS editor. `jsEditor` (not `codeNodeEditor`) is used deliberately: it omits n8n's `$json`/`$input` autocomplete, which would mislead for loomcycle-runtime JS.
- **`code_body` is only folded when the provider is `code-js`**, so a stale value in the editor can't leak onto an LLM agent definition.

## [1.2.0] — 2026-05-25

**Minor release.** Closes the long-standing memory-writes gap + adds runtime channel admin CRUD. Both surfaces consume `@loomcycle/client@^0.11.5`'s newly-typed `setMemoryEntry` / `deleteMemoryEntry` / `createChannel` / `updateChannel` / `deleteChannel` methods.

### Added

- **`Memory → Set Entry` action-node operation** (`client.setMemoryEntry`). Idempotent JSON-value upsert by `(scope, scope_id, key)`. Optional `embed=true` triggers a synchronous embedding via the operator-configured embedder (response reports whether the embedding actually landed). Optional `ttlSeconds` for time-bounded entries.
- **`Memory → Delete Entry` action-node operation** (`client.deleteMemoryEntry`). Idempotent — deleting a missing row is a non-error.
- **`Channel → Create Channel` action-node operation** (`client.createChannel`). Creates a runtime-substrate channel with operator-configurable scope / semantic / TTL / max-messages / publisher / period. Yaml-declared channels refuse with HTTP 409 (`channel_yaml_immutable`).
- **`Channel → Update Channel` action-node operation** (`client.updateChannel`). Partial update: only the fields you set are touched. Yaml channels refuse.
- **`Channel → Delete Channel` action-node operation** (`client.deleteChannel`). Cascades messages + cursors. Yaml channels refuse.
- **`LoomCycle Memory Tool` cluster sub-node** now exposes `setEntry` + `deleteEntry` ops in its Zod schema. **This is the strategic addition**: AI Agents can now write to memory mid-reasoning, unlocking stateful agentic workflows (cache across reasoning turns, persist across runs). The default tool description grew from *"Read loomcycle Memory entries"* to *"Read or write loomcycle Memory entries"*.

### Changed

- **Adapter pin bump:** `@loomcycle/client` `^0.11.4` → `^0.11.5`. v0.11.5 added the 5 new methods consumed here. All existing methods unchanged.
- **`Memory` resource ops** went from 4 (read-only) → 6 (full CRUD).
- **`Channel` resource ops** went from 5 → 8.
- **README + `doc/SUPPORT.md`** updated to reflect the new ops and version compatibility.

### Notable design decisions

- **Channel admin CRUD is NOT exposed on the cluster `LoomCycle Channel Tool` sub-node.** Channel lifecycle is operator concern, not AI Agent concern. The tool sub-node keeps its publish + peek ops as agent-callable surfaces; create / update / delete stay on the action node where operators wire them deliberately.
- **The strict-JSON parse from publish payload also applies to memory `setEntry` value field.** A non-JSON string would otherwise land server-side opaquely; the strict parse throws early with the operator-facing `Invalid JSON: ...` error.
- **n8n-nodes-base lint rule alignment.** The Update Channel param was renamed `Update Settings` → `Update Fields` per `node-param-display-name-wrong-for-update-fields`. Create Channel settings collection alphabetised per `node-param-collection-type-unsorted-items`.

### Verified

- `npm run lint` clean
- `npm run typecheck` clean
- `npm test` — 240 passing + 4 skipped (was 229 + 4; +11 new cases covering memory CRUD writes, channel admin CRUD, and the cluster Memory Tool's new write surface)
- `npm run build` produces all 8 node paths

## [1.1.4] — 2026-05-24

Patch release. **Defence-in-depth fix for `messages[*].tool_call_id` gateway rejection** — adds synthetic tool-call id generation at every wire boundary where the id could be empty.

### Background

v1.1.3 attempted to fix this via `_getType()`-based message detection + simplified streaming tool-call emission. The error persisted on the operator's TrueNAS deployment, which led to a deeper investigation of LangChain's tool-call reconstruction logic.

### Root cause (confirmed)

LangChain's `AIMessageChunk` constructor (`@langchain/core/messages/ai.js:178`) explicitly rejects tool calls with empty/missing `id`:

```javascript
if (!id || parsedArgs === null || ...) {
    throw new Error("Malformed tool call chunk args.");
}
// → tool call goes into invalid_tool_calls, NOT tool_calls
```

When the empty-id tool call lands in `invalid_tool_calls`, the AI Agent's Tools Agent still runs the tool but creates a `ToolMessage` with empty `tool_call_id`. That message then flows into our gateway request and trips the substrate-side validator with `messages[*].tool_call_id: tool message requires tool_call_id`.

Why did the id arrive empty? Could be a substrate-side gateway behaviour (we couldn't observe the wire from this side), or a LangChain accumulation edge case. Either way, our package can defend against both.

### Fixed

- **Synthetic id generation at every wire boundary.** New helpers `generateToolCallId()` + `ensureNonEmptyToolCallId()` in `langchainChatModel.ts`. Applied at:
  - **Streaming `content_block_start`** (`_streamResponseChunks`): if the gateway-emitted `id` is empty, substitute a synthetic `tool_<hex>` id. Logs a warning via `console.warn` so operators see the path is firing.
  - **Non-streaming `chatResponseToAIMessage`** (`_generate`): same defensive substitution on the tool_use content blocks of the response.
  - **`langchainToLoomcycleMessage` tool-message conversion**: last-line-of-defence — if a `ToolMessage` somehow reaches us with empty `tool_call_id`, substitute a synthetic id to avoid the gateway-reject path. The round-trip won't correlate cleanly in that pathological case but the request will succeed (preferable to a hard failure).

### Internal

- Helpers exported as `__generateToolCallIdForTests` + `__ensureNonEmptyToolCallIdForTests` for direct unit coverage.
- 4 new test cases (synthetic-id format, pass-through behaviour, empty-input fallback, ToolMessage empty-id substitution). Total: **229 passing + 4 skipped** (was 225 + 4).

### Diagnostic notes

The `console.warn` lines fire ONLY when the defensive substitution kicks in. If operators see them in n8n's logs, that's a signal something upstream is emitting empty ids — file a substrate-side issue against loomcycle so we can pin down whether it's a gateway emit issue or an accumulation edge case.

### Verified

- `npm run lint` clean
- `npm run typecheck` clean
- `npm test` — 229 passing + 4 skipped
- `npm run build` produces all 8 node paths

## [1.1.3] — 2026-05-24

Patch release. **Fixes `messages[*].tool_call_id: tool message requires tool_call_id` gateway error** during AI Agent tool-loop turns, plus tightens streaming tool-call emission and clarifies operator-facing parameter descriptions.

### Fixed

- **Message-type detection now uses `_getType()` instead of `instanceof`.** The previous `instanceof ToolMessage` / `HumanMessage` / etc. checks failed when LangChain messages crossed n8n's worker-thread / IPC boundary — the prototype chain breaks on the receiving side. Misclassified messages fell through to the catch-all `'user'` branch OR (worse) routed as `'tool'` with an empty `tool_call_id`, causing the gateway to reject the request mid-conversation with the cited error. The fix: detect via `BaseMessage._getType()` (a method on the prototype that returns a stable string tag like `'tool'` / `'human'` / `'ai'`), with a defensive shape-inspection fallback (presence of `tool_call_id` ⇒ `'tool'`, presence of `tool_calls` ⇒ `'ai'`) for the edge case where the prototype chain is completely lost.
- **Streaming tool-call emission simplified.** Previously emitted both `tool_call_chunks` AND `tool_calls` on the same `content_block_stop` chunk. LangChain's `AIMessageChunk.concat()` accumulation could double-process this combination and corrupt the resulting tool-call `id` field — which then propagated downstream as the empty `tool_call_id` that hit the gateway-reject path. Now emits only `tool_call_chunks` with `type: 'tool_call_chunk'`; LangChain reconstructs the final `tool_calls` cleanly from the chunks.

### Changed

- **`LoomCycle Chat Model` parameter descriptions rewritten** for operator clarity:
  - `Provider` / `Model`: no longer suggests `"anthropic / openai / deepseek / ollama"` as if it's a closed list. Descriptions now explain that values come from the operator's loomcycle.yaml resolver config; the examples are just common conventions.
  - `Tier` / `User Tier`: removed the misleading `default / pro / free` placeholder. Loomcycle tiers are operator-defined in yaml (could be `internal`, `premium`, `research`, anything). Description updated to reflect that.
  - All routing-hint descriptions clarify that the canonical values depend on operator deployment, not a fixed enum in this package.

### Internal

- Exported `langchainToLoomcycleMessage` as `__langchainToLoomcycleMessageForTests` so unit tests can directly exercise the conversion function on IPC-degraded message shapes (LangChain's `invoke()` validates inputs upstream of our conversion, blocking the test path through the model). 4 new direct-conversion test cases cover: intact-prototype ToolMessage, `_getType()`-present plain object, fully-prototype-lost shape-only object, and AIMessage `tool_calls` round-trip via shape inspection.

### Verified

- `npm run lint` clean
- `npm run typecheck` clean
- `npm test` — 225 passing + 4 skipped (was 221 + 4; +4 conversion-helper coverage cases)
- `npm run build` produces all 8 node paths

## [1.1.2] — 2026-05-24

Patch release. **Fixes `this.bind is not a function` runtime error** in n8n AI Agent when wiring `LoomCycle Chat Model` + any tool.

### Fixed

- **`LoomcycleChatModel.bindTools` now constructs `RunnableBinding` directly** instead of calling `this.bind({...})`. The 1.1.1 release wired up `bindTools` per the standard LangChain pattern (`return this.bind({ tools, ...kwargs })`), but at runtime inside n8n's AI Agent invocation flow, `this.bind` resolved to undefined and the workflow failed with:

  > Problem in node 'AI Agent': this.bind is not a function

  The new implementation matches exactly what `Runnable.bind()` does internally (per `@langchain/core/runnables/base.js`): `new RunnableBinding({ bound: this, kwargs, config: {} })`. Sidesteps the problematic `this.bind` lookup entirely. Same runtime tool-translation path as before — tools land on `options.tools` for every subsequent invoke/stream call, and our existing `extractToolsFromOptions` normalises them to the gateway's `LLMTool` shape.

### Verified

- `npm run lint` clean
- `npm run typecheck` clean
- `npm test` — 221 passing + 4 skipped (same as 1.1.1)
- `npm run build` produces all 8 node paths

## [1.1.1] — 2026-05-24

Patch release. **Fixes the `Tools Agent requires Chat Model which supports Tools calling` error** when wiring `LoomCycle Chat Model` into an AI Agent that has tools in its Tool slot.

### Fixed

- **`LoomcycleChatModel.bindTools` now explicitly implemented.** LangChain's `BaseChatModel.bindTools` is declared as optional (`bindTools?`) — subclasses opt into tool-calling support by providing an override. n8n's Tools Agent checks `typeof model.bindTools === 'function'` to detect tool-calling capability and refused to wire the workflow when the method was missing from our instance (1.1.0). The override forwards bound tools through `this.bind({ tools })` so they land on `options.tools` for every subsequent invoke/stream call — same conversion path our existing `extractToolsFromOptions` already handled at call time. No change to the runtime tool-translation logic; the fix is purely a capability advertisement.

### Internal

- 2 new test cases in `test/nodes/cluster/chatModel.test.ts` — one asserts `typeof model.bindTools === 'function'` (matching n8n's check), one verifies pre-bound tools propagate through to `client.llmChat`'s `options.tools`. Total: **221 passing + 4 skipped** (was 219 + 4).

### Verified

- `npm run lint` clean
- `npm run typecheck` clean
- `npm test` — 221 passing + 4 skipped
- `npm run build` produces all 8 node paths

## [1.1.0] — 2026-05-24

**Minor release.** Adds the long-awaited fifth cluster sub-node: **`LoomCycle Chat Model`**, which plugs into n8n's AI Agent's Chat Model slot and routes the agent's LLM calls through loomcycle's gateway (`POST /v1/_llm/chat`, substrate v0.10.x+, adapter `@loomcycle/client@^0.11.0`). Consumes the LLM Gateway endpoint that landed upstream in loomcycle following the cross-repo RFC.

### Added

- **`LoomCycle Chat Model`** cluster sub-node. Plugs into n8n's AI Agent's **Chat Model** slot (`outputs: [NodeConnectionTypes.AiLanguageModel]`). Exposes loomcycle's provider routing, auth substitution, retry, host allowlist, and per-user quota policy via a single n8n credential — replacing per-provider Chat Model nodes (Anthropic / OpenAI / Gemini / etc.) with a single routing-aware gateway shim.
- **`nodes/_shared/langchainChatModel.ts`** — `LoomcycleChatModel` class extending LangChain's `BaseChatModel`. Implements both `_generate` (non-streaming via `client.llmChat`) and `_streamResponseChunks` (token-streaming via `client.llmStream`). Honours LangChain `bindTools` — tools passed via the AI Agent's options arrive on every call and are translated to the gateway's provider-agnostic `LLMTool` shape (substrate-side handles per-provider translation: Anthropic `input_schema` / OpenAI `function.parameters` / Gemini `function_declarations`).
- **Node parameters:** Provider, Model, Tier, User ID, User Tier, Max Tokens, Temperature, Streaming. All routing hints are optional — empty values fall through to credential defaults or the resolver's automatic pick.
- **`doc-internal/llm-gateway-request.md`** — the RFC document sent to the loomcycle team that drove the upstream `POST /v1/_llm/chat` design. Preserved here for historical reference.

### Changed

- **Adapter pin bump:** `@loomcycle/client` `^0.10.3` → `^0.11.0`. v0.11.0 adds the typed `llmChat()` + `llmStream()` methods wrapping the gateway endpoint. All existing methods (Channel CRUD / MCPServerDef / streamUserRunStates / etc.) remain unchanged.

### What loomcycle provides via the new sub-node

| Feature | How |
|---|---|
| **Single credential** | One `LoomCycle API` bearer; all provider auth lives in loomcycle's env. n8n no longer needs per-provider credentials. |
| **Provider routing** | Loomcycle's resolver picks the provider / model at request time based on tier policy + availability + fallback rules. |
| **Per-user quotas** | `userId` field feeds loomcycle's per-user quota policy — useful for multi-tenant n8n deployments. |
| **Single audit log** | All LLM calls audit into loomcycle's `/v1/_events` log; no need to stitch logs across multiple provider dashboards. |
| **Tool calling** | Provider-agnostic tool definitions translated to each provider's native format substrate-side. n8n AI Agent's Tools Agent mode works unchanged. |

### Out of scope (still tracked upstream)

The 1.1.0 release ships against the v0.10.x gateway endpoint's v1 surface. Items deferred upstream (and therefore not yet available via this sub-node):

- `stop_sequences` parameter (deferred until loomcycle's providers package exposes the equivalent)
- `user_bearer` template substitution (deferred until the gateway grows an MCP path)
- Multi-modal content (image inputs) — text-only conversations in v1
- `tool_choice` field (defaults to provider's `auto`)
- Embedding endpoint (separate RFC pending)

### Verified

- `npm run lint` clean
- `npm run typecheck` clean
- `npm test` — 219 passing + 4 skipped (was 210 + 4; added 9 new cases covering the LangChain wrapper + sub-node fixture)
- `npm run build` produces all 8 node paths

## [1.0.5] — 2026-05-24

Patch release. **Hygiene + docs + CI bump.** No wire-API changes; no operator workflow changes required.

### Fixed

- **`LoomCycle: Run Completed` trigger — editor test mode now honours the `Transport` setting.** When the operator clicks `Execute step` on the trigger node in the editor and `Transport: SSE (Push)` is selected, the manual path subscribes to `client.streamUserRunStates` for ~30s and emits the first live event — instead of falling back to `pollOnce` (which returned historical snapshot data because `workflowStaticData` doesn't persist between editor test runs). Polling mode still uses `pollOnce` (matches the "show me what would currently match" test-mode semantics). Production / published mode is unchanged — `runSseLoop` / `runPollLoop` continue to drive the persistent path.

### Added

- **`runSseListenOnce`** in `nodes/LoomCycleRunCompleted/helpers/sse.ts` — single-shot SSE subscriber with timeout. Emits the first matching event then returns; swallows close/open meta-frames; resolves cleanly on timeout abort.
- **`README.md` — "Verified deployments" subsection** documenting the TrueNAS n8n `2.22.1` / direct-IP / sub-20 ms SSE round-trip validation from the 1.0.4 smoke test.
- **`doc/SUPPORT.md` — Verified deployments table** + version compatibility rows for 1.0.1 through 1.0.5.

### Changed

- **GitHub Actions versions bumped:** `actions/checkout@v4` → `@v5`, `actions/setup-node@v4` → `@v5`, across `ci.yml` / `publish.yml` / `integration.yml`. Silences the Node 20 deprecation warning that started appearing on every workflow run after June 2026.
- **README adapter pin documentation** updated to reflect `^0.10.3` (was `^0.9.2` in the README; the package itself had been on `^0.10.x` since 1.0.1).
- **README n8n compatibility** notes the Tools Agent / dual-mode-cluster-sub-node story (introduced in 1.0.4).

### Verified

- `npm run lint` clean
- `npm run typecheck` clean
- `npm test` — 210 passing + 4 skipped (was 207 + 4; added 3 new `runSseListenOnce` cases)
- `npm run build` produces all 7 node paths

## [1.0.4] — 2026-05-24

Patch release. **Fixes cluster sub-nodes on n8n's current Tools Agent (v1.82+)**: each of the 4 sub-nodes (Memory / Channel / Sub-Agent / MCP Server Tool) now implements both `supplyData()` (legacy LangChain-direct AI Agent modes) AND `execute()` (current Tools Agent mode), so they work across n8n versions.

### Fixed

- **`Problem in node 'LoomCycle Memory Tool': has a "supplyData" method but no "execute" method`** — and the same error for the other three cluster sub-nodes when wired into n8n's AI Agent in v1.82+. Root cause: n8n migrated its default AI Agent from older modes (OpenAI Functions Agent, Conversational Agent) that consume tools via LangChain's `DynamicStructuredTool.func` to the **Tools Agent** which invokes connected tools by calling their `execute()` directly through n8n's regular node-execution pipeline. We shipped only the `supplyData()` path; under Tools Agent the LLM's tool-call args land in `getInputData()` and n8n expects an `execute()` to consume them.
- **Dual-mode tool nodes.** Each cluster sub-node now exposes both paths:
  - `supplyData()` returns a LangChain `DynamicStructuredTool` for older agent modes (unchanged behaviour).
  - `execute()` reads the LLM's tool-call args via `getInputData()`, validates them against the same Zod schema, runs the same operation, and returns the result as `INodeExecutionData[][]` for Tools Agent consumption.
- **Shared logic, no duplication.** Each cluster sub-node extracts its operation body into a module-level helper (`runMemoryOp`, `runChannelOp`, `runSubAgentOp`, `runMcpServerOp`) that both `supplyData()` and `execute()` call. The MCP Server Tool's idempotent ensure-on-spawn (`mcpServerDef get→create`) runs once per `supplyData()` or `execute()` invocation just like before.

### Added

- **`executeToolFn` helper** in `nodes/_shared/clusterTool.ts` — sibling of `buildTool`. Handles the Tools Agent execute() plumbing: input parsing, Zod validation, error wrapping with bearer redaction (CLAUDE.md §security.6), result envelope shaping into `INodeExecutionData[][]`.

### Internal

- New test fixtures `makeExecuteContext` + `invokeExecute` in `test/nodes/cluster/_helpers.ts` mirror the existing `makeSupplyDataContext` + `invokeSupplyData`.
- 5 new test cases (one execute() test per cluster sub-node + a bearer-redaction case on the new path). Total: **207 passing + 4 skipped** (was 202 + 4).

### Known limitations (still tracked; not blocking)

- `manualTriggerFunction` on `LoomCycle: Run Completed` still calls `pollOnce` regardless of `Transport` setting in editor test mode. Production (published) mode honours the setting correctly. Polish patch deferred.
- `cleanupOnEnd` on the MCP Server Tool is honoured only via `supplyData()`'s `closeFunction`. Tools Agent's `execute()` path has no workflow-end lifecycle hook; operators wanting retire-on-execute should call `MCPServerDef → retire` via the umbrella action node.

### Verified

- `npm run lint` clean
- `npm run typecheck` clean
- `npm test` — 207 passing + 4 skipped
- `npm run build` produces all 7 node paths

## [1.0.3] — 2026-05-24

Patch release. **Real fix for the `Spawn → Agent` dropdown**: now populated from the loomcycle agent library (yaml-static + dynamically-registered AgentDefs), not from per-user run history.

### Fixed

- **`loadAgents` now calls `client.listLibraryAgents()`** instead of `client.listUserAgents(userId)`. The library endpoint (`GET /v1/_library/agents`, shipped in loomcycle v0.9.3) merges yaml-declared agents and dynamic AgentDef registrations into one source-tagged envelope. Brand-new yaml agents that have never spawned now appear in the dropdown; dynamic-only registrations appear too.
- **Each dropdown option carries a source-tag description** (yaml-static / dynamic AgentDef / yaml + dynamic) plus version metadata (`vN · N versions`). Operators can tell at a glance which definition is yaml-baseline vs. AgentDef-evolved.
- **Operator-scoped lookup, no userId required.** The library endpoint is bearer-authed at operator-trust scope; the dropdown no longer depends on the credential's optional Default User ID setting.

### Changed

- **Adapter pin bump:** `@loomcycle/client` `^0.10.1` → `^0.10.3`. v0.10.3 is an adapter-only release ([loomcycle PR — adapter-only release](https://github.com/denn-gubsky/loomcycle)) that adds typed wrappers for the three Library v2 endpoints (`listLibraryAgents`, `listLibrarySkills`, `listLibraryMcpServers`). All three become available to future dropdowns; only `listLibraryAgents` is wired up in this release.
- **Spawn field description rewritten** to reflect the new behaviour — points operators at the merged library and explains the source-tag descriptions.

### Internal

- `test/nodes/LoomCycle/loadOptions.test.ts` — replaced the `listUserAgents` mock with `listLibraryAgents`; added test cases for source-tag formatting, alphabetical sort, empty-library placeholder, and operator-scoped lookup (no userId requirement).
- The previously-closed PR #11 (honest-UX patch that kept the misleading wire call) is superseded by this PR. Library v2 turned out to be available since loomcycle v0.9.3 — the adapter wrapper was the only missing piece, and that's what v0.10.3 ships.

### Future work tracked (not in this release)

`listLibrarySkills` and `listLibraryMcpServers` are now available on the adapter but not yet wired to any dropdown. Candidates for future use:
- `LoomCycle → Skill Definition → List` / `Get` / `Promote` / `Retire` ops — their `name` parameter could populate from `listLibrarySkills`.
- `LoomCycle → MCP Server Definition → Get` / `Rediscover` / `Retire` ops — same pattern via `listLibraryMcpServers`.
- The `LoomCycleMcpServerTool` cluster sub-node's parent-canvas sniffer could fall back to the library list when no explicit MCP-Client-Tool sibling is found.

### Verified

- `npm run lint` clean
- `npm run typecheck` clean
- `npm test` — 202 passing + 4 skipped (added 2 cases covering source-tag rendering + operator-scoped lookup)
- `npm run build` produces all 7 node paths

## [1.0.2] — 2026-05-23

Patch release. **Fixes node-picker visibility on n8n 2.x** (reported as: package loads cleanly, all 7 nodes register, Community Nodes panel shows green check, but `LoomCycle`, `LoomCycle: Run Completed`, and `LoomCycle: Channel Message` don't appear when searched in the workflow canvas's general node-picker / trigger-picker).

### Fixed

- **Removed `"categories": ["AI"]` from the codex registration of the 3 user-facing nodes**: the umbrella `LoomCycle` action node, `LoomCycle: Run Completed` trigger, and `LoomCycle: Channel Message` trigger. n8n 2.x treats codex `categories: ["AI"]` as a strong filter that scopes a node to AI-Agent contexts only; combined with `group: ['transform']` / `group: ['trigger']` it produced a contradiction that hid these nodes from the regular workflow node-picker entirely. The 4 cluster sub-nodes (Memory Tool / Channel Tool / Sub-Agent Tool / MCP Server Tool) keep their AI category — they legitimately belong there (their `outputs: [NodeConnectionTypes.AiTool]` already restricts them to AI Agent tool slots).

### Verified

- `npm run lint` clean
- `npm run typecheck` clean
- `npm test` 200 passing + 4 skipped (no test changes; codex JSONs aren't covered by the test surface)
- `npm run build` produces all 7 node paths
- Codex JSON sanity: 3 user-facing nodes have no `categories` field; 4 cluster sub-nodes retain `categories: ["AI"]`

## [1.0.1] — 2026-05-23

Patch release. **Fixes install on n8n's CommonJS community-node loader** (reported on self-hosted n8n / TrueNAS as: `No "exports" main defined in @loomcycle/client/package.json`).

### Fixed

- **CJS interop with `@loomcycle/client`**. Bumped pin from `^0.9.2` → `^0.10.1`. The adapter v0.10.1 ships as a dual ESM + CommonJS distribution ([loomcycle PR #196](https://github.com/denn-gubsky/loomcycle/pull/196)) — n8n's `require()`-based loader now resolves it cleanly. ESM consumers continue to use the same import path; this is strictly additive on the adapter side.

### Internal

- `nodes/_shared/clusterTool.ts` — narrowed-then-widened the schema generic to break `@langchain/core@0.3.80`'s `DynamicStructuredTool<T>` recursion (TS2589 "Type instantiation is excessively deep"). Runtime behaviour unchanged; covered by the 26 cluster-sub-node test cases.
- `.eslintrc.js` — registered the `@typescript-eslint` plugin (parser was already configured; just needed the plugin name registered so `eslint-disable-next-line @typescript-eslint/no-explicit-any` comments resolve).
- Tarball size: 96.6 kB / 99 files (was 62 kB pre-bump — increase from the fresh `@langchain/core@0.3.80` peer dep being slightly heavier in dev-tree resolution; published tarball still excludes peer deps).

### Verified

- `npm run lint` clean
- `npm run typecheck` clean
- `npm test` 200 passing + 4 skipped (same surface as 1.0.0)
- `npm run build` produces all 7 node paths
- `npm pack --dry-run` packs cleanly

## [1.0.0] — 2026-05-23

**First stable release.** Sub-phase 2.6 of [`docs/IMPLEMENTATION_PLAN.md`](docs/IMPLEMENTATION_PLAN.md). All of Phase 2 (Sub-phases 2.0 through 2.5) is now bundled under one stable major version + this package is ready for the n8n community-node directory.

### Pre-publish: renamed to scoped `@loomcycle/n8n-nodes-loomcycle`

Before first npm publish, the package was renamed from the original unscoped `n8n-nodes-loomcycle` to the scoped `@loomcycle/n8n-nodes-loomcycle`. The scoped name groups the package alongside [`@loomcycle/client`](https://www.npmjs.com/package/@loomcycle/client) under the same `@loomcycle` npm organisation — same maintainer, same trust boundary, easier multi-maintainer publish access. **No operator migration needed** — the unscoped name was never published.

Codex registration in every `*.node.json` updated accordingly (`"node": "@loomcycle/n8n-nodes-loomcycle.<nodeId>"`). The example workflow JSONs in `examples/` use the new `type: "@loomcycle/n8n-nodes-loomcycle.*"` prefix. The schema-validation test now reads the package name from `package.json` instead of hard-coding the prefix, so future renames (if any) only touch one file.

This supersedes the RFC's original unscoped lock; the locking rationale changed mid-development (recognised that `@loomcycle/*` org cohesion + multi-maintainer org-publish ergonomics outweigh the slightly-longer install name).

### What's in 1.0.0

The cumulative shape from the 6 sub-phases:

- **1 credential** — `LoomCycle API` (bearer + base URL + optional defaults; `/healthz` test)
- **1 umbrella action node** — `LoomCycle` with 6 resource groups and ~40 operations (Run / Memory / Channel / AgentDef / SkillDef / MCPServerDef + Context-shape ops where adapter-available)
- **2 trigger nodes** — `LoomCycle: Run Completed` (SSE primary, polling fallback) and `LoomCycle: Channel Message` (long-poll subscribe with at-most-once + at-least-once delivery modes)
- **4 cluster sub-nodes** — Memory / Channel / Sub-Agent / **MCP Server Tool** (the strategic differentiator)
- **6 example workflow JSONs** under `examples/` covering the canonical composition patterns

### Sub-phase 2.6 deliverables

- **Operator-facing `README.md`** — comprehensive install / configure / node-reference / examples / troubleshooting / MCP env-var-mirror / version-compatibility-matrix guide. Replaces the 2.0 stub.
- **`doc/RELEASE.md`** — internal tag/publish/announce checklist. Documents the `1.0.0-rc1` soak procedure.
- **`doc/SUPPORT.md`** — version compatibility matrix + breaking-change policy + how to file issues + security-disclosure path.
- **`.github/workflows/publish.yml`** — wired to fire on `v*.*.*` tags with `npm publish --provenance --access public`. `workflow_dispatch` defaults to dry-run; flip the `dry_run` input to `false` to publish via manual trigger.
- **`.github/workflows/integration.yml`** — daily-cron live-loomcycle smoke matrix (uses `LOOMCYCLE_BASE_URL` + `LOOMCYCLE_AUTH_TOKEN` GitHub secrets; auto-skips when unset).

### Cumulative stats

| Metric | Value |
|---|---|
| Files | 70 source + 18 test |
| Lines of TypeScript | ~6,500 (excluding tests + JSON) |
| Lines of JSON examples | ~750 |
| Vitest cases | **200 passing + 4 skipped** |
| Min loomcycle | v0.9.2 |
| Min n8n | 1.82.0 |
| Min Node.js | 20.15 |

### Migration from 0.x

This is the first stable release; no migration needed. Operators on the `0.x` interim releases (0.1.0 — 0.6.0) can upgrade directly to `1.0.0` — no breaking changes were introduced in the 1.0 release itself; the version bump signals API stability.

### Acknowledgements

The locked design across all 6 sub-phases tracks the operator's [RFC `n8n-comparison.md`](https://github.com/denn-gubsky/loomcycle-internal/blob/main/doc-internal/rfcs/n8n-comparison.md) and the [MCPServerDef cross-repo plan](doc-internal/mcp-server-def-cross-repo.md) — both authored before this package's code existed.

## [0.6.0] — 2026-05-23

Sub-phase 2.5 — **example workflows**. Six importable n8n workflows demonstrating canonical composition patterns, plus a live-loomcycle smoke test + helper scripts.

### Added

- **`examples/01-multi-agent-research.json`** — researcher → summariser → channel-published digest.
- **`examples/02-slack-loomcycle-slack.json`** — Slack trigger → loomcycle agent (per-channel session) → Slack reply.
- **`examples/03-daily-activity-report.json`** — Cron → `listAgents` (parallel completed + failed) → JS aggregation → email. Uses `listAgents` instead of the deferred `Evaluation` tool.
- **`examples/04-n8n-as-loomcycle-tool.json`** — Vector 2 RFC pattern: n8n workflow exposed as an MCP server consumed by loomcycle agents.
- **`examples/05-ai-agent-with-loomcycle-memory.json`** — n8n AI Agent + `LoomCycleMemoryTool` + `LoomCycleSubAgentTool` cluster sub-nodes.
- **`examples/06-dynamic-mcp-provisioning.json`** — **crown jewel** — `LoomCycleMcpServerTool` provisioning Slack MCP into the loomcycle substrate dynamically.
- **`examples/README.md`** — per-example narrative + prerequisites + import instructions.
- **`scripts/import-examples.sh`** — helper to bulk-import via `n8n import:workflow`.
- **`scripts/start-loomcycle.sh`** — local helper for spinning up the loomcycle binary.
- **`test/examples/workflowSchema.test.ts`** — 37 Vitest cases per-workflow: shape validation + connection-reference integrity + cross-reference against `package.json` `n8n.nodes[]` (catches drift if a node type is renamed/deleted without updating the examples).
- **`test/integration/live-loomcycle.test.ts`** — 4 smoke tests against a running loomcycle (health, listChannels, listMemoryScopes, mcpServerDef list). Auto-skips when `LOOMCYCLE_BASE_URL` is unset; ships green in standard CI.

### Out of scope (deferred to Sub-phase 2.6)

- The daily-cron CI workflow that spins up loomcycle + n8n containers and runs the example workflows end-to-end. Infrastructure-heavy; the schema-validation tests + the smoke matrix here cover the wire-API surface. The container-cron lands alongside the npm publish + community-node directory submission.

### Notes for operators

- All example JSONs use placeholder credential IDs (`loomcycle-creds`, `slack-creds`, etc.). After import, click each LoomCycle node and (re)select your actual credential.
- Example #06 requires loomcycle ≥ v0.9.2 (PR #177 `MCPServerDef` substrate) AND the `LOOMCYCLE_SLACK_TOKEN` env var on the loomcycle side. The n8n side carries only the template string `${LOOMCYCLE_SLACK_TOKEN}` — plaintext credentials never traverse the wire.

## [0.5.0] — 2026-05-23

Sub-phase 2.4 — **cluster sub-nodes**. n8n's AI Agent can now reach into loomcycle through 4 new tools.

### Added

- **`LoomCycle Memory Tool`** — discriminated tool exposing the 4 Memory read ops (listScopes / listScopeIDs / listEntries / getEntry). The agent calls it with `{op, scope?, scopeID?, key?, prefix?, limit?}`.
- **`LoomCycle Channel Tool`** — exposes Channel `publish` + `peek` ops with `scope: global|user`. Subscribe stays a trigger; Ack stays the action node.
- **`LoomCycle Sub-Agent Tool`** — delegates the parent AI Agent's tool-call to a configured loomcycle agent via `runStreaming`, returns the drained `finalText`. Defaults `treatPromptAsUntrusted: true` (the prompt comes from a model).
- **`LoomCycle MCP Server Tool` — strategic differentiator.** On `supplyData`: refuses stdio transport → idempotent ensure (`get` then `create` on `NotFoundError`) → returns a tool that, when invoked, spawns the configured loomcycle agent with `allowed_tools: ['mcp__<name>__*']`. **`cleanupOnEnd: false` default** (locked design); opt-in retire-on-workflow-end via `closeFunction`. Env-var hints (`${LOOMCYCLE_*}` tokens in headers) logged for operator visibility.
- **`nodes/_shared/clusterTool.ts`** — `buildTool({name, description, schema, fn})` helper. Wraps `DynamicStructuredTool` from `@langchain/core/tools`. Errors thrown inside the tool's `fn` are caught, redacted (CLAUDE.md §security.6), and returned as `{error: "..."}` JSON strings so the parent agent reads the failure mode without leaking bearer fragments into its context.
- **+ tests** — 26 new Vitest cases (`memoryTool`, `channelTool`, `subAgentTool`, `mcpServerTool`). Total: **162 / 16 files**.

### Dependencies

- `@langchain/core` (peer + dev) — LangChain's `DynamicStructuredTool` is the canonical n8n AI Agent tool contract.
- `zod` (peer + dev) — input-schema validation on the tool callbacks.

n8n provides both at runtime; we peer-depend so we don't ship duplicate copies.

### Notes for operators

- Each cluster sub-node carries a `Tool Name` parameter; this must be **unique across sibling sub-nodes** under the same AI Agent.
- The MCP Server Tool's `cleanupOnEnd: false` default means an MCP registration survives workflow re-executions. Flip the toggle if you want per-execution-scoped registrations (e.g. for ephemeral teams).
- Memory writes (set/delete/search) remain deferred until `@loomcycle/client` exposes admin write endpoints — consistent with the 2.1 / 2.2 deferral pattern (no one-shot-agent workarounds).

## [0.4.0] — 2026-05-23

Sub-phase 2.3 — trigger nodes. n8n workflows can now START from loomcycle events. Also includes the **full code-review fix-up** for sub-phases 2.0–2.3 (9 review findings addressed in the same commit set; see "Code-review fixes" below).

### Added

- **`LoomCycle: Run Completed`** trigger — fires when an agent run reaches a terminal state (completed / failed / cancelled). Two transports:
  - **SSE (default)** — persistent `streamUserRunStates` consumer with transparent reconnect on the substrate's 30-min server cap. `parentAgentId` filter + `debug` toggle forwarded; opt-in `Surface Stream Open/Close Events` parameter surfaces the synthetic `stream_close` meta-frames as `__meta: 'stream_close'` rows.
  - **Polling fallback** — periodic `listUserAgents` calls with `workflowStaticData`-backed dedup. Use when the deployment can't sustain long-lived SSE (Cloudflare workers, naive nginx with `proxy_buffering on`, etc.).
- **`LoomCycle: Channel Message`** trigger — fires per new message on a watched channel. Direct `subscribeChannel` long-poll (v0.9.2 Channel CRUD, PR #180). Two delivery modes:
  - **Auto-ack (default)** — substrate auto-commits the cursor on a non-empty batch (at-most-once).
  - **Peek + Explicit Ack** — `peekChannel` + emit + `ackChannel` after; cursor persisted in `workflowStaticData` (at-least-once, survives workflow crashes mid-processing).
- **`nodes/LoomCycle/helpers/staticData.ts`** — typed wrappers for `getWorkflowStaticData('node')` (seen-set + cursor with bounded retention).
- **Tests:** +18 Vitest cases across 3 new test files (sse + poll + subscribe), totalling 127 / 11 files.

### Notes for operators

- Both triggers honour the credential's `Default User ID` when the per-node parameter is empty.
- Both triggers implement `manualTriggerFunction` so the n8n editor's "Listen for Test Event" button does a single one-shot listen.
- The SSE trigger's reconnect backoff is exponential (capped at 4×). After 5 consecutive failures the loop gives up.

### Code-review fixes (applied 2026-05-23)

Full independent code review against sub-phases 2.0–2.3 surfaced 4 High + 1 Medium + 4 Low findings; all addressed:

- **H1 — Bearer redaction in loadOptions fallback messages.** All three `loadOptions` methods now run the error string through `redactBearerFragments` before placing it in the dropdown's instructional placeholder. Closes a potential editor-UI leak path. Regression-tested.
- **H2 — `ChannelCursorRegressionError` mapping.** Added a branch in `wrapLoomcycleError` mapping the 409 `channel_cursor_regression` typed error to a clear "Re-fetch the channel's committed cursor and retry" `NodeApiError`. Regression-tested.
- **H3 — SSE loop `emitError` semantics.** Previously fired `emitError` on every reconnect attempt (1–4) and silently returned on attempt 5. Now suppresses errors during transient retries (normal for SSE — 30-min server cap, reverse-proxy drops, etc.) and fires `emitError` ONCE on the terminal give-up so n8n's trigger lifecycle deactivates instead of going silently deaf.
- **H4 — `drainRunStream` unbounded memory.** Dropped the `events: AgentEvent[]` field from `RunDrainResult`. Long-running agent runs were inflating n8n's execution-record storage with thousands of frames. Downstream consumers wanting per-event visibility should use the RunCompleted trigger.
- **M5 — Peek-ack loop bounded retry.** ChannelMessage trigger now gives up after 5 consecutive failures (e.g. permanent `ChannelCursorRegressionError`) instead of spinning forever at the backoff interval.
- **L2 — Dead test fixtures removed.** `createMockClient()` + `MockClient` type removed from `_helpers.ts`; replaced with a comment explaining WHY each test file inlines its own `mockClient` (vi.mock hoisting).
- **L3 — Unnecessary cast in `sse.ts`.** Removed `RunStateEvent` import + `as RunStateEvent['status'][]` cast — `statuses` is already typed `string[]` in `StreamUserRunStatesOptions`.
- **L6 — Added SSE reconnect-after-clean-close test.** Guards against regressions of the `attempt = 0` counter reset that allows the loop to recover from transient drops without crossing into terminal give-up.
- **L7 — Strict JSON parsing for Channel Publish payload.** `parseJsonField` gains an opt-in `strict: true` mode that throws `NodeOperationError` on invalid JSON instead of silently forwarding the raw string. Wired on the publish path.

Test count: 109 → 136 (+27 new across 2.3 itself and the review additions). All gates remain clean (lint, typecheck, build).

## [0.3.0] — 2026-05-23

Sub-phase 2.2 — substrate-admin resources. The umbrella `LoomCycle` node gains three new resources for versioned-definition management.

### Added

- **Resource: Agent Definition** — 7 ops (Create, Fork, Get, List Versions, Promote, Retire, Verify). Maps to `client.agentDef({op, ...})`. Supports overlay-diff JSON for Create/Fork, `content_sha256` round-trip for Verify.
- **Resource: Skill Definition** — 7 ops (same shape as AgentDef). Maps to `client.skillDef`.
- **Resource: MCP Server Definition** — 8 ops (Fork, Get, List Versions, Promote, Rediscover, Register, Retire, Verify). Maps to `client.mcpServerDef`. Register UI uses structured `transport` + `URL` + `headers` fields (stdio transport rejected with `NodeOperationError` — yaml-only). Headers support `${LOOMCYCLE_*}` substitution; the UI surfaces a "Required env vars on the loomcycle deployment" notice. Substrate live as of loomcycle v0.9.2 (PR #177).
- **Helpers:** `capability.ts` (`requireLoomcycleVersion` + `parseSemver` + `semverGte` for forward-compat gating against future-feature additions) + `envVarHints.ts` (`extractEnvVarNames` / `extractEnvVarsFromHeaders` / `formatEnvVarHint` for the MCPServerDef Register UI hint).
- **Tests:** +40 Vitest cases (12 AgentDef / 9 MCPServerDef / 19 capability+envVarHints), totalling 109 across 8 files.

### Deferred (consistent with 2.1's Memory-write decision)

- **Resource: Evaluation** — substrate has an in-band tool with submit/get/list_for_run/list_for_def/aggregate ops, but no admin endpoint. Lands when `@loomcycle/client` adds `evaluation()` analogous to `agentDef()`.
- **Resource: Context** — same situation. Help / Self / Lineage / History are agent-internal; no admin surface.

### Notes for operators

- MCPServerDef Register defaults `promote: true` (typical "register and use" intent). Other Create / Fork ops default `promote: false` (caller explicitly Promotes after review).
- The Headers fixed-collection accepts template strings; the n8n node never transmits plaintext credentials — only `${LOOMCYCLE_FOO}` references.

## [0.2.0] — 2026-05-22

Sub-phase 2.1 — first action node. The umbrella `LoomCycle` node with three resources and ~14 operations against a live loomcycle ≥ v0.9.2.

### Added

- **Action node:** `LoomCycle` (umbrella, op-discriminated).
- **Resource: Run** — 5 ops: Spawn (drains `runStreaming` to a structured result), Get Status (`getAgent`), Wait for Completion (client-side poll with configurable interval + timeout), Cancel (`cancelAgent`, cascades via `parent_agent_id`), List Agents (`listUserAgents` with optional status filter).
- **Resource: Memory** — 4 read ops: List Scopes, List Scope IDs, List Entries (with optional prefix + limit), Get Entry. Set/Delete/Search deferred pending adapter additions.
- **Resource: Channel** — 5 ops: Publish (with optional `deliver_at`), Subscribe (long-poll auto-ack), Peek (non-destructive), Ack (advance cursor), List Channels. All ops support `scope: global | user` with per-user `userId` parameter.
- **Helpers:** `getClient` (constructs `LoomcycleClient` from credential), `wrapLoomcycleError` (maps every typed adapter error to `NodeApiError` / `NodeOperationError` with bearer-fragment redaction), `buildSegments` (string → `PromptSegment[]`), `drainRunStream` (collects `AgentEvent` iterable into a structured `RunDrainResult`), `loadAgents` / `loadChannels` / `loadMemoryScopes` (dynamic dropdowns).
- **Tests:** 69 Vitest cases across runs / memory / channels / error-mapping. Covers parameter forwarding, credential default fall-through, typed-error mapping per adapter error class, bearer-redaction security regression.

### Notes for operators

- Long runs (`Spawn` operation) block the node's `execute()` until completion. Use the upcoming `LoomCycleRunCompleted` trigger (Sub-phase 2.3) for async patterns.
- Memory writes (Set / Delete / Search) are deferred. They will land when the adapter exposes typed methods (mirroring how Channel CRUD landed in loomcycle PR #180).
- The `loadAgents` dropdown returns agent names from runs visible to the credential's Default User ID. If that field is empty or no agents are visible, the dropdown falls back to manual entry.

### Internal

- Disabled two `eslint-plugin-n8n-nodes-base` rules whose autofixes are destructive (`node-param-display-name-miscased` mangles acronyms; `node-param-description-wrong-for-dynamic-options` duplicates instead of replacing). The underlying convention is honoured manually.

## [0.1.0] — 2026-05-22

Sub-phase 2.0 of the [implementation plan](docs/IMPLEMENTATION_PLAN.md). Scaffolding + credential only — no nodes yet.

### Added

- Repository scaffolding: `package.json`, `tsconfig.json` + `tsconfig.build.json`, ESLint config (n8n-nodes-base ruleset), Prettier config, Gulp icon-copy task, Vitest config.
- CI: GitHub Actions workflow running lint / typecheck / build / test on Node 20 + 22.
- Publish workflow (DRY-RUN ONLY through Sub-phase 2.5; activates fully at 2.6).
- `LoomCycleApi` credential type — bearer token + base URL + optional default user_id / user_tier / mcp_url; `/healthz` credential-test endpoint.
- Test harness: Vitest with shape assertions for the credential (no live network calls at this sub-phase).
