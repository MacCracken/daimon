# Security Audit — 2026-09-23: daimon on AGNOS (2.4.0)

**Scope**: daimon 2.4.0 running on the agnos kernel 1.57.5. That means its agent lifecycle
(`spawn_path`, `kill`, `waitpid`), its agent channels (`chan_op`), its HTTP API on its own polled loop,
and what the agnos kernel does and does not provide underneath.
**Method**:
- Every kernel claim was read in the agnos source (`kernel/core/syscall.cyr`, `net_tcp.cyr`,
  `net.cyr`, `proc.cyr`, `vfs.cyr`, `arch/x86_64/pic.cyr`).
- Every behavioural claim was measured under QEMU: daimon's guest test (`tests/agnos/run.sh`) and a
  minimal socket server in the guest.
- The agnos-side gaps are filed in the agnos repo, `docs/development/issues/2026-09-23-*.md`
  (ADR-007).

Findings are numbered AG-1 onward. Severity is for daimon on agnos; each finding gives daimon's interim.

---

### AG-1: Any process can read, write or close any TCP connection (HIGH) — fixed in agnos 1.57.7; measured in 2.6.0

`sock_send`#48, `sock_recv`#49 and `sock_close`#50 take a connection id (0–7, one table per machine)
and check only its range. Nothing records who owns a connection. An agent daimon starts on agnos can
therefore:
- read requests arriving at daimon's API (`#49` drains the ring before daimon sees it);
- inject answers (`#48`);
- close daimon's listener (`#50` on the LISTEN slot, which also reaps its pending connections).

