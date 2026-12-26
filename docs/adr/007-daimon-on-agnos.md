# ADR-007: daimon on AGNOS — the kernel's own primitives, a polled loop, and gaps filed rather than designed around

**Status**: Accepted, with addenda for 2.4.1, 2.4.2, 2.4.3, 2.4.4, 2.5.2 and 2.6.0 below. The 2.4.1 addendum
corrects decision 2, the 2.4.3 addendum replaces the 2.4.1 writer's 1 KB pieces, and the 2.4.4 addenda
retire the 2.4.2 one and two rows of decision 3's table (the listener, and what ends a process). The
2.6.0 addendum retires the rest of that table and the 2.4.3 writer.
**Date**: 2026-09-23 (2.4.0)
**Context**: AGNOS is daimon's primary target, but through 2.3.4 daimon only *built* for it. There an
agent start answered 501, and the HTTP API ran on sandhi's sync loop. Mapping daimon's agent lifecycle
onto the agnos kernel (1.57.5), and testing it on that kernel for the first time, turned up two kinds
of problem:
- Primitives that exist but have their own shape. `spawn_path`#43 is one line split on spaces. A
  `chan_op`#97 channel carries 64-byte records. `accept` and `recv` never block. A child inherits its
  parent's whole fd table.
- Gaps: nothing ends another process; there are no resource limits; `sleep_ms`#41 holds the CPU;
  inbound SYNs are dropped in interrupt context; connection ids have no owner; and so on.

## Decisions

### 1. Use the kernel's primitives directly, behind daimon's existing seams

The seams are the platform arms that already existed for this: `agent_spawn_with_limits` /
`agent_start`, `daimon_signal` / `daimon_reap_code`, the channel functions in `src/ipc.cyr`, and the
loop's I/O functions in `src/server.cyr`. The mapping:

| daimon | agnos |
|---|---|
| fork + exec | `spawn_path`#43 (argv line, env blob) |
| signal an agent | `kill`#16 (a pending bit; the agent reads a signalfd) |
| reap | `waitpid`#4 (non-blocking: code, -2 running, -1 not a child) |
| the agent's channel | `chan_op`#97: `CH_MINT`, `CH_ENDOW`, `CH_SEND` / `CH_RECV` |
| /proc readings | `proclist`#99 (+56: CPU ticks, resident pages) |

**One wire format.** An agent writes the same frames on both targets: a 4-byte length, then JSON,
with one reply byte per frame. On agnos the bytes travel in 64-byte records and `_ipc_recv` joins them
back. The only visible difference is a frame limit of 4092 bytes there: an inbox holds 64 records and
drops its oldest when full.

### 2. daimon's own event loop runs on agnos too, polled

Neither sockets nor channels can be waited on with epoll there, and `accept`#57 and `recv`#49 never
block. So each pass accepts, reads every connection still arriving, and serves every channel. It then
yields with `pause`#14, never `sleep_ms`#41, which disables preemption for the whole sleep. Everything
else is the Linux loop's code: slots, deadlines, deferred answers, `agents_tick`. `server_detach` has
no agnos arm, because agnos has no fork for daimon's use. *(Corrected at 2.4.1: that was wrong. agnos
has had `fork`#96 since 1.56.54. See the addendum.)*

*Rejected:* keeping sandhi's sync loop. It retries accept's `EAGAIN` at once and never yields, it has
no tick for reaping or channels, and a silent connection holds it for 30 s. On agnos that is the
peer's receive deadline, because sandhi's `idle_ms` sets an `SO_RCVTIMEO` agnos does not have.

### 3. A gap in agnos is filed with agnos; daimon's interim behaviour is explicit, documented and audited

On 2026-09-23 the operator ruled on the first of these: *"file issue with AGNOS — YOU ACT LIKE THESE
THINGS CAN'T BE CHANGED!"* agnos is changeable, so daimon does not design around a gap as if it were
permanent. Each gap has a filing in the agnos repo (`docs/development/issues/2026-09-23-*.md`, nine
of them at 2.4.0 and twelve since 2.4.1), and a stated interim:

