# `--explain` — Web-assisted failure diagnosis (design)

**Status:** proposal · **Target:** v0.1.6 (after v0.1.5 lands) · **Date:** 2026-12-23
**Depends on:** v0.1.5 Phase 6 (`stderr_tail`, secret redaction, `── Failures ──` block — `plan_v0.15.md` §6.2–6.4)
**External service:** Exa Search API (`POST https://api.exa.ai/search`)

---

## 1. Summary

When a task fails, `--explain` turns the failure's error output into a short, scrubbed
search query, sends it to Exa, and prints the top few results (GitHub issues, Stack
Overflow answers, docs) under the failure in the run summary and the saved report.

```
  ── Failures ──────────────────────────────────────────────────
  build  exit 101  (cargo build --release)
    error[E0599]: no method named `try_lock_owned` found for struct `Arc<Mutex<Cache>>`
    ...

  ── Explain ───────────────────────────────────────────────────
  build  query: cargo error[E0599] no method named try_lock_owned found for struct Arc<Mutex>
    1. Arc<Mutex<T>>::try_lock_owned requires tokio "sync" feature — github.com/tokio-rs/tokio/issues/…
       "try_lock_owned is only available on Arc<Mutex<T>> when the `sync` feature is enabled…"
    2. …
```

It is **opt-in, off by default, and the only feature in the binary that talks to a
third-party service.** Without `--explain`, behaviour and network traffic are identical
to today. The README's "fully offline" claim stays true for the default path and gets an
explicit footnote.

## 2. Goals and non-goals

**Goals**

- Save the user a copy-paste-into-a-search-engine round trip on failures.
- Never send a secret, a path that identifies the user, or source code to Exa.
- Never change a pipeline's exit code, timing, or cache behaviour.
- No new runtime dependencies (`reqwest` + `serde_json` already present).

**Non-goals**

- LLM-generated "here's the fix" answers. We show sources; the user judges them.
- Explaining successful-but-slow tasks, warnings, or flaky retries that eventually passed.
- Any telemetry. Exa sees one short query per explained failure and nothing else.

## 3. User-facing surface

### 3.1 Flags and subcommand

| Surface | Behaviour |
| --- | --- |
| `run <pipeline> --explain` | Explain failures during this run. |
| `run-all [dir] --explain` | Same, across all workflows, under one shared budget (§6.3). |
| `explain [TASK]` | Explain failures from `.rustyochestrator/last-run.json` after the fact. No `TASK` → all failed tasks. Uses the persisted (already redacted) tail; never re-runs anything. |
| `--explain-dry-run` (on `run`, `run-all`, `explain`) | Build and print the exact queries that *would* be sent; make no network call. Implies `--explain`. |

New `clap` fields in `src/cli.rs`: `explain: bool` and `explain_dry_run: bool` on `Run`
and `RunAll`; a new `Commands::Explain { task: Option<String>, dry_run: bool }`.

### 3.2 Configuration

