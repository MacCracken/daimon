# Security Audit — 2026-12-24: agnos's primitives adopted, and a stricter JSON parser (2.6.0)

**Scope**: what 2.6.0 changes. On AGNOS: limits, signals, descriptors, captured output, the peer's address and the
writer (`src/agent.cyr`, `src/syscalls.cyr`, `src/ipc.cyr`, `src/server.cyr`). On every target: bayan 1.11.7's parser and
what it does to daimon's own stores (`src/mcp_pin.cyr`, `src/files.cyr`) and to other servers' errors
(`src/api_mcp.cyr`), and the vector comparison (`src/files_vectors.cyr`).
**Method**:
- Internal review of the change, then a test for each finding.
- Mutation: each new condition was taken out or turned round in a scratch copy, and the suite or guest test that should
  notice was run. Three were noticed by nothing at first, all in how an old acceptance row is read. Assertions were
  added, and all three are caught.
- The AGNOS guest test on agnos 1.58.2, on 1.57.17 (where one check fails, as the kernel has no power source to
  read), and with QEMU held to 30% of a CPU. The vector suite under an
  emulated processor without SSE4.1.
- External research: parsers that take raw control bytes, and descriptors a child inherits. Citations are with the findings.

The agnos findings keep their numbers from [the platform audit](2026-09-23-agnos-platform-audit.md), whose last open ones
this release closes. A new one there continues them (AG-16). The others are numbered PS- (parser and stores).

---

## Findings fixed in this release, before it shipped

### PS-1: One old row would have turned every tool pin off (HIGH)

bayan 1.11.2 and later refuse a byte that is not UTF-8 inside a JSON string. Through 2.5.6 a tool could be registered
under such a name, and its pin was written with the bytes as they came. The pin store is refused whole when a line of it
cannot be read, as evidence of tampering. So one such name in the store, and the first start of the new daimon would
have rejected the file: no pin loaded, and every tool trusted again on first use. Anyone who may register a tool on a
2.5.6 daimon could have prepared that.
**Found by** reading what the parser's change does to files daimon wrote itself, and shown with a store that 2.5.6 made.
**Fixed**: a line with such bytes is read with each of them spelled `%xx`, checked as any other row is, and left out,
with a warning and the audit entry `mcp.pin.store.left_out`. The other pins load. Leaving it out opens nothing: no body
can register that name any more. A row no daimon could have written still refuses the file.

### PS-2: A saved search would have been lost (LOW)

The same bytes in a smart folder's query. The journal skips a line it cannot read, so the folder would have vanished from
the list. A query is percent-encoded text, so it is read with those bytes spelled that way and asks the same thing.

### PS-5: An MCP server's error lost its words (LOW, observability)

The same parser read the JSON-RPC error of a server daimon forwards to. Where that server's message, or anything else in
its answer, held a raw control byte or a byte that is not UTF-8, daimon dropped the message and answered the fixed text
`upstream MCP error`. 2.5.6 passed the message on.
**Fixed**: where the typed parser refuses the answer, sandhi's reader, which the error's code comes from, reads the message.
A byte in it that is not UTF-8 becomes U+FFFD, so daimon's own answer is JSON a strict client can read. The words of a 502
are treated the same. `tests/smoke.sh` has a server that sends each kind.
**The other places another program's JSON is parsed** were looked for. A result from an MCP server is passed on unparsed, as
before. `web_search` parses the search server's answer in bote, and says it could not when that breaks the rule; SearXNG
escapes what it sends.

### AG-16: On AGNOS a pause could stop an agent and report a failure (MEDIUM, availability)