| gap | daimon until it is fixed |
|---|---|
| no resource limits | start without them (operator's ruling); `limits_enforced:false`, audit `agent.limits.unenforced` |
| nothing ends a process | a stop asks with SIGTERM; an agent that ignores it stays Stopping; audit `agent.stop.pending` |
| no SIGSTOP/SIGCONT | pause and resume answer 501 |
| argv split on spaces, 127 bytes | 422 for a name with a space or a longer line |
| every fd inherited; `exec_redirect` one fd | `--agent-output capture` refused at startup |
| `sock_listen` has no address | listen on the NIC's address; warn and audit `http.listen.not_loopback` |
| connection ids have no owner | documented exposure (the audit): an agent can interfere with the API |
| `sleep_ms` holds the CPU | `daimon_yield_ms` (`pause`#14) for every wait of daimon's |
| SYNs dropped in interrupt context; no EOF after FIN; 127.0.0.1 dropped | nothing daimon can do; the API is unreachable from the network until fixed |

*Rejected:* refusing to run on agnos until every gap closes. The mapping is testable now, and each
interim is one decision point to revisit when its filing closes.

### 4. Test on the kernel, not only for it

`tests/agnos/run.sh` boots the prebuilt kernel under QEMU and reads a verdict from the serial console.
It runs:
- `src/agent.cyr` directly (`guest.cyr`);
- the real daimon binary, driven over TCP to the guest's own address (`http_client.cyr`). That path
  goes through the kernel's loopback queue, drained in syscall context, so the SYN defect does not
  touch it.

A launcher holds the `/bin/agnsh` slot that kybernet execs. Everything under test runs as a
background process, as daimon would in service.

## Consequences

- An agent on agnos is started, stopped, collected, heard on its channel and measured. It is checked
  on the real kernel, 64 checks (92 since 2.4.1).
- daimon's HTTP API on agnos works for local clients on the guest's own address. It is unreachable
  from the network until the SYN filing is fixed, and exposed to other processes on the box until
  the connection-owner filing is.
- The Linux paths are unchanged in behaviour. Benchmarks are within ±3% on the paths 2.4.0 touched.
- Every interim in the table above is a place to come back to when its agnos filing closes.

## Addendum — 2.4.1

**Capacity: `max_agents` stays at 1000 on agnos.** It bounds registrations, and a registration costs
the kernel nothing. What bounds *running* agents is the kernel's tables: 16 process slots and 16
channels for the whole machine, and 32 fds per process. Measured in the guest, 4 processes were live
before the first agent, so 12 agents ran at once. The 13th start was refused by `spawn_path`, and
every slot and channel came back when they stopped. Lowering `max_agents` would not prevent that
refusal. It would only refuse registrations that cost nothing. A start past the tables is refused
cleanly, and the refusal is as precise as agnos allows:
- no free channel (`CH_MINT` answers `-CH_E_FULL`): `AGENT_OP_CAPACITY`, **503**, audited
  `agent.spawn.capacity`, and the agent stays as it was;
- `spawn_path` failed: 500, "its process table is full, or it cannot load the executable". `#43`
  gives the same -1 for both (filed), and `proclist` cannot tell them apart either, because an
  exited, unreaped process holds its slot without being listed.

**daimon keeps its own clock (`daimon_now_ms`).** cyrius's `clock_now_ms` on agnos is
`uptime_us`#95. The kernel calibrates it once, at boot. If it refuses that calibration, #95 answers
-1 for the whole boot, and `clock_now_ms` stands still. A guest booted with QEMU held to 25% of a CPU
did refuse it, and hung in its first 10 ms wait. `daimon_now_ms` falls back to `uptime_ms`#40, the
100 Hz tick, which advances for a background process. Every deadline in daimon reads it. Filed with
agnos (retry or fall back in the kernel) and with cyrius (fall back in `clock_now_ms`).

**Correction: agnos has a fork, so detached calls run there too (2.4.1).** Decision 2 said
`server_detach` has no agnos arm "because agnos has no fork for daimon's use". That was not checked,
and it is wrong: `fork`#96 (1.56.54, fixed 1.56.55) copies the address space and the fd table, and
the peer wraps it as `sys_fork`. Until 2.4.1, an MCP forward and the builtins that wait on another
server (`web_fetch`, `web_search`) ran in place on agnos. They held every other client, every channel
and every stop until their server answered, which could be up to 30 s for each receive that got
nothing. 2.4.1 gives `server_detach` its agnos arm, the Linux design over `fork`#96 and `pipe`#25,
with three differences:
- **The child writes its answer whole.** An agnos pipe is a 4080-byte ring whose write returns short
  when full, and sandhi's `sock_send` is one `sys_write` that ignores a short count. The child names
  its pipe (`http_answer_into_pipe`), and its answer goes through `daimon_write_all`, which waits while
  the loop drains the pipe. The loop relays each detached slot on every pass and reaps the children
  on its tick.
- **A child cannot be killed at the deadline** (AG-4). The client is answered 504 at 60 s as on
  Linux. The SIGKILL is only a request, so the child runs until its upstream gives up.
- **At most 4 children are alive at once** (`SERVE_DETACH_CHILDREN_MAX`). One past that answers 503.
  The machine has 16 process slots, and the agents need them.

**daimon writes its answers in 1 KB pieces on agnos** (512 bytes since 2.4.3; see its addendum). A TCP connection's receive ring there is 2048
bytes, and `sock_send`#48 holds the CPU while it waits for room. So one write of more than that to a
process on the same machine never finishes, because the receiver cannot run to drain its ring.
Measured: a `GET /v1/agents` with a 2389-byte body stopped the guest. On agnos, `http_send_response`
writes the same bytes sandhi would, through `daimon_write_all`: at most 1 KB at a time, with a yield
between writes. A client that reads keeps up. One that stops reading can still stop the machine. That,
and `sock_connect`#47 holding the CPU up to ~8 s, is the agnos filing
`2026-09-23-sock-send-and-connect-hold-the-cpu.md`.

**The guest test runs in CI** (the `agnos-guest` job). It uses the released agnos and gnoboot
binaries, downloaded by `tests/agnos/run.sh --release` and pinned by SHA-256 in that script. They are
byte-identical to the builds 2.4.0 was measured on. It runs under QEMU TCG, and every wait in it is a
deadline poll. Measured locally with 2.4.1's final code, all 92 checks pass: unrestricted in 77 s,
with QEMU held to 50% of a CPU in 136 s (the kernel accepted a calibration 2.6× too large there), and
at 25% in 295 s, where the kernel refused its calibration and daimon ran on the tick.

## Addendum — 2.4.2

**A detached call's read waits for the RTC, not for 6000 pauses.** A child's blocking read on a
socket is the stdlib's `_agnos_sock_recv_block` (cyrius, `lib/syscalls_x86_64_agnos.cyr`). It pauses
between polls, and gives up at the RTC's 30 s or after 6000 pauses, which its comment calls "a
hlt-count backstop for when the RTC is unreadable". But a pause halts only when nothing else is
ready. With daimon's loop and its agents ready, 6000 pauses took 1.08 s in the guest. So a server
slower than that was taken for one that had closed, and the call was answered 502. CI's guest test
failed on it, intermittently.

daimon now sets the stdlib's `AGNOS_SOCK_RECV_MAX_SPINS` beyond reach at `serve`'s start, when
`sys_time_unix()` reads (`daimon_agnos_recv_bound`). The RTC's bound then decides, as the stdlib
intends, and detached children inherit the setting. It is the stdlib's own knob, not a copy of its
read, so the fix upstream (filed with cyrius, agnos audit AG-15) replaces it with nothing else to
change. Rejected:
- a read loop of daimon's own for the children: sandhi's client would have to take it as a
  transport, and it would fork the emulation;
- a larger fixed count: a pause lasts anything from under a millisecond to a tick, so no count of
  them is a time.

## Addendum — 2.4.3: the writer's pacing

**512 bytes a piece, 1 ms apart, and never two pieces back to back.** 2.4.1 wrote answers in 1 KB
pieces with one `pause` between them. That gives each ready process one turn. It assumed the
receiver drains its ring in that turn. With QEMU held to 30% of a CPU, a watchdog on QEMU's monitor
caught the guest standing still twice. Each time one process sat in `tcp_send`'s wait for an ACK,
halted with preemption held and the same CR3 in every sample. Once it was daimon relaying a detached
call's answer, a 1 KB piece. Once it was the test client sending that answer to daimon's child. The
receivers had not stopped. They had only fallen behind, and the relay also sent the next pipe read's
first piece straight after the last read's final one.

So `daimon_write_all` writes `DAIMON_WRITE_PIECE` (512) bytes, and waits `DAIMON_WRITE_GAP_MS` (1 ms)
between pieces with `daimon_yield_ms`: many rounds of the scheduler, not one. The 2048-byte ring then
holds four pieces, not two. `_srv_relay` waits the same gap between the reads it relays, so no two
pieces go out together. An answer goes at 512 KB/s at most, which is the trade. Measured with QEMU
held to 30% of a CPU: the guest stood still in 1 run of 6 with the old pacing, 1 of 6 with only the
client's fixed, and 0 of 9 with both. Rejected: waiting until the receiver has drained, which agnos
gives a sender no way to see (the filing's ask); a longer gap, which would slow every answer for a
hazard the measurement no longer shows.

## Addendum — 2.4.4: the read bound goes back to the stdlib

cyrius 6.6.7 resolved the filing behind the 2.4.2 addendum. `_agnos_sock_recv_block` now times its
wait with `uptime_us`#95, or the RTC when the TSC calibration was refused, and counts pauses only when
no clock reads at all. A timeout answers -11 (EAGAIN) instead of 0, which callers took for EOF.
daimon pins cyrius 6.6.20 since 2.4.4, and `daimon_agnos_recv_bound` is gone: it now applied only
in that last case, and there it made the wait unbounded. As the 2.4.2 addendum expected, nothing
else had to change.

## Addendum — 2.4.4: agnos 1.57.14, and the gaps agnos closed

agnos 1.57.6 and 1.57.7 closed every filing behind decision 3's table, and daimon 2.4.4 needs 1.57.7:
cyrius 6.6.7 (its CVE-48) makes a 127/8 bind listen on loopback only, which an older kernel refuses
rather than widen. The guest test moved from 1.57.5 to the latest release, 1.57.14. What changed in
daimon with it:
- **The listener** row is retired. The listener is on the bind address, 127.0.0.1 by default, as on
  Linux; the `http.listen.not_loopback` warning and audit are gone. A listener that cannot open now
  says so (`daimon: cannot listen on …`) instead of returning 1 after the banner.
- **Nothing ends a process** is retired. `kill`#16 9 ends a child since 1.57.7, so the SIGKILL a stop
  already sent at the end of its grace period ends an agent that ignores SIGTERM: Stopped, exit 137.
- **A status word from `waitpid`#4** (1.57.7: 265 for a SIGKILLed child). `daimon_reap_code` decodes
  it as on Linux; it had passed the value through as the exit code.
- **A pipe read waits since 1.57.8** when a4 is 0, which `sys_read` passes. The loop read a detached
  call's pipe that way and held every client until the child answered (15 s in the guest test).
  `_srv_pipe_read` uses `sys_read_nb`.

The other rows stand until daimon adopts the new primitives: limits (`spawn_limits`#107), pause and
resume (signals 19 and 18), separate argv (`SPAWN_F_ARGV`), captured output (`SPAWN_F_CLEANFD`), and
one write per answer once `sock_send`#48 no longer holds the CPU. The roadmap lists them.

## Addendum — 2.5.2: argv and the spawn's reason

Two more rows of decision 3's table retire. daimon starts an agent with `sys_spawn_argv`
(`SPAWN_F_ARGV`, agnos 1.57.6): each argument passes as it is, so a name may hold spaces, up to 1024
bytes in all. And `spawn_path`#43 now says why it refused: a full process table or no memory is
room (503, the agent's status kept, as for a full channel table); anything else is the executable.
The rows that stand are limits, pause and resume, captured output and the writer's pacing (roadmap
2.7.x; adopted in 2.6.0, the next addendum).

## Addendum — 2.6.0: the rest of the table

Every interim of decision 3 is gone but one that costs nothing: daimon still waits with `pause`#14, though `sleep_ms`#41 has
held up only its caller since agnos 1.57.7. The guest test runs agnos 1.58.2. On 1.57.17 the same test passes but for
one check, the power source. What daimon does now, and where agnos is not Linux:

| | how | what differs from Linux |
|---|---|---|
| limits | `spawn_limits`#107, armed last before the spawn. A refusal is `AGENT_OP_NO_LIMITS`, and nothing starts | memory counts in 2 MB steps, so a limit is rounded down to one. An agent past its CPU limit dies of SIGXCPU (152) |
| pause and resume | signals 19 and 18, to the tree | a program the agent waits for in the foreground (`execwait`#37) cannot be stopped and runs on. `kill`#16 answers -2 then. The agent is stopped, so it is Paused, and `agent.pause.partial` is audited |
| a signal to all an agent started | `kill`#16 with `KILL_TREE` | a process whose own parent is gone is no longer a descendant and is not reached, so `contained` stays `false` |
| descriptors | `SPAWN_F_CLEANFD` | an agent has stdio and its channel |
| captured output | a pipe, with `exec_redirect`#62 for fd 1 and again for fd 2 | the pipe holds 4080 bytes, not 64 KB, so an agent that prints more waits for the loop's next pass. It takes a second of daimon's 32 descriptors, so 13 agents fit where 16 do without it |
| who is asking | `sock_peer`#106 | none: 120 requests a minute per address. Every local program is 127.0.0.1, so they share it, as on Linux |
| an answer | one write, bounded by `sock_send_dl`#109 | none; 10 s for an answer, as on Linux |

**The limits are armed last**, after the endowment and the redirects. All of these are one-shots that the next
spawn takes, so a start that gives up in between must clear them, and `_agent_start_undo_agnos` is the one
place that does.

**A kernel without `sock_send_dl`#109 or `power_source`#114 is asked each time, and a refusal has an answer.** daimon
does not remember that the call is missing. #109 came with 1.57.13. Before it each write of an answer is refused
there first, then goes through the stdlib's `sock_send`#48, which waits without a bound of daimon's. #114 came with 1.57.18,
and before it each poll finds the power `unknown`. `spawn_limits`#107, `sock_peer`#106 and the signals came with
1.57.7, which daimon has needed since 2.4.4.

**The 2.4.3 writer is gone.** It wrote 512 bytes at a time, 1 ms apart, because `sock_send`#48 held the CPU while
it waited for room. It has not since 1.57.7. Measured with QEMU held to 30% of a CPU, where the old writer was
found: the guest test passes with whole answers.

*Rejected:*
- **Undoing a pause that passed over a program** with a SIGCONT, and answering that it failed. An agent that runs its
  work in the foreground could then never be paused.
- **Reading `contained` as true because `KILL_TREE` exists.** A daemon that forks twice leaves the tree. On Linux
  the cgroup still holds it.
- **More than 8 KB of rows in one page of `GET /v1/files`.** The loop still waits while an answer is written: 11 ms
  for 8 KB and 64 ms for 48 KB, measured in the guest.
