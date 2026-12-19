# AI Features

## Overview

All AI surfaces share a common infrastructure:

- **`OpenAIClient`** (`source/app/iris_engine/ai/openai_client.py`) — thin wrapper
  around the OpenAI-compatible HTTP API; backends can be LM Studio or any
  OpenAI-compatible endpoint. **`BedrockConverseClient`** (`bedrock_client.py`, since
  `IRIS-NG-v2.5.0`) subclasses it and speaks the AWS Bedrock Converse API while returning
  the same reply shape, so no surface knows which provider answered. **`OpenAIApiClient`**
  (since `IRIS-NG-v2.6.0`) is the second subclass: OpenAI's own API, which wants
  `max_completion_tokens` instead of `max_tokens`; and both OpenAI-style clients adapt their
  request shape after one rejected call (see [OpenAI](#openai-apiopenaicom) below)
- **`case_ai_artifact` table** — content-addressed cache keyed on `input_hash` (MD5 of
  prompt + payload); adding one IOC re-runs only the affected specialist, not the whole summary
- **Async job queue** — `POST` to any AI endpoint returns `202 + task_id`; a dedicated
  `ai_worker` container runs jobs off the `ai_queue` so long LLM calls never block a
  gunicorn worker

## Backend configuration

### Admin UI

`/manage/settings` → **AI tab**

**Any number of backends** (since `IRIS-NG-v2.7.0`; two fixed slots before that). The tab
shows one card per backend and a **+ Add backend** button. Each card carries a label, a
**Provider** select (since `IRIS-NG-v2.5.0`: *OpenAI-compatible (LM Studio, OpenRouter,
vLLM, Ollama)*, *OpenAI (api.openai.com)* since `IRIS-NG-v2.6.0`, or *AWS Bedrock*), the URL
or region, the model and the API key, and **saves and deletes on its own** with the buttons on
the card — a bad URL on one card never blocks another. The **Use this backend** radio picks
the active backend; it is saved with the tab's Save, and switching it needs no restart.
Rules: labels are unique; the active backend cannot be deleted (make another one active and
save first); any other backend can be deleted, down to none, at which point every AI surface
reports *"AI backend is not configured"*; a backend added while none is active becomes the
active one; a per-feature pin to a deleted backend falls back to the active backend.

**Per-feature overrides:** a collapsible table at the bottom of the AI tab lets you pin
individual surfaces to a specific backend, by label, regardless of the radio. The table is
saved with the tab. Since `IRIS-NG-v2.8.0` it carries a *Case Summary verifier (claim checks)* row — the verifier and
the review-question builder of the [executive summary](#executive-case-summary), so a different
backend can check the writer's work — and the tab gains a **Verify executive summaries** checkbox
(on by default; off keeps the deterministic checks and drops the model verdicts). Since `IRIS-NG-v2.40.0` the
table has a **Prompts** column - *Default*, or how many of the feature's prompts are customized, linking to them in
[Custom prompts](#custom-prompts) - and a row for the [IOC deduplication pass](#ioc-deduplication-pass). Since
`IRIS-NG-v2.43.0` it has a *Relation suggester (Graph tab)* row, and since `IRIS-NG-v2.49.0` an *AI workflows (AI steps)* row ([AI workflows](#ai-workflows)).

**Confidence threshold** (since `IRIS-NG-v2.44.3`; before, the field changed nothing): the lowest confidence at which
an IOC a model found is added without anyone reviewing it first - the IOCs
[mail triage](Mail-Rules#ai-triage-optional) adds to an alert, and those extracted when a working-timeline event is
[promoted](Dual-Timeline#promoting-events). From 0 to 1; empty, or a value outside that range, means 0.70, the fixed
floor until then. IOCs [extracted from notes](#ioc-extraction-from-notes) keep their own 0.5 floor, because an
analyst accepts each one.

**API keys are write-only** (since `IRIS-NG-v2.5.0`): a stored key is never returned by the
settings API or prefilled into the page; a green *stored* badge shows one is set, and leaving
the field blank on *Save backend* keeps it. To replace a key, type the new one. A stored key
cannot be cleared to empty from the page — delete the backend or disable the AI features
instead. The **Pinecone API key** (*Vector Database (Pinecone)* on the same tab: optional grounding of the ATT&CK
suggester, the case-template suggester and IOC extraction in Sigma rules and the ATT&CK techniques they carry - only
the Sigma index is queried, and the ATT&CK and Atomic index fields say *not used yet* since `IRIS-NG-v2.44.3`) is
write-only the same way since `IRIS-NG-v2.44.1`; to stop using it, turn *Enable RAG grounding* off. Before, the settings API returned it
and a key saved went into the activity log - see
[Troubleshooting](Troubleshooting#a-pinecone-api-key-saved-before-iris-ng-v2441-is-in-the-activity-log).

**Upgrading from the two slots** (`IRIS-NG-v2.7.0`'s migration): every slot that held a URL
or a model becomes a backend card with its label kept (a duplicate label gets a suffix), the
slot that was active becomes the active backend and every per-feature pin is remapped.
Nothing needs retyping. The old slot columns stay in the database, unread, and the retired
settings keys (`ai_backend_url`, `ai_backend_alt_*`, `ai_backend_active_slot`, the slot
providers, labels and catalogs) no longer appear in the settings payload — see
[API Reference](API-Reference#added-in-iris-ng-v270).

### Supported backends

| Backend | How to configure |
|---|---|
| LM Studio (local) | Provider *OpenAI-compatible*; URL `http://host.docker.internal:1234/v1` |
| OpenAI's own API | Provider *OpenAI (api.openai.com)* (since `IRIS-NG-v2.6.0`); URL `https://api.openai.com/v1` (or a regional host), the model name, an API key — see [OpenAI](#openai-apiopenaicom) below. *OpenAI-compatible* also works after one rejected call per worker |
| Azure OpenAI / OpenRouter / vLLM / Ollama / any `/v1/chat/completions` gateway | Provider *OpenAI-compatible*; the gateway's URL + API key |
| Anthropic API | Any OpenAI-compatible gateway in front of the Claude API, or **AWS Bedrock** below |
| AWS Bedrock (Claude, GPT, Kimi, GLM, Qwen, …) | Provider *AWS Bedrock*; see [AWS Bedrock](#aws-bedrock) |

### OpenAI (api.openai.com)

Since `IRIS-NG-v2.6.0`. OpenAI's current models reject the classic `max_tokens` field
(*"Unsupported parameter: 'max_tokens' is not supported with this model. Use
'max_completion_tokens' instead."*) and its reasoning models reject any explicit
`temperature` (*"Only the default (1) value is supported"*), while LM Studio, OpenRouter,
vLLM and Ollama still take the classic shape — so one request shape cannot serve both.

- **Provider *OpenAI (api.openai.com)*** (`OpenAIApiClient`) sends `max_completion_tokens`
  from the first call. Same envelope back, same per-surface budgets, same output-limit retry:
  `max_completion_tokens` counts the model's reasoning tokens exactly as Bedrock's
  `maxTokens` does, which the budgets under
  [`max_tokens` for reasoning models](#max_tokens-for-reasoning-models) are sized for.
- **Both OpenAI-style providers self-heal.** A 400 that rejects `max_tokens` (and names the
  replacement) is resent once with `max_completion_tokens`; a 400 that rejects `temperature`
  is resent once without it. Each lesson is remembered for that backend URL and model for
  the life of the worker process — one rejected call per field per worker, then silence —
  so a gateway that fronts OpenAI works on the *OpenAI-compatible* setting too, and a backend
  pointed at OpenAI without switching the provider works after its first call. Choosing
  *OpenAI* only avoids those first rejected calls (the executive summary's five specialists
  run in parallel, so on a worker's very first summary each of them pays one). Only an
  explicit instruction is followed, only a 400 counts, and every other error is raised as
  before.
- The URL is the API base (`https://api.openai.com/v1`; regional hosts such as
  `https://us.api.openai.com/v1` work the same way), the Model is the model name, and the
  key is write-only like every AI key.

### AWS Bedrock

Since `IRIS-NG-v2.5.0`. Bedrock's OpenAI-compatible route does not serve every model
(Anthropic models are not on it), so IRIS speaks the **Converse API**, which every
text model on Bedrock supports:

```
POST https://bedrock-runtime.<region>.amazonaws.com/model/<modelId>/converse
Authorization: Bearer <Bedrock API key>
```

| Field | What to enter |
|---|---|
| Region | An AWS region code such as `us-west-2`. The server builds `bedrock-runtime.<region>.amazonaws.com` (inference) and `bedrock.<region>.amazonaws.com` (the profile listing). A full `https://` URL is accepted instead, for a VPC or private endpoint — the listing is then unavailable unless the host follows the public `bedrock-runtime.<region>` pattern |
| Model | An **inference profile ARN** (`arn:aws:bedrock:<region>:<account>:application-inference-profile/<id>`, pasted plain or URL-encoded exactly as the console copies it), a system-defined profile id such as `us.anthropic.claude-sonnet-5-5`, or a model id. The short id at the end of an application profile's ARN does not route on its own |
| API Key | A **Bedrock API key** (Bedrock console → API keys). A *long-term* key suits an unattended server; *short-term* keys expire within 12 hours |

**Load models** lists the inference profiles the key can see and turns the Model field into
a dropdown: your *application* profiles first, by the names you gave them in the console
(with the foundation model beside each), then the *system-defined* cross-region profiles.
The chosen entry's ARN or id is what the backend stores; the names are cached on the
backend so the page renders the dropdown without an AWS call, and *Load models* refreshes
(since `IRIS-NG-v2.7.0` the card has to be saved once before *Load models* works, because the
listing is cached on the saved backend). *Other*
reveals the text field for a pasted value. The listing uses the key typed in the field
when there is one, otherwise the stored key, resolved on the server. It needs
`bedrock:ListInferenceProfiles` (and `bedrock:GetInferenceProfile`) on the key's IAM user —
a console-generated long-term key does **not** have it, and the error names the policy to
attach; pasting the ARN under *Other* works meanwhile.

What the adapter does with the reply:

- **Reasoning content** from thinking models (Kimi K3, GLM, Claude with thinking) arrives
  in its own `reasoningContent` blocks and is dropped structurally — only `text` blocks
  become the answer. The `max_tokens` guidance under
  [Reasoning model support](#reasoning-model-support) applies in full: a reasoning model
  on Bedrock spends its budget thinking first.
- **No Bedrock Guardrail is applied** — IRIS sends no `guardrailConfig`. A
  `guardrail_intervened` stop can therefore only come from an account-level policy, and the
  provider's own `content_filtered` stop cannot be switched off; both are raised as errors
  and never cached as an artifact.
- **`temperature`.** Some models reject the field outright (Kimi K3: *"This model doesn't
  support the temperature field"*). The adapter retries once without it and omits it for
  the rest of that client's calls, so a multi-stage surface pays the retry once, not per
  stage.
- **Token usage.** Bedrock reports prompt tokens served from its prompt cache separately;
  the adapter folds them into `prompt_tokens` and details the cached share, so a 4 KB prompt
  does not log as 7 tokens.
- The `SYNTHESIZER_FAST_MODEL_MAP` routing below keys on model ids, so a backend whose Model
  is an inference profile ARN uses the same model for every stage.

### Synthesizer model routing

For AI features with a "reason then compose" shape (the executive summary's writer, called the
synthesizer up to `IRIS-NG-v2.7.0`), the compose stage routes to a smaller/faster sibling model:

| Configured model | Synthesizer routes to |
|---|---|
| Claude Opus / Sonnet | `claude-haiku-4-5` |
| LM Studio / other | unchanged (same model) |

This is configured via `SYNTHESIZER_FAST_MODEL_MAP` in `case_summary.py`.
When adding a new "reason then compose" feature, add the pairing there.

## Custom prompts

**Settings → AI prompts** (since `IRIS-NG-v2.40.0`; in the AI group of the sidebar's Settings menu since `IRIS-NG-v2.41.0`) shows every system prompt the AI
features send, grouped like the per-feature backend table: the [executive summary](#executive-case-summary)'s five
specialists and its writer, the verifier's claim and document passes and the review questions, the
[chat assistant](#case-scoped-chat-assistant)'s prompt per tab and the follow-up block added to each, and one prompt
for every other surface - 37 in all (35 before `IRIS-NG-v2.43.0` added the
[relation suggester](#relation-suggester-graph-tab), 36 before `IRIS-NG-v2.49.0` added the AI step of [AI workflows](#ai-workflows)). A customized prompt is kept in the database and used from the surface's next
run, in the app and in the AI worker alike; the shipped prompts stay in the image, so changing one needs no rebuild.

Pick a prompt to edit it. **Compare with the default** shows the shipped text beside the editor (**Copy into the
editor** takes it over), **Discard changes** goes back to the saved text and **Revert to default** returns to the
shipped prompt; saving the shipped text again is a revert too. The page asks before leaving unsaved changes.

- **Versions.** Every save, restore and revert is listed with who made it, when, and the start of the text's
  SHA-256. **View** opens an earlier text beside the editor; **Restore** makes it the prompt again, as a new version
  naming the one it came from.
- **The reply format.** Most prompts end with the exact format the surface reads back: the JSON keys of its reply,
  or the chat's `<<<FOLLOWUPS>>>` marker. The page lists them under the editor (*What the feature reads from the
  reply*), each green while the text still mentions it in quotes or backticks. Saving a text that no longer
  mentions one names it and asks first; the version records what was missing. If the model then stops writing that
  key, the surface fails with its usual error or leaves out the items it could not read. Prose surfaces (the
  profiles, the narratives, the chat answer) have no such keys.
- **Default updated.** When an IRIS-NG release changes the shipped default of a prompt you customized, the page marks
  it and says so above the editor; your text stays in use. Compare it with the new default and take over what you
  want, or revert.
- **Provenance and the cache.** Output made with a customized prompt records it in its prompt id:
  `<id>+custom.<the first 8 characters of the text's SHA-256>` (for example
  `TimelineNarrativeSystemPrompt-v5+custom.1a2b3c4d`), the same short code the versions list shows. AI answers are
  cached per prompt text, so a changed prompt gets fresh answers on the surface's next run and a revert finds the
  answers cached for the shipped prompt.
- **Who.** Server administrators, and the groups you grant `ai_prompts_manage` in Manage -> Groups. A prompt shapes
  the AI output every analyst reads, on every case: grant it accordingly.

## What the AI is allowed to see

Timeline events carry a **verdict**, and it decides which events reach the AI at all. An
event marked **False positive** is excluded from the executive case summary, the running
timeline analysis, the case chat, and the context of the per-event drawer. **To be
determined** (the default) and **True positive** are included.

The surfaces are also *told* how many events were held back, and their prompts are
explicit that a curated timeline must not be reported as a quiet incident. Full
behaviour, including what a verdict deliberately does not filter, is on
[Event Triage](Event-Triage).

## Surfaces

### Executive case summary

**Endpoints:** `POST /api/v2/cases/<id>/ai/summary` (generate), `GET …/ai/summary/verification`,
`POST …/ai/summary/flags/<flag_id>/answer`, `POST …/ai/summary/apply-answers` (the last three since `IRIS-NG-v2.8.0`)
**Prompt files:** `case_summary_writer.md` (the writer, `CaseSummaryWriter-v1`), `case_summary_verifier_claims.md`,
`case_summary_verifier_document.md`, `case_summary_questions.md` + `case_summary_{notes,timeline,iocs,assets,evidence}.md`
(the specialists); `case_summary.md`, the one-pass synthesizer up to `IRIS-NG-v2.7.0`, is superseded
**Cache kind:** `case_summary:<domain>` (specialists) + `case_summary` (final); the review state lives in
`case_summary_run` / `case_summary_step` / `case_summary_flag`

Since `IRIS-NG-v2.8.0` the summary is a **verified pipeline** rather than one prose pass:

1. **Five domain specialists** (notes / timeline / IOCs / assets / evidence) run in a `ThreadPoolExecutor`
   and compress the case into JSON. Each one cites the objects it drew on (`[note:12,15]`, an
   `event_id`, an `asset_id`, `evidence_ids`); an id that is not in the case fails that domain, and a
   reply that is not the contract is never stored (the existing fallback covers a failed domain).
2. The server builds the **case record**: the full text of every note, event, task, asset, IOC and
   evidence item, with task status words, compromise status, assignee presence and the evidence
   attributes stated in words, so that a check or a verifier reading the source sees them.
3. A **writer** role turns the specialists' output into **claims** — one sentence each, with a
   section, a confidence **tier** (`confirmed`, `suspected`, `unverified`, `third_party_reported`),
   the objects it cites and, for timeline claims, the event time. The server renders the claims into
   the familiar ten sections (Situation Overview, Current Status, Business Impact, Affected Assets,
   Evidence Preservation, Key Findings, Actions Taken, Outstanding Actions, Recommendations for
   Leadership, Timeline of Key Events; Lessons Learned only on a closed case). Every count, the status
   line, the inactivity / unassigned / overdue lines, the assets table and the evidence counts sentence
   are the server's — a model never tallies. `unverified` claims render with ` *(unverified)*`,
   `third_party_reported` with ` *(third-party reported)*`.
4. **Deterministic checks** compare every claim with its cited sources and nothing else: the cited ids
   exist in the case; every number, date, IP address, host name and account in the sentence appears in
   a cited source (or is a server-computed count); a timeline claim's time matches its event; task
   wording matches the task's status (an *Actions Taken* task is done, an *Outstanding* one is not; a
   cancelled task is not an action); an evidence claim's file name, hash, size and custodian match the
   register; no relative-time phrase ("yesterday", "in the past few hours"); a `confirmed` claim
   without a source is flagged.
5. A **verifier** role judges each claim against only its cited sources (batches of ten claims, the
   sources deduplicated and capped) and reads the whole briefing once for contradictions and the known
   failure patterns: a download described as a file, one address treated as one actor, a third-party
   figure stated as confirmed, an unsourced impact number, relative time, a status line the claims do
   not support. It never edits; it only flags.
6. When a high-severity flag remains (one the pipeline itself did not raise), **one automatic revise
   pass** runs: the writer sees its previous claims and the flags and returns a corrected list; the
   checks and the verifier run again. Never a third pass.
7. Every flag of the final pass becomes a **review question** (below). One pass is one database
   commit — a crashed worker persists nothing.

A **sparse case** (too little case data to brief on) renders the usual blockquote only; nothing is
written or verified. The ordinary cache still applies: a generation whose input has not changed
returns the stored pass without re-verifying it.

**Opening the case page.** Since `IRIS-NG-v2.8.10` the case page carries the cached summary itself —
what `GET /api/v2/cases/<id>/ai/summary` returns — so the panel shows it as the page appears instead
of filling in a moment later. *No AI summary yet* means the server checked and the case has none. If
the server could not read the summary while building the page, the panel says it is loading the
cached summary and requests it, and says so if that request fails too. Generate, Refresh and the
tabs work as before; nothing about generation changed.

**Flag codes.** One severity table drives the checks, the verifier and the pipeline:

| Severity | Codes |
|---|---|
| high | `REF_MISSING`, `CONFIRMED_WITHOUT_REFS`, `NUMBER_NOT_IN_SOURCE`, `NUMBER_UNSOURCED`, `TIMELINE_DATE_MISMATCH`, `TIMELINE_NO_EVENT_REF`, `IP_NOT_IN_SOURCE`, `TASK_STATUS_MISMATCH`, `EVIDENCE_MISMATCH`; verifier `CLAIM_CONTRADICTED`, `CLAIM_UNSUPPORTED`, `TIER_OVERSTATED` (on a `confirmed` claim), `DOC_CONTRADICTION`, `THIRD_PARTY_AS_CONFIRMED`, `IMPACT_NUMBER_UNSOURCED`; pipeline `VERIFIER_FAILED`, `VERIFIER_UNAVAILABLE` |
| medium | `DATE_NOT_IN_SOURCE`, `HOSTNAME_NOT_IN_SOURCE`, `ACCOUNT_NOT_IN_SOURCE`, `TASK_CANCELED_AS_ACTION`, `TASK_ASSIGNEE_MISMATCH`, `RELATIVE_TIME_PHRASE`; verifier `CLAIM_PARTIALLY_SUPPORTED`, `TIER_OVERSTATED` (on a lower tier), `VERIFIER_NO_VERDICT`, `DOWNLOAD_AS_FILE`, `IP_AS_ACTOR`, `STATUS_INCONSISTENT`; pipeline `REVISE_FAILED` |
| low | `CLAIM_DROPPED`, `TIER_COERCED`, `REF_DROPPED`, `STATUS_MISSING`, `TASK_STATUS_UNKNOWN` (the writer's output needed coercion) |

Where the checks and the verifier flag the same claim for the same code, the deterministic flag wins.
Word-numbers ("three servers") are the verifier's job; the checks read digits.

#### Review questions and the answers pass

The panel has three tabs since `IRIS-NG-v2.8.0`: **Summary**, **Review** (a badge counts the open
questions) and **Audit**. Every flag — low included — is asked as a question on the Review tab with
concrete options proposed from the context: one batched call on the verifier role suggests up to
three (a rewritten sentence, a lower tier, drop the claim), and the server appends **Keep as written
(I confirm it)** and **Other (describe the change)**. A document-level flag gets keep and other. A
rewrite must carry text, a retier must go lower, a drop must name a known claim; options that do not
validate are replaced by the fixed set (lower tier / drop / keep / other), which is also what you get
when the verifier is switched off.

Once every question is answered, **Apply answers** runs the **answers pass**: the chosen rewrites,
retiers and drops are applied in code, the text is re-rendered and the deterministic checks re-run
(a flag you kept is not asked again; anything new comes back as a question). Only *Other* answers go
back to the writer, which may change only the claims you instructed. The pass is recorded as
`pass_kind: answers` with `verifier_status: carried` — the verifier's verdicts carry over from the
pass you answered. Apply is refused while a question is open and when every answer is *Keep* (there
is nothing to apply; confirming every flag is itself the review). It fires `on_postload_case_update`
like a generation does.

**Status.** A summary is `draft` while a question is unanswered (the pill reads *Draft · N
questions*; a summary from before 2.8.0 reads *Draft · not reviewed*) and `verified` otherwise
(*Verified*, or *Verified · checks only* when the verifier is off). Nothing gates the investigation
report or the API on the status — `summary_status` and `summary_questions_open` travel with the
case payload for report templates and webhooks, and the status is derived, never stored.

**Audit.** Every step of every pass — each specialist (cache hits included), the writer, the checks,
the two verifier passes, the question builder, the answers apply — records provider, backend id and
label, model, prompt id, start / finish, token usage and outcome. Backend ids are recorded without a
foreign key, so the trail survives a deleted backend. The Audit tab lists the roles, the step table,
every pass in the chain and the superseded pass's questions.

#### Roles, settings, budgets

- **Writer** = the existing *Case Summary* per-feature override (`case_summary`); the specialists use
  the same backend. The compose model routes through `SYNTHESIZER_FAST_MODEL_MAP` as before.
- **Verifier and question builder** = the new *Case Summary verifier (claim checks)* override row
  (`case_summary_verifier`). With no pin the active backend verifies its own writing — one click to
  fix, and worth fixing: a different model catches what the first one believes.
- **Verify executive summaries** (Settings → AI backends, on by default; `ai_summary_verify`, `null` = on). Off
  = the deterministic checks only: the summary still reads *verified* once its questions are
  answered, the Audit tab marks the verifier `disabled`, questions use the fixed options.
- Budgets: specialists 6 000, writer 12 000 with the compact retry (a reasoning model thinks before
  each claim list — four to five minutes per generation on a Bedrock reasoning model is normal),
  verifier and question builder 6 000; every call has the 600 s timeout.

**Module hooks.** Since `IRIS-NG-v2.4.6` a change to what this card displays — an analyst
correction, a revert, a generation that stores a new summary, and since `IRIS-NG-v2.8.0` an applied
set of answers — fires `on_postload_case_update` after the commit, only when the text actually
changed; a cached generation fires nothing. Case details payloads carry the displayed text as
`executive_summary`, so a webhook consumer (an n8n flow syncing to Jira, for example) reads it from
the hook body ([#138](https://github.com/zach115th/iris-ng/issues/138)).

> **Available from `IRIS-NG-v1.3.0`.** On `IRIS-NG-v1.2.2` and earlier you will see four
> specialists and no Evidence Preservation section — that is expected, not a fault. The
> same applies to evidence in the case chat assistant, described below. Up to `IRIS-NG-v2.7.0`
> the briefing was one synthesizer pass over the specialists' output, unchecked.

**Evidence preservation.** The evidence specialist reports what was preserved and how
defensible it is, which is a leadership question (legal hold, insurance, regulatory
response) rather than an investigative one. Two rules make it trustworthy:

- **The counts are computed server-side**, not by a model, and since `IRIS-NG-v2.8.0` rendered by
  the server too (`evidence_integrity`: items total, hashed, missing a hash, without an asset link,
  without a coverage window). A model asked to tally rows will occasionally get it wrong, and "3 of
  11 items are unhashed" is exactly the sort of figure that ends up in front of counsel. Where the
  prose and the counts disagree, the counts win — and a number in a claim that matches neither its
  sources nor the counts is a high-severity flag.
- **Names are allowed only when sourced.** Up to `IRIS-NG-v2.7.0` filenames, hashes, barcodes and
  storage locations were barred from the briefing outright. Since `IRIS-NG-v2.8.0` a host, account,
  address, file name or hash may appear when a cited source contains it and the executive needs it;
  the `EVIDENCE_MISMATCH` and `*_NOT_IN_SOURCE` checks hold every such token to the record, and the
  writer is still told to prefer the business role ("a finance workstation") over the value.

Evidence is deliberately **excluded from the sparse-case test**: collecting artifacts is
not the same as having analysed them, so a large evidence register never on its own makes
a case briefable.

**Upgrading to `IRIS-NG-v2.8.0`.** One migration (`c4d9a2e7f1b3`) adds the three review tables and
the settings switch; dump first. Existing summaries keep their text and read *Draft · not reviewed*
until regenerated. The specialist prompts changed, so the five specialist caches re-run once per
case on the next generation — as do the case chat and task-suggester caches that share the case
payload. Answering a question does not invalidate the summary cache (the activity-log timestamp
left the cache key).

Pool worker threads do NOT inherit the calling thread's Flask app context — each worker
pushes its own `with app.app_context():`. ORM objects created in worker context detach
on exit; return artifact IDs and re-fetch from the main thread.

**`?sync=true`** keeps the old inline path for scripted use.

The generated summary can be corrected by hand — see [Manual override](#manual-override). An edit
changes the text, not the claims or the questions behind it; regenerating with `discard_edit`
rebuilds both.

### Case-scoped chat assistant

**Endpoint:** `POST /api/v2/cases/<id>/ai/ask`  
**Prompt files:** `case_chat_<variant>.md` (falls back to `case_chat.md`)  
**Body:** `{question, history, variant?, csrf_token}`

Available on six case-detail tabs: Notes, Timeline, Assets, IOC, Tasks, Evidence.
Each tab passes `chat_variant` to the include which loads the matching specialized prompt.
Multi-turn; client owns the history array.

The case context sent with every question covers notes, timeline, IOCs, assets, tasks and
evidence — the full case, not just the tab you are on, so cross-referencing works.

> **Evidence in the chat context is available from `IRIS-NG-v1.3.0`.** Up to and including
> `IRIS-NG-v1.2.2`, the Evidence tab's assistant had its specialised prompt but no evidence
> data behind it: asked which records lack a hash, it answers that it cannot see an evidence
> inventory. That is a real limitation of those releases, not a misconfiguration on your
> side. Upgrade to `IRIS-NG-v1.3.0` or later.

**`?sync=true`** bypasses the job queue for scripted use.

**Follow-up questions** *(since `IRIS-NG-v2.2.1`)*. Under its newest answer the assistant offers up to
three follow-up questions as chips, styled like the starter suggestions; one click asks.
They come from the same model call as the answer — no second job on the queue. The model
ends its reply with a delimited block, the server lifts that block out of the answer and
returns it separately as `followups`, so the block never appears in the conversation and
is never sent back as history. Questions already asked in the conversation are not
offered again, and a reply with no block is simply an answer with no chips. Three things
turned out to matter with small models, and they apply to any surface that appends a
structured tail to a prose answer:

- **The instruction is restated next to the question.** At the top of the system prompt it
  sits several thousand tokens of case JSON away from the question, and a small model
  ignores it there. The server appends a one-line reminder to the current turn only; the
  history keeps the analyst's own words.
- **The delimiter is matched by shape, not byte for byte.** A 2.6B model wrote the marker
  with one bracket missing, consistently. Stray `<<` in an answer and the bare word are
  still not a marker.
- **The reply needs room.** See the token budget note below.

**Answers that hit the output limit** *(since `IRIS-NG-v2.2.1`)*. The chat's budget is 6 000 tokens (was
2 000): a reasoning model was measured spending 1 912 of 2 000 on its thinking step, which
left the visible answer to stop mid-sentence. When a reply still ends on the limit the
result carries `truncated: true`, the bubble says the answer was cut off, and a **Continue**
chip asks the model to carry on from where it stopped.

### Per-event AI analysis drawer

**Endpoint:** `POST /api/v2/cases/<id>/ai/timeline/events/<eid>/analysis`  
**Prompt file:** `event_analysis.md`  
**Cache kind:** `event_analysis:<event_id>`

Four sections: what this event implies / suggested ATT&CK / related events in this case /
open questions and next steps.
Right slide-in opened by clicking a timeline card body.

### Running master-timeline analysis panel

**Endpoint:** `POST /api/v2/cases/<id>/ai/timeline-analysis`  
**Prompt file:** `timeline_analysis.md` (prompt id `TimelineNarrativeSystemPrompt-v5`)  
**Cache kind:** `timeline_analysis`

Three sections (prose only, 250-450 words):
1. What the timeline tells us
2. What's still uncertain
3. Where to dig next

Flag-aware: `is_flagged: false` events contribute with HIGH confidence (reviewed fact);
`is_flagged: true` events contribute with MEDIUM confidence (provisional).

The panel header shows `model · prompt_id · age` from the cached artifact.

**When it re-runs** (since `IRIS-NG-v2.44.3`): once the server has accepted a change to the timeline - an event
added, edited, duplicated, flagged or deleted, a verdict set or a delete on several events, a CSV import. Before, it
re-ran as an edit or a delete started (before the server answered, and for a cancelled delete too) and never after
an event was added.

### MITRE ATT&CK + Unified Kill Chain suggestion

**Endpoint:** `POST /api/v2/cases/<id>/ai/attack-suggestion`  
**Stateless** (not cached)

Returns up to 4 validated ATT&CK technique IDs plus a single UKC v1.3 phase.
Per-type regex shape validation, confidence ≥ 0.5 enforced server-side.
A `Set Event Category` button on the event modal auto-selects the matching dropdown option.

UKC phases are also wired into the Event Category dropdown (7 phases added via `post_init`).

### IOC extraction from notes

**Endpoint:** `POST /api/v2/cases/<id>/ai/ioc-extraction`  
**Stateless** (not cached)

Returns up to 10 IOC candidates with:
- `type_id` pre-resolved against the live `IocType` table
- Per-type regex shape sanity (drops mis-classified IOCs)
- Noise flags (`⚠ Public DNS resolver`, `⚠ CDN domain`, etc.)
- Dedup against existing case IOCs (renders `in case` instead of `+ add`)

`Accept all` is `async/await`-serialized to avoid celery prefork concurrency crashes.

Available in both the modal note editor and the inline (full-page) note editor.
`+ add` auto-fires `POST /api/v2/cases/<id>/iocs/<id>/source-notes` to create the IOC ↔ Note provenance link.

**Mentions become links** (since `IRIS-NG-v2.3.0`; see also [Case Notes](Case-Notes)). When an extracted IOC is added, every
mention of it in the note text is rewritten as the *Copy MD link* shape with the value as
the link text — a tag glyph followed by the value as written, pointing at that IOC on the
IOC tab — and the note is saved. An extracted IOC the case already holds shows a **link**
action instead of *in case* (the extractor returns its `existing_ioc_id`), and *Accept all*
links those too. A **Link known IOCs** button beside *Extract IOCs* does the same for every
IOC already on the case without calling the model — for notes written after the IOCs
existed. Defanged spellings in the note (`hxxp`, `[.]`, `(.)`, `[dot]`, `[at]`, `[:]`) are
recognised and **kept** as the link text, so the note stays safe to paste; matching is
case-insensitive and bounded (a value inside a longer hostname or hash is not a mention);
a mention already inside a link, a code span, a fenced block or an HTML tag is left alone;
a URL wins over the domain inside it; running it twice changes nothing. Each linked IOC
records the note as a source (`note_link`, or `ai_extractor` when the link came with the
add), so the IOC's Notes tab shows where it was mentioned. On the IOC tab a
`?shared=<id>` link now selects that indicator and opens its side panel.

### AI-suggested evidence type

**Endpoint:** `POST /api/v2/cases/<id>/ai/evidence-type-suggestion`  
**Stateless** (not cached)

Auto-fires alongside the hash/size step when the analyst clicks *Process* in the
Register Evidence modal. The browser reads the file with `FileReader` and sends only its
name, size, the description and its first 4 KB as hex to the server and the AI backend;
the rest of the file never leaves the browser. Returns one validated `EvidenceTypes` catalog entry with
confidence + reason. Auto-applies to the dropdown; analyst override clears the chip.

Evidence type catalog is snapshotted at request time — admin-added types are picked up
automatically.

### AI-suggested case template on alert escalation

**Endpoint:** `POST /api/v2/alerts/<alert_id>/ai/case-template-suggestion`  
**Stateless** (not cached)

Auto-fires when the Escalate modal opens. Pulls alert title + description + source +
severity + classification + tags + first 20 IOCs + first 20 assets from the Alert ORM.
Returns one validated `CaseTemplate` with confidence + reason. Validated 13/13 MATCH
against the full template catalog at ≥ 0.92 confidence.

Regression harness: `scripts/sim_alert_template_pick.py --all` (exit 2 on any non-MATCH).

### AI tag suggester

**Endpoint:** `POST /api/v2/cases/<id>/ai/tag-suggestion` (object-type variants)  
**Stateless** (not cached)

Validates output against the bundled MISP catalog (169 taxonomies + 122 galaxies = 66,109
records). ✨ Suggest tags pill appears on IOC, asset, task, and event modals — and, *(since `IRIS-NG-v2.3.0`)*, on the **Notes** page.

**Notes** *(since `IRIS-NG-v2.3.0`; the tab itself is on [Case Notes](Case-Notes))*. Every case note carries tags the way IOCs, assets, tasks and
events do: a tag input under the note title with the usual autocomplete, saved with the
note and on every add or remove; the directory tree shows each note's tags as chips, a
chip click filters the tree to notes carrying it, and the notes search box matches tags
as well as titles and content. The pill sends the note's title, folder and text with
`object_type: "note"`. Two things differ from the other objects:

- **The case's own vocabulary is allowed.** Besides the MISP catalog, the model is handed
  `case_vocabulary` — every tag already in use anywhere in the case (the case itself, its
  notes, IOCs, assets, tasks and timeline events, first-seen spelling, capped at 80) — and
  may propose any of them verbatim; such a suggestion comes back with `kind: "case"` and
  the description *Already used in this case*. A tag in neither the catalog nor the
  vocabulary is still refused server-side. Narrative notes are where analysts label by
  case convention (`meeting`, `client-call`) rather than by taxonomy, and this keeps those
  labels consistent across a case without letting the model invent new ones.
- **Nothing is written until a chip is accepted.** Accepting appends to the input, which
  saves the note; tags then travel into the AI summary and chat payloads, the report
  (`note.note_tags`) and the [case export](Case-Export-Import).

**Budget.** *(since `IRIS-NG-v2.3.0`)* The suggester asks for 6 000 output tokens (it was 1 200) and,
when a reply comes back empty at `finish_reason: length`, retries once asking for the
answer first with short reasons. On a reasoning backend the old cap was spent entirely on
the thinking step — the reply was empty for every object type, not only notes — see
[`max_tokens` for reasoning models](#max_tokens-for-reasoning-models). An empty reply at
`finish_reason: stop` is not retried; a reply cut off before its JSON closed is reported
as truncated rather than as "did not return JSON".

### AI cluster narrative

**Endpoint:** `POST /api/v2/correlation/cluster-narrative`  
**Prompt file:** `cluster_narrative.md` (prompt id `ClusterNarrativeSystemPrompt-v2`)  
**Cache:** `case_ai_artifact` anchored to `min(cluster.case_ids)`, kind `cluster_narrative:<cluster_id>`

Generates a short narrative for a cross-case IOC cluster from each case's name, customer,
dates, classification, severity and tags, read by the server (since `IRIS-NG-v2.44.2`; the last
three were empty before, and a narrative made before is made again at the next run). Cached
server-side; `force: true` bypasses cache. Also cached client-side in `CORR._narrativeCache[cluster_id]`
for toggle-within-session without API calls.

**Entity-name prohibition (v2 prompt, load-bearing for STIX safety):** the prompt
explicitly forbids echoing specific organization names, client names, or case identifiers
in the output. Victims are described by sector role only. This makes cached narratives
safe to embed in STIX bundles shared with third parties.

When bumping the prompt, update both the `# ClusterNarrativeSystemPrompt-<N>` header in
`cluster_narrative.md` AND the `PROMPT_ID` constant in `cluster_narrative.py`. Existing
cache entries miss automatically (input_hash includes full prompt text).

The narrative title and prose can be corrected by hand, and the correction also flows
into the STIX export — see [Manual override](#manual-override).

### New surfaces in `IRIS-NG-v2.0.0`

Version 2 adds several surfaces, all following the same house rules — advisory, cached
where they persist, never authoritative, and a failed generation is reported as a
failure rather than stored as content:

- **Mail triage** — refines a matched mail rule's severity/classification against the
  live catalogs and extracts indicators from the body; what the model suggested is
  recorded on the ingest log entry. See [Mail Rules](Mail-Rules).
- **Cluster triage narrative** — what a cluster's alerts have in common and what to
  check first, on the cluster's Summary tab; hand-editable with the same regeneration
  guard as the correlation narrative. See [Alert Clusters](Alert-Clusters).
- **Asset and indicator profiles** — a cached per-object profile on the rebuilt Assets
  and IOC detail panels; opening an object reads the cache only, generation is an
  explicit click.
- **AI-drafted situation reports** — composes a draft from the linked cases' cached
  summaries and the room's activity; the draft lands in the editor as a draft, and
  **AI never publishes**. See [War Rooms](War-Rooms). *(since `IRIS-NG-v2.2.1`)* Once a room
  has a published SitRep, the draft is a **delta** against it — the model receives the
  previous report in full and is told to write only what changed, carrying still-open
  decisions forward; the server writes the "Delta since …" line itself and counts the
  draft lines that repeat the previous report verbatim, which the editor shows so a
  model that re-narrated anyway is caught before review.

> At release, the asset and indicator profiles had produced real output against a live
> backend; the other new surfaces had been proven with injected test clients only —
> plumbing verified, model output quality not yet reviewed.

### AI pass over the ICS forms (since `IRIS-NG-v2.1.1`)

The [ICS forms](ICS-Forms) a war room seeds on its first case attach are completed in
a second pass by the model: it proposes text for the fields the deterministic seed left
empty — situation summary, objectives, actions, resources, command emphasis, ICS 203
positions, and, since `IRIS-NG-v2.2.0`, the 204 work assignments and special
instructions and the 209 status-summary blocks — from the attached cases' descriptions,
cached executive summaries, tasks and recent activity. The 205A contact list and the
214 activity log are records and are never drafted. Three properties make it safe to
run unattended:

- it fills **only empty fields**, so nothing a person wrote is ever rewritten, and a
  re-run over unchanged data costs no model call;
- **every fill is marked** — a header line on the note names what the AI filled, and
  each filled block carries an *AI draft* line the Incident Commander deletes after
  review;
- **ICS 203 names are validated server-side** against room members and case owners
  (the lead is already Incident Commander; one person, one position); an invented
  name is dropped, never written.

It runs automatically after the seed when a backend is configured and on demand from
the Notes rail. A failed or unparseable reply changes nothing. Reasoning models get a
6000-token budget and, when a reply comes back empty at the token limit, one retry on a
trimmed payload — see [Reasoning model support](#reasoning-model-support).

### IOC deduplication pass

Since `IRIS-NG-v2.2.0`. The feature itself — what counts as a duplicate, the modal, what a keep or a merge carries
over, the API — is on [IOC Deduplication](IOC-Deduplication); this section is the model's
part of it.

*Find duplicates* in the IOC page's ⋮ menu first does the deterministic work without a
model: **exact** duplicates — same type and the same value after trimming, refanging
(`hxxp://`, `[.]`, `[at]`, `\.` and the like) and case-folding — are grouped with the
first entry as the survivor and collapsed in one click, and **near** candidates (a URL
whose host is another indicator, `host:port` beside `host`, the same value under two
types, close spellings within a type) are listed for review. **Run AI pass** then sends
the model the case's indicators (id, type, normalised value, a short description —
capped at 400 rows) and asks for the pairs that are the same indicator written two ways:
the things a string comparison misses, such as a file by name and by path, a hash
recorded under two types, or `HKLM` beside `HKEY_LOCAL_MACHINE`. Each proposal carries a
confidence and a one-line reason.

The pass is **advisory and stateless**: nothing is applied by the model, its pairs are
validated server-side (both ids must exist in the case, no self pairs, exact pairs are
dropped because the deterministic scan owns them, confidence is clamped), and no cached
verdict is kept — the list changes as you merge, and a stale opinion about it would be
worse than a fresh call. For every pair, from any of the three sections, you choose
*Keep left*, *Merge into left/right*, *Keep right* or *Keep both*. A keep and a merge
both carry the removed row's links — assets, timeline events, note provenance, alert
association, comments, and the MISP attribute link when the survivor has none — onto the
survivor; a merge also unions the tags and appends a differing description, and the
survivor's history records what was folded in. Scope is one case: cross-case matches are
what [IOC Correlation](IOC-Correlation) is for. The same first-entry rule now holds at
ingestion — a CSV import skips and reports a row the case already holds, and escalating
an alert links the existing indicator instead of minting a second one.

### Task suggester

*(Since `IRIS-NG-v2.2.1`.)* The sparkle button on the Tasks tab proposes the tasks a
case is missing — findings with no follow-through, scope questions the data raises,
evidence with no analysis task — with a rationale, a priority, the skills each task needs
and what it depends on. It is advisory: a task exists only when an analyst accepts it.
The model never sees an analyst; it tags skills and the server ranks who is proposed. A
reply that is not the expected JSON is an error and is never stored, so a refusal cannot
read as "nothing to do". The panel, the assignee rule, the cache and the API are on
[AI Task Suggester](AI-Task-Suggester).

### Relation suggester (Graph tab)

*(Since `IRIS-NG-v2.43.0`.)* **Suggest relations** in the Graph tab's Insights panel sends the case's assets and
IOCs (at most 400, those the newest events name first) and its newest 300 timeline events, and asks for relations of
the server's types between them, each with a confidence, a reason and its supporting events. It is advisory: at most
25 a run are stored as relations to review, origin AI, the reason as the note, and nothing is accepted without an
analyst. A suggestion that names an unknown object or type, joins an object to itself, or repeats a stored relation
(a rejected one included) or another of the same reply is dropped and counted; a reply that is not the expected JSON
is an error and stores nothing. It runs on the AI queue (feature `graph_suggester`, a budget of 12 000 tokens); its
prompt is *Relation suggester (Graph tab)* in [Custom prompts](#custom-prompts), and the per-feature table pins it to
a backend. See [Knowledge Map](Knowledge-Map#insights).

### War-room operational summary

*(Since `IRIS-NG-v2.4.0`.)* The war room's Summary tab holds an ongoing summary
of the room's cases for emergency-management leadership rather than for analysts: eight
fixed ICS-209-shaped sections written in ICS / ESF vocabulary, with the Emergency Support
Functions derived on the server from the attached cases' sector tags (the California list
ships in `resources/ca_esf_map.json`; a deployment can swap it; CA-ESF 18 Cybersecurity is
on every room) so the model quotes them and never invents one. The payload is built from
stored rows only — cases with their cached executive summaries (explicitly `null` when none
exists), the room's ICS 201/202/209 notes, room tasks, the stream and case activity — and
never from a SitRep; the SitRep drafter in turn never reads this artifact, so the two
reports cannot feed each other. It is its own artifact: `room.summary`, the short text that
becomes the campaign description on STIX export and MISP push, is untouched and shown under
it as "Export description".

*Ongoing* means event-driven while untouched: attaching or detaching a case, changing the
room status, publishing a SitRep or saving an ICS note queues a regeneration through the
async queue, with the input-hash cache so an unchanged room costs nothing. The first
*Generate* is the per-room opt-in. An analyst edit freezes the text until *Revert to AI*;
regenerating over an edit answers 409 unless the caller confirms the discard. A
server-computed "inputs changed" badge shows in every mode. The budget is 6000 tokens with
one compact retry when a reasoning model spends it all thinking; a reply that is not the
contract is an error and is never stored. Endpoints on [API Reference](API-Reference#added-in-iris-ng-v240);
the generate route carries `/ai/` in its path so nginx applies its ten-minute timeout.

### AI workflows

*(Since `IRIS-NG-v2.49.0`.)* [AI workflows](AI-Workflows) run AI steps of your own. Each sends its instructions and the
data the workflow read to the backend pinned to *AI workflows (AI steps)* - else the active one - under the system
prompt *AI step* (`ai_workflow_step`, editable in [Custom prompts](#custom-prompts)), and asks for one JSON reply
holding the fields the step lists; a reply without them leaves by the step's *error* port and is never used. The data
goes in marked as untrusted input, so text in an alert or a note that reads like an instruction is not followed. A
workflow only suggests: what it proposes is done when an analyst accepts it, with that analyst's own access. AI steps
run on the AI queue at the lowest priority, after analysts' own AI requests, within a token budget per run and per day.
Since `IRIS-NG-v2.50.0` the switch for every workflow and their daily token budget are the *Workflows* card of
Settings → AI backends ([AI Workflows](AI-Workflows#the-switch-and-the-daily-budget)).

## Manual override

Two AI surfaces can be corrected by hand instead of re-rolling the model: the
**executive case summary** and the **AI cluster narrative**. Both share the same
mechanics and the same storage.

### Why it exists

Regenerating is a poor fix for a summary that is 95% right. Manual override lets an
analyst correct the wrong detail directly, while keeping the model's original output for
comparison and revert.

### Storage

`case_ai_artifact` carries three nullable columns (Alembic `d3b8f5a1c674`):

| Column | Meaning |
|---|---|
| `content` | The original model output, **never** overwritten by an edit |
| `edited_content` | The analyst's corrected text; takes display precedence while non-NULL |
| `edited_by_id` | FK to `user` (`ON DELETE SET NULL`) |
| `edited_at` | When the edit was saved |

`CaseAiArtifact.display_content` returns the edit when present and the model output
otherwise; `CaseAiArtifact.is_edited` is the flag. Read paths use `display_content` so a
correction propagates everywhere without per-consumer changes.

**API shape:** the serialized `content` field carries the *corrected* text when an edit
exists, with the untouched model output exposed as `ai_content`. Existing consumers
therefore pick up analyst corrections automatically rather than continuing to serve
superseded machine output.

### Regeneration guard (load-bearing)

Each generation **INSERTS a new artifact row**, and reads take the most recent one. An
unguarded regeneration would therefore silently orphan an analyst's corrections rather
than conflict with them.

Both surfaces refuse to regenerate over an edited artifact, returning **HTTP 409** with
`reason: manual_edit_present`, unless the caller passes `discard_edit=true`:

```
POST /api/v2/cases/<cid>/ai/summary                  -> 409 (query param  ?discard_edit=true)
POST /api/v2/correlation/cluster-narrative           -> 409 (body field   discard_edit: true)
```

The guard lives in the **endpoint**, not the browser, so the async job queue, scripts and
API clients are all covered. The UI renders the 409 as a confirm dialog; declining
restores the panel rather than leaving it blank.

> `response_api_error()`'s second positional argument is `data`, not a status code, and
> the function always emits 400 — it cannot express a conflict. The 409 bodies are built
> via `response()` directly.

### Provenance

Editing flips the surface's badge from *AI Generated* to *Edited by analyst* and records
who and when. Both surfaces offer **View AI original** (client-side toggle, no extra
request — the model text ships alongside the edit) and **Revert to AI**, which clears the
three columns and restores the original.

### Per-surface behaviour

| | Executive case summary | AI cluster narrative |
|---|---|---|
| Editable | Whole summary (Markdown); since `IRIS-NG-v2.8.0` an edit changes the text, not the claims or review questions behind it | Campaign title + prose |
| Not editable | — | `confidence` (grades the correlation data, not the wording) |
| Stale hint | Yes — warns when case data changed after the edit | No |
| Downstream effect | Any consumer reading the artifact | **Also the STIX 2.1 export** |

The summary's stale hint reuses the same cross-object recency signal the synthesizer
already computes (`case_last_activity_at`). It is advisory only and never overwrites
anything.

**The cluster narrative feeds the STIX export.** A corrected title becomes
`campaign.name` and corrected prose becomes `campaign.description`, so partners receive
the analyst's version. The v2 prompt's entity-name prohibition constrains *model* output;
since `IRIS-NG-v2.44.2` the export also removes client and case names from the text as the
[MISP push](MISP-Cluster-Publishing#entity-name-redaction) does, but a name that is in no
customer record and no case title passes - text you write by hand is still your own
responsibility.

### Endpoints

| Method | Path | Description |
|---|---|---|
| `PUT` | `/api/v2/cases/<cid>/ai/summary/edit` | Save a correction (body: `content`) |
| `DELETE` | `/api/v2/cases/<cid>/ai/summary/edit` | Revert to the AI original |
| `PUT` | `/api/v2/correlation/cluster-narrative/edit` | Save (body: `cluster_id`, `case_ids`, `suggested_name`, `narrative`) |
| `DELETE` | `/api/v2/correlation/cluster-narrative/edit` | Revert to the AI original |

Both correlation routes resolve the artifact anchor as `min(case_ids)` — the same
convention `generate_cluster_narrative` uses.

Since `IRIS-NG-v2.15.3` the three cluster-narrative routes answer only when the caller can
open every case in `case_ids` (read-only access is enough, as for the correlation report)
and `cluster_id` is the id those cases give; anything else is a 404 (`Cluster not found
among the cases you can access`).

### Extending it to another surface

The columns live on `case_ai_artifact`, so any cached AI surface can adopt this without a
migration. Four steps:

1. Read through `display_content` instead of `content` wherever the artifact is rendered.
2. Add save/revert helpers that write `edited_content` / `edited_by_id` / `edited_at`.
3. Add the 409 guard to that surface's generate endpoint, keyed on `is_edited`.
4. Surface the badge, **View AI original** and **Revert to AI** in the panel.

## Async job queue

`POST` to `/api/v2/cases/<id>/ai/summary` or `.../ai/ask` returns:

```json
{"task_id": "abc123", "state": "queued"}
```

Poll:

```
GET /api/v2/ai/jobs/<task_id>
→ {state: "running"|"done"|"error"|"cancelled", result: {...}}

DELETE /api/v2/ai/jobs/<task_id>   # cancel a queued job
GET /api/v2/ai/jobs?case_id=<id>&state=<state>   # list jobs
```

While a job is `queued`, its reply carries `queue_position`: 1 plus the queued jobs ahead of it
(a higher priority first, then older). It is an estimate - celery does the scheduling - and since
`IRIS-NG-v2.16.1` it counts only jobs submitted in the last 24 hours, so a job whose queue message
was lost no longer pushes later ones back.

**Adding a new async surface:** add one entry to the `FEATURES` registry in
`source/app/iris_engine/ai/ai_jobs.py` (`{runner, kind: 'artifact'|'dict', priority}`).
No dispatcher edits needed — but restart **both** `worker` and `ai_worker` afterwards.
Each holds its own copy of the registry in memory, and a worker started before the
entry existed answers `Unknown AI feature '<name>'` for every job of that kind.

**Where the jobs run:** on the `ai_worker` alone, one at a time (`--concurrency=1`). Since
`IRIS-NG-v2.14.2` the main worker consumes only the default queue; before, it took about
half the AI jobs, and a long model call held a slot that module hooks and imports need.
Without an AI worker the jobs stay queued - to run them on the main worker instead, set
`IRIS_WORKER_QUEUES=celery,ai_queue` on it (the Helm chart does when
`irisaiworker.enabled` is false). `celery -A app.celery inspect active_queues` shows which
worker takes which queue.

## Reasoning model support

`OpenAIClient.extract_content()` strips internal chain-of-thought before returning text
to orchestrators. Callers receive clean JSON/text and need no per-feature handling.

| Format | Models | Stripping |
|---|---|---|
| Gemma-4 channel format | Gemma-4, Gemma-4-e4b | Extracts everything after the last `<\|channel>output` marker; if the output channel is empty, falls back to `_last_json_object(thought)` which walks the thought channel backwards for the last valid JSON block |
| `<think>` tags | DeepSeek R1, Qwen-thinking | Strips `<think>…</think>` with `re.DOTALL`; also handles truncated (unclosed) tags |
| Converse `reasoningContent` blocks | Any thinking model on AWS Bedrock (since `IRIS-NG-v2.5.0`) | Dropped structurally by the Bedrock adapter before the envelope is built; the two regex passes above still run on what remains |

`content = None` is normalised to `""` before stripping.

### `max_tokens` for reasoning models

Reasoning models spend 500–1 000 tokens on the thinking step before emitting output.
Budget `default_max_tokens = thinking_budget + output_budget`:

- The ATT&CK suggester uses `default_max_tokens = 2 000` (was 800 — reasoning models
  hit `finish_reason=length` mid-JSON fence at 800)
- Short JSON responses still need at least 200–400 tokens above expected output size
- The tag suggester used 1 200 up to `IRIS-NG-v2.2.1` — measured empty at
  `finish_reason: length` with all 1 200 spent as reasoning tokens on a note-sized payload;
  6 000 plus one compact retry *(since `IRIS-NG-v2.3.0`)*
- The case chat uses 6 000 (since `IRIS-NG-v2.2.1`); its earlier 2 000 was measured
  leaving under 100 tokens for the answer on a 43-indicator case. The 500–1 000 figure
  above is a floor, not a ceiling — a small reasoning model thinking over a large case
  payload spent close to 3 000, and Kimi K3 on AWS Bedrock spent ~2 800 on a 5-task case
- When adding a new orchestrator, test with a small `max_tokens` first to surface truncation
- On OpenAI's own API the field is `max_completion_tokens` (the *OpenAI* provider sends it,
  the *OpenAI-compatible* provider learns it — since `IRIS-NG-v2.6.0`); it counts the
  model's reasoning tokens exactly as Bedrock's `maxTokens` does, so every figure here
  applies unchanged

**The output-limit retry (the task suggester since `IRIS-NG-v2.5.1`, five war-room and
correlation surfaces since `IRIS-NG-v2.5.2`, every remaining JSON surface since
`IRIS-NG-v2.5.3`).** Every JSON-contract surface runs one shared routine
(`iris_engine/ai/json_reply.py`): when
the reply stops at `finish_reason=length` and its JSON does not parse — empty (the whole
budget went to thinking) or cut mid-string — the call is retried **once** with a compact
instruction appended to the user turn (answer first, fewer and shorter items), same budget.
A `length` stop whose JSON still closes is an answer and is not retried; non-JSON at a normal
stop is a refusal or prose and is an error straight away. If both attempts truncate, the
error says so and names the surface's per-feature Settings override as the lever. Nothing is
cached on either failure. Budgets per surface:

| Surface | Budget | Since |
|---|---|---|
| War-room operational summary, ICS AI pass | 12 000 | `IRIS-NG-v2.5.2` (were 6 000) |
| Task suggester | 12 000 | `IRIS-NG-v2.5.1` (was 6 000) |
| Relation suggester (Graph tab) | 12 000 | `IRIS-NG-v2.43.0` |
| SitRep AI draft | 8 000 | `IRIS-NG-v2.5.2` (was 2 500) |
| Tag suggester, case chat | 6 000 | `IRIS-NG-v2.3.0` / `IRIS-NG-v2.2.1` |
| Alert-cluster triage | 6 000 | `IRIS-NG-v2.5.2` (was 1 500) |
| Cluster narrative (Correlation) | 4 000 | `IRIS-NG-v2.5.2` (was 800) |
| IOC extraction from notes, IOC deduplication pass | 8 000 | `IRIS-NG-v2.5.3` (were 1 500 / 3 000) |
| ATT&CK + UKC suggester, mail-ingest triage | 6 000 | `IRIS-NG-v2.5.3` (were 2 000 / 1 200) |
| Evidence-type suggester, case-template suggester | 4 000 | `IRIS-NG-v2.5.3` (were 600) |
| Executive case summary: specialists / writer (claims JSON) | 6 000 / 12 000 | `IRIS-NG-v2.8.0` (the one-pass synthesis had 8 000 since `IRIS-NG-v2.5.3`) |
| Executive case summary: verifier passes, review-question builder | 6 000 | `IRIS-NG-v2.8.0` |

The model stops when the object closes, so a higher ceiling costs nothing on a model that
needs less; the ICS pass retries on a *compact payload* (fewer activity rows) rather than a
compact instruction, since its prompt carries the whole room. The prose surfaces (per-event
analysis, asset and IOC profiles, the timeline panel, the working-event *Explain* pill) keep
their budgets: a thinking model can still cut their text short, but never fail them.

**Diagnostic:** `"AI backend returned non-JSON content (parse error: Expecting value: line 1 column 1 (char 0))"` → model completed its thinking channel but emitted nothing in the output channel; either `max_tokens` is too low or `_last_json_object` found no valid JSON in the thought.

## Timeout chain

Three layers all need matching headroom when adding any synchronous AI path:

| Layer | Setting | Current value |
|---|---|---|
| `OpenAIClient.timeout` | urllib socket timeout | per surface — see below |
| nginx `proxy_read_timeout` | AI endpoint location block | 10 min |
| Gunicorn `--timeout` | worker ceiling | 600 s (baked into entrypoint, needs rebuild) |

Per-surface client timeouts:

| Surface | Timeout |
|---|---|
| Executive case summary, case chat, task suggester | 600 s |
| ICS AI pass | 360 s (since `IRIS-NG-v2.5.2`; was 240 s) |
| War-room operational summary, SitRep AI draft | 300 s (since `IRIS-NG-v2.5.2`; were 180 s) |
| Cluster narrative, alert-cluster triage | 240 s (since `IRIS-NG-v2.5.2`; were 120 s) |
| IOC extractor | 300 s (since `IRIS-NG-v2.5.3`; was 180 s) |
| ATT&CK / evidence-type / case-template suggesters | 240 s (since `IRIS-NG-v2.5.3`; were 180 s) |
| Tag suggester, mail-ingest triage | 180 s (mail triage since `IRIS-NG-v2.5.3`; was 90 s) |

**These are ceilings, not waits.** A backend that answers in two seconds is unaffected by
a 180 s limit.

> **Raised from 60–90 s in `IRIS-NG-v1.1.1`.** The original values assumed a local model
> answering in seconds. A backend that reaches a hosted API — particularly one that spawns
> a subprocess per request — takes an order of magnitude longer: a measured 28–34 s for a
> single tag suggestion, against a 60 s ceiling. That is under the limit only until any
> variance or concurrency pushes it over, and the failure looks like a generic error
> rather than a timeout. If you run a slower backend than these values allow, raise the
> `timeout=` argument in the orchestrator's `build_default_client(...)` call; the nginx
> and gunicorn layers already permit far more.

## Troubleshooting

### Model identifiers are exact strings

A backend rejects a name it does not recognise, and the failure surfaces as a generic AI
error rather than "unknown model". Two things to check:

- **Separators.** Model identifiers use hyphens throughout. `claude-haiku-4.5` with a dot
  is not the same string as `claude-haiku-4-5` and will not resolve.
- **What the backend actually offers.** Any OpenAI-compatible backend exposes
  `GET /v1/models`. Ask it rather than guessing:

  ```bash
  curl -s http://<backend-host>:<port>/v1/models | python -m json.tool
  ```

  Use an identifier from that list verbatim in the AI tab.

### A model declines the request

Some hosted models apply safety classification and will refuse security content — IOCs,
compromise details, attacker infrastructure — returning prose rather than the JSON the
orchestrator expects. This is a decision by the model provider, not a fault in IRIS-NG.

The same happens behind an **organisational AI gateway** that injects its own system
prompt — an internal assistant with a fixed persona and data-handling rules. Your own
system message does not override it, and the symptoms differ by surface: a JSON surface
fails cleanly with `AI backend did not return JSON`, but the **case chat renders prose**, so
a gateway that is declining or answering in its own voice can look as though it works. One
specialist of a multi-stage surface can refuse while the others succeed — the executive
summary then reports that domain as unavailable rather than inventing it. A tell-tale is
a large prompt-token count on a trivial question. Judge a new backend on a surface with a
strict contract, not on the chat.

Options: make a backend that does not classify this content the active one (a local model
is the usual answer), pin only the affected surface with a **per-feature override**, or
take up whatever verification programme the provider offers for security work.

### Reading AI errors

From `IRIS-NG-v1.1.1`, the message shown includes **what the backend actually said**:

```
AI backend did not return JSON. Backend said: <the backend's own message>
```

Earlier releases showed only the JSON parse failure — typically
`Expecting value: line 1 column 1 (char 0)` — which was identical whether the model had
declined the request, the model name was wrong, or the response was empty. If you are on
an older release, the backend's message is in the application log:

```bash
docker logs --tail 100 iriswebapp_app | grep -i "returned non-JSON"
```

### Nothing happens, then a generic failure

Usually a timeout. Compare the elapsed time against the table above: a failure at almost
exactly 60, 120, 180 or 600 seconds is the client timeout for that surface, not the model
failing. The application log records the request start, so the gap to the error tells you
which layer gave up.

## Adding a new AI orchestrator

1. Create `source/app/iris_engine/ai/<name>.py`
2. Call `OpenAIClient.build_default_client(feature='<prompt_file_stem>')` — this makes
   the surface participate in per-feature backend routing automatically
3. Add the prompt as `source/app/resources/ai_prompts/<key>.md`, list it in
   `source/app/iris_engine/ai/prompt_registry.py` (`PROMPTS`, and `REPLY_TOKENS` for the keys its parser reads)
   and load it with `prompt_store.load_prompt('<key>')`, never from the file, stamping what it produces with
   `prompt_stamp(<PROMPT_ID>, system_prompt, '<key>')` - so it can be [customized](#custom-prompts)
4. Cache output in `case_ai_artifact` with a descriptive `kind` discriminator
5. If the orchestrator has a "reason then compose" shape, add the model pairing to
   `SYNTHESIZER_FAST_MODEL_MAP` in `case_summary.py`
6. If it should be async, add it to `FEATURES` in `ai_jobs.py`
7. Add the `feature` key to `FEATURES` in `prompt_registry.py`: the per-feature override table and the AI Prompts
   page both read it