| Variable | Required | Purpose |
| --- | --- | --- |
| `EXA_API_KEY` | yes, unless dry-run | Sent as the `x-api-key` header. |
| `RUSTYOCHESTRATOR_EXA_URL` | no | Override base URL (tests; Exa's EU host `https://api.eu.exa.ai`). Default `https://api.exa.ai`. |

The key is read **from the environment only** — not stored in `~/.config` the way
`connect` stores the dashboard token. Rationale: one less secret at rest, and it composes
with CI secret stores.

**Missing key is loud** (standing rule 5): `--explain` without `EXA_API_KEY` aborts
*before* any task runs with
`error: --explain needs EXA_API_KEY (or use --explain-dry-run to preview queries)`.
It does not silently degrade to "no explanations".

### 3.3 Per-task opt-out

New optional task field, `#[serde(default = "default_true")]`:

```yaml
tasks:
  - id: deploy
    command: ./scripts/deploy.sh
    explain: false   # never send anything about this task off-machine
```

For GitHub Actions workflows, the translator in `src/github.rs` leaves it at the default
(`true`). There's no GHA-native equivalent, and we don't invent one.

## 4. Architecture

```
executor::run_command ──(redacted lines)──▶ ring buffer (v0.1.5 §6.2)
                                                │ on final failed attempt
                                                ▼
scheduler: TaskOutcome{ failure: Some(FailureInfo) }
                                                │ if explain enabled && task.explain
                                                ▼
explain::extract_query(tail, command) ──▶ explain::scrub(query) ──▶ budget/dedup
                                                │
                                   tokio::spawn │ (non-blocking, like Reporter::send)
                                                ▼
                                  explain::ExaClient::search ──▶ Vec<Hit>
                                                │
             end of run: join handles (bounded wait) ──▶ RunReport.tasks[i].explain
                                                ▼
                          print `── Explain ──` / markdown / json; save last-run.json
```

### 4.1 New module: `src/explain.rs`

```rust
pub struct ExplainConfig {
    pub api_key: Option<String>,      // None only in dry-run
    pub base_url: String,
    pub dry_run: bool,
    pub budget: Arc<ExplainBudget>,   // shared across run-all schedulers
}

pub struct ExplainBudget { remaining: AtomicUsize, seen: Mutex<HashSet<String>> }

#[derive(Serialize, Deserialize, Clone)]
pub struct Explanation {
    pub query: String,
    pub hits: Vec<Hit>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub error: Option<String>,        // "rate limited", "out of credits", …
}

#[derive(Serialize, Deserialize, Clone)]
pub struct Hit { pub title: String, pub url: String, pub snippet: Option<String> }

pub fn extract_query(tail: &[String], command: &str) -> Option<String>;
pub fn scrub(query: &str, ctx: &ScrubContext) -> String;
pub async fn explain(cfg: &ExplainConfig, query: String) -> Explanation;
```

`pub mod explain;` is added to `src/lib.rs`.

### 4.2 Where it hooks in

| File | Change |
| --- | --- |
| `src/executor.rs` | Nothing new beyond v0.1.5 §6.2/6.4. The ring buffer must live **outside** the `tokio::time::timeout` future (allocate it in `execute_task`, pass `Arc` into `run_command`), so a timed-out task still has its tail. Phase 6 should do this anyway; this design requires it. |
| `src/scheduler.rs` | `Scheduler::with_explain(ExplainConfig)`. In `spawn_task` (`:756`), after a final failed attempt, if enabled and `task.explain`, spawn the lookup and keep its `JoinHandle<Explanation>` keyed by task id. Before building `RunReport` (`:648`), await all handles under a single overall deadline (§6.2). |
| `src/report.rs` | `TaskReport.explain: Option<Explanation>` (`skip_serializing_if = "Option::is_none"`, `#[serde(default)]` so old `last-run.json` files still load). `print_timing_summary` and `print_markdown` render a `── Explain ──` block after the v0.1.5 `── Failures ──` block. |
| `src/tui.rs` | Nothing during the run. The dashboard shows `explaining…` beside a failed task while its lookup is in flight; the results print after `finish()`, so the live display is never cluttered. |
| `src/pipeline.rs` | `Task.explain: bool`, default `true`. **Excluded from the task hash.** It doesn't change what runs, so toggling it mustn't bust the cache. |
| `src/main.rs` | Wire flags; build `ExplainConfig`; new `Commands::Explain` handler that loads `RunReport`, runs `extract_query → scrub → explain` per failed task, rewrites `last-run.json`. |

## 5. From error output to query

This is the part that decides whether the feature is useful or noise. The query is
**built from one or two lines**, never the full tail.

### 5.1 Extraction (`extract_query`)

1. Take the tail (already secret-redacted by v0.1.5 §6.4). Prefer stderr lines; fall
   back to stdout lines (pytest, `go test`, and `tsc` print failures to stdout).
2. Scan **bottom-up** for the first line matching a known error signature, in priority
   order:

   | Ecosystem | Signature (regex-ish) | Notes |
   | --- | --- | --- |
   | Rust | `^error(\[E\d{4}\])?: ` | Keep the code; it's the best search key there is. |
   | Rust panic | `panicked at .*?:\s*(.+)$` | Use the message, drop the location. |
   | Node/npm | `^npm ERR! (code\|errno) `, `^(Type\|Reference\|Syntax)Error: ` | |
   | TypeScript | `error TS\d+: ` | |
   | Python | last line after `Traceback` → `^\w+(Error\|Exception): ` | |
   | Go | `^(\.\/)?\S+\.go:\d+:\d+: ` → message part; `^--- FAIL: ` | |
   | Java/Gradle | `^(Caused by: )?[\w.]+(Exception\|Error): ` | |
   | Generic | `\b(error\|fatal\|FAILED)\b:?\s` (case-insensitive) | Last resort. |

   Rust is scanned **top-down**, because `rustc` prints the root error first and the
   `could not compile` summary last.
3. If nothing matches, use the last non-empty stderr line. If that's empty too, return
   `None`. Then there's no query, no network call, and the report says
   `explain: no error signature found`.
4. Prefix with the tool name: the first token of `command` (`cargo`, `npm`, `pytest`,
   `go`…), if it's a bare word and not a path. `./scripts/build.sh` contributes nothing.

### 5.2 Scrubbing (`scrub`)

v0.1.5 already replaced known secret *values* with `***`. `scrub` is a second,
independent layer that runs **only on the extracted query string**:

| Rule | Example in → out |
| --- | --- |
| Remove `***` redaction markers and the token they replaced | `token *** rejected` → `token rejected` |
| Known credential shapes: `ghp_…`, `github_pat_…`, `gh[osu]_…`, `AKIA[0-9A-Z]{16}`, `sk-…`, `xox[abp]-…`, JWT `eyJ….….…`, `Bearer \S+`, PEM headers | dropped |
| High-entropy runs: ≥24 chars of `[A-Za-z0-9+/_=-]` with Shannon entropy > 4.0 bits/char | dropped |
| URLs with userinfo (`https://user:pass@host`) | whole URL dropped |
| Absolute paths | basename only: `/Users/alice/work/acme/src/db.rs:42:7` → `db.rs` |
| `~`, `$HOME`, home directory literal | dropped |
| Line:col, hex addresses `0x7ff…`, UUIDs, ISO timestamps, PIDs, ports, IPv4/IPv6 | dropped |
| Email addresses | dropped |
| Quoted string literals longer than 40 chars | dropped (may be user data) |
| Collapse whitespace; truncate to **200 chars** at a word boundary | |

What's **never** sent: the command line, env var names or values, file contents, the
pipeline name, the repo name, the git remote, the user's login, more than one query per
failure.

`ScrubContext` carries the home directory, the CWD, and the git repo root (if any), so
those exact strings are removed even when they don't look like paths.

### 5.3 Transparency

- The exact query sent is printed above its results (`query: …`) and stored in the
  report, so the user can always see what left their machine.
- `--explain-dry-run` prints queries with no network call: the recommended first use in a
  new repo.

## 6. Exa client

### 6.1 Request

```http
POST {base_url}/search
x-api-key: $EXA_API_KEY
content-type: application/json

{
  "query": "<scrubbed query>",
  "type": "auto",
  "numResults": 3,
  "contents": { "highlights": { "maxCharacters": 300 } }
}
```

- `type: "auto"`: Exa's balanced default. (`neural`/`keyword` aren't valid request
  values.)
