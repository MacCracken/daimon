# Daimon Roadmap

> **Scope**: open work only. Shipped work is recorded in [CHANGELOG.md](../../CHANGELOG.md), not here — if an item's text is mostly explaining what was *fixed*, it belongs there instead.
>
> **Severity legend**: **P0** blocking (security / correctness — must-fix before ship) · **P1** high (must-have for the current arc) · **P2** medium (schedule when capacity opens) · **P3 / Low** nice-to-have, no urgency. Upstream-blocker items quote the upstream tracker's own severity.

**Where daimon stands** — `2.5.6`, cyrius 6.7.18, every dependency at its latest release (bote 3.8.15,
nein 1.9.3). It builds for x86_64, aarch64 and AGNOS, and CI runs the suites, the HTTP smoke and the
fuzz harnesses on Linux, every suite and the binary's smoke on a real aarch64 kernel, and the AGNOS
guest test on agnos 1.57.17.
- Agents are registered, started under their limits, stopped, paused, resumed and deleted through
  the API, each in a cgroup of its own where daimon can make one. They talk to daimon on a channel.
- Scheduled tasks are placed by samay, started and completed through the API.
- daimon runs one thread and its own event loop. A call that waits on another server runs in a child.
- The API binds 127.0.0.1 unless `--listen` says otherwise, refuses other sites' pages, and has no
  caller authentication. Everything that changes the firewall, reads its live state, or archives
  the audit chain is refused until it does (2.6.x).
- Each MCP tool's first definition is pinned across restarts, and a change is marked and audited.
- With `--index-root`, daimon holds an index of the files there, with tags, ratings and smart folders, and
  answers a question in words with ranked files (names, and content with `--index-content`), and by
  meaning given a table of word vectors (`--index-vectors`).

**Building and testing.** The commands and the rules a change must meet are in [CLAUDE.md](../../CLAUDE.md):
`sh tests/test.sh` for the suites, `cyrius build src/main.cyr build/daimon`, `sh tests/agnos/run.sh --release` for the
AGNOS guest test. Two rules shape most items below: an API handler must not block the loop, and nothing on a tick may
allocate. There is no `state.md`; `VERSION` and the CHANGELOG say what is current.

## Start here

In this order. The first three need nothing from anyone and none of them blocks another; the fourth is the large one.

