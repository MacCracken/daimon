---
name: Daimon Documentation Health
description: Living state of doc currency in the daimon repo — fresh / stale / archived / open-question, refreshed as docs are touched
type: state
---

# Documentation Health — daimon

> **Last refresh**: 2026-12-24 (2.6.0: what AGNOS does now, the stricter request bodies, a new audit, the roadmap, and agnos's power-source filing archived). Before that, 2026-11-08 (2.5.6: word vectors in ADR-010, the API guide and quickstart, a new audit, the roadmap, and crab's filing archived). Before that, 2026-11-06 (2.5.5: search, consumers, the t-ron gate, ADR addenda, the audit addendum, thoth's filing archived). Before that, 2026-11-06 (2.5.4: the bote and kernel pin moves; tool definition pins and the file index, with ADR-009, ADR-010, an audit and their guides; both open issues' Status). Before that, 2026-11-04 (2.5.3: the bote and nein pin moves; api.md's builtin results). Before that, 2026-11-03 (2.5.0 – 2.5.2: the cyrius 6.7.x pin moves, the gates and the roadmap rewrite touched the rows dated 2026-11-03). Before that, 2026-11-02 (2.4.4: the cyrius 6.6.20 pin move). Before that, 2026-09-23 (after 2.4.3 — a full sweep, riding the next release: every guide read against the running binary, the README rewritten, the module map, ADR status lines, CLAUDE.md's sandhi row. Before that, 2.4.3 — the QEMU round.)
> **Refresh cadence**: when docs are touched, update the affected row. Full re-audit at each minor cut.
> **Scope**: this repo only (`daimon`) — root-level files plus the entire `docs/` tree.