- `numResults: 3`. The base price covers up to 10 results, but 3 is what fits on screen.
- No `includeDomains` by default. A fixed allowlist (github.com, stackoverflow.com,
  docs.rs…) would miss niche toolchains. Leave it as an open question (§10) and
  revisit with real queries.
- Response fields used: `results[].title`, `results[].url`, `results[].highlights[0]`
  → `Hit.snippet`. Everything else is ignored. Parse with a minimal `#[derive(Deserialize)]`
  struct with unknown fields allowed, so Exa adding fields never breaks us.
- `requestId` from the response is logged at `debug!` for support, not shown.

### 6.2 Timeouts and failure handling

| Situation | Behaviour |
| --- | --- |
| Per-request timeout | 8 s (`reqwest::Client::builder().timeout`). |
| End-of-run wait | All outstanding lookups are awaited under one **10 s overall deadline** after the last task finishes. Stragglers are dropped and reported as `explain: timed out`. The pipeline's exit code is already decided and is unaffected. |
| `429` / `503` | One retry, honouring `Retry-After` capped at 3 s; otherwise 1 s. |
| `401` | `explain: Exa rejected the API key (401)`. Disable further lookups for this run. |
| `402` | `explain: Exa credits/budget exhausted (402)`. Disable further lookups for this run. |
| `400` / `403` / `5xx` / network error | Record a one-line `error` on that task's `Explanation`; continue. |