**CWE**: [CWE-284](https://cwe.mitre.org/data/definitions/284.html), Improper Access Control.
**Filed**: `2026-09-23-socket-ids-have-no-owner.md` (the ask: an owner and epoch per connection,
checked on every call, as `chan_auth` does for channels).
**daimon**: documented exposure. Until agnos fixes it, anything an agent can do on the box includes
interfering with daimon's API.

### AG-2: The API cannot be loopback-only on agnos (MEDIUM) — fixed in agnos 1.57.7 and cyrius 6.6.7; loopback only since daimon 2.4.4

`sock_listen`#56 takes a port and no address, so daimon's default 127.0.0.1 binding (VULN-011) cannot
hold there. The listener serves the NIC's address. TCP to 127.0.0.1 is also dropped
(`net_handle_tcp`'s `dst_ip != net_ip` check). Measured: 17/17 checks against the guest's own
address, and every request failing against 127.0.0.1.
**Filed**: `2026-09-23-tcp-server-cannot-be-loopback-only.md`.
**daimon**: `serve` warns and audits `http.listen.not_loopback`. The Host check (VULN-012) still refuses
requests that do not name a loopback host, which stops browsers and DNS rebinding. It does not stop a
network client that sends `Host: 127.0.0.1`. Today inbound SYNs are dropped (AG-8), so the API is not
reachable from the network at all. That changes when AG-8 is fixed.

### AG-3: Agents run without memory or CPU limits (MEDIUM) — fixed in agnos 1.57.7; agents run under them since daimon 2.6.0

There is no rlimit equivalent on agnos: `grep -ci rlimit` over the kernel finds 0. VULN-010's
guarantee (a start whose limits fail is refused) cannot hold there.
**Filed**: `2026-09-23-no-per-process-resource-limits.md`.
**daimon**: by the operator's ruling (2026-09-23), agents start without limits on agnos. Every start
is audited `agent.limits.unenforced`, and the agent's JSON says `"limits_enforced":false`.

### AG-4: A stop can only ask (MEDIUM) — fixed in agnos 1.57.7: the stop's SIGKILL ends the agent since daimon 2.4.4

`kill`#16 sets a pending bit. No signal has a default action, so SIGKILL does not end a process that
does not read its signalfd. A hung or hostile agent keeps running after its stop, and keeps its slot
of the 16-entry process table.
**Filed**: `2026-09-23-parent-cannot-end-stop-or-continue-a-child.md`.
**daimon**: the stop sends SIGTERM, waits the grace period, sends SIGKILL (a no-op there), gives up and
audits `agent.stop.pending`. The agent stays *Stopping*, and a later reap collects it if it ever
exits. Pause and resume answer 501.

### AG-5: Every agent inherits every descriptor daimon holds (MEDIUM) — fixed in agnos 1.57.7; clean descriptors and capture since daimon 2.6.0

`spawn_path` copies the parent's whole fd table into the child, and there is no close-on-exec. This is
VULN-013's class. Channel fds are safe, because an inherited channel is inert by construction
(`chan_auth`). Files and pipes are not.
**Filed**: `2026-09-23-child-inherits-every-fd-and-spawn-arms-leak.md`.
**daimon**:
- `serve --agent-output capture` is refused on agnos. Capture would put every agent's output pipe in
  every later agent, which could then read or forge another agent's output.
- Without capture, the kernel fds daimon holds at a spawn are its console (0–2), its channel ends and,
  since 2.4.1, the read end of the pipe of each detached call under way (AG-13).
  Its listener and connections are the cyrius peer's user-space handles, not kernel descriptors, and
  every file it opens is opened and closed within one call (`src/` checked: no file descriptor is kept
  across calls).

### AG-6: A failed `spawn_path` leaves the channel endowment armed (LOW) — fixed in agnos 1.57.6; daimon closes the channel

`CH_ENDOW` is a per-CPU one-shot that `#43`'s failure path does not clear. Left armed, it would place
daimon's endpoint into whatever that CPU spawns next.
**daimon**: on a failed spawn it closes both ends of the channel. `chan_place_into_child` then refuses
the closed endpoint.

### AG-7: `sleep_ms` holds the CPU (LOW, availability) — fixed in agnos 1.57.7; daimon yields

`sleep_ms`#41 disables preemption for the whole sleep. Measured in the guest: waiting with it, the
agents a stop was waiting for did not run until the stop gave up.
**daimon**: every wait of its own is `daimon_yield_ms` (`pause`#14 until the deadline).

### AG-8: Inbound connections are mostly never accepted (HIGH, availability) — fixed in agnos 1.57.7; measured in 2.6.0

The passive open refuses a SYN in interrupt context (`net_tcp.cyr:768`), and the RX ring is drained in
interrupt context by the timer tick and the NIC MSI. Measured:
- a minimal server that waits between polls: 0/12 connections accepted;
- a busy-polling one: 2/12;
- a busy-polling one with MSI-X off: 9/12;
- daimon: 8/20.

**Filed**: `2026-09-23-inbound-tcp-syn-dropped-by-isr-drain.md`.
**daimon**: nothing to do in ring 3. Its own loop polls, and yields between passes so its agents can
run. Clients on the same box reach it through the loopback queue.

### AG-9: The receive path never reports EOF after the peer's FIN (LOW) — fixed in agnos 1.57.7

**Filed**: `2026-09-23-sock-recv-never-reports-eof-after-peer-fin.md`.
**daimon**: its server does not depend on EOF. It reads a request to its own framing and closes after
answering.

### AG-10: An agent's command line cannot carry a space (LOW) — fixed in agnos 1.57.6; argv passed as it is since daimon 2.5.2

**Filed**: `2026-09-23-spawn-path-args-cannot-contain-spaces.md`.
**daimon**: an agent whose name has a space, or whose command line is over 127 bytes, is refused (422)
rather than started with a split name.

### AG-11: A failed `spawn_path` gives no reason (LOW, observability) — fixed in agnos 1.57.6; read since daimon 2.5.2

`#43` answers -1 for every failure, from a missing executable to a full process table. `proclist`#99
cannot tell them apart either: agnos has no zombie state, so an exited, unreaped process holds its
slot without being listed.
**Filed**: `2026-09-23-spawn-path-failure-gives-no-reason.md`.
**daimon**: a failed spawn answers 500, "its process table is full, or it cannot load the
executable", and is audited `agent.spawn.fail`. A full *channel* table is distinct (`-CH_E_FULL`):
daimon answers it with 503 and leaves the agent as it was. Measured: 12 agents run at once in the
guest, where 4 of the 16 process slots are already taken.

### AG-12: A refused TSC calibration stopped daimon's clock (MEDIUM, availability) — fixed in daimon; agnos and cyrius filings (2.4.1)

cyrius's `clock_now_ms` on agnos reads `uptime_us`#95. The kernel calibrates that once at boot, and
refuses a result outside 100–10000 cycles per µs. After a refusal, #95 answers -1 for the whole boot
and `clock_now_ms` returns 0 forever. Through 2.4.0 every deadline in daimon read `clock_now_ms`, so
none would ever pass:
- a connection's read deadline, so a silent client would hold its slot, and 5 of them the whole
  server;
- deferred answers;
- a stop's SIGKILL escalation;
- `daimon_yield_ms`, which would spin forever.

Measured: a guest booted with QEMU held to 25% of a CPU logged `tsc: calibration REFUSED`, and hung
in its first 10 ms wait.
**Filed**: agnos `2026-09-23-tsc-calibration-refused-stops-the-us-clock.md`; cyrius
`2026-09-23-daimon-agnos-clock-stands-still-when-tsc-calibration-refused.md`.
**daimon**: `daimon_now_ms` (`src/syscalls.cyr`) reads #95, and after a -1 reads `uptime_ms`#40, the
100 Hz tick. Every deadline in daimon goes through it. Measured: with the calibration refused, the
guest test passes. The vendored libraries' own reads of `clock_now_ms` are not covered, but daimon's
loop on agnos does not run sandhi's.

### AG-13: A call that waited on another server ran on the loop (MEDIUM, availability) — fixed in daimon (2.4.1)

On Linux, an MCP forward and the builtins that wait on another server (`web_fetch`, `web_search`)
run in a child process (`server_detach`, 2.3.4), and the loop keeps serving. Through 2.4.0 they ran
in place on agnos, because `server_detach` had no agnos arm. 2.4.0 put that down to agnos having no
fork. It has one: `fork`#96, since 1.56.54. So a slow upstream held every other client, every agent
channel and every stop. The peer bounds each receive at 30 s by the RTC, so that could be up to 30 s
for each receive that got nothing. (That is the documented bound. In practice a receive gave up after
about a second until 2.4.2: AG-15.) External MCP registration is unauthenticated (2.5.x), so any local
client could point daimon at such an upstream.
**Fixed** (2.4.1): `server_detach` forks on agnos too. Measured in the guest: with a forwarded call
waiting on its server, `GET /v1/health` is answered in 2 ms, and a 9 KB answer comes back whole
through the child's pipe. Residuals, each on an agnos filing:
- a child past the deadline cannot be killed (AG-4). The client gets its 504, and the child runs until
  its upstream gives up. At most 4 children are alive at once, and one more call answers 503;
- an agent started while a detached call is under way inherits that call's pipe (AG-5), and could
  read its answer. Today that adds nothing to AG-1, under which any process can already read daimon's
  connections;
- a child's connect to a host that does not answer holds the CPU for up to ~8 s (AG-14).

### AG-14: A send over 2 KB to a local process stops the machine (HIGH, availability) — fixed in agnos 1.57.7; one write per answer since daimon 2.6.0

A TCP connection's receive ring on agnos is 2048 bytes. `sock_send`#48 holds the CPU while it waits
for each chunk's ACK, and sends 1-byte probes into a zero window, each waiting up to ~8 s. The
receiver, a process on the same machine, cannot run to drain its ring. So a single write over
~2 KB to it never finishes, and nothing else runs meanwhile. `sock_connect`#47 holds the CPU the same
way for up to ~8 s.
Measured: a `GET /v1/agents` with a 2389-byte body stopped the guest (150 s, no progress), and so did
a 9 KB answer sent to daimon's detached child.
**Filed**: `2026-09-23-sock-send-and-connect-hold-the-cpu.md`.
**daimon**: on agnos it writes every answer, and every relayed one, in pieces of at most 1 KB, with a
yield between them (`daimon_write_all`). A client that reads keeps up: the same `GET` now arrives
whole. A local client that stops reading can still stop the machine from inside daimon's `#48`, and
only agnos can fix that.
**Caught (2.4.3)**: the hold was not only for a receiver that stops.
- With QEMU held to 30% of a CPU, a watchdog on QEMU's monitor caught the guest standing still
  twice. The vCPU was halted in ring 0 with interrupts on and CR3 unchanged across six samples, and
  the kernel stack read `arch_wait` ← `net_wait_backoff` ← `tcp_send`'s ACK wait ← the `#48` arm.
- Once the sender was daimon relaying a 1 KB piece, once the test client sending one. Neither
  receiver had stopped reading; both had fallen behind one pause.
- daimon now writes 512 bytes at a time with a 1 ms yield between pieces, and between the reads it
  relays (ADR-007's addendum). The test client pauses 20 ms between 512-byte pieces.
- The evidence is added to the agnos filing.

### AG-15: A detached call's read gave up after about a second (MEDIUM, availability) — fixed in cyrius 6.6.7; daimon's interim removed (2.4.4)

A blocking socket read on agnos is the stdlib's `_agnos_sock_recv_block` (cyrius
`lib/syscalls_x86_64_agnos.cyr`). It polls `sock_recv`#49 with a `pause`#14 between polls. It is
bounded by the RTC (30 s), and by 6000 pauses, which its comment calls "a hlt-count backstop for when
the RTC is unreadable". But that bound is applied whether the RTC reads or not. And on agnos a pause
halts only when nothing else is ready; otherwise it yields and comes back. Measured in the guest
test: 6000 pauses took 1.08 s. So a detached call's child, reading through sandhi's HTTP client, took
a server that had not answered within about a second for one that had closed, and daimon answered
502.
- CI's guest test failed on it (the 9 KB answer). The step took 13.7 min against 1.3 min for 2.4.1,
  because after the failure the guest stood still until the launcher's wait was long past.
- So did one of three local runs. There the guest stood still before the check could report, and
  the harness gave up at 240 s.
- Measured: with the test's MCP server answering after 3 s, the call was answered 502. A second run,
  with a 5 s server and no fix, failed the same way.

**Filed**: cyrius `2026-09-23-daimon-agnos-socket-read-gives-up-after-a-second.md`.
**daimon**: `daimon_agnos_recv_bound` (`src/syscalls.cyr`), at the start of `serve` on agnos, lifts the
spin bound when the RTC reads, so the RTC's 30 s decides. Detached children inherit it. The guest
test's MCP server now answers after 5 s. Without the fix that failed (502) in both runs made. With it
the test passed 9 runs of 9 unrestricted (one of them CI's own job steps in a fresh container), and
with QEMU held to half a CPU. Held to 30%, where the kernel
refused its TSC calibration and its tick ran at about a third of its rate, one of two runs passed.
The other stood still after the forwarded calls, idle (under 2% of its quota), until the harness gave
up at 1500 s. 2.4.1 passed its one run there.
**Not captured**: where the guest stood still. AG-14 fits it: the reader stopped mid-answer while
the test's server went on sending into its connection. That is not measured.

---

## What 2.4.0 fixed in daimon itself

- **`sys_access` is a stub on agnos**, always -1, so no agent executable could ever be found.
  `_agent_runnable` uses stat#33.
- **daimon's blocking waits held the CPU on agnos**: `agent_stop`'s loop and `daimon_reap_within`
  used `sleep_ms`. The blocking stop gave up on an agent that would have exited; measured, it now
  completes with the agent's exit code 0.
- **The channel's frame bound is per target.** On agnos a frame over 4092 bytes is refused
  (NACK_INVALID, channel closed, audited `ipc.frame.oversize`). A longer one would lose its first
  records in the kernel's drop-oldest inbox before daimon read them.

## What 2.4.1 fixed in daimon itself

- **daimon's clock on agnos** (AG-12).
- **CI never verified the committed `cyrius.lock`.** `cyrius deps` rewrote it just before
  `cyrius deps --verify` ran, so the verify step checked a lock written a moment before. CI now
  resolves with `--no-lock`, so the committed lock is what gets verified. The committed lock also
  carried 36 entries that a clean resolution does not vendor: leftovers from a local `lib/`,
  identical to the 6.6.6 stdlib's own files and included by nothing. They are gone.

## What 2.4.2 fixed in daimon itself

- **A detached call's read gave up after about a second** (AG-15).

## What 2.4.3 changed in daimon itself

- **daimon's writer on agnos** (AG-14): 512-byte pieces, 1 ms apart, never two back to back, and
  the same gap between the reads `_srv_relay` relays. It mitigates the hold. Only agnos can fix it.

## What 2.4.4 changed in daimon itself

agnos 1.57.6 and 1.57.7 closed every agnos filing above, and the guest test runs 1.57.14 since
2.4.4. The findings whose filing is closed but whose fix daimon has not adopted (AG-3, AG-5, AG-10,
AG-11, AG-14; AG-1 and AG-8 not re-measured) are on the roadmap.

- **AG-2: the listener is loopback only.** cyrius 6.6.7 passes the bind address to `sock_listen`#56,
  and agnos 1.57.7 honours it; an older kernel refuses it. `serve` no longer warns or audits
  `http.listen.not_loopback`, and a listener that cannot open says so.
- **AG-4: a stop ends the agent.** The SIGKILL daimon sends at the end of the grace period ends an
  agent that ignores SIGTERM: Stopped, exit code 137, no `agent.stop.pending`. `daimon_reap_code`
  decodes the status word `waitpid`#4 answers since 1.57.7 (265 for SIGKILL).
- **A detached call no longer holds the loop on agnos 1.57.8 and later**, where a pipe read with
  a4 = 0 waits: `_srv_pipe_read` reads with `sys_read_nb`. Found by the guest test on 1.57.14 (health
  took 15 s while a forwarded call waited; 2 ms after).

- **AG-15's interim is gone.** cyrius 6.6.7 resolved the filing: `_agnos_sock_recv_block` times its
  wait with `uptime_us`#95, else the RTC, and counts pauses only when no clock reads at all. A
  timeout answers -11 (EAGAIN), no longer 0, which read as EOF. With 6.6.20 pinned,
  `daimon_agnos_recv_bound` could only make that last case unbounded, so it was removed.
- **AG-12's fallback stays.** cyrius 6.6.7 also resolved its filing: `clock_now_ns` falls back to
  `uptime_ms`#40, latched, when `#95` answers -1, so the vendored libraries' deadlines end too.
  `daimon_now_ms` has the same shape and is left as it is.

## What 2.5.2 changed in daimon itself

- **AG-10: argv as separate arguments.** daimon starts an agent with `sys_spawn_argv`
  (`SPAWN_F_ARGV`), so a name may hold spaces and the arguments may take 1024 bytes; through 2.5.1
  the one line was split on spaces and stopped at 127 bytes, and such a start answered 422.
- **AG-11: the spawn's reason.** `-SPAWN_E_NOPROC` (a full process table) and `-SPAWN_E_NOMEM` are
  room, not the agent: the start answers 503 and the agent keeps its status, as for a full channel
  table. Anything else is the executable (500, the agent FAILED).
- Verified in the guest test on agnos 1.57.14: "two words" starts and stops (the fixture prints
  `argc 5`), an argument blob over 1024 bytes is refused, and the start past the process table is
  refused as capacity with the agent still PENDING.

## What 2.6.0 changed in daimon itself

agnos has closed every finding above, and daimon's interims for them are gone but one that costs nothing: it still waits
with `pause`#14 (AG-7). The guest test runs agnos 1.58.2.

- **AG-3: limits.** `spawn_limits`#107 is armed before each spawn, and a start whose limits are refused does not
  happen (VULN-010's guarantee, on agnos too). The guest test starts an agent that maps memory until it is refused,
  and one that burns its CPU second and ends by SIGXCPU. `agent.limits.unenforced` is gone.
- **AG-4's other half: pause and resume**, by signals 19 and 18, read back from `proclist`#99. A stop reaches what the
  agent started (`KILL_TREE`), except a process whose own parent has gone. A pause does not stop a program the agent
  waits for in the foreground (AG-16, in [2.6.0's audit](2026-12-24-agnos-adoption-and-parser-audit.md)).
- **AG-5: descriptors.** An agent is spawned with `SPAWN_F_CLEANFD`: the guest test's agent counts what it holds while
  daimon has other channels and pipes open, and finds stdio and its channel. So `--agent-output capture` works.
- **AG-6:** a start that fails after arming clears every arm itself, whatever the kernel does.
- **AG-14: one write per answer**, bounded by `sock_send_dl`#109 (agnos 1.57.13). With QEMU held to 30% of a CPU, the
  condition the hold was caught in, the guest test passes with whole answers.
- **AG-1, measured:** a process that asks for daimon's listener and for another process's connection by number is
  refused on receive and on close (`tests/agnos/http_client.cyr`). A send was not tried.
- **AG-8, measured** from the host against daimon listening on every address in the guest: 60 of 60 connections one
  after the other and 40 of 40 five at a time were answered, where 8 of 20 had been.
- **The rate limit is per address** (VULN-009): `sock_peer`#106 names the peer. The 121st request in a minute from one
  address was answered 429. Every program on the machine is 127.0.0.1, so they share one bucket.

## Verification

- 2.6.0: the guest test passes its 190 checks on agnos 1.58.2, also with QEMU held to 30% of a CPU. On 1.57.17 it passes
  189: the power source is `unknown` there. 12 agents run at once on that kernel, and 16 on 1.58.2. With their output
  captured it is 12 and 13.
- 2.4.4: the guest test passes its 92 checks on agnos 1.57.14 (gnoboot 0.7.2), with the client
  dialing 127.0.0.1.

- 2.4.3: with QEMU held to 30% of a CPU, the guest stood still in 0 runs of 9, against 1 in 6 with
  2.4.2's pacing (AG-14). A run that times out now prints where the guest is, from QEMU's monitor
  (`tests/agnos/monitor.py`).
- 2.4.2: the guest test's MCP server answers after 5 s (AG-15). A check that fails prints 240 bytes
  of the response and its length: printing the whole 9 KB answer, at about 65 ms a console line,
  outlasted the launcher's wait in CI. The launcher prints each exit code once its wait is over.
  Before, CI's "-2" (the client still running after 120 s) read as the client's response.
- 2.4.1: the guest test runs in CI on the released agnos 1.57.5 and gnoboot 0.7.2, pinned by SHA-256
  (`tests/agnos/run.sh --release`), with 92 checks. Measured locally, it passes unrestricted, with
  QEMU held to 50% of a CPU, and at 25%, where the kernel refused its TSC calibration.
- The guest test passes 44 + 20 checks on agnos 1.57.5 under QEMU (57 s; 2.4.0).
- The Linux suites, smoke (131) and fuzz are unchanged and green.
- The agnos-specific refusals (pause 501, the 422, capture at startup) and the audits
  (`agent.limits.unenforced`, `http.listen.not_loopback`) are in the code paths the guest test runs.
  The startup refusal and the listen audit are read from the code, not asserted in the guest.