agnos does not stop a program its parent waits for in the foreground (`execwait`#37), and `kill`#16 then answers -2 for the
tree: the agent and all else it started ARE stopped. daimon read every answer but 0 as a signal not delivered. The client
got a 500, the agent stood still under the status Running, a resume was refused for that status, and a stop had to wait
for its SIGKILL, because only a paused agent is continued first.
**Fixed**: the agent is stopped, so it is Paused, and the audit chain gets `agent.pause.partial`, which says that a program
runs on. The guest test pauses an agent in that wait, lets its program end meanwhile, and resumes it: the agent goes on
with the program's result.

---

## Findings in what shipped before, fixed here

### PS-3: A body with raw control bytes or invalid UTF-8 was taken (LOW)

RFC 8259 §7 requires a control character in a string to be escaped, and §8.1 requires UTF-8. daimon took both and
kept them, and sent bytes that are not UTF-8 back as they came, in an answer a strict client could not read. Where two
parsers disagree on what is JSON, a check made by one can be passed by the other: jsoncpp took the same control bytes
until 1.9.7 ([AIKIDO-2026-10454](https://intel.aikido.dev/cve/AIKIDO-2026-10454)). Refused with 400 now, at any depth,
and on an agent's channel with reply 3. **This changes an answer**: a client that builds JSON by hand must escape them.

### PS-4: Every request kept 40 bytes (LOW, availability)

`daimon_peer_ip` took its two buffers from the heap, which is never freed, once per request, before the rate limit had
its say. They are on the stack now, and `tests/syscall_portability.tcyr` asks a hundred times and finds the heap as it was.
(On AGNOS the function returned before it allocated.)

### AG-3, AG-5, AG-14, and AG-4's other half

Agents on AGNOS run under their limits, hold no descriptor of daimon's but their channel
([CWE-403](https://cwe.mitre.org/data/definitions/403.html)), and are paused and resumed. An answer is one write with a
bound. A start whose limits the kernel refuses does not happen. AG-1 and AG-8 were measured and are closed. The
details are in the platform audit, under "What 2.6.0 changed".

### VULN-009 on AGNOS

Every client there shared one bucket of 960 requests a minute. Each address has its own 120 now, as on Linux, and the
shared bucket stays for a peer whose address cannot be learned. **That separates machines, not programs.** Every program on
the machine is 127.0.0.1, and the default listener takes no one else, so there all of them share one bucket of 120, and one
can use up the others', as on Linux ([ADR-006](../adr/006-own-event-loop.md)). It is an eighth of what they shared before.
Telling local programs apart is caller identity (roadmap 2.7.x).

---

## Hardening

- **The vector comparison runs instructions an old processor does not have.** `iv_dp8` is SSSE3 and SSE4.1 on x86, and
  faults without them. `files_vectors_open` asks CPUID once, and the byte loop answers where they are missing. Under
  `qemu-x86_64 -cpu core2duo` the suite's comparisons all pass, and with the question forced to *yes* the suite dies there.
- **A start that gives up clears what it armed.** The channel, the redirects and the limits are one-shots for the next
  spawn. Left behind, one agent's would go to another. The guest test refuses a start after its output was arranged and
  finds all four redirects free.
- **The processor's clock.** On an x86 machine without an invariant TSC, 2.5.6 ended at its first log line. sakshi 2.7.1
  goes on, and daimon serves there.

## VULN-007, looked at again for this `2.x.0`

Each gate is still closed, so per-agent arenas stay with 3.0.0:
- **Multi-tenant hosting**: no. Every client on the host is one trust domain, and a consumer's token (2.5.5) names a caller
  on one route without giving it anything of its own.
- **kavach sandboxing**: daimon does not link it.
- **Untrusted federation**: no route reaches the module.
- **External MCP callbacks**: daimon calls servers it was told of, and parses what they answer in a child process whose
  memory ends with the call. The loop only relays the child's bytes. What a registration says (a name, a description, a
  schema) is in daimon's own heap, as any client's request is.

## Residuals

- **On AGNOS, a process whose own parent has gone** is out of a stop's reach. daimon says `"contained":false`.
- **On AGNOS, a program an agent waits for in the foreground** runs on while the agent is paused (AG-16). A stop does end it.
- **Any local program can use up the rate limit** of every other one: they share an address.
- **On AGNOS, a directory swapped for a link** after the walk can have a file outside a root read (2.5.4 audit R-3).
- **The API has no caller authentication** (roadmap 2.7.x), and everything earlier audits say follows from that stands.