This is a **ledger**, not a one-time audit. Rewrite-in-place as docs change. Pattern lifted from [agnosys/docs/doc-health.md](https://github.com/MacCracken/agnosys/blob/main/docs/doc-health.md) and [cyrius/docs/doc-health.md](https://github.com/MacCracken/cyrius/blob/main/docs/doc-health.md) — same buckets, daimon-shaped tiers.

Daimon is the AGNOS agent orchestrator — every consumer (hoosh, agnoshi, aethersafha, the agent fleet) depends on the HTTP API surface and the supervisor / scheduler / federation primitives. Stale endpoint docs propagate downstream, so doc currency carries weight: 42 markdown files today.

---

## At a glance — 2026-09-23 inventory

**42 markdown files**: 7 at the root (plus `LICENSE`) and 35 under `docs/` (counted at 2.6.0).

| Bucket | Count | What it means |
|---|---|---|
| ✅ **Fresh — checked against the code on 2026-09-23** | 27 | The root six (README, CHANGELOG, CLAUDE.md, CONTRIBUTING, SECURITY, BENCHMARKS); the overview, roadmap and this file; the three guides; the ten ADRs; the lifecycle, AGNOS, 2.5.4, 2.5.6 and 2.6.0 audits, which take addenda. The rows below say when each was last touched. |
| 🟡 **Stale — refresh in place** | 0 | None known after the sweep. See **Stale set** below. |
| 🔵 **Probably evergreen** | 1 (+ `LICENSE`) | `CODE_OF_CONDUCT.md`. No version-tied claims. Re-read yearly. |
| 📦 **Frozen by design** | 13 | The 2026-04-13 and 2026-04-27 audits, and the eleven filings in `development/issues/archive/`. |
| 📌 **Open filing** | 1 | selah's screen capture routes. It says what it waits for. |
| ❓ **Open strategic question** | 0 | None outstanding. See [Open questions](#open-strategic-questions). |

**Doc work shipped in 2.6.0 (2026-12-24):**
- ✅ ADR-007 — an addendum: what replaced each interim on AGNOS, and where it still differs from Linux. ADR-010 — the power
  source there, and how a question is compared with a file.
- ✅ `docs/audit/2026-12-24-agnos-adoption-and-parser-audit.md` — **new**: PS-1, PS-2, PS-5 and AG-16 fixed before shipping,
  PS-3 and PS-4 in what shipped before, VULN-007 looked at again. The AGNOS platform audit says which of its findings closed.
- ✅ `docs/guides/api.md` and `agent-ipc.md` — what a JSON string may hold; limits, pause, output, power and the rate limit on
  AGNOS; that local programs share one rate limit; an MCP server's error; where a callback's host ends.
- ✅ `docs/development/roadmap.md` — agnos's adoption, the vector pass and the body parser are done and gone from it; caller
  identity is 2.7.x; a list of what waits for agnos.
- ✅ `docs/development/issues/` — agnos's power-source filing resolved and moved to `archive/`; selah's stays open, dated.
- ✅ `README.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `SECURITY.md`, the overview, the quickstart, BENCHMARKS.md.

**Doc work shipped in 2.5.6 (2026-11-08):**
- ✅ ADR-010 — a second addendum: a table of word vectors, how a file stands out, why no model server.
- ✅ `docs/audit/2026-11-08-word-vectors-and-serving-audit.md` — **new**: SV-1, WV-1, WV-2 and SV-2 fixed before shipping; the residuals.
- ✅ `docs/guides/api.md` — search by meaning, status and progress, the answer deadline, the callback host list, each driven against the binary.
- ✅ `docs/development/issues/` — crab's filing resolved and moved to `archive/`, at the maintainer's word. What it did not ask for is on the roadmap.
- ✅ `README.md`, `CLAUDE.md`, the overview, the quickstart, the roadmap, BENCHMARKS.md, SECURITY.md.

**Doc work shipped in 2.5.5 (2026-11-06):**
- ✅ ADR-009 and ADR-010 — a 2.5.5 addendum each: a consumer accepts for itself, and a question in words.
- ✅ The 2026-11-06 audit — an addendum: C-1 – C-3, R-6 – R-8.
- ✅ `docs/guides/api.md` — consumers and **Search**, each answer driven against the binary.
- ✅ `docs/development/issues/` — thoth's filing resolved and moved to `archive/`. crab's stays open: it
  asks for ranking by meaning, which needs a local model, and its Status says so.
- ✅ `README.md`, `SECURITY.md`, `CLAUDE.md`, the overview, the quickstart, the roadmap, BENCHMARKS.md.

**Doc work shipped in 2.5.4 (2026-11-06):**
- ✅ `docs/adr/009-tool-definition-pins.md` — **new**: daimon pins each tool's first definition, a
  registration cannot move it, the bytes hashed, and how the store fails.
- ✅ `docs/adr/010-file-index.md` — **new**: off unless a root is named, a walk in slices on the loop,
  two generations, duplicates by a whole SHA-256, and why `index` and `meta` fail differently.
- ✅ `docs/audit/2026-11-06-tool-pins-and-file-index-audit.md` — **new**: TP-1, FX-1 – FX-4 (fixed before
  shipping), what was checked and found sound, residuals R-1 – R-5.
- ✅ `docs/guides/api.md` — **Tool definition pins** and **Files**, each answer driven against the binary.
- ✅ `docs/development/issues/` — both open filings' Status: thoth's items 1–3 and crab's M7 shipped;
  what is left of each is on the roadmap. Neither is archived, as each has an open item.
- ✅ `README.md`, `SECURITY.md`, `CLAUDE.md`, the overview, the quickstart, the roadmap, BENCHMARKS.md.

**Doc work for the next release (2026-09-23, unreleased — a full sweep after 2.4.3):**
- ✅ Method: every route in `src/router.cyr` driven against the 2.4.3 binary with curl, and every
  answer in the guides compared with what came back. Counts measured (`cyrius fuzz`, the builds,
  the lock). Read in full: the root docs but the CHANGELOG, the guides, the overview, the roadmap,
  this file and the eight ADRs. BENCHMARKS.md, the audits and the CHANGELOG were checked where they
  summarise the present (titles, status lines, summary tables, the newest entries), not re-read
  through their dated history.
- ✅ `README.md` — rewritten. It named five builtin MCP tools (there are 13), none of the resource
  and prompt routes, and 2.3.1's sizes, and listed federation and screen capture as features
  (neither has a route).
- ✅ `docs/guides/api.md` — the MCP section (builtins, manifest, resources and prompts), scheduler
  ids (samay's UUIDs), task listing (counts only), schedule decisions (`score`), health and metrics
  (every field), error bodies (404 / 405 / 429 without `code`, framing refusals without a body),
  the rate limit (a fixed window; one shared bucket on AGNOS), AGNOS's 5 connection slots, the edge
  list's numeric status.
- ✅ `docs/guides/quickstart.md` — the 6.6.6 pin (was 6.3.43), the real answers, 28 benchmarks (was
  27), sizes.
- ✅ `docs/architecture/overview.md` — the module map now lists the 29 included modules. It named
  `scheduler.cyr` / `cron.cyr` (gone since 2.0.0) and missed `syscalls.cyr`, `secmem.cyr` and
  `trace.cyr`. It had `json_escape_str` in the wrong file, a "sliding" rate window, "SSRF
  protection" for a scheme check, and 2026-07 dependency versions.
- ✅ ADRs — 002 marked superseded by 006. 001, 004, 006 and 007 say what later releases changed.
- ✅ `CLAUDE.md` — the sandhi, tls and async rows (daimon's own loop since 2.3.4; sandhi's MCP
  client is in use), the ADR-002 note, the ADR list.
- ✅ `CONTRIBUTING.md` — `cyrius deps` alone; the lock workflow; the `path` pins of samay and nein.
- ✅ `BENCHMARKS.md` — retitled and laid out (baseline, per-release sections, frozen port era); the
  mcp and api rows; 30 benchmarks, 143 smoke checks, 33 audit findings.
- ✅ Audits — the lifecycle audit names its 2.4.2 addendum and says agents start on AGNOS; the AGNOS
  audit gains 2.4.3 and corrects 2.4.1's check count (85 → 92).
- ✅ `docs/development/roadmap.md` — routes for the federation and screen-capture modules, unsequenced.
- ✅ This file — the inventory, the blocks newest first, the stale set, the tracker rows, the open
  questions.
- ✅ `CHANGELOG.md` — an `[Unreleased]` entry.

**Doc work shipped in 2.4.3 (2026-09-23):**
- ✅ `docs/adr/007-daimon-on-agnos.md` — addendum: the writer's pacing (512 bytes, 1 ms apart, never two
  pieces back to back), with the throttled-QEMU measurement (1 stall in 6 runs before, 0 in 9 after).
- ✅ `docs/audit/2026-09-23-agnos-platform-audit.md` — AG-14: the hold caught with QEMU's monitor, twice.
- ✅ `docs/guides/api.md`, `docs/architecture/overview.md`, `docs/development/roadmap.md`,
  `SECURITY.md`, `CLAUDE.md` — the pacing; the roadmap's status (ai-hwaccel 2.4.0, every suite in the
  aarch64 VM).
- ✅ `README.md`, `CONTRIBUTING.md`, `BENCHMARKS.md` — the aarch64 VM runs every suite and the smoke.
- ✅ `CHANGELOG.md` / `VERSION` / `src/config.cyr` — 2.4.3 (`scripts/version-bump.sh`).

**Doc work shipped in 2.4.2 (2026-09-23):**
- ✅ `docs/adr/008-agent-containment-cgroup.md` — **new**: a cgroup per agent where daimon's cgroup
  is its own. The agent moves itself in before exec, stops reach the whole cgroup, and what an agent
  left ends with it. It records the measured cost (0.25 ms a start) and the limit: not a boundary
  against an agent acting as daimon's user.
- ✅ `docs/adr/006-own-event-loop.md` — "Addendum — 2.4.2: when every slot is taken" (the oldest
  request still arriving gives way, `http_evicted`).
- ✅ `docs/audit/2026-09-22-agent-lifecycle-audit.md` — "2.4.2 addendum — the three residuals": what
  closed each, the four faults review found in containment before release, and what is left.
- ✅ `docs/guides/api.md` — slot eviction; `"contained"` in the start example; a Containment
  paragraph; `http_evicted`.
- ✅ `docs/architecture/overview.md` — containment in `agent.cyr`; `_srv_slot_for_new`.
- ✅ `docs/development/roadmap.md` — 2.3.x closed; status (2.4.2, ai-hwaccel 2.3.29, 1087 tests,
  the aarch64 VM).
- ✅ `README.md`, `docs/guides/quickstart.md`, `CONTRIBUTING.md` — `tests/aarch64/run.sh`, the
  containment checks, 1087 assertions.
- ✅ `SECURITY.md` — agent containment and connection slots in scope, with their known limits.
- ✅ `BENCHMARKS.md` — the 2.4.2 section; coverage rows.
- ✅ `CLAUDE.md` — "Commands (verified at 2.4.2)": the aarch64 VM and the containment checks; the
  agent-process rule (`_agent_spawn`, `_agent_signal_all`, exact-match markers); upkeep on the tick
  must not allocate; the ai-hwaccel row (2.3.29).
- ✅ `CHANGELOG.md` / `VERSION` / `src/config.cyr` — 2.4.2 (`scripts/version-bump.sh`).
- ✅ After CI's AGNOS guest test failed on 2.4.2: `docs/audit/2026-09-23-agnos-platform-audit.md` AG-15
  (and AG-13's 30 s corrected), the CHANGELOG's Fixed entry, CLAUDE.md's agnos conventions (the
  read bound, the console's cost), the roadmap's cyrius filings, ADR-007's 2.4.2 addendum, the API
  guide's note on forwarded calls; a second cyrius filing recorded under the upstream trackers.

**Doc work shipped in 2.4.1 (2026-09-23):**
- ✅ `docs/adr/007-daimon-on-agnos.md` — a 2.4.1 addendum: capacity (`max_agents` stays), the clock
  (`daimon_now_ms`), the guest test in CI, answers written 1 KB at a time, and detached calls on
  agnos. It corrects decision 2's "agnos has no fork for daimon's use", which was never checked and
  is wrong.
- ✅ `docs/audit/2026-09-23-agnos-platform-audit.md` — AG-11 to AG-14, "What 2.4.1 fixed", and the
  verification. AG-5 now names the detached calls' pipes.
- ✅ `docs/guides/api.md` — "On AGNOS": room (503), and answers written 1 KB at a time; the 503 row;
  detached calls on AGNOS.
- ✅ `docs/guides/agent-ipc.md` — the machine's 16 channels and the 503.
- ✅ `docs/architecture/overview.md` — `server_detach` on agnos; the clock and the paced writes.
- ✅ `docs/development/roadmap.md` — status (2.4.1, ai-hwaccel 2.3.27, the guest test in CI); twelve
  agnos filings and the cyrius one; daimon's own agnos items closed.
- ✅ `README.md`, `docs/guides/quickstart.md`, `CONTRIBUTING.md` — `tests/agnos/run.sh --release`;
  1050 assertions, 92 guest checks; `daimon_now_ms` and `daimon_write_all`.
- ✅ `SECURITY.md` — AGNOS scope: detached calls, and large answers to a local client.
- ✅ `BENCHMARKS.md` — the 2.4.1 section; coverage rows.
- ✅ `CLAUDE.md` — "Commands (verified at 2.4.1)": `run.sh --release` and the lock rebuild; the
  AGNOS conventions (`daimon_now_ms`, 1 KB writes, the kernel's room); the ai-hwaccel row (2.3.27).
- ✅ `CHANGELOG.md` / `VERSION` / `src/config.cyr` — 2.4.1 (`scripts/version-bump.sh`).

**Doc work shipped in 2.4.0 (2026-09-23):**
- ✅ `docs/adr/007-daimon-on-agnos.md` — **new**: the kernel's primitives behind daimon's seams, the
  polled loop, one wire format for channels, and the rule that an agnos gap is filed with agnos,
  with daimon's interim for each in one table.
- ✅ `docs/audit/2026-09-23-agnos-platform-audit.md` — **new**: AG-1 to AG-10. Each has its kernel
  citation, its measurement, its agnos filing, and daimon's interim.
- ✅ `docs/guides/api.md` — an "On AGNOS" section: start, limits, stop, capture, listener. The 501 row
  and the start line are corrected (no longer "501 on AGNOS until 2.4.x"). `limits_enforced` is in
  the start example.
- ✅ `docs/guides/agent-ipc.md` — an "On AGNOS" section: the fd, 64-byte records, the 4092-byte frame.
- ✅ `docs/architecture/overview.md` — the agnos arms. The data flow still drew 2.3.3's channel
  thread and hand-off; it is now the loop's.
- ✅ `docs/development/roadmap.md` — the status header; 2.4.0 shipped; what waits on each agnos
  filing and what daimon changes when it closes.
- ✅ `README.md`, `docs/guides/quickstart.md`, `CONTRIBUTING.md` — the agnos guest test; 1038.
- ✅ `SECURITY.md` — supported 2.4.x; AGNOS scope.
- ✅ `BENCHMARKS.md` — the 2.4.0 section (Linux A/B; no AGNOS performance claim); coverage rows.
- ✅ `CLAUDE.md` — "Commands (verified at 2.4.0)" with the guest test; the AGNOS conventions (never
  `sleep_ms`, the foreground slot, file gaps with agnos); the ai-hwaccel row (2.3.24, no `path`).
- ✅ `CHANGELOG.md` / `VERSION` / `src/config.cyr` — 2.4.0 (`scripts/version-bump.sh`).

**Doc work shipped in 2.3.4 (2026-09-22):**
- ✅ `docs/adr/006-own-event-loop.md` — **new**. Why daimon runs its own loop (one thread, one epoll
  set) instead of sandhi's serve loops and a channel thread; what stays sandhi's (framing, smuggling
  checks, senders); the rejected alternatives; the consequences, including the handlers that still
  block.
- ✅ `docs/adr/005-agent-channels.md` — status: §2 (the service thread) superseded by ADR-006.
- ✅ ADR-006, the API guide, the audit addendum, CLAUDE.md, overview — calls that wait on another
  server run in a child (`server_detach`); 504 after 60 s. The API guide's error table gains 502,
  which MCP forwarding has answered since 1.2.1 without a row.
- ✅ `docs/guides/agent-ipc.md` — reply 4 (`NACK_NO_TARGET`), replies given after routing, names
  (first wins), the bus byte limit, the HTTP message routes, the two new metrics.
- ✅ `docs/guides/api.md` — who may call (Host allowlist, foreign Origin), the event loop, stop
  semantics, the message and output routes, `--agent-env` / `--agent-output`, edge capabilities,
  metrics, errors.
- ✅ `docs/audit/2026-09-22-agent-lifecycle-audit.md` — the 2.3.4 addendum. VULN-012's remainder,
  VULN-014 and VULN-018 fixed with evidence; VULN-015 given an operator option; CVE-2007-6750
  (slowloris) cited for the loop's deadlines.
- ✅ `docs/architecture/overview.md` — the loop, the message layout, captured output; the route
  count (41 → 44, counted from `src/router.cyr`).
- ✅ `docs/development/roadmap.md` — 2.3.4 done and removed; what stays open is listed with the reason
  (handlers that block, `setsid` escaping the group stop, the 128-connection cap, aarch64
  `RLIMIT_AS` unverified on hardware).
- ✅ `README.md`, `docs/guides/quickstart.md` — 1033 assertions; the message and output routes; `help`.
- ✅ `BENCHMARKS.md` — the 2.3.4 section: the allocation-lock A/B, HTTP on the 200 and 429 paths, the
  poll-versus-epoll scan cost, the suite A/B. The ipc and coverage rows are updated.
- ✅ `SECURITY.md` — the IPC and browser-reach scope.
- ✅ `CONTRIBUTING.md` — the endpoint rules: Host / Origin coverage and not blocking the event loop.
  Its setup named cyrius 6.3.43 and `cyrius check` as "format + lint + test + build"; it is a syntax
  check (`cyrius help`). It now names the 6.6.6 pin and the real gate.
- ✅ `CLAUDE.md` — the event-loop conventions, the `thread` row, "Commands (verified at 2.3.4)".
- ✅ `CHANGELOG.md` / `VERSION` / `src/config.cyr` — 2.3.4 (`scripts/version-bump.sh`).

**Doc work shipped in 2.3.3 (2026-09-22):**
- ✅ `docs/guides/agent-ipc.md` — **new**: the wire protocol an agent speaks on fd 3. It covers the
  frame, the body, the replies, what closes a channel, where messages go, the metrics, sh and Python
  examples, and the limits with their constants.
- ✅ `docs/adr/005-agent-channels.md` — **new**. It records why a socketpair per agent, why a
  service thread, and the bounds. Its consequences include the allocation-lock cost, measured.
- ✅ `docs/audit/2026-09-22-agent-lifecycle-audit.md` — the 2.3.3 addendum:
  - the three parked socket-file defects, resolved by removal;
  - the new surface against D-Bus CVE-2014-3638 / -3639 and journald CVE-2018-16865;
  - the three defects found and fixed before release;
  - the thread-safety analysis;
  - VULN-018 (heap growth per message, open).
- ✅ `docs/audit/2026-04-13-security-audit.md` — VULN-006 marked superseded.
- ✅ `docs/guides/api.md` — agents talk back on fd 3; the metrics example was missing fields and is
  now the real output, with the three new counters.
- ✅ `docs/architecture/overview.md` — the ipc module map and the agent data flow. The "none over
  ~350 LOC" claim was already stale (agent.cyr ~800, api_mcp.cyr 472); it now names the largest.
- ✅ `README.md`, `docs/guides/quickstart.md` — 917 assertions, 27 + 2 benchmarks, the IPC guide
  linked. README's audit-event list named "IPC auth denials" from the removed socket code.
- ✅ `BENCHMARKS.md` — the 2.3.3 section: the broadcast A/B, the two channel benchmarks and the
  suite with the thread running. The ipc and coverage rows are updated.
- ✅ `SECURITY.md` — the IPC scope line describes the channel, not socket files.
- ✅ `CLAUDE.md` — the thread conventions (exit_group, what the service thread may touch, the fork
  child), the include rule for `src/agent.cyr`, and judging a suite by its exit status. The `thread`
  and `libro` rows are updated.
- ✅ `docs/development/roadmap.md` — 2.3.3 done. Message routes are next, then the channel
  follow-ups: the allocation lock, VULN-018 and delivery without HTTP traffic.
- ✅ `CHANGELOG.md` / `VERSION` / `src/config.cyr` — 2.3.3 (`scripts/version-bump.sh`).

**Doc work shipped in 2.3.2 (2026-09-22):**
- ✅ `docs/guides/api.md` — a **Request bodies** section: one JSON object, strings decoded, the
  refusals, and field types. The 2.3.1 known-issue note is removed, because the issue is fixed.
- ✅ `CONTRIBUTING.md` — a new **Adding an HTTP Endpoint** section: read bodies with
  `http_body_json` / `http_json_*`, never bayan's flat `json_parse`.
- ✅ `docs/audit/2026-09-22-agent-lifecycle-audit.md` — the 2.3.2 addendum: VULN-017, the
  flat-parser differential.
- ✅ `docs/architecture/overview.md` — `http.cyr`'s request-body readers.
- ✅ `README.md`, `docs/guides/quickstart.md` — 833 assertions, 24 + 2 benchmarks, 7 fuzz harnesses.
- ✅ `BENCHMARKS.md` — the 2.3.2 section (the new read against the flat baseline, and the
  2.3.1 / 2.3.2 A/B) and the coverage rows.
- ✅ `docs/development/roadmap.md` — 2.3.2 done, IPC next, and a P3 for edge ids sharing the agent
  counter.
- ✅ `CHANGELOG.md` / `VERSION` / `src/config.cyr` — 2.3.2 (`scripts/version-bump.sh`).

**Doc work shipped in 2.3.1 (2026-09-22):**
- ✅ `docs/guides/api.md` — the task start / complete routes, a node's work list, the new task JSON
  and stats fields, and a task's life through the API. Also a **known-issue** note: request strings
  keep their JSON escapes until 2.3.2.
- ✅ `docs/audit/2026-09-22-agent-lifecycle-audit.md` — addendum: VULN-016, any client can report
  any task's state.
- ✅ `docs/architecture/overview.md` — `sched.cyr`, and the route count 38 → 41 (counted from
  `src/router.cyr`).
- ✅ `README.md`, `docs/guides/quickstart.md` — counts: 797 assertions, 17 suites, 23 + 2 benchmarks.
  Both still called the binary **181 KB**, the v1.0.1 port-era figure; it is 3,223,048 bytes, of
  which 1,613,123 are unreachable code the 6.x toolchain NOPs in place (build output, 2.3.1).
- ✅ `BENCHMARKS.md` — the 2.3.1 benchmark and the 2.3.0 / 2.3.1 A/B; the scheduler, api and
  coverage rows.
- ✅ `docs/development/roadmap.md` — 2.3.1 done. 2.3.2 (request-string decoding) is next, then IPC,
  and VULN-016 sits under identity.
- ✅ `CHANGELOG.md` / `VERSION` / `src/config.cyr` — 2.3.1 (`scripts/version-bump.sh`).

**Doc work shipped in 2.3.0 (2026-09-22):**
- ✅ `docs/audit/2026-09-22-agent-lifecycle-audit.md` — new. VULN-011 (bound every interface),
  VULN-012 (cross-site requests / DNS rebinding), VULN-013 (descriptors leaked into agents),
  VULN-014 (a stop holds the server), VULN-015 (inherited environment). Each has observed evidence and
  CVE / CWE references.
- ✅ `docs/adr/004-agent-process-control.md` — new. The four decisions behind process control on an
  unauthenticated API: the executable is chosen by type and never by a request, loopback bind,
  browser-originated agent control refused, and a synchronous bounded stop. Rejected alternatives
  are recorded with their reasons.
- ✅ `docs/guides/api.md` — the lifecycle routes, `type` / `exit_code`, what runs and how the child
  is set up, the Origin rule, the bind address, and 403 / 405 / 409 / 500 / 501 in the error table.
- ✅ `docs/guides/quickstart.md` — a start / stop walk-through, the bind address, and counts
  (741 assertions, 22 + 2 benchmarks).
- ✅ `docs/architecture/overview.md` — agent.cyr and server.cyr entries, and CLI flags. The route
  count read "24 endpoints", which was already stale; it is now 38, counted from `src/router.cyr`.
- ✅ `README.md` — bind address, counts, and what the smoke script covers.
- ✅ `BENCHMARKS.md` — a 2.3.0 section: 3 lifecycle benchmarks and a back-to-back 2.2.3 / 2.3.0 A/B
  of the 19 existing ones. The correctness and coverage rows are updated.
- ✅ `SECURITY.md` — supported versions `2.2.x` → `2.3.x`.
- ✅ `docs/development/roadmap.md` — 2.3.x narrowed to task start/complete then IPC, with the
  lifecycle follow-ups. 2.4.x is unblocked; 2.5.x says what 2.2.2 and 2.3.0 closed and what is still
  open. Its two function names were wrong (`ipc_send`, `complete_task`); they are now
  `agent_ipc_send` and samay's `task_scheduler_complete_task`.
- ✅ `CHANGELOG.md` / `VERSION` / `src/config.cyr` — 2.3.0 (`scripts/version-bump.sh`).

**Doc work shipped in 2.2.3 (2026-09-22):**
- ✅ `README.md`, `docs/guides/quickstart.md` — test commands and counts were 1.3-era (`225 assertions`,
  one suite, 17 benchmarks); now `cyrius tests` / `cyrius fuzz` / `tests/smoke.sh`, 645 assertions in
  16 suites, 21 benchmarks, 6 fuzz harnesses.
- ✅ `CONTRIBUTING.md` — "add tests in `tests/daimon.tcyr`" steered new work back into the copied-code
  suite the 2.2.x arc removed; now: a per-module suite that includes the real `src/` file, and fuzz
  harnesses on `fuzz/rng.cyr` with portable exits.
- ✅ `BENCHMARKS.md` — current baseline replaced with numbers from the REAL code (the old one timed
  local copies); the frozen port-era comparison kept but corrected (its two "Cyrius wins" were
  measured on copies); the correctness table's "Complete" rows for the memory store and IPC — never
  true, both crashed on first call — and "firewall: Blocked" (integrated since 2.1.8) corrected.
- ✅ `docs/development/roadmap.md` — 2.2.x closed and removed; the gaps 2.2.3 found recorded under
  2.3.x (tasks never start; IPC items), 2.5.x (memory API, registration ownership) and a P3.
- ✅ `SECURITY.md` — supported versions rolled `1.3.x` → `2.2.x` (+ `< 2.2` unsupported); it had
  named 1.3.x as the supported line through the whole 2.x series.
- ✅ `CHANGELOG.md` / `VERSION` / `src/config.cyr` — 2.2.3 cut (`scripts/version-bump.sh`).

**Doc work shipped in 1.3.1 (2026-07-03):**
- ✅ `docs/development/roadmap.md` — **trimmed to open-work-only**: all completed (`[x]`) sections removed (they live in CHANGELOG), the met v1.0-criteria block dropped, and the overlapping "Blocked on Upstream Ports" / current-arc sections consolidated. Now holds just the VULN-007 security gate, the nein firewall-MCP blocker, and the v1.4.0+ backlog, under a lean status header.
- ✅ `README.md` — expanded: intro notes the libro audit trail; deps example lists sakshi/bote/libro/majra; benchmark count 16 → 17; added an "MCP audit tools" section and a "Documentation" link block. (Footprint line left as-is.)
- ✅ `SECURITY.md` — supported-versions table rolled `1.0.x` → `1.3.x` (+ `< 1.3` unsupported).
- ✅ `CHANGELOG.md` / `VERSION` — 1.3.1 cut (`## [1.3.1] - Unreleased` opened; VERSION 1.3.0 → 1.3.1).

**Doc work shipped in 1.3.0 (2026-07-03):**
- ✅ `CHANGELOG.md` — 1.3.0 entry: cyrius 6.2.11 → 6.3.43, sandhi 1.6.2 → 1.7.0, sakshi 2.3.0 → 2.4.3, sigil declared in `[deps].stdlib`; VERSION single-source-of-truth; doc refresh.
- ✅ `CLAUDE.md` — Cyrius pin 6.2.11 → 6.3.43; stdlib table refreshed (sandhi 1.7.0, sigil added, sakshi 2.4.3 row).
- ✅ `README.md`, `CONTRIBUTING.md`, `docs/architecture/overview.md`, `docs/guides/quickstart.md` — the v1.2.x stale-doc backlog drained: cyrius pin, `cyrius lib sync` + `cyrius deps` workflow, `lib/` gitignored, `[deps].stdlib` list (incl. sigil), 225-test count, sync+async HTTP correction.
- ✅ `BENCHMARKS.md` — re-baselined under cyrius 6.3.43 (current-baseline table added; frozen v1.0.1 port comparison preserved).
- ✅ `docs/guides/api.md` — verified current (24-endpoint reference carries no version-tied claims; no change needed).
- ✅ `VERSION` — 1.2.9 → 1.3.0.

**Post-1.2.2 housekeeping (2026-05-10):**
- ✅ Daimon-side blocker trackers migrated upstream per the "blockers live where they're fixed" rule. Two files removed from `daimon/docs/development/issues/`; replaced with upstream pointers in roadmap + CHANGELOG (severity tagged in both).
- ✅ Daimon roadmap current-arc items now carry explicit severity markers.

**Doc work shipped in 1.2.2:**
- ✅ `CHANGELOG.md` — 1.2.2 entry: sync `serve` threads sandhi opts with `idle_ms = 5000`; `serve_async` applies SO_RCVTIMEO per accepted cfd (closes VULN-async-slowloris); `serve_async` collapse stays deferred (max_conns upstream).
- ✅ `docs/development/roadmap.md` — idle_ms half marked shipped; collapse half kept open with upstream pointer.
- ✅ `docs/doc-health.md` — last-refresh date rolled.

**Doc work shipped in 1.2.1:**
- ✅ `CHANGELOG.md` — 1.2.1 entry for external MCP forwarding (sandhi_rpc_mcp_call dispatch, validate_callback_url enforced at register boundary, +13 test assertions, +1 360 bytes binary).
- ✅ `docs/development/roadmap.md` — 1.2.1 marked complete; rescoping note on the original `McpToolDescription.endpoint_url` plan (rescoped to use the existing external-wrapper struct + `mcp_find_external_url` accessor).
- ✅ `docs/doc-health.md` — last-refresh date rolled.

**Doc work shipped in 1.2.0:**
- ✅ `CHANGELOG.md` — 1.2.0 entry recording the cyrius 5.10.34 / sakshi 2.2.3 bump + CI/release rewrite + `/lib/` gitignored.
- ✅ `CLAUDE.md` — cyrius pin reference refreshed 5.7.12 → 5.10.34; sakshi line refreshed 2.0.0 → 2.2.3; sandhi note remains "in use".
- ✅ `docs/development/roadmap.md` — 1.1.5 items rescoped to 1.2.1 / 1.2.2; "Future (v1.2.0+)" renamed to "Future (v1.3.0+)".
- ✅ `docs/doc-health.md` — this file (initial scaffold; agnosys convention).

⚠ This ledger said "stale set: cleared" through the whole 2.x line while README quoted 1.3-era test
counts and BENCHMARKS.md called untested modules "Complete". A doc can only be as fresh as the check
that reads it: the rows below are what was last *recorded*, not a guarantee.

**Stale set:** none known after the 2026-09-23 sweep. Its block above lists the drift it found, and
how each doc was checked. The frozen audits, the archived filings and the ledger blocks were left
alone: they record what was true when they were written.

**2026-09-22**: `CLAUDE.md` was refreshed at the maintainer's request. Each change was checked
against `cyrius.cyml`, the source or the tool's own help:
- pins: cyrius 6.6.6, samay 1.1.3, bote 3.3.13, libro 2.10.3, majra 2.9.1, with bayan 1.5.6 and
  nein 1.7.0 added;
- the `bayan` row: request bodies are read with `http_body_json` / `http_json_*`, and
  `json_escape_str` lives in `src/error.cyr`;
- sandhi's serve entry points, and the `http_*` shims in `src/http.cyr`;
- "CalVer" became `MAJOR.MINOR.PATCH`;
- `cyrius check` (a syntax check only) is replaced by the real gate under **Commands**;
- the Rust tags are `0.5.0` / `0.6.0`;
- new sections: **Commands**, **Conventions that bite**, the version-naming rule, and two DO NOTs.

---

## Tier 1 — Root files

| File | Last touched | Status | Notes |
|---|---|---|---|
| `README.md` | 2026-12-24 | ✅ Fresh | 2.6.0: what AGNOS does; sizes, src size and counts, measured. 2.5.6: ranking by meaning. 2.5.3: sizes; src size; 153 smoke checks. 2.5.2: the gated nein tools; sizes; 151 smoke checks. 2.5.1: the 6.7.18 pin; sizes after dead-code removal; the retention gate. 2.5.0: the 6.7.9 pin; sizes. 2.4.4: AGNOS needs 1.57.7; the gaps agnos closed. 2.4.4: the 6.6.20 pin; no `path` pins; the sizes at 2.4.4. Sweep (unreleased, 2026-09-23): rewritten: what daimon does (13 MCP builtins, resources and prompts, containment, tracing), security, platforms, release assets, 2.4.3's sizes, the modules with no route. 2.4.3: the aarch64 VM runs every suite and the binary's smoke. 2.4.2: the aarch64 VM, containment and connection slots in the smoke line. 2.4.1: `run.sh --release` (CI), 92 guest checks, detached calls on AGNOS. 2.4.0: 1038 assertions; the agnos guest test; an "On AGNOS" paragraph. |
| `CHANGELOG.md` | 2026-12-24 | ✅ Fresh | 2.6.0 entry: AGNOS, the request bodies, the vector comparison, the pins. 2.5.6 entry: word vectors, nein 1.9.3, 2.8.x items, two defects a new smoke check found. 2.5.4 entry: tool definition pins, the file index, bote 3.8.15, agnos 1.57.17. 2.5.3 entry: bote 3.8.9 and nein 1.9.1, what each carries for daimon, two smoke checks. 2.5.2 entry: nein 1.9.0 gate migration, agnos argv and spawn reasons, the roadmap. 2.5.1 entry: the retention gate, the 6.7.18 pin move, bayan 1.11. 2.5.0 entry: the 6.7.9 pin move, one bote packaging, bote 3.4. 2.4.4 entry: the 6.6.20 pin move and what each pin carries; the sweep moved under it. Sweep (unreleased, 2026-09-23): an `[Unreleased]` entry for it. 2.4.3 entry: QEMU findings (every suite and a smoke on aarch64, the stall caught with the monitor, the version_sync crash), ai-hwaccel 2.4.0. Source of truth for shipped work. 2.4.2 entry: containment, slot eviction, the aarch64 VM, ai-hwaccel 2.3.29. 2.4.1 entry: detached calls, the clock and 1 KB writes on AGNOS, the 503, the guest test in CI, the lock verified, four filings. |
| `CLAUDE.md` | 2026-12-24 | ✅ Fresh | 2.6.0: every pin row; what a JSON string may hold; the agnos rules; commands verified at 2.6.0. 2.5.6: the nein pin; sandhi's senders and URL parser; search and its table; ask the client what a URL means; 22 suites; a spawn line's limit; commands verified at 2.5.6. 2.5.4: bote pin, nein's row, the data directory, the file index, `strstr`, rename on agnos; commands verified at 2.5.4. 2.5.3: bote and nein pins; commands verified at 2.5.3. 2.5.2: nein 1.9.0 gate contract and classes; bote and nein pins. 2.5.1: every pin row; the retention gate. 2.5.0: every pin row; bote as `[deps.bote-core]`; pin the fold versions. 2.4.4: lint's exit status and CYRIUS_DCE=0; agnos 1.57.7 needed, `sys_read_nb`, the wait status word. 2.4.4: every pin row; samay and nein without `path`; `_by_cstr`; the lock command after a pin move; the agnos read bound. Sweep (unreleased, 2026-09-23): the sandhi, tls and async rows; ADR-002 superseded; the ADR list. 2.4.3: 512-byte, 1 ms pacing on agnos; the monitor on a guest timeout; the aarch64 smoke; ai-hwaccel 2.4.0. Durable rules. 2.4.2: `_agent_spawn` / `_agent_signal_all`, exact-match markers, no allocation on the tick, the aarch64 VM, ai-hwaccel 2.3.29. 2.4.1: `daimon_now_ms`, 1 KB writes, the kernel's room, `run.sh --release`, the lock rebuild, ai-hwaccel 2.3.27. 2.4.0: never sleep_ms, the foreground slot, file gaps with agnos. |
| `CONTRIBUTING.md` | 2026-12-24 | ✅ Fresh | 2.6.0: the 6.7.24 pin; writing and waiting on agnos. 2.5.1: the 6.7.18 pin. 2.5.0: the 6.7.9 pin. 2.4.4: the 6.6.20 pin; delete the lock after a pin move; no `path` pins. Sweep (unreleased, 2026-09-23): `cyrius deps` alone; the lock workflow; the `path` pins; the writer's pacing. 2.4.3: the aarch64 VM runs every suite and the smoke. 2.4.2: `tests/aarch64/run.sh`; changes to starting and stopping agents are run contained. 2.4.1: `run.sh --release`; the clock and write shims. 2.4.0: the agnos guest test and testing agnos arms; the six endpoint rules; the 6.6.6 pin and the real gate. |
| `SECURITY.md` | 2026-12-24 | ✅ Fresh | 2.6.0: what a client on AGNOS can and cannot do; identity is 2.7.x. 2.5.4: what the API exposes by design, the two new stores. Sweep (unreleased, 2026-09-23): read, unchanged. 2.4.3: on agnos a local client that falls behind, not only one that stops, can stop the machine. Supported versions `2.4.x`. 2.4.2: agent containment and connection slots in scope, with their known limits. 2.4.1: detached calls and large answers in the AGNOS scope. 2.4.0: AGNOS scope and the platform audit. |
| `CODE_OF_CONDUCT.md` | (initial) | 🔵 Evergreen | Standard. |
| `BENCHMARKS.md` | 2026-12-24 | ✅ Fresh | 2.6.0: the A/B; how much is the instruction and how much the compiler. 2.5.6: the A/B; two vector rows; the index at 41,200 files with a real table. 2.5.4: the A/B; the index under load; five rows. 2.5.3: the A/B; 153 smoke checks. 2.5.2: the A/B; 151 smoke checks. 2.5.1: the cyrius 6.7.18 A/B (bayan 1.11). 2.5.0: the cyrius 6.7.9 A/B. 2.4.4: the cyrius 6.6.20 A/B. Sweep (unreleased, 2026-09-23): retitled; the layout said up front; the mcp and api rows; 30 benchmarks, 143 smoke checks, 33 audit findings. 2.4.3: coverage row (every suite and the smoke in the aarch64 VM). A section per release with its A/B; 2.4.2: the contained start's cost and the Linux A/B; 2.4.1 and 2.4.0: Linux A/B, no AGNOS performance claim. Frozen v1.0.1 port comparison kept. |
| `VERSION` | 2026-12-24 | ✅ Fresh | `2.6.0`, written with `src/config.cyr` by `scripts/version-bump.sh`; `tests/version_sync.tcyr` checks they agree. |
| `LICENSE` | (initial) | 🔵 Evergreen | GPL-3.0-only. |

---

## Tier 2 — Architecture (`docs/architecture/`)

| File | Last touched | Status | Notes |
|---|---|---|---|
| `overview.md` | 2026-12-24 | ✅ Fresh | 2.6.0: the AGNOS rows; the vector comparison; src size. 2.5.6: files_vectors; src size. 2.5.4: mcp_pin, files, api_files; src size. 2.5.3: src size. 2.5.2: the nein gate line; src size. 2.5.1: src size. 2.5.0: 83 lock entries; src size. 2.4.4: 84 lock entries and commit pins; `daimon_agnos_recv_bound` gone. Sweep (unreleased, 2026-09-23): the module map is the 29 included modules (it had `scheduler.cyr` / `cron.cyr`, and lacked `syscalls` / `secmem` / `trace`); `json_escape_str`'s file; the rate window; the scheme check; the dependency paragraph. 2.4.3: 512-byte pieces on agnos. 2.4.2: containment; `_srv_slot_for_new`. 2.4.1: `server_detach` on agnos, the clock, paced writes. 2.4.0: the agnos arms; the data flow no longer draws 2.3.3's channel thread. |

---

## Tier 3 — Project state (`docs/development/`)

| File | Last touched | Status | Notes |
|---|---|---|---|
| `roadmap.md` | 2026-12-24 | ✅ Fresh | 2.6.0: status; what shipped is gone; caller identity is 2.7.x; **Waiting for agnos**. 2.5.6: status; 2.8.x reduced to what is left; meaning replaced by a table on agnos and a sentence model. 2.5.4: the status line; what 2.6.x now waits on; the power source; R-3; ranked file search. 2.5.3: the status line. 2.5.2: rewritten: open work only; releases 2.6.x (identity) – 2.9.x and 3.0.0. 2.4.4: the agnos table is now adoption work (every filing closed). 2.4.4: the status line; both cyrius waits closed; a whole-answer write deadline (unsequenced); the 6.7.6 note's `path` bullet. Sweep (unreleased, 2026-09-23): routes for the federation and screen-capture modules, unsequenced; the rest checked. 2.4.3: ai-hwaccel 2.4.0; every suite in the aarch64 VM; the pacing in the agnos table. Open work only. 2.4.2: 2.3.x closed; 1087 tests; the aarch64 VM. 2.4.1: daimon's own agnos items closed; twelve agnos filings and one cyrius filing, and what daimon changes when each closes; 2.5.x. |

**Suggested at 1.2.x, not written:**
- `development/state.md` — agnosys convention for the live volatile state file (pin / build sizes / test count / consumer table / recent releases / slot ledger). The roadmap's status header and README's **Status** carry most of it today.
- `development/capability-map.md` — auto-generated per-module kernel-surface map. On Linux daimon's surface is userland (the HTTP API, agent channels, /proc, cgroups); on agnos, ADR-007's table and `src/syscalls.cyr` list the syscalls it uses. Nice-to-have, not P1.

**Tier — Engineering issues (upstream trackers)**

⚠ **Corrected 2.1.7.** This line read *"Daimon does not carry its own `docs/development/issues/` directory"* — false since 1.2.x. Daimon carries `docs/development/issues/` for filings it owns or co-owns, with resolved ones moved to `issues/archive/`. As of **2.6.0** there is **one open filing** (selah's screen capture routes) and **eleven archived**. (At 2.4.3: none open and eight archived; the 2.1.7 count named one open filing that was already in `archive/`). The table below tracks filings that live in an UPSTREAM repo's tracker.

| Tracker | Severity | Filed | Status | Notes |
|---|---|---|---|---|
| [cyrius § daimon-async-aarch64-sys-epoll-wait](https://github.com/MacCracken/cyrius/blob/main/docs/development/issues/2026-05-10-daimon-async-aarch64-sys-epoll-wait.md) | **P2** | 2026-05-10 | ✅ **RESOLVED upstream — verified 2.1.7** | `lib/async.cyr` no longer references `SYS_EPOLL_WAIT` at all; the aarch64 peer defines `SYS_EPOLL_PWAIT = 1022` (a private alias, since native 22 is taken by x86 `pipe`). Confirmed end-to-end: daimon's `--aarch64` cross-build succeeds and the binary serves under `qemu-aarch64`. CI's warn-on-detect allowlist for this symbol now matches nothing — kept for older pins. |
| agnos `2026-09-23-inbound-tcp-syn-dropped-by-isr-drain.md` | **High** (daimon's view) | 2026-11-03 | ✅ Resolved upstream (agnos 1.57.7) | Measured in 2.6.0: 100 of 100 connections from the host answered. Was: A SYN drained in interrupt context is dropped: servers accept 0–9 of 12. daimon's API is reachable only from the box. |
| agnos `2026-09-23-socket-ids-have-no-owner.md` | **High** | 2026-11-03 | ✅ Resolved upstream (agnos 1.57.7) | Measured in 2.6.0: refused. Was: Any process can read, write or close any TCP connection (audit AG-1). |
| agnos `2026-09-23-parent-cannot-end-stop-or-continue-a-child.md` | Medium | 2026-11-03 | ✅ Resolved upstream (agnos 1.57.7) | A stop ends the agent (2.4.4), and pause and resume work (2.6.0). Was: no default signal actions, so a stop only asked and pause and resume answered 501. |
| agnos `2026-09-23-no-per-process-resource-limits.md` | Medium | 2026-11-03 | ✅ Resolved upstream (agnos 1.57.7) | Agents run under their limits (2.6.0). Was: Agents run without limits (operator ruling), audited. |
| agnos `2026-09-23-tcp-server-cannot-be-loopback-only.md` | Medium | 2026-11-03 | ✅ Resolved upstream (agnos 1.57.7) | daimon listens on loopback only (2.4.4). No listen address; 127.0.0.1 TCP dropped; no peer address. |
| agnos `2026-09-23-child-inherits-every-fd-and-spawn-arms-leak.md` | Medium | 2026-11-03 | ✅ Resolved upstream (agnos 1.57.6) | Clean descriptors and captured output (2.6.0). Was: No close-on-exec; one redirect; CH_ENDOW armed after a failed spawn. Capture refused on agnos. |
| agnos `2026-09-23-sleep-ms-holds-the-cpu.md` | Low | 2026-11-03 | ✅ Resolved upstream (agnos 1.57.7) | `daimon_yield_ms` stays: it costs nothing. Was: daimon waits with `daimon_yield_ms`. |
| agnos `2026-09-23-sock-recv-never-reports-eof-after-peer-fin.md` | Low | 2026-11-03 | ✅ Resolved upstream (agnos 1.57.7) | Nothing to change in daimon. Was: CLOSE_WAIT reads as "nothing yet". |
| agnos `2026-09-23-spawn-path-args-cannot-contain-spaces.md` | Low | 2026-11-03 | ✅ Resolved upstream (agnos 1.57.6) | argv passed as it is (2.5.2). Was: 422 for a name with a space. |
| agnos `2026-09-23-sock-send-and-connect-hold-the-cpu.md` (2.4.1) | **High** (daimon's view) | 2026-11-03 | ✅ Resolved upstream (agnos 1.57.7) | One bounded write per answer (2.6.0). Was: A send over 2 KB to a local process stops the machine, and so can a receiver that falls behind; a connect holds the CPU up to ~8 s. daimon writes 512 bytes at a time, 1 ms apart (2.4.3; AG-14). |
| agnos `2026-09-23-tsc-calibration-refused-stops-the-us-clock.md` (2.4.1) | Medium | 2026-11-03 | ✅ Resolved upstream (agnos 1.57.6) | `daimon_now_ms` still reads the tick when the clock says no. Was: One calibration at boot, refused or wrong under a CPU quota. daimon falls back to the tick (AG-12). |
| agnos `2026-09-23-spawn-path-failure-gives-no-reason.md` (2.4.1) | Low | 2026-11-03 | ✅ Resolved upstream (agnos 1.57.6) | The reason is read (2.5.2). Was: A full process table and a bad executable both answer -1 (AG-11). |
| cyrius `2026-09-23-daimon-agnos-clock-stands-still-when-tsc-calibration-refused.md` (2.4.1) | Medium | 2026-11-02 | ✅ Resolved upstream (cyrius 6.6.7), pinned at 2.4.4 | `clock_now_ns` on agnos now falls back to `#40` when `#95` answers -1, the shape of `daimon_now_ms`, which stays. |
| cyrius `2026-09-23-daimon-agnos-socket-read-gives-up-after-a-second.md` (2.4.2) | Medium-high | 2026-11-02 | ✅ Resolved upstream (cyrius 6.6.7), pinned at 2.4.4 | The wait is timed by `#95` or the RTC; pauses count only with no clock. `daimon_agnos_recv_bound` removed at 2.4.4. |
| [sandhi § daimon-server-max-conns](https://github.com/MacCracken/sandhi/blob/main/docs/development/issues/archive/2026-05-10-daimon-server-max-conns.md) | **Low** | 2026-05-10 | ✅ **RESOLVED both sides — corrected 2.1.7** | ⛔ This row read "Open upstream / no daimon-side action", which was wrong on both halves. Sandhi shipped the epoll-cooperative `max_conns` enforcement in **`sandhi_server_run_async` at 1.4.9** (hardened 1.4.10) and ARCHIVED its filing; daimon collapsed `serve_async` onto that call at **1.2.6** (`src/server.cyr:224-244`). Nothing is open on either side. The `"reserved for 0.8.0+"` text still in `lib/sandhi.cyr` is a stale doc comment on the **sync** options struct (`sandhi_server_run_opts`), not the async path daimon used. Since 2.3.4 daimon runs its own loop (ADR-006) and calls neither. |

---

## Tier 4 — ADRs (`docs/adr/`)

| File | Last touched | Status | Notes |
|---|---|---|---|
| `001-rust-to-cyrius-port.md` | 2026-09-23 | ✅ Accepted | 0.7.0. Rust → Cyrius port rationale. Sweep (unreleased, 2026-09-23): a **Since then** list: the blocked features ship, the event loop, the `cyrius.cyml` pin, nine first-party deps, today's size. |
| `002-synchronous-http.md` | 2026-09-23 | 📦 Superseded | Superseded by ADR-006 (2.3.4), and marked so in the sweep: neither of its modes exists; `serve --async` runs the one loop. It had been amended by 1.1.0 (async) and overtaken by 1.1.4 (sandhi). |
| `003-security-audit-process.md` | 2026-04-13 | 📦 Frozen | Accepted (0.7.0). P(-1) + Work-Loop audit cadence. Verified by every release since; the rule holds. |
| `004-agent-process-control.md` | 2026-09-23 | ✅ Accepted, decision 4 superseded | 2.3.0. Process control on an unauthenticated API: executable by type, loopback bind, browser control refused, bounded stop. Sweep (unreleased, 2026-09-23): a **Since then** list: decision 3 extended and decision 4 superseded at 2.3.4 (ADR-006); agents start on AGNOS since 2.4.0. |
| `005-agent-channels.md` | 2026-09-22 | ✅ Accepted, §2 superseded | 2.3.3. A socketpair per agent on fd 3; §2 (the service thread) superseded by ADR-006 at 2.3.4. |
| `006-own-event-loop.md` | 2026-09-23 | ✅ Accepted | Sweep (unreleased, 2026-09-23): its status names ADR-002 as superseded too, and its "AGNOS keeps sandhi's loop" as superseded by ADR-007. 2.3.4. daimon's own epoll loop over sandhi's HTTP; the serving model since 2.3.4. 2.4.2 addendum: when every slot is taken. |
| `007-daimon-on-agnos.md` | 2026-12-24 | ✅ Accepted | 2.6.0 addendum: limits, signals, descriptors, output, the peer and whole answers. 2.5.2 addendum: argv and the spawn reason. 2.4.4 addendum: agnos 1.57.14 and the retired rows. 2.4.4 addendum: the read bound goes back to the stdlib. Sweep (unreleased, 2026-09-23): the status names the addenda; twelve filings since 2.4.1; 92 checks; the 1 KB pieces point to 2.4.3. 2.4.3 addendum: the writer's pacing (512 bytes, 1 ms, never back to back), measured under a throttled QEMU. 2.4.0. The agnos kernel's primitives behind daimon's seams; the polled loop; gaps filed with agnos. 2.4.1 addendum: capacity, the clock, CI, 1 KB writes, detached calls, and the corrected fork claim. 2.4.2 addendum: a detached call's read waits for the RTC (`daimon_agnos_recv_bound`). |
| `009-tool-definition-pins.md` | 2026-12-24 | ✅ Accepted | 2.6.0: caller identity is 2.7.x. 2.5.4. Each tool's first definition, across restarts; a registration cannot move a pin. |
| `010-file-index.md` | 2026-12-24 | ✅ Accepted | 2.6.0: the power source on AGNOS; `iv_dp8`. 2.5.6 addendum: word vectors, the table, how a file stands out. 2.5.4. Off with no `--index-root`; slices on the loop; two generations. |
| `008-agent-containment-cgroup.md` | 2026-09-23 | ✅ Accepted | 2.4.2. A cgroup per agent where daimon's cgroup is its own; uncontained, warned and audited elsewhere. |

**ADR posture**: low decision-velocity. Only architecturally significant calls earn an ADR — minor decisions ride CHANGELOG + design comments. 1.1.4 sandhi adoption was a candidate but rode the CHANGELOG entry; the migration audit at `docs/audit/2026-04-27-sandhi-migration.md` carries the deep rationale. An ADR that a later one overtakes says so in its **Status** line, and keeps its text.

---

## Tier 5 — Audit reports (`docs/audit/`)

Date-stamped, frozen by design. Each P(-1) hardening pass per CLAUDE.md cadence lands a new report — old reports stay verbatim as the historical record.

| File | Date | Status | Notes |
|---|---|---|---|
| `2026-04-13-security-audit.md` | 2026-04-13 | 📦 Frozen | 0.7.0 P(-1) security audit. 10 findings, 9 fixed at 0.7.0, VULN-007 gated. |
| `2026-04-27-sandhi-migration.md` | 2026-04-27 | 📦 Frozen | 1.1.4 sandhi adoption — VULN-001 strengthened, VULN-008 trade-off documented (sandhi's 30s SO_RCVTIMEO replaces no-timeout), 1.1.5 sandhi follow-ups (now 1.2.1 / 1.2.2). |
| `2026-09-22-agent-lifecycle-audit.md` | 2026-09-23 | ✅ Open (addenda per release) | VULN-011 – VULN-018. Sweep (unreleased, 2026-09-23): the title names the 2.4.2 addendum; the AGNOS verification limit notes 2.4.0. 2.4.2 addendum: the three residuals closed, four containment faults found in review and fixed, what is left. 2.3.4 addendum: VULN-012 remainder, VULN-014 and VULN-018 fixed; VULN-015 an operator option; VULN-016 waits for 2.5.x identity. |
| `2026-12-24-agnos-adoption-and-parser-audit.md` | 2026-12-24 | ✅ Open | 2.6.0. PS-1, PS-2, PS-5 and AG-16 fixed before shipping; PS-3 and PS-4 in what shipped before. The residuals are open. |
| `2026-11-08-word-vectors-and-serving-audit.md` | 2026-11-08 | ✅ Open | 2.5.6. SV-1 (the callback list against the client's parser), WV-1, WV-2, SV-2 fixed before shipping. The residuals are open. |
| `2026-11-06-tool-pins-and-file-index-audit.md` | 2026-11-06 | ✅ Open | 2.5.4. TP-1 and FX-1 – FX-4 fixed before shipping; residuals R-1 – R-5, of which R-1 and R-2 wait on caller identity (2.7.x). |
| `2026-09-23-agnos-platform-audit.md` | 2026-12-24 | ✅ Open | 2.6.0: AG-1, AG-3, AG-5, AG-8 and AG-14 closed, and AG-4's other half. 2.5.2: AG-10 and AG-11 fixed. 2.4.4: AG-2 and AG-4 fixed; the pipe read. 2.4.4: AG-15's interim removed; "What 2.4.4 changed". Sweep (unreleased, 2026-09-23): "What 2.4.3 changed" and its verification line; 2.4.1's guest checks corrected to 92 (it said 85). 2.4.3: AG-14 caught with QEMU's monitor (a receiver that falls behind). AG-1 – AG-15: the agnos kernel's (and, AG-12 and AG-15, cyrius's agnos code's) gaps as they reach daimon, each filed upstream, with daimon's interim. 2.4.2 fixed AG-15 in daimon. 2.4.1 fixed AG-12 and AG-13 in daimon, and mitigates AG-14. |

Next audit slot: the CLAUDE.md cadence sets the trigger (security-touching work, or a CVE pattern in daimon's surfaces: its event loop and sandhi's HTTP framing, bayan's JSON parser, the agent channels, /proc scrape paths, the bump allocator).

---

## Tier 6 — Guides (`docs/guides/`)

| File | Last touched | Status | Notes |
|---|---|---|---|
| `api.md` | 2026-12-24 | ✅ Fresh | 2.6.0: request bodies; AGNOS; the rate limit. 2.5.6: search by meaning, status and progress, the answer deadline, `--mcp-callback-host`, the relayed error. 2.5.4: Tool definition pins, Files. 2.5.3: builtin results as bote builds them (libro's were called bare JSON, untrue since bote 3.4.10; the libro_verify example); nein_validate's table and chain. 2.5.2: nein tool classes; agnos argv and 503 on a full process table. 2.5.1: libro_retention refused; duplicate keys at any depth, leading zeros. 2.4.4: on AGNOS the listener is loopback only and a stop ends the agent. Sweep (unreleased, 2026-09-23): checked route by route against the binary: the MCP section (builtins, manifest, resources and prompts), scheduler UUIDs and counts, every health and metrics field, error bodies, the fixed rate window and AGNOS's shared bucket, AGNOS's 5 slots, the edge list's numeric status. 2.4.3: answers on agnos 512 bytes at a time, 1 ms apart. 2.4.2: slot eviction, `contained`, Containment, `http_evicted`. 2.4.1: room and the 503, 1 KB answers, detached calls on AGNOS. 2.4.0: "On AGNOS" (start, limits, stop, capture, listener); limits_enforced. 2.3.4: who may call, the loop, stops, messages, output. |
| `quickstart.md` | 2026-12-24 | ✅ Fresh | 2.6.0: the 6.7.24 pin and the counts. 2.5.6: building and using a table. 2.5.4: keeping state and indexing files; sizes and counts. 2.5.3: size. 2.5.2: size. 2.5.1: the 6.7.18 pin and size. 2.5.0: the 6.7.9 pin and size. 2.4.4: the 6.6.20 pin and the binary's size. Sweep (unreleased, 2026-09-23): the 6.6.6 pin, `cyrius deps`, the real answers, 28 benchmarks, sizes. 2.4.2: 1087 assertions. 2.4.1: 1050 assertions; `run.sh --release`. 2.4.0: tests/agnos. |
| `agent-ipc.md` | 2026-12-24 | ✅ Fresh | 2.6.0: what a frame may hold. Sweep (unreleased, 2026-09-23): read, and its limits checked against `src/ipc.cyr`; unchanged. 2.3.3, new: the fd-3 wire protocol. 2.3.4: reply 4, names, the HTTP message routes. 2.4.0: the AGNOS channel. 2.4.1: the machine's 16 channels, the 503. |

---

## Open strategic questions

None outstanding. The three this section once listed are settled: external MCP forwarding shipped
in 1.2.1, the `idle_ms` tuning in 1.2.2 (the `serve_async` collapse in 1.2.6), and distributed
tracing in 1.3.3. jnana, gRPC, WebSocket and
agent migration are under the roadmap's **Beyond the arc**.

Reopen the strategic-questions bucket if:
- A new consumer (hoosh, agnoshi, aethersafha) drives a transport choice we haven't made.
- The federation / scheduler primitives need a multi-host coherence story (agent migration between nodes is unsequenced on the roadmap; if a consumer asks for it, that's a strategic question).
- A CVE class hits daimon's attack surface (its event loop and sandhi's HTTP framing, the agent channels, /proc and cgroup paths, outbound MCP calls and `web_fetch`, bump-allocator memory).

---

## Refresh discipline

When you touch a doc:
1. Update its row in this file (Last touched date + Status bucket if it changed).
2. If the doc shipped a substantive change (not just a typo), note the change in the relevant tier's narrative.
3. If a bucket count shifts, update the at-a-glance summary.

When a release ships:
1. Roll the "doc work shipped in X.Y.Z" block (newest first, below the inventory). A block written
   before the cut, such as "Doc work for the next release", takes the release's number.
2. Re-audit the **Stale** bucket: anything that should have been refreshed during the release cycle but wasn't carries forward as a 1.X.(Y+1) doc cleanup pass.
3. Renumber the "Last refresh" line at the top.