1. **Move the cyrius pin from 6.7.18 to 6.7.24, and make the vector pass use the `iv_dp8` kernel.** It cuts what search
   by meaning adds to a question from about 9 ms to about 1 ms at 41,200 files, all of it time the loop serves nobody
   else. Written out under [The vector pass](#the-vector-pass-eight-to-eleven-times-faster).
   - The pin move comes first, as a change of its own. Three tags move with it, because `cyrius deps` keeps the
     toolchain's own copy: `sakshi`, `sigil` and `bayan` go to the versions 6.7.24 bundles (2.7.1, 3.14.9 and 1.11.7).
     Then `rm -rf lib cyrius.lock && cyrius deps`, and run everything before touching the loop. cyrius 6.8.0 came out
     on 2026-12-21, after this was measured: if you take it instead, read those three versions from its own bundles.
2. **Read the power source on AGNOS**, which agnos 1.57.18 now answers. Written out under
   [The power source on AGNOS](#the-power-source-on-agnos). It uses the same pin move.
3. **Say what each tool may do**: the standard MCP hints on the thirteen builtins. Written out under
   [Tool hints, and a label for outside text](#tool-hints-and-a-label-for-outside-text), first half.
4. **Caller identity (2.6.x)**, the release the gated tools, the memory API, task reporting and screen capture wait
   on. First step: an ADR that says what a caller shows, who issues it, and what each route asks for. Start from the
   consumer tokens of 2.5.5 (`mcp_consumer_of` in `src/mcp_pin.cyr`, ADR 009's addendum), which name a caller on one
   route today.

## The releases ahead

Each line is a release train, not a single release. One bite at a time, suite green at every step. The first three
items of "Start here" are small and can ship in whichever train is open.

| release | theme | severity | why this order |
|---|---|---|---|
| **2.6.x** | **Caller identity and MCP authentication** | P1 | Every gated tool, the memory API and task reporting wait on it, and 3.0.0 needs it to know what a tenant is. |
| **2.7.x** | **Adopting agnos 1.57.7** — limits, pause and resume, captured output, one write per answer | P2 | agnos closed every gap daimon filed; daimon still runs its interims. Independent of 2.6.x. |
| **2.8.x** | **Serving hardening** — what 2.5.6 left | P2 | Bounded, measurable items; none blocks another. |
| **2.9.x** | **Modules without a route** — federation, screen capture, the memory API; and the `/v1/rag` routes | P3 | The memory API and screen capture need 2.6.x. |
| **3.0.0** | **Per-agent arena isolation** (VULN-007's open half) | P0 when any gate below opens | Changes the allocation model under every agent. Needs 2.6.x. |

⚠ The 3.0.0 line is where the security gates open, not where they are first considered. Each `2.x.0`
cut re-evaluates the P0 below.

---

## 2.6.x · P1 — Caller identity and MCP authentication

`POST /v1/mcp/call` and every other route have **no caller authentication**: a request is answered
for whoever can reach the port. What exists stops browsers, not a local process:
- every state change is POST or DELETE, and one from another site's page is refused on every route;
- the API binds 127.0.0.1 by default, on AGNOS too since 2.4.4, and while it does a request must
  name a loopback host (DNS rebinding);
- agent and task control answer 403 to any request that carries `Origin`.

**Still open**: anything on the host can do everything, and so can any client on the network once
`--listen` opens it. bote's `claims` argument, the seam an identity arrives through, is a reserved
`0` in its 3.x ABI.

Refused until this lands, each with an operator flag that reopens it on a trusted single-tenant host:
- `nein_allow` / `nein_deny` (change the firewall; `_nein_admin_enabled`, since 2.1.8);
- `nein_status` / `nein_list` / `nein_diff` (run `nft` as root, return the live ruleset;
  `_nein_live_reads_enabled`, since 2.5.2);
- `libro_retention` (archives the audit chain; `_libro_retention_enabled`, since 2.5.1);
- accepting a changed tool definition for everyone (`POST /v1/mcp/tools/{name}/accept` with no token;
  `serve --mcp-pin-accept`, since 2.5.4).

Also waiting on identity:
- **The agent memory API.** The store works, but no route reaches it, and one must not until a caller
  can be tied to an agent: otherwise any client reads any agent's memory. Its records also need the
  Rust original's `tags` field: `list_by_tag` is a substring search over the record today.
- **Who may replace an external MCP registration.** Re-registering a name replaces what is served,
  whoever registered it first. (Taking a builtin's name is refused since 2.2.3. Since 2.5.4 it cannot
  move the pin, and is marked and audited.)
- **Consumer tokens across the API.** 2.5.5's tokens mean something on one route and in a manifest.
  Identity should reuse them, and can close trust on first use's gap: it can say who made a first
  registration.
- **Who may see the file index.** Any local process reads what an operator's roots hold, edits tags,
  ratings and saved queries, and with `--index-content` can ask whether a file holds a word. Decide per
  caller, and whether a caller sees only what its own permissions would show.
- **Who may report a task** (VULN-016). Any caller can mark any task running, completed or failed,
  and completing one early returns its capacity while the work may still run.
- **`libro_export` / `libro_query`** answer the whole audit chain to any caller (bote's consumer
  audit, Medium). Read-only, so not gated; decide what a caller may see once callers exist.
- **Screen capture** (2.9.x) and **the label on a tool call that says outside text was read** (next section).

### Tool hints, and a label for outside text

Text an agent reads from a web page or a file can tell it to call a tool. daimon runs the tool, but it cannot know
what caused the call: only the program that owns the agent loop (agnosai, thoth) knows what the model had read. So the
work splits in two.

**Ready now: the hints.** The manifest says nothing about what a tool does, so a client cannot ask before a risky one.
- Give daimon's tool type (`mcp_tool_new` in `src/mcp.cyr`) the marks *only reads*, *may destroy* and *touches the
  outside world*, set them for the thirteen builtins, and publish them from `_mcp_manifest_entry` as MCP's own
  `readOnlyHint`, `destructiveHint` and `openWorldHint`. bote already has the type and the JSON
  (`tool_def_with_annotations`), so use its names and add no scheme of daimon's own.
- First step: write the table of the thirteen tools and their marks. `web_fetch` and `web_search` touch the outside
  world; `libro_retention`, `nein_allow` and `nein_deny` change something. Take the marks of nein's six from
  `nein_tool_class`, as the gate does, so that they cannot drift from nein's own.
- Decide whether a hint is part of the pinned definition, and record it in ADR 009. The digest covers name,
  description and `inputSchema`, and a client computes the same value. Adding the hints makes a changed hint visible,
  but every client must change with daimon and every builtin is re-pinned once (audited `mcp.pin.builtin.moved`).
  Leaving them out costs nothing, but a changed hint then goes unmarked: say so in `docs/guides/api.md`.
- Done when `GET /v1/mcp/tools` shows the hints and a test fails if a builtin is registered without them. Hints are
  what a tool says of itself: a client must not trust them from a server it does not trust
  ([MCP's note on annotations](https://blog.modelcontextprotocol.io/posts/2026-03-16-tool-annotations/)).

**Waiting: the label.** The caller would say in the call's MCP `_meta` that untrusted text was in the context. daimon
would hand it to t-ron, whose policy may only make the answer stricter; a call without a label counts as untrusted. It
waits for three things: t-ron's policy on where a call came from (its roadmap's "Provenance chain ingestion", which
says daimon already publishes the source; it does not), caller identity, and an agent loop that sends the label
(agnosai has the item). No client sends one today, so switch it on as t-ron does its other policies: log what would
have been refused, then audit, then refuse.
- Done when a call labelled untrusted to a tool that changes something is refused, the same call without outside text
  runs, and removing the check fails the test.
- Why a label and not a better detector: attacks written against a known detector got past most of twelve published
  defences more than 90 % of the time ([study](https://arxiv.org/abs/2510.09023)). t-ron's `injection_detector_check`,
  which `src/mcp_pin.cyr` calls, stays as a filter. The label scheme is Microsoft's FIDES
  ([paper](https://arxiv.org/abs/2505.23643),
  [as shipped](https://learn.microsoft.com/en-us/agent-framework/agents/security)).

## 2.7.x · P2 — Adopting agnos 1.57.7

agnos 1.57.6 and 1.57.7 closed all twelve filings daimon made (`docs/development/issues/archived/
2026-09-23-*.md` in the agnos repo). daimon has taken the loopback listener, a stop that ends the
agent, the wait status (2.4.4), argv as separate arguments and the spawn failure's reason (2.5.2).
Still to adopt, each verified in the guest test:

| agnos filing | daimon today | to do |
|---|---|---|
| `no-per-process-resource-limits` | agents run without limits, audited `agent.limits.unenforced` | arm `spawn_limits`#107 (pages, ms) before the spawn; `limits_enforced:true`; refuse a start whose arm fails; a CPU-burning fixture to see SIGXCPU (wait status 280) |
| `parent-cannot-end-stop-or-continue-a-child` | pause / resume answer 501 | signals 19 / 18; the guest test reads `PROCLIST_STOPPED`; reach an agent's descendants |
| `child-inherits-every-fd-and-spawn-arms-leak` | `--agent-output capture` refused at startup | `SPAWN_F_CLEANFD` with the redirect armed; capture stdout and stderr |
| `sock-send-and-connect-hold-the-cpu` (P1 for daimon) | answers written 512 bytes at a time, 1 ms apart | measure a whole-answer write on the pinned kernel under a CPU quota; one write per answer if it holds |
| `tcp-server-cannot-be-loopback-only` | loopback-only listener (2.4.4), one rate-limit bucket for every client | per-client rate limiting, if agnos gives a peer address |
| `no-way-to-read-the-power-source` (filed 2026-11-06; agnos 1.57.18 answers it for a machine on mains) | `power` is `unknown`, and a file walk runs on battery | ready: see below |
| a digest through a swapped directory (2.5.4 audit R-3; closed on Linux in 2.5.6) | agnos has only `O_NOFOLLOW`, so a directory swapped for a link after the walk can have a file outside a root read | an `openat2` peer in agnos |
| `inbound-tcp-syn-dropped-by-isr-drain`, `socket-ids-have-no-owner` | nothing in daimon | re-measure accept from the host; close audit AG-1 and AG-8 |

Nothing to change in daimon for `sleep-ms-holds-the-cpu`, `sock-recv-never-reports-eof-after-peer-fin`
and `tsc-calibration-refused-stops-the-us-clock` (`daimon_now_ms` stays for older kernels).

### The power source on AGNOS

A file walk pauses on battery, and on AGNOS daimon has never been able to ask. agnos 1.57.18 has `power_source`#114.
It answers *mains* or *cannot say*. A code for *battery* is reserved and never returned, so this makes a desktop or
QEMU read `mains`; a laptop still reads `unknown` and keeps walking. It does not yet stop a walk on battery.

- Add an AGNOS branch to `_fx_power_find` and `_fx_power_poll` in `src/files.cyr`. `_fx_power_poll` returns early when
  it has no battery files, so its branch must come before that test. A negative answer means an older kernel:
  `unknown`.
- cyrius names the call `sys_power_source` from 6.7.22, so move the pin first and write no raw number.
- The guest test boots agnos 1.57.17. Move it to 1.57.18 or later: the version and its hash in `tests/agnos/run.sh`
  (`AGNOS_RELEASE`), and the comment in `.github/workflows/ci.yml`.
- Done when the guest test reads `"power":"mains"` from `GET /v1/files/index` on that kernel, and `unknown` on
  1.57.17. Then close `docs/development/issues/2026-11-08-agnos-power-source-arm-for-fx-power-find.md`, and file the
  battery half with agnos.

## 2.8.x · P2 — Serving hardening

- [ ] **An answer that does not hold the loop at all** (2.5.6's lead). Since 2.5.6 an answer a client will not take is
  given up after 10 s, and one write offers at most 64 KB, so a slow reader's cost is bounded. It is not gone: for up to
  those 10 s the loop waits on that client. Non-blocking writes, queued per connection and driven by `EPOLLOUT`.
- [ ] **Which callback hosts are allowed by default** (bote's consumer audit, Medium). `serve --mcp-callback-host` (2.5.6)
  lets an operator say. With none, any http(s) host is allowed, loopback and private addresses included, and daimon
  relays what it answers. Local MCP servers on loopback are the main use, so a default that refuses them breaks working
  setups: decide it with caller identity (2.6.x), when who may register is known.
- [ ] **The vector pass on the loop at the largest sizes** (2.5.6). It is linear in files times dimensions, and every
  question pays for it. The fix is a faster dot product, next section, not deferring or slicing.
- [ ] **The request-body parse cost** (2.5.1). bayan 1.11's bounds-checked parser made
  `http_body_read3` 47% slower (1.30 → 1.91 µs). Upstream's; re-measure at each bayan move.

### The vector pass, eight to eleven times faster

`_s_vec_stage` in `src/files_search.cyr` calls `_fv_dot` (`src/files_vectors.cyr`) once per file, a scalar loop over
the row's bytes. cyrius has a compiler builtin for exactly this, with no module to add: `iv_dp8(a, b, n)` answers the
sum of unsigned bytes times signed bytes.

| files × dimensions | `_fv_dot` | `iv_dp8` |
|---|---|---|
| 41,200 × 100 | 11.1–13.0 ms | 1.0–1.1 ms |
| 262,144 × 100 | 56–85 ms | 6.3–7.3 ms |

Measured 2026-12-22 on a Ryzen 7 5800H, best of 15, on a scratch copy of the loop, with the machine busy (load 12 to
18). The scores were equal.

- **No format change.** Rows are stored as value + 128, which is the unsigned operand. Convert only the question's
  vector to signed bytes, once; compute 128 × the sum of its values, once; a file's score is
  `iv_dp8(row, question, n)` minus that.
- **The pin must be 6.7.19 or later.** Before it, `iv_dp8` on x86 could clamp partial sums and give a wrong score, and
  a length that is not a multiple of 16, as 100 is not, was rounded up.
- **Keep the scalar loop.** `iv_dp8` needs SSE4.1 on x86, and a processor without it would fault. The loop is the
  fallback there, and the answer the test compares with. The library has no public test for SSE4.1: read CPUID once at
  start (leaf 1, ECX bit 19), as `lib/cpuid.cyr` does for its own bits.
- Done when the `files_vector_stage_41k_100d` bench row (8.62 ms in `BENCHMARKS.md`) is under 2 ms, with the old loop
  timed in the same session, and `tests/files_vectors.tcyr` shows equal scores for every row of its table, rows of all
  1 and all 255 included.
- Tried before: four scalar forms, 26.4 → 9.2 → 7.7 → 6.8 ms (`BENCHMARKS.md`, "Choosing the dot product").

## 2.9.x · P3 — Modules without a route

- [ ] The agent memory API, once 2.6.x can tie a caller to an agent.
- [ ] **Screen capture. Waits for aethersafha to answer a capture request, and for caller identity.** selah's capture
  client asks for `POST /v1/screen/capture` and `GET /v1/screen/monitors`, and is tested only against a mock; its
  request and answer shapes are in `docs/development/issues/2026-11-14-selah-screen-capture-routes.md` (a region under
  1×1 is 400, the rate limit is 429). SecureYeoman's video bridge asks for the same capture route and for
  `/v1/screen/recording/*`.
  - A route alone would have nothing to answer with. `src/screen.cyr` holds permissions, rate limits and recording
    sessions, not pixels and no list of monitors. The pixels are in aethersafha (`src/screen_capture.cyr`, which works
    on a framebuffer inside its own process), and its roadmap has agent capture requests as future work.
  - Nor can it ship before 2.6.x: no route grants a capture permission, and without caller identity any local process
    could read the screen. Like the other gated routes, it is refused until then, with an operator flag.
  - First step: agree in both roadmaps how a frame gets from aethersafha to daimon. Done when selah's client passes
    against a real daimon in a session with aethersafha, and a machine that cannot capture answers 501, never an empty
    picture.
- [ ] **Federation. Waits for a use.** The module came with the port and has its own tests, but no route reaches it
  and nobody in the tree calls one, so `federation_nodes` in `/v1/metrics` is always 0. Whoever names a use says which
  routes.
- [ ] **`/v1/rag` finds passages by a hash of their letters: decide whether it stays.** `rag_ingest_text` and
  `rag_query_text` in `src/rag.cyr` add up each word's bytes, take that modulo 32 and count, so *listen* and *silent*
  are the same word and thousands of words share 32 slots. What is ingested is never saved and never removed.
  - Who calls it: mneme has two functions for it that nothing calls. SecureYeoman's `daimon-store.ts` and
    `agnos-store.ts` do, and read `chunks` from the answer, which daimon does not send, so that path cannot work
    today. It also calls routes daimon does not serve (`/v1/vector/insert`, `/v1/vector/search`, `/v1/memory/{agent}`,
    `/v1/rag/stats` and others). Read its `daimon-client.ts` before changing or removing a route.
  - First step: a test of twenty short passages and twenty questions, two passages being anagrams of each other.
    Record how often the right passage comes first today. That number decides.
  - If it stays: score passages with the integer BM25 already in `src/files_search.cyr`, add the word-vector ranking
    when a table is loaded, and answer scored `chunks` beside `formatted_context`. Done when the right passage comes
    first at least as often as with BM25 alone and an anagram no longer wins. If it goes: deprecate it in a 2.x,
    remove it at 3.0.0, and tell SecureYeoman.

## 3.0.0 · P0 (gated, dormant) — VULN-007: per-agent arena isolation

**MUST be resolved before enabling any of**: multi-tenant hosting, kavach sandboxing, untrusted
federation, or external MCP callbacks (bote). Dormant today because no consumer has flipped any of
those; **P0 the moment one does.** Re-evaluate at every `2.x.0` cut.

Zero-on-reset and secret hygiene close the *reuse* and *leak* channels but do not **isolate trust
domains**: one bump allocator still backs every agent. Isolation is the open half and the hard
prerequisite. Needs 2.6.x to know what a tenant is.

## Beyond (unsequenced)

Severity assigned when one is scheduled.

- [ ] **A table of word vectors on an agnos image.** 2.5.6 ranks by meaning given one, and the guest test proves it on
  the real kernel with a small fixture. Nothing puts a real one on a machine: a recipe in zugot, and a decision about
  which one.
  - Compare two: the GloVe table 2.5.6 was tried with, and MinishLab's blink-8M (MIT, 30,000 rows of 256 numbers, 30.7
    MB). Its published retrieval score on the MTEB benchmark is 38.86; GloVe's (300 numbers) is 21.80
    ([results](https://raw.githubusercontent.com/MinishLab/model2vec/main/results/README.md)).
  - Do not expect that gap here. The scores are for blink's whole table with its word pieces, and
    `daimon vectors build` takes whole words only: blink has 22,035 of them against 72,472 in the GloVe table. Its
    rows are 2.6 times larger, on disk and in the scan. And the importer weighs a word by its place in the file, most
    frequent first, an order blink's list does not have, so the converter must supply it.
  - First step: a small converter outside this repo that writes blink's whole words in GloVe's text form. Build both
    tables, ask at least 50 labelled questions of one set of files. Done when recall at 10 and the share of question
    words found are written down for both, with one paragraph saying which and why, the licence included. GloVe's
    (said to be PDDL 1.0) is not confirmed: its page did not load on 2026-12-22.
- [ ] **Ranking files by a sentence model.** 2.5.6's word vectors know what a file is about, not what it says. ADR 010
  rules out a model server inside daimon, so the vectors would come from hoosh's `/v1/embeddings` where one is
  running, with word vectors when it is not. That is a proposal, not yet a decision. It waits for a sentence model
  that runs on agnos; none does. Share whatever comes of it with mneme, whose README names `/v1/knowledge/*`, which no
  route serves.
- [ ] A breaking `2.x` → `3.0.0` item: drop the non-standard `code` from a relayed tool error (bote's consumer audit). Kept
  in 2.5.6 because it is documented and a client may read it.
- [ ] Search inside PDFs and office files, which 2.5.5 finds by name alone.
- [ ] jnana integration — grounded knowledge queries backed by verified AGNOS science data
- [ ] gRPC transport option alongside HTTP
- [ ] WebSocket streaming for real-time agent events
- [ ] Agent migration between nodes

## Looked at and not worth it

- **An approximate index (HNSW) over the file vectors.** Comparing the question with all 262,144 files takes about 7
  ms with `iv_dp8` (2026-12-22, busy machine), is exact, and has nothing to rebuild.
- **A sentence model inside daimon.** ADR 010 says no model server, and a call that blocks the loop is against the
  rules.
- **More injection detectors as the main defence.** See the study under "Tool hints, and a label for outside text".
