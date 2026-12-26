# Daimon — Claude Code Instructions

## Project Identity

**Daimon** (Greek: δαίμων — guiding spirit) — AGNOS agent orchestrator

- **Type**: Service binary + library
- **Language**: Cyrius (ported from 9,724 LOC Rust)
- **Purpose**: AGNOS agent orchestrator — HTTP API, supervisor, IPC, scheduler, federation, edge fleet, memory, MCP dispatch (binds `127.0.0.1:8090` by default)
- **License**: GPL-3.0-only
- **Cyrius**: 6.7.24 (pinned in `cyrius.cyml`, which is authoritative for every pin below)
- **Version**: `MAJOR.MINOR.PATCH` in the `VERSION` file (not CalVer). `./scripts/version-bump.sh <v>` writes `VERSION` and `src/config.cyr`'s `DAIMON_VERSION` together; `tests/version_sync.tcyr` fails if they drift
- **Genesis repo**: [agnosticos](https://github.com/MacCracken/agnosticos)
- **Philosophy**: [AGNOS Philosophy & Intention](https://github.com/MacCracken/agnosticos/blob/main/docs/philosophy.md)
- **Standards**: [First-Party Standards](https://github.com/MacCracken/agnosticos/blob/main/docs/development/applications/first-party-standards.md)
- **Recipes**: [zugot](https://github.com/MacCracken/zugot) — takumi build recipes
- **Language ref**: [cyrius](https://github.com/MacCracken/cyrius) — compiler, stdlib, docs
- **Port reference**: [vidya](https://github.com/MacCracken/vidya) — first completed Rust→Cyrius port

## Cyrius Stdlib — Available Modules

The following stdlib modules are available via `cyrius.cyml` deps. Async is available, but daimon's
event loop is its own (ADR-006).

| Module | Purpose |
|--------|---------|
| `async` | Cooperative async runtime: epoll event loop, spawn, sleep, await_readable, timeout. **daimon does not use it**: since 2.3.4 it runs its own epoll loop (`server_loop`, ADR-006). It stays in `[deps].stdlib` because sandhi's async server, in sandhi's bundle, is built on it. |
| `thread` | Clone-based threads, mutex, MPSC channels. **daimon starts no thread** (2.3.4, ADR-006). 2.3.3 ran the agent channels on one, and from the moment it started every `alloc()` took the stdlib's heap lock (`alloc(64)` 10 → 53 ns); `tests/ipc.tcyr` checks `_threads_active` stays 0. Only `tests/agent.tcyr` includes it (its thread-count tests start one). |
| `net` | TCP sockets (connect, listen, accept, read, write) |
| `sandhi` | **In use since 1.1.4** (`lib/sandhi.cyr` is sandhi 1.14.10, from the cyrius 6.7.24 snapshot). Through 2.3.3 its serve loops ran daimon's HTTP. Since 2.3.4 daimon runs its own loop (`server_loop`, ADR-006), and sandhi provides the HTTP pieces:<br>• a request's completeness (`sandhi_server_body_offset`, `sandhi_server_content_length`);<br>• the three smuggling checks (`sandhi_server_request_has_cl_te_conflict`, `_has_dup_smuggling_header`, `_has_unsupported_te`);<br>• the refusal sender (`sandhi_server_send_status_a`). Every other answer daimon writes itself since 2.5.6, on every target, as the same bytes, through `daimon_write_all`: sandhi's sender had no bound on a whole answer;<br>• the URL parser (`sandhi_url_parse_a`), which is also what decides whether a callback's host is allowed (2.5.6);<br>• `sandhi_net_parse_ipv4` for `--listen`;<br>• the MCP client (`sandhi_rpc_mcp_call` / `_with_headers`, since 1.2.1), which forwards tool calls, `resources/read` and `prompts/get`.<br>daimon does not use sandhi's HTTP/2 or SSE modules. Their compile-time deps (`tls`, `mmap`, `dynlib`, `fdlopen`) are in `[deps].stdlib`, and `sigil` is an explicit `[deps.sigil]` git pin (see the `sigil` row below), because sandhi's bundle unconditionally references `TLS_EARLY_DATA_ACCEPTED` (0-RTT client-write path) and, since 6.3.43, `sha384_init_into` (defined in `sigil`, called by `tls_native_lowlevel`). DCE NOPs what is unreached. |
| `tls`, `mmap`, `dynlib`, `fdlopen` | Pulled in transitively by sandhi's bundle. daimon calls none of these itself. sandhi's client wraps an `https://` connection in `tls`, which an MCP server registered with an https:// callback, or a `web_fetch` of an https:// page, reaches. (`tls_native` is split into per-concern peers — `tls_native_conn/ctx/hs12/hs13/keysched/lowlevel` — all resolved transitively.) |
| `sigil` (3.14.9) | Crypto (sha256/sha384/hmac/ed25519/ML-DSA…). Provides the `sha384_init_into` that `tls_native_lowlevel` calls (0-RTT / handshake path) plus the symbols libro/bote consume. **Moved from `[deps].stdlib` to an explicit `[deps.sigil]` git pin at 1.4.2**: sigil 3.12.x ships a *modular* dist (`dist/sigil-mldsa.cyr`, `dist/sigil-sha.cyr`, …) which libro 2.8.x's `.deps` sidecar pulls, and that collided with the monolithic `dist/sigil.cyr` the stdlib snapshot vendored — 227 `duplicate fn (last definition wins)` warnings between two packagings of the *same* release. The explicit top-level pin at `modules=["dist/sigil.cyr"]` (self-contained umbrella) overrides the transitive modular selection so exactly one packaging is vendored. Mirrors bote/libro/majra, which all pin sigil explicitly. Since 2.4.4 the pinned sakshi, bayan and sigil are the versions the cyrius snapshot folds (6.7.24: sakshi 2.7.1, sigil 3.14.9, bayan 1.11.7), byte-identical, so `cyrius deps` keeps the snapshot's file and warns `refusing to overwrite stdlib leaf`: harmless while the two agree. **Pin the fold's version, not a newer tag**: `cyrius deps` keeps the snapshot's file either way, so a newer pin changes only the lock's commit line (measured at 2.5.0: sakshi pinned 2.5.10 still vendored 2.5.8). |
| `bayan` (1.11.7) | JSON parse/emit (+ base64, csv, u128). Also an explicit `[deps.bayan]` pin at `modules=["dist/bayan.cyr"]`, for the same one-packaging reason as `sigil` (see the `cyrius.cyml` comment). **daimon reads request bodies ONLY with `http_body_json` + `http_json_str` / `_int` / `_has` / `_text` (`src/http.cyr`)**, which use bayan's TYPED parser (`bayan_json_v_parse`) and look a member up with `bayan_json_v_obj_get_by_cstr` (a C-string key; `_by_str` takes a `Str`). The bare `bayan_json_v_obj_get` is deprecated since bayan 1.5.10 (2.4.4 moved daimon off it). Never the flat `json_parse` / `json_get`. Its own contract says values keep their JSON escapes undecoded, and its scan misreads nested objects, which is why daimon's `jget` was removed at 2.3.2 (CHANGELOG 2.3.2, audit VULN-017). **Since bayan 1.11.2 (daimon 2.6.0) the typed parser refuses a raw control byte or invalid UTF-8 inside a string**, daimon's own files included: a store that keeps a caller's bytes must escape them, and a line an older daimon wrote is read through `json_percent_raw` (`src/error.cyr`), as `src/mcp_pin.cyr` and `src/files.cyr` do. `json_escape_str` (output escaping, every control byte) lives in `src/error.cyr`. |
| `hashmap` | Hash map. `map_new()` = cstr keys; `map_new_str()` = `Str` struct keys; `map_u64_new()` = u64 inline keys (5.5.20). Pick at construction. |
| `process` | Fork, exec, waitpid |
| `fs` | File operations |
| `chrono` | Timestamps |

External (non-stdlib) deps used by daimon:

| Dep | Purpose |
|--------|--------|
| `sakshi` (2.7.1) | Structured logging/tracing — git-pinned via `[deps.sakshi]` in `cyrius.cyml`; resolved into `lib/sakshi.cyr` (gitignored) by `cyrius deps`. The 2.4.x line carries the daimon-class slot-array fix (`ts[2]` timespec → `i64[N]`; requires pin ≥ 6.2.1), arch-portable syscalls (x86_64 + aarch64), opt-in `sakshi_clock_recalibrate()`, and the agnos x86-TSC-calibration guard. Since 2.6.0 it no longer ends the program on an x86 processor without an invariant TSC, where daimon 2.5.6 stopped at its first log line. **2.4.4** adds 128-bit trace-id support (`sakshi_trace_set_128`/`_hi`/`_lo`) that daimon's tracing (`src/trace.cyr`) adopts for full W3C `traceparent` round-trip. The `msg_len`-required call surface is unchanged since 2.0.0. |
| `bote` (3.9.0) | MCP core service. daimon hosts **13 builtin MCP tools** (`src/mcp_builtin.cyr`): bote's five `libro_*` audit tools (1.3.0), bote's `web_fetch` / `web_search` (1.4.0) and nein's six firewall tools (2.1.8). Vendored as the full `dist/bote.cyr` bundle, which references libro and majra without bundling them, so both are declared before it in `cyrius.cyml`. **Since 2.5.0 it is declared as `[deps.bote-core]` with `modules = ["dist/bote.cyr"]`, vendored as `lib/bote-core_bote.cyr`**: nein pulls bote's core bundle (`bote-core`), and from bote 3.4 the two bundles cannot both be compiled (each declares `const BOTE_LOG_LINE_BYTES`; a duplicate `const` is an error where a duplicate `fn` only warned). A root `[deps.X]` naming its own `modules` replaces a transitive one's, as the `sigil` pin does, so exactly one packaging is vendored; the full bundle defines every symbol of the core one. ⚠ `modules = []` does NOT do this: it only stops the root block vendoring, and nein's selection resolves anyway (tried at 2.5.0). daimon calls the handlers directly rather than bote's `dispatcher_dispatch`, keeping its own MCP registry and response shape. An external registration can never take a builtin's name (2.2.3). |
| `libro` (2.15.0) | Hash-linked audit chain (chain / merkle / query / retention / proof) backing bote's libro tools. daimon owns one `chain_new()` chain in `src/audit.cyr` (genesis-seeded at `daimon_audit_init`); the `daimon_audit` / `daimon_audit_agent` helpers append daimon's own lifecycle + security events (agent spawn/stop/exit, agent-channel faults `ipc.frame.*`, Host / Origin refusals `http.host.reject` / `http.origin.reject`, rate-limit, MCP SSRF-reject, external MCP call) to it, and the libro_* MCP tools read the same chain. **`libro_retention` is gated shut** (2.5.1, `_mcp_libro_retention` in `src/mcp_builtin.cyr`): it archives entries off the chain, and on the unauthenticated API one call emptied it. It stays registered and answers nein's refusal, audited `libro.retention.deny`, until caller authentication (roadmap 2.7.x), as `nein_allow` / `nein_deny` do. Vendored `dist/libro.cyr`; pulls the `ct` / `keccak` / `random` / `slice` / `thread_local` / `sync` stdlib modules. |
| `majra` (2.13.1) | Event-sink dep of bote's bundle (`events_majra.cyr`). Present for compile-time resolution of the full bote bundle; daimon does not use it at runtime today. **Owns `ERR_IPC = 4`** — historically daimon renamed its own IPC error `ERR_IPC_FAULT` (1.3.0) to dodge this collision; at 1.4.2 every daimon error constant was namespaced `DAIMON_ERR_*` (now `DAIMON_ERR_IPC_FAULT`), so no daimon constant can collide with a vendored `ERR_*` and the rename satisfies cyrlint's `lint_error_enum_namespace` rule (6.4.51). |
| `samay` (1.5.2) | Task scheduler — the extraction of daimon's own `scheduler.cyr`/`cron.cyr`, which daimon 2.0.0 replaced with this library. Resolved from its tag with no `path` since daimon 2.4.4: the sibling checkout had moved to samay 1.5.x, built for cyrius 6.7.x, and a local build vendored it in place of the pin (it calls a bayan function bayan 1.5.6 lacked, so the build failed). samay has no scheduler-level "start": daimon's task start / complete live in `src/sched.cyr` (2.3.1). ⚠ `task_scheduler_complete_task` answers `Err(1)` both for an unknown id and for a refused transition, so look the task up first. |
| `nein` (1.9.4) | Firewall MCP tools (2.1.8, `dist/nein-mcp.cyr`). It is declared after `bote` and `sigil` in `cyrius.cyml` because its bundle leaves their symbols for the host to supply. Every tool but `nein_validate` is **gated shut** until caller authentication (roadmap 2.7.x; below). Resolved from its tag with no `path` since 2.4.4, like samay. Its manifest declares `bote-core` (bote's core profile); daimon's root `[deps.bote-core]` supplies bote's full bundle in its place (see `bote`). 1.9.4 pins the set daimon does (bote-core 3.9.0, patra 1.17.3), but for sigil, where it names 3.14.10 and daimon the version the snapshot folds. **The gate (`daimon_nein_gate`) answers `NEIN_GATE_PERMIT` to permit since nein 1.9.0; any other answer, `1` included, denies.** It classifies with `nein_tool_class(nein_tool_index(name))`: `NEIN_TOOL_OFFLINE` (`nein_validate`) runs; `NEIN_TOOL_READS_LIVE` (`nein_status` / `_list` / `_diff`, which run `nft` as root and return the ruleset) and `NEIN_TOOL_MUTATES` are refused and audited `nein.gate.deny` until caller authentication (2.5.2; flags `_nein_live_reads_enabled`, `_nein_admin_enabled`). `nein_mcp_set_gate` answers 1 when it refuses the gate, and daimon audits that. The smoke covers each class: a nein contract change failed nothing in 2.5.2's first build. Keep nein's pins in step with daimon's when either moves. |
| `t-ron` (2.2.6) | The gate on a consumer's accept (`_pin_gate`, `src/mcp_pin.cyr`, 2.5.5): `tron_check` with the consumer as agent, `mcp_accept.<tool>` as the action and the definition as parameters, then `injection_detector_check` on the description. Only `VK_ALLOW` passes, and with no `serve --tron-policy` nobody may accept. 2.2.5 renamed `tron_agent_policy_new` and `tron_policy_engine_new`, which collided with nein's in one global scope. **Before adding any bundle, compare its top-level names with `lib/`**: a duplicate `fn` of one arity only warns, and the last definition wins. Its own MCP tool `tron_policy` replaces the whole policy: daimon does not register it, and must not without a gate. |
| `ai-hwaccel` (2.5.7) | samay's hardware-acceleration dependency (samay's own `[deps.ai-hwaccel]`), declared here since 2.0.0 so the full `dist/samay.cyr` bundle resolves at compile time. daimon calls nothing in it directly. ⚠ **Not 2.6.0**: its private `_hex_digit` reads a digit, and patra's (through libro) writes one. The last definition wins for both, and the build only warns. Resolved from its tag with no `path` since daimon 2.4.0: with a `path`, the tag is inert and every build re-copies the sibling checkout, which leaked one mid-change into the lock at 2.3.4. |

**ADR-002 is superseded by ADR-006** (2.3.4). ADR-002 assumed Cyrius had no async runtime, but
`lib/async.cyr` provides one. daimon no longer serves with it or with sandhi's loops: it runs one
epoll loop of its own, polled on agnos (see **The event loop** below). For code outside daimon's
loop, `lib/async.cyr`'s functions are `async_new`, `async_spawn`, `async_run`, `async_sleep_ms`,
`async_read`, `async_await_readable` and `async_timeout`.

## Consumers

Every AGNOS agent, every consumer app, hoosh, agnoshi, aethersafha.

## Development Process

### P(-1): Scaffold Hardening (before any new features)

0. Read roadmap, CHANGELOG, and open issues — know what was intended before auditing what was built
1. Test + benchmark sweep of existing code
2. Cleanliness check — the gate under **Commands** below (vet, fmt, lint, three builds, `sh tests/test.sh`). ⚠ `cyrius check` is only a syntax check (`cyrius help`), not this gate
3. Get baseline benchmarks (`./scripts/bench-history.sh`)
4. Internal deep review — gaps, optimizations, security, logging/errors, docs
5. External security research — search for CVEs, 0-days, and vulnerability patterns relevant to daimon's attack surface (HTTP servers, Unix sockets, process supervisors, JSON parsers, file-based stores, bump allocators). Cross-reference against our code.
6. Security audit report — write findings to `docs/audit/{date}-security-audit.md` with severity, CVE references, affected code, and remediation steps. Roadmap any repair work found.
7. External research — domain completeness, missing capabilities, best practices, world-class accuracy
8. Cleanliness check — must be clean after review
9. Additional tests/benchmarks from findings
10. Post-review benchmarks — prove the wins
11. Documentation audit — ADRs, source citations, guides, examples (see Documentation Standards in first-party-standards.md)
12. Repeat if heavy

### Work Loop / Working Loop (continuous)

1. Work phase — new features, roadmap items, bug fixes
2. Cleanliness check (the gate under **Commands**)
3. Test + benchmark additions for new code
4. Run benchmarks (`./scripts/bench-history.sh`)
5. Internal review — performance, memory, security, throughput, correctness
6. External security research — if security-touching changes were made, search for relevant CVEs/0-days affecting the changed subsystems. Write findings to `docs/audit/` and roadmap any repair work.
7. Cleanliness check — must be clean after review
8. Deeper tests/benchmarks from review observations
9. Run benchmarks again — prove the wins
10. If review heavy → return to step 5
11. Documentation — update CHANGELOG, roadmap, docs, ADRs for design decisions, source citations for algorithms/formulas, update docs/sources.md, guides and examples for new API surface, verify recipe version in zugot
12. Version check — VERSION, cyrius.cyml, recipe (in zugot) all in sync
13. Return to step 1

### Task Sizing

- **Low/Medium effort**: Batch freely — multiple items per work loop cycle
- **Large effort**: Small bites only — break into sub-tasks, verify each before moving to the next. Never batch large items together
- **If unsure**: Treat it as large. Smaller bites are always safer than overcommitting

### Refactoring

- Refactor when the code tells you to — duplication, unclear boundaries, performance bottlenecks
- Never refactor speculatively. Wait for the third instance before extracting an abstraction
- Refactoring is part of the work loop, not a separate phase. If a review (step 5) reveals structural issues, refactor before moving to step 6
- Every refactor must pass the same cleanliness + benchmark gates as new code

### Key Principles

- Never skip benchmarks
- Own the domain — daimon IS the agent orchestration vocabulary
- Every type should have serde roundtrip tests (JSON via lib/bayan.cyr)
- All HTTP endpoints must validate input at the boundary
- Agent operations require explicit approval for sensitive actions
- Use `Result`/`Option` tagged unions for error handling
- Zero-crash in library code — no unguarded aborts
- Use accessor functions for struct fields
- **Fixed local arrays: use element-typed `var a: i64[N]` for slot arrays** (and `u8[N]` / `i32[N]` / `u32[N]` for sized byte/scalar buffers). Since cyrius 6.2.1, bare `var a[N]` is **N bytes in a function** (N i64 slots only at top level) — an address-taken `var a[N]` written via `store64(&a + i*8)` under-reserves and silently corrupts adjacent memory. This caused the 1.2.6 routing-404 bug; swept in 1.2.7. Before re-testing any "fixed" compiler footgun, **read the cyrius language CHANGELOG** — fixes there are often language changes, not silent codegen patches.
- Original Rust implementations are in git history at tags `0.5.0` / `0.6.0` (e.g. `git show 0.6.0:src/agent.rs`). The Cyrius port starts at `0.7.0`.

## Commands (verified at 2.6.0)

```sh
export CYRIUS_NO_WARN_SHADOW_LIB=1 CYRIUS_DCE=1   # what CI sets
cyrius build src/main.cyr build/daimon           # also: --agnos build/daimon-agnos, --aarch64 build/daimon-aarch64
cyrius test tests/<suite>.tcyr                   # one suite (22 suites, each includes its real src/ module)
sh tests/test.sh                                 # every suite + tests/smoke.sh (the linked binary over HTTP) + cyrius fuzz
cyrius vet src/main.cyr
cyrius fmt <file> --check                        # CI runs this on src/*.cyr tests/*.tcyr tests/*.bcyr tests/agnos/*.cyr fuzz/*
CYRIUS_DCE=0 cyrius lint <file>                  # CI fails on any `warn` and on a non-zero exit (see below)
./scripts/bench-history.sh                       # tests/daimon.bcyr; `cyrius bench tests/rag_ingest.bcyr` for the other two
./scripts/version-bump.sh <version>              # VERSION + src/config.cyr, only when the user names the version
sh tests/agnos/run.sh --release                  # AGNOS guest test on the released kernel, SHA-256 pinned (CI runs this)
sh tests/agnos/run.sh                            # ... on the sibling builds ../agnos/build/agnos, ../gnoboot/build/BOOTX64.EFI
rm -rf lib && cyrius deps                        # when cyrius.lock names files a clean checkout does not vendor (CI fails on it)
rm -rf lib cyrius.lock && cyrius deps            # after a pin move: since 6.6.20 the lock keeps the commit pins earlier resolves made
sh tests/aarch64/run.sh                          # every suite + the binary's smoke in an aarch64 VM, real kernel (CI runs this)
systemd-run --user --scope -q sh tests/containment.sh   # containment checks alone (smoke.sh runs them this way)
```

`cyrius fmt <file>` without `--check` rewrites the file in place. `cyrius check` is only a syntax check.
A suite prints its `N passed` line BEFORE it exits. Judge a run by its exit status and elapsed time,
not by a grepped summary (2.3.3: a suite printed 102/102 and then hung). aarch64 suites:
`cyrius build --aarch64 tests/<suite>.tcyr <out>` then `qemu-aarch64 <out>`. Under qemu, `agent.tcyr`
fails six checks that also fail on 2.3.2 there: QEMU applies no RLIMIT_AS, and qemu-user runs a
thread of its own.
`tests/agnos/run.sh` (2.4.0) builds `tests/agnos/*.cyr` and daimon for agnos, boots the PREBUILT
kernel (`AGNOS_KERNEL`, `GNOBOOT_EFI`; read, never written) under QEMU with its own image in
`build/agnos-guest/`, and reads `GUEST DONE` / `CLIENT DONE` from the serial log. `--release` (2.4.1)
downloads the agnos and gnoboot releases pinned in the script instead, into `build/agnos-release/`,
and refuses them unless their SHA-256 matches. Move a pin by changing the version and hash together.
A run that does not finish prints where the guest is, from QEMU's monitor (2.4.3;
`tests/agnos/monitor.py` says how to read it). The rare stalls under a slow QEMU were found that way, with a watchdog that
sampled the monitor once the serial log went quiet.
Do not run the agnos repo's own harnesses from daimon: they write into `../agnos/build`, and a
sibling checkout may be another session's work in progress.
`cyrius deps` (and every build, which runs it first) rewrites `cyrius.lock` from what `lib/` holds,
leftovers included. CI resolves with `--no-lock` and verifies the committed lock (2.4.1), so a lock
that names a file a clean checkout does not vendor fails there.

## Conventions that bite (read before writing code)

- **Read the contract before you use a stdlib function** (`lib/*.cyr` header comments; the cyrius
  docs and CHANGELOG). Cyrius is not C or Rust. When daimon breaks, assume daimon's usage first, not
  the stdlib or compiler. A grep miss proves nothing: read the source.
- **`Str` is a fat pointer `{data, len}`.** Its data is NUL-terminated only when the maker made it
  so: `str_builder_build`, `str_clone`, `str_from_buf`, `str_cstr`, `str_from_int`. `str_cat` does
  not. A string literal passed to a `: Str` parameter is converted; a `str_data(...)` expression is
  not. At every C-string boundary (paths, syscalls, `map_new()` cstr keys, argv, audit details) use
  `str_cstr` or `path_join`. 2.2.3's CI failure was `str_data(str_cat(...))` handed to `is_dir`.
- **Request bodies**: `http_body_json` + `http_json_*` only (see the `bayan` row). They are already
  decoded, owned copies.
- **Retention**: anything a struct keeps from a request must be owned (`str_clone`). sandhi reuses the
  request buffer, and this caused the 1.2.5 / 2.1.6 / 2.2.1 leaks.
- **Agent processes**: only through `_agent_spawn` (`src/agent.cyr`; `agent_spawn_with_limits` is it
  with no cgroup), which:
  - makes the child lead its own process group, and die with daimon (PDEATHSIG);
  - moves the child into the agent's own cgroup before exec, where daimon can make one (2.4.2,
    ADR-008; `agent_start` passes it, and `_agent_cg_confirm` reports whether it took, from
    `/proc/<pid>/cgroup`: `cgroup.procs` does not list a process that has exited);
  - closes inherited descriptors (`lib/net.cyr` sockets are not close-on-exec), except the channel
    on fd 3 and, with `--agent-output capture`, the output pipe on fds 1 and 2;
  - gives the child stdin from `/dev/null`;
  - resets SIGPIPE;
  - applies checked rlimits, and daimon's original descriptor limit;
  - reports exec failure synchronously.

  Signal an agent with `_agent_signal_all(h, sig)`: its group, and every process in its cgroup
  when it is contained. When its process is collected, `_agent_cg_release` ends what it left.
  In a test, find a marker process by its whole command line from `/proc` (`tests/containment.sh`
  `ct_pids`), never a substring or `pgrep -f`: those also match the shell that runs the test.

  The executable comes from the agent's TYPE (`agnos-agent-<type>-agent` in `/usr/lib/agnos/agents`,
  `/opt/agnos/agents` or `serve --agents-dir`), **never from a request**.
- **The HTTP API has no authentication** until roadmap 2.7.x:
  - it binds 127.0.0.1 (`serve --listen` widens it), and while it does, a request must name a
    loopback host (`http_host_allowed`, in `handle_request`);
  - state changes are POST / DELETE only (`route_method`), and one from another site's page is
    refused on every route (`http_origin_foreign`, in `handle_request`);
  - agent and task control, and every route under `/v1/files`, reads too, answer 403 to any request
    carrying `Origin` (`_route_refuse_browser`).

  Keep all of these for new routes. Anything a local process must not read waits for 2.7.x, or is off
  until an operator opens it: `serve --index-root` and `--index-content` (ADR-010), `serve --mcp-pin-accept`
  (ADR-009). A consumer's token (`daimon consumer`, 2.5.5) means something on the accept route and in a
  manifest, and nowhere else: it is not 2.7.x's identity. Its accept passes t-ron (`--tron-policy`).
- **What outlives a restart lives under `config_data_dir`** (`serve --data-dir`, default
  `/var/lib/agnos`; 2.5.4): `mcp/toolpins` and `files/`. Open it in `serve`, not `app_init`, which runs
  before the arguments are read. Say what a store's failure means in an answer (`pins.state`,
  `persisted`), and decide by what it holds: a security record is refused whole and left as evidence
  (`src/mcp_pin.cyr`), a derived file is rebuilt, and what a person gave costs one bad line at most
  (`src/files.cyr`). Absent and empty are different answers: reading an empty store as no store
  turned truncation into a reset of every pin (2.5.4's first test run).
- **The file index walks in slices and allocates nothing per file** (`files_tick`, ADR-010). Reserve at
  `files_open`, and keep `tests/files.tcyr`'s `alloc_used` checks true. Duplicates compare a whole
  SHA-256: crab offers to delete them.
- **Search says how it ranked** (`src/files_search.cyr`, `cost.method`): by words, and by meaning only when a table of
  word vectors is open (`serve --index-vectors`, `src/files_vectors.cyr`, 2.5.6, ADR-010). Do not ship a hash and call it
  an embedding, which is what the crab filing faults RAG for. Reading content is `--index-content`, an opt-in of its own,
  because it makes a word in a file an oracle. **Anything read from a table is checked before it is trusted, whatever
  its digest says**: a digest proves the file is the one written, not that it is well made.
- **Ask the client what a URL means** (`_mcp_callback_host_ok`, 2.5.6). The way past an allow-list is a checker and a client
  that read one URL differently (CVE-2025-68458, CVE-2026-25960). The first version of the check took the host after `@`;
  sandhi had no userinfo, and would have connected to `evil.test` for `http://evil.test:80@127.0.0.1/`. Since 1.14 it
  refuses that one, and ends a host at `#` too.
- **A check that runs before anyone is known must not allocate.** `alloc` never frees, so 64 KB per token
  check was a leak any caller could drive. Same for answering a refusal.
- **A file that is absent and a file that is bad are different answers.** TP-1 and C-2 were one bug, twice:
  0 for both, so a truncated store reset every pin and a symlinked consumers file would have lost everyone.
- **`strstr` answers an index or -1**, so `strstr(...) != 0` is true when nothing matched. A test
  built on it passed 16 checks vacuously at 2.5.4. Use `>= 0`, and make a helper in a test. An assert
  should be seen to fail once.
- **The event loop (2.3.4, ADR-006)**: daimon is ONE thread running `server_loop` (`src/server.cyr`)
  over one epoll set: the listener, connections being read, agent channels and output pipes
  (`src/ipc.cyr` registers those). Upkeep runs on its tick (`agents_tick`: reap, advance stops).
  On agnos the same loop is polled (2.4.0, ADR-007).
  - **Do not start a thread.** It arms the stdlib's heap lock for every allocation, for good.
  - A handler runs on the loop, so **a handler that blocks holds everything**: channels, other
    clients, stops. Never wait in place. Wait for a process by deferring the answer
    (`server_defer`, as `api_agent_stop` does). Run work that waits on another server in a child
    (`server_detach`, as the MCP forwards and `web_fetch` do; on agnos too since 2.4.1, over
    `fork`#96). The child's memory is a copy: anything the call must record (an audit entry) is
    done before detaching. The child answers through `http_send_response` on the fd it is given.
  - **Every deadline reads `daimon_now_ms`**, never `clock_now_ms` (2.4.1). On agnos, a refused TSC
    calibration stops `clock_now_ms` for the whole boot; `daimon_now_ms` falls back to the tick.
  - **Upkeep on the tick must not allocate.** `alloc` is a bump allocator with no free
    (`lib/alloc.cyr`), so an allocation on every tick grows daimon for as long as it runs.
    Measured at 2.4.2: `agents_tick` allocates nothing, idle or with a live agent (the gap between
    two `alloc(8)` across 1000 ticks). `agent_cgroups_tick` reads `cgroup.events` into a buffer it
    keeps, and bounds the one walk that allocates (`AGENT_CG_PRUNE_TRIES`; `tests/agent.tcyr`
    checks it).
  - End a program or suite with `sys_exit_group` / `syscall(SYS_EXIT_GROUP, …)`, the epilogue
    `lib/syscalls.cyr` prescribes (`sys_exit` ends only the calling thread).
  - The fork child (`_agent_child`) must not allocate: it runs only syscalls and stack buffers.
  - **Every answer goes through `daimon_write_all` with a deadline** (2.5.6). On Linux a socket's `SO_SNDTIMEO` restarts
    whenever a write makes progress, so it does not bound a client reading a trickle; and one large write on an AF_UNIX
    stream stays in the kernel for as long as its peer keeps taking bytes. So one write offers at most 64 KB.
- **Every unit that includes `src/agent.cyr` must include `src/ipc.cyr`.** An undefined function is
  only a *warning* when no call reaches it, and a build error when one does.
- **Two string literals join with `+`** (since cyrius 6.7.19; `"a" "b"` is a syntax error), and `cyrius fmt
  --check` does not compile: build or run the suite after every edit. `cyrius lint` compiles each
  file alone for the host since cyrius 6.6.11, and exits non-zero on a refusal: judge it by its exit
  status, and run it with `CYRIUS_DCE=0` (under `CYRIUS_DCE=1` cycc compacts each one-file compile
  and refuses it). An agnos-only file must compile for the host too: call an agnos syscall whose
  wrapper's arity differs by number (`tests/agnos/launcher.cyr`).
- **AGNOS is the primary target.** Arch- and kernel-specific calls go through the shims in
  `src/syscalls.cyr` (`daimon_reap_code`, `daimon_signal`, `daimon_yield_ms`, …) and the agnos arms
  in `src/agent.cyr`, `src/ipc.cyr` and `src/server.cyr` (2.4.0, ADR-007): `spawn_path`#43, `kill`#16,
  `waitpid`#4, `chan_op`#97, `proclist`#99. For agnos syscalls read `agnos/kernel/core/syscall.cyr`,
  not the cyrius peer `lib/syscalls_x86_64_agnos.cyr`, which mirrors an older kernel.
  - **daimon needs agnos 1.57.7 or later**: its listener is loopback only (2.4.4), and since 2.6.0 an
    agent does not start without its limits (`spawn_limits`#107). The guest test runs 1.58.2 in CI. A call
    newer than 1.57.7 needs an answer for a kernel without it, as `sock_send_dl`#109 and `power_source`#114
    have: run the guest test on 1.57.17 too when an agnos arm changes (`AGNOS_KERNEL`). There one check fails, and
    only one: the power source, which reads `unknown`.
  - **What #43 takes is armed for the next spawn**: the channel (`CH_ENDOW`), the redirects
    (`exec_redirect`#62) and the limits. Arm the limits last, and leave a start that failed through
    `_agent_start_undo_agnos`, or the next agent gets them.
  - **`proclist`#99 fills what the buffer holds and does not say that it missed some.** Ask for more records
    than the kernel has slots (48 since agnos 1.58.0).
  - **Read a pipe with `daimon_pipe_read`** (`sys_read_nb`: a4 = 1, answers -2 for "nothing yet"). `sys_read` passes
    a4 = 0, which since agnos 1.57.8 waits on an empty pipe or channel endpoint: on the loop that
    held every client (2.4.4). A channel record is `sys_chan_recv`, which never waits.
  - **`waitpid`#4 answers a status word since agnos 1.57.7**: decode it with `WIFSIGNALED` /
    `WTERMSIG` / `WEXITSTATUS`, as `daimon_reap_code` does (a SIGKILLed agent is 265, reported
    137).
  - **Never `sleep_ms` / `sys_nanosleep` on agnos**: both are `sleep_ms`#41, which through agnos
    1.57.6 disabled preemption for the whole sleep, so the agents daimon waits for did not run. Wait
    with `daimon_yield_ms` (`pause`#14 until the deadline).
  - **A `rename#31` onto an existing file needs agnos 1.57.17.** Before that ext2 refuses it, so
    `file_write_atomic` works once and fails from the second write. A store then says `unavailable`.
    Do not work around it with an unlink: that gives up crash atomicity.
  - **Write with `daimon_write_all`**, which bounds a whole answer (`sock_send_dl`#109, agnos 1.57.13) and finishes a
    short write: a pipe there is a 4080-byte ring. `http_send_response` already does. Through 2.5.6 it wrote 512
    bytes at a time, because `sock_send`#48 held the CPU while it waited; it does not since agnos 1.57.7.
  - **A blocking socket read waits 30 s, timed by a clock** (cyrius 6.6.7). It is the stdlib's
    `_agnos_sock_recv_block`: `uptime_us`#95, else the RTC, and a count of 6000 pauses only when no
    clock reads, because a pause yields whenever anything else is ready (1.08 s in the guest). A
    timeout answers -11, not 0. 2.4.2 to 2.4.3 lifted the pause count at `serve`'s start
    (`daimon_agnos_recv_bound`); 2.4.4 removed it (agnos audit AG-15).
  - **A spawn line is at most 127 bytes** (`SPAWN_LINE_MAX`, the line form of #43; past it, -6). Use `sys_spawn_argv`,
    which holds 1024 and 16 arguments, for anything longer.
  - **The guest's console costs about 65 ms a line.** A guest program prints a bounded excerpt,
    never a whole answer.
  - **Room is the kernel's**: 48 process slots (16 before agnos 1.58.0) and 16 channels for the machine, 32 fds per
    process, 8 TCP slots for every end of every connection (one inside the machine takes two).
  - **Only signals 9, 18 and 19 act there.** Any other is a pending bit the agent may read. `KILL_TREE`
    (`daimon_signal_tree`) reaches descendants, but not a process whose own parent has gone. Its -2 is
    no failure: a stop that passed over a program someone waits for with `execwait`#37 and stopped the
    rest (`_daimon_tree_result`, 2.6.0).
  - **The `/bin/agnsh` slot is a foreground `execwait` child** (kybernet runs it to completion):
    something tested there does not behave as daimon in service would. `tests/agnos/` puts a launcher
    in that slot and runs everything under test as background processes.
  - **A gap in agnos is filed with agnos, not designed around as permanent**: a dated issue in the
    agnos repo's `docs/development/issues/`, in its format (cited lines, measurements, the ask, what
    daimon does meanwhile). daimon's interim is explicit, documented and audited (ADR-007's table).

## DO NOT

- **NEVER bump VERSION without the user's express permission.** Not as part of a
  feature, a fix, a lint repair, a doc update, or "the work loop" — never on your
  own initiative. The user owns versioning and release scheduling. If a change
  seems to warrant a version bump, *ask first*. (Work-loop step 12 below means
  keep VERSION/cyrius.cyml/recipe *consistent with each other*, NOT "bump VERSION
  yourself.")
  **When the user NAMES the version for the work** ("do 2.3.0 next", "cut it as
  2.2.3"), **that IS the permission**. Run `./scripts/version-bump.sh <version>`
  at once and do the release's work; do not ask again.
- **Do not commit or push** — the user handles all git operations
- **NEVER use `gh` CLI** — use `curl` to GitHub API only
- Do not add unnecessary dependencies
- Do not break backward compatibility without a major version bump
- Do not skip benchmarks before claiming performance improvements
- Do not blame the Cyrius stdlib, compiler or kernel for a defect in daimon's usage. Read the
  contract first; report what failed, with its output, not a guessed cause
- Do not raise, or work on, other projects (agnos, agnoshi, cyrius, …) unless they block daimon work

## Documentation Structure

```
Root files (required):
  README.md, CHANGELOG.md, CLAUDE.md, CONTRIBUTING.md, SECURITY.md, CODE_OF_CONDUCT.md, LICENSE

docs/ (required):
  architecture/overview.md — module map, data flow, consumers
  development/roadmap.md — completed, backlog, future, v1.0 criteria

docs/ (when earned):
  adr/ — architectural decision records, 001–010 (each one's Status line says what superseded it)
  audit/ — security audit reports (ADR-003; required after security-touching work)
  guides/ — usage guides, integration patterns
  examples/ — worked examples
  standards/ — external spec conformance
  compliance/ — regulatory, audit, security compliance
  sources.md — source citations for algorithms/formulas (required for science/math crates)

docs/doc-health.md — the doc-currency ledger; update its rows when docs change.
docs/development/roadmap.md — OPEN work only; shipped work goes in CHANGELOG.md.
```

## CHANGELOG Format

Follow [Keep a Changelog](https://keepachangelog.com/). Performance claims MUST include benchmark numbers. Breaking changes get a **Breaking** section with migration guide.