Every failure is **visible** in the `── Explain ──` block (rule 5). None is fatal; none
changes the exit code.

### 6.3 Budget and dedup

- **Max 3 lookups per invocation** (constant `MAX_EXPLAIN_LOOKUPS`). `run-all` shares
  one `Arc<ExplainBudget>` across all schedulers, so 12 workflows failing the same way
  cost 3 requests, not 36.
- **Dedup by scrubbed query** inside an invocation. If the same query comes up again,
  the existing result is reused.
- Only **root failures** are explained. Tasks that are `cancelled` because a dependency
  failed are never explained (they're not failures of their own).
- Order: failures are explained in the order they occur, so the first (usually root)
  failure always gets a slot.

### 6.4 Response cache

`.rustyochestrator/explain-cache.json`, keyed by `sha256(query)`, TTL 7 days, max 200
entries (LRU by timestamp). A fix-run-fail loop on the same error costs one request,
not one per attempt. Written **once at end of run** with the same atomic
write-temp-then-rename strategy v0.1.5 introduces for the task cache. With `run-all`, it
goes through the single shared `ExplainBudget`, so there's one writer per process. Corrupt
or unreadable cache → ignore it with a `warn!` and continue (it's an optimisation, not
state).

### 6.5 Cost

From Exa's published pricing: `auto` search is **$7 per 1,000 requests** (≤10 results).
Highlights don't appear as a separate `/search` line item. Verify against the
dashboard's `costDollars` on the first real calls. Worst case per invocation is 3
requests ≈ **$0.021**. If the Exa open-source grant is approved, its credits cover
development and evals, and Exa's downstream discount codes can go in the README section
for `--explain`.

## 7. Output formats

- **Plain / TUI summary:** a `── Explain ──` block after `── Failures ──`. Per task: the
  query (dimmed), then up to 3 numbered hits: the title, the URL with `https://` stripped
  and truncated to terminal width, and the snippet on the next line, truncated to one line.
- **`report --markdown`:** `### Explain` section; hits as `- [title](url) — snippet`.
- **`report --json`:** `tasks[i].explain` exactly as the `Explanation` struct serialises.
- **`--log-file`:** the Explain block is appended to the log as well.
- **Dashboard reporter (`src/reporter.rs`):** explanations are **not** forwarded to
  dashhy. Sending third-party search results to a second service isn't something
  the user asked for.

## 8. Testing

All network tests use a **hand-rolled stub HTTP server on `tokio::net::TcpListener`**
bound to `127.0.0.1:0`, pointed to by `RUSTYOCHESTRATOR_EXA_URL`. That means no new
dev-dependency (rule 8; `tempfile` from v0.1.5 is reused for isolation). The stub records
every raw request body.

New file `tests/explain_tests.rs`, plus unit tests in `src/explain.rs`:

**Extraction (fixtures in `tests/fixtures/explain/`, real captured output)**
- cargo compile error → query starts with `cargo error[E…]` and uses the *first* error.
- Rust panic → message kept, `src/…:LL:CC` dropped.
- npm `ERR! code ERESOLVE`, `tsc` `error TS2322`, pytest traceback, `go test` `--- FAIL`,
  Gradle `Caused by:` → each picks the expected line.
- No signature + empty stderr → `None` and **zero** requests to the stub.

**Scrubbing (the safety-critical tests)**
- Every credential shape in §5.2 is absent from the output.
- Home directory, CWD, and repo root literals are absent, including inside longer paths.
- Property-style test: for 1,000 random secret strings injected into fixture lines
  (as env values resolved via `${{ secrets.X }}`), the stub never receives a body
  containing any of them. This is the end-to-end guarantee and the test that must
  never be weakened.
- Output ≤200 chars, never cut mid-word.

**Client behaviour**
- 200 → hits parsed; unknown response fields ignored.
- 401 / 402 → visible error, further lookups disabled, exit code unchanged.
- 429 with `Retry-After: 1` → exactly one retry.
- Stub that never responds → `timed out` within the deadline; run still finishes.

**Integration**
- `run` **without** `--explain` on a failing pipeline → the stub receives **zero
  connections** (the offline guarantee).
- `--explain` without `EXA_API_KEY` → exits non-zero before any task starts.
- `--explain-dry-run` → queries printed, zero connections.
- `explain: false` task fails → no request; report says `explain: disabled for task`.
- `run-all` with 5 identically failing workflows → exactly 1 request (dedup) and ≤3 in
  total (budget).
- Timed-out task → tail preserved, query extracted (guards the §4.2 ring-buffer
  placement).
- `explain` subcommand on a saved report → same query as the live run; report rewritten
  with results; old `last-run.json` without the `explain` field still loads.
- Toggling `explain:` on a task doesn't change its cache hash.

Target: **~30 new tests.** fmt / clippy `-D warnings` / test all green, as usual.

## 9. Rollout

1. **Phase A: extraction + scrubbing + dry-run.** No network code at all. Ship it
   behind `--explain-dry-run` only and collect real queries from your own pipelines.
   This is where quality gets tuned.
2. **Phase B: Exa client, budget, dedup, report fields, `explain` subcommand.**
3. **Phase C: response cache, markdown/log output, docs.**

Docs in the same commit as the code (rule 9):
- README: a new "Failure explanations (`--explain`)" section. Add a row to the feature
  table. Footnote the "fully offline" row: *"`--explain` is the one opt-in feature that
  calls an external API; see what it sends with `--explain-dry-run`."*
- CHANGELOG `[0.1.6]` entry.
- README env var table: `EXA_API_KEY`, `RUSTYOCHESTRATOR_EXA_URL`.
- Note the public library API change: `TaskReport` gains a field. It's additive, but
  `executor`/`report` are `pub mod` in `src/lib.rs`, so it's called out.

## 10. Open questions (product calls, not engineering ones)

1. **Default domain allowlist?** None (current proposal) vs. a curated list of developer
   sites. Decide after Phase A with real queries.
2. **Budget of 3** per invocation: right number, or expose `--explain-max N`?
3. **Explain in CI by default when `EXA_API_KEY` is set?** Current answer: no. The flag
   is always required. An env var being present shouldn't silently start network calls.
4. **Retried-then-passed tasks:** worth an optional "this flaked, here's why" lookup
   later? Out of scope for v0.1.6.

## 11. Risks

| Risk | Mitigation |
| --- | --- |
| A secret leaks in a query | Two independent layers (value redaction in v0.1.5 + shape/entropy scrub), one-line queries only, 200-char cap, printed query, dry-run mode, per-task opt-out, end-to-end property test. |
| Bad queries → useless results | Ecosystem-specific signatures; Phase A dry-run tuning before any spend. |
| Exa outage / pricing change | Never fatal; visible error; feature is opt-in and isolated in one module. |
| Erodes the "offline" pitch | Off by default, explicit flag every time, zero-connections test, honest README footnote. |
| Scope creep into a v0.1.5 that's about correctness | Ship after v0.1.5; it reuses Phase 6's work and adds no changes to cache or process handling. |
