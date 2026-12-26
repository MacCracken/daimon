# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/).

## [2.6.0] - 2026-12-24

**On AGNOS, agents run under their limits, are paused and resumed, and have their output captured, as on Linux. All programs on an
AGNOS machine together have 120 requests a minute, where they had 960. Comparing a question's meaning with every indexed file takes a
tenth of the time it took, on the 41,200 files measured. And a request body with raw control bytes or invalid UTF-8 is refused.** cyrius 6.7.24
(was 6.7.18). agnos's filing about the power source is closed and archived, and selah's about screen capture stays open.
**2,278 tests** across 22 suites, **310 HTTP smoke checks** (10 new) and 10 fuzz harnesses, all green on Linux. On a real aarch64
kernel: all 2,277 checks (one is for x86 alone) and the binary's 20-check smoke. The AGNOS guest test passes 190 checks on
agnos 1.58.2 (125 + 65; it had 120). fmt, lint and vet are clean; x86_64, aarch64 and agnos build; `cyrius.lock` verifies 89 of 89.

### Changed — answers a client may notice

- ⚠ **A JSON string with a raw control byte (a newline or a tab included) or a byte that is not UTF-8 is refused**, at any depth:
  400 for a request body, reply 3 on an agent's channel. So is a number no double holds, such as `1e400`. RFC 8259 never
  allowed them, and bayan 1.11.2 stopped taking them. **What to do**: write a control character as an escape. Every JSON library
  does; a shell script that pastes text between quotes does not (`jq -n --arg` will).
- **What another server answers is held to that in one place.** `web_search` says it could not parse the search server's answer when
  that has such a byte in it (SearXNG escapes its own). A result an MCP server returns is passed on as it came, and an MCP server's
  error message is told whatever its JSON holds. A byte in the message that is not UTF-8 is shown as U+FFFD, where 2.5.6 sent it on
  and the answer was not JSON.
- **A `#` ends the host of a callback URL**, and what follows is not sent (sandhi 1.14). `http://127.0.0.1#@evil.test/` is 127.0.0.1, to
  `serve --mcp-callback-host` and to the connection. 2.5.6 refused it under a list that names 127.0.0.1, and sent a fragment to the
  server as part of the path.
- **On AGNOS**:
  - an agent's JSON says `"limits_enforced":true`, and a start whose limits the kernel refuses answers 500;
  - `POST /v1/agents/{id}/pause` and `/resume` work, where they answered 501. The kernel does not stop a program the agent waits for in
    the foreground (`execwait`#37): the agent is paused, that program runs on, and the audit chain gets `agent.pause.partial`;
  - `serve --agent-output capture` works, where it exited 1;
  - `GET /v1/files/index` says `"power":"mains"` on a machine that declares no battery (agnos 1.57.18 or later). One that may have a
    battery still says `unknown`, and its walks run;
  - ⚠ **the rate limit is 120 requests a minute for each address**, as on Linux, where it was 960 for every client together. By default
    daimon listens on 127.0.0.1 only, and every program on the machine has that address, so **all of them together now have 120 a
    minute**, an eighth of what they had, and one can still use up the others' share. Programs that poll daimon should ask less often.
    With `--listen`, clients on other machines each have their own 120;
  - an answer a client does not take is given up after 10 s, as on Linux, not 30;
  - an agent holds no descriptor of daimon's but its channel;
  - `agent.limits.unenforced` is no longer written to the audit chain.

### Added

- **Limits on AGNOS**: `spawn_limits`#107, armed for each spawn. Memory counts in steps of 2 MB there. An agent past its CPU limit ends
  with exit code 152.
- **A stop, pause or resume on AGNOS reaches what the agent started**, too (`KILL_TREE`), but not a process whose own parent has
  gone, and a pause not a program that is waited for in the foreground. So `contained` stays `false` there.
- **Captured output on AGNOS**, stdout and stderr, in the same 32 KiB as on Linux. The pipe holds 4080 bytes, so an agent that prints
  faster than daimon reads waits for it.
- **More agents at once on AGNOS**: 16, where agnos 1.57.17 has room for 12. agnos 1.58.0 has 48 process slots, and the 16 channels are the
  limit now. With `--agent-output capture` it is 13 (12 on 1.57.17): each agent then takes two of daimon's own 32 descriptors. daimon read only the
  first 16 processes of the list. It reads up to 128.

### Performance

`BENCHMARKS.md`, 2.6.0: 2.5.6 on cyrius 6.7.18 against 2.6.0 on 6.7.24, 7 alternating runs of each on a busy machine.
- **What meaning adds to a question** over 41,200 files of 100 dimensions (`files_vector_stage_41k_100d`): 19.2 → 1.69 ms. The question is
  compared with each file by the compiler's `iv_dp8`, sixteen bytes at a time. The scores are the same ones, and
  `tests/files_vectors.tcyr` compares them. A processor without SSE4.1 is asked for once, and gets the old loop, which takes
  12.5 ms from the new compiler.
- **Every other row** ran code that hardly changed, from the new compiler and libraries. None of the 40 is slower by over 10%, and most are 25 to
  60% faster: reading a request body (`http_body_read3`) 4.49 → 2.74 µs, a full bus queue 28.4 → 14.7 µs.
- **The binaries are smaller**: x86_64 2,691,048 → 1,190,792 bytes, aarch64 5,819,992 → 4,303,720, agnos 2,599,528 → 1,169,064.

### Fixed

- **daimon starts on an x86 processor without an invariant TSC.** 2.5.6 ended at its first log line there (`sakshi: clock_init:
  invariant TSC absent`, exit 1). agnoshi reported it. sakshi 2.7.1 goes on. Checked
  under `qemu-x86_64 -cpu max`: 2.5.6 exits, and 2.6.0 serves.
- **Every request kept 40 bytes of the heap**, which is never given back: two buffers for the client's address, taken before the rate
  limit is looked at. They are on the stack now.
- **AGNOS answers are written whole.** They went 512 bytes at a time, 1 ms apart, because a larger write to a client on the same
  machine could stop it. agnos 1.57.7 closed that. With QEMU held to 30% of a CPU the guest test passes with whole answers.
- **The release workflow and CI ran the installer as `curl … | sh`**, where a failed download runs nothing and passes. They download it
  first now.
- **The aarch64 build's result was `tee`'s**, in both workflows, so a build that failed was not seen as one. CI's check of the file then
  found "aarch64" in its name, and a release would have gone out without its aarch64 binary and said nothing. Both read the
  build's own result now, and CI looks at what the file is.
- **`tests/smoke.sh` waits for the servers it starts** before it calls them through daimon. A first `python3` that took over a second to
  start failed two checks.

### Fixed before shipping

- **One old row would have turned every tool pin off.** Through 2.5.6 a tool could be registered under a name that is not UTF-8, and its
  pin was stored as it came. The stricter parser refuses that row, and a store with a row that cannot be read is refused
  whole, so every tool would have been trusted anew. Such a row is checked, left out and reported now
  (`mcp.pin.store.left_out`), and the others load. No request can use such a name any more. (PS-1)
- **A saved search with such bytes** would have vanished from the list. It is read with them spelled `%xx`, which asks the same. (PS-2)
- **An MCP server's error would have lost its words** when its JSON holds a raw tab, a raw newline or a byte that is not UTF-8. The stricter
  parser refused the answer, and the caller read `upstream MCP error`. (PS-5)
- **A pause on AGNOS would have answered 500 for an agent that waits for a program in the foreground**, and left the agent stopped while
  daimon called it running, so that no resume would continue it. (AG-16)

### Changed — toolchain and dependency pins

| dep | was | now |
|---|---|---|
| cyrius | 6.7.18 | **6.7.24** |
| bote | 3.8.15 | **3.9.0** |
| t-ron | 2.2.5 | **2.2.6** |
| nein | 1.9.3 | **1.9.4** |
| libro | 2.11.3 | **2.15.0** |
| majra | 2.13.0 | **2.13.1** |
| samay | 1.5.1 | **1.5.2** |
| ai-hwaccel | 2.5.6 | **2.5.7** |
| sakshi / sigil / bayan | 2.5.10 / 3.13.15 / 1.11.1 | **2.7.1 / 3.14.9 / 1.11.7** |
| agnos (guest test) | 1.57.17 | **1.58.2** |

sakshi, sigil and bayan are the versions cyrius 6.7.24 carries. ⚠ **ai-hwaccel is not at its latest, 2.6.0**: that has a private function,
`_hex_digit`, of the name of one of patra's. ai-hwaccel's reads a hex digit and patra's writes one, both are in one scope, and the
last definition wins for both. It can move once either is renamed. libro's longer retention periods change nothing here:
`libro_retention` is still refused.

### Tests

- **The AGNOS guest test**: a mapper stopped by its memory limit and a burner by its CPU limit, a pause and a resume read from
  the process list, an agent paused while it waits for a program in the foreground, a child ended with its agent, an agent counting its
  descriptors, 10,000 bytes of output captured, how many agents fit with and without that, the power source, no connection of another
  process readable, and a 429 after 120 requests.
- **`tests/files_vectors.tcyr`** (203 → 222): the instruction against the loop at every length from 8 to 130 and at four longer ones, on rows of all 1, all
  255, both in turn and mixed values; which processors have it; and the answer without it.
- **`tests/mcp_pin.tcyr`** (237 → 284), **`tests/files.tcyr`** (303 → 322), **`tests/http.tcyr`** (117 → 121): the stricter parser, and what it makes
  of an older daimon's stores.
- **`tests/mcp.tcyr`** (106 → 108): what follows a `#` in a callback URL. ⚠ One expected value was turned round:
  `http://127.0.0.1#@evil.test/` is allowed where the list names 127.0.0.1, and was refused. A host ends at a `#` (RFC 3986 §3.2), and the
  added checks ask sandhi's parser, which the connection uses, for the host it reads there.
- **`tests/agent.tcyr`** (212 → 216): a pause or a resume of a process that is not there is an error and changes no status.
- **`tests/syscall_portability.tcyr`** (46 → 57): a client's address read over a real connection, a hundred times, keeping nothing of the heap, and
  what each answer of agnos's tree signal means.
- **`fuzz/json_strings.fcyr`** (16,000 → 26,000 cases): bytes that are not UTF-8 refuse a body and no others do, by a check of the harness's own, and
  a line an older daimon wrote comes back with the bytes it had.
- **`tests/smoke.sh`** (300 → 310): a raw tab and a byte that is not UTF-8 are 400, an MCP server's error with either is told, and the
  121st request of a minute is refused to one address and not to another.

### Security

`docs/audit/2026-12-24-agnos-adoption-and-parser-audit.md`: the pin store against the stricter parser, what agnos closed, and what is left. The
last open findings of the AGNOS platform audit are closed. AG-1 (a connection belongs to its process) and AG-8 (connections from the
network are accepted: 100 of 100, where 8 of 20 were) were measured. VULN-007 was looked at again, as every `2.x.0` asks, and
its gates are all still closed.

### Documentation

- ADR-007 and ADR-010 say what AGNOS does now, as do the API guide, the overview, `SECURITY.md` and `CLAUDE.md`.
- **The roadmap**: the adoption of agnos 1.57.7, the vector pass and the request-body cost are done and gone from it. Caller identity
  is 2.7.x, where 2.6.x stood. What daimon still wants from agnos is a list of four.
- selah's filing says what it waits for.

## [2.5.6] - 2026-11-08

**A question answered by meaning, from a table of word vectors, on every target, with nothing called.** crab's filing is closed and
archived: every item it lists is answered. What it did not ask for is on the roadmap: this is word vectors, not a sentence model, and no
table ships on an agnos image yet. Most of 2.8.x's serving items are done, and a new smoke check found that a JSON-RPC error
from an external server had never worked as documented. **2,172 tests** across 22 suites, **300 HTTP smoke checks** (26 new)
and 10 fuzz harnesses, all green on Linux. On a real aarch64 kernel: all 2,172 checks and the binary's 20-check smoke. The AGNOS guest
test passes 120 checks on agnos 1.57.17 (61 + 59; three new), ranking by meaning among them. fmt, lint and vet are clean; x86_64,
aarch64 and agnos build; `cyrius.lock` verifies 93 of 93.

### Added — ranking by meaning (crab's item 5, ADR-010's second addendum)

- **`serve --index-vectors FILE`**, and `GET /v1/files?q=receipt` finds a file about an `invoice` that never says the word. `why`
  says *"Close in meaning to the question (0.64)"*, and never that a file contains a word it does not. `cost.method` says which
  ran: `vector + words + name`, `vector + name` without `--index-content`, `words + name` when no word of the question is in
  the table or there is no table. `cost.vectors` names the table.
- **`daimon vectors build SRC OUT [--top N] [--name NAME]`** turns GloVe, word2vec or fastText text into the table, once, on any machine.
- ⛔ **Nothing is called.** A file's vector is arithmetic over a table in memory, in the walk's slices: no model server, no socket,
  no fork. So it pauses on battery, allocates nothing per file, and runs on agnos, where no model server exists.
- ⛔ **A trained embedding, not a hash of a word's bytes**, which is what the filing faults RAG for. Measured on GloVe at 100
  dimensions: `invoice` and `receipt` 0.639, `invoice` and `banana` 0.069.
- **What it is not**: a sentence model. A file's vector is the weighted sum of its words', the first 256 distinct ones of its first
  64 KB, so it says what a file is about and nothing about word order.
- **A table that is absent or damaged stops `serve`**, each with its own message. A flag that named a table and got words
  would be worse than no flag.
- **A similarity means nothing by itself** (the same 0.5 is one question's best and another's average), so a file must stand two
  deviations above what this question scores against the whole index, be at least 0.25 similar, and be among the best 64.
- **Status** adds `vectors`, `vectors_model`, `vectors_dims`, `vectors_words`, `vectors_files`. While reading, `progress.phase` is
  `embed`, and `progress.total` is now the files left to read, which is the canvas's *"251 / 812"*. It was a count of
  something else before.
- **`index` is format 3**: a 2.5.5 file is dropped and rebuilt, once. Moving to another table does the same.

### Added — serving hardening (roadmap 2.8.x)

- **An answer has a deadline** of 10 s on Linux, 30 s on agnos. daimon writes every answer itself now (the same bytes as sandhi's, which
  `tests/http.tcyr` compares), one write offering at most 64 KB. Before, a client reading a trickle of a large answer held the
  loop for as long as it liked, each write that made progress restarting `SO_SNDTIMEO`.
- **`serve --mcp-callback-host HOST`** (repeatable): where daimon may forward, checked at registration and at each forward. With none, any
  http(s) host, as before.
- **A digest or a word read through a swapped directory** is refused on Linux (2.5.4 audit R-3): `openat2` with `RESOLVE_BENEATH |
  RESOLVE_NO_SYMLINKS`, beneath each root, so a link above a root, which is the operator's, still works.
- **nein's live readers run in a child** when an operator has opened them, each waiting on `nft` for up to 60 s. `nein.live.read` is audited
  first.
- **CI and the release workflow verify with `cyrius deps --locked`**, which also re-resolves each tag. Rehearsed in CI's steps: it
  fails on a tampered file, an extra file and a tampered lock, as `--verify` does.

### Fixed

- **A JSON-RPC error from an external server was never the `isError` result the API guide promises.** sandhi counts one as a failed call,
  so each became a 502, and a resource or prompt read lost the server's code. bote's consumer audit reported the branch dead, and it was.
  The JSON-RPC error is now looked for first.
- **That error's content block said `"type":"text/plain"`**, which MCP does not define. It says `"text"`.
- **Its message was escaped twice**: sandhi answers the value as it stands in the JSON. Read with the typed parser now.

### Measured, nothing to change

- **The agent-frame arena** (2.5.1 lead) has a high-water mark: after frames rising to the cap, 200 of the largest grow daimon by 0 bytes.

### Changed — dependency pins

| dep | was | now |
|---|---|---|
| nein | 1.9.1 | **1.9.3** |

nein 1.9.3 validates each rule against its table's family and its base chains' hooks: what is refused now is what nft always refused at
apply. No contract change, and nein's own pins now match daimon's in full. Every other pin is still its repo's latest tag.

### Fixed before shipping

- **The first callback host check parsed the URL itself**, taking the host after `@`. sandhi, which connects, has no userinfo, so
  `http://evil.test:80@127.0.0.1/` passed a list of `127.0.0.1` and would have connected to `evil.test:80`. It asks sandhi's parser now.
  Found reading sandhi after the research (CVE-2025-68458, CVE-2026-25960). (SV-1)
- **Among fewer than 32 files, nothing matched by meaning**: a sample of five cannot stand two deviations above its own mean. (WV-1)
- **A file 0.08 similar was called close.** The floor is 0.25. (WV-2)
- **One large write on a stream was not bounded by its timeout**, seen as a 40 s write on AF_UNIX. (SV-2)

### Tests

- **`tests/files_vectors.tcyr`** (new, 203): the number parser, the builder, tables that are short, long, flipped, and well-formed under a digest
  they pass, meaning-only hits by name, a restart, a change of table, names alone, and nothing allocated by a re-walk or a comparison.
- **`tests/mcp_builtin.tcyr`** (new, 24): what waits and what answers on the loop, against nein's own classes.
- **`tests/http.tcyr`**, **`tests/mcp.tcyr`**, **`tests/ipc.tcyr`**, **`tests/files_search.tcyr`**: the deadline over real TCP, the URL bypasses, the arena, a
  swapped directory and a link above a root.
- **`fuzz/files_vectors.fcyr`** (new, 44,000 cases): noise as numbers, lines, sources and tables, and tables lying under a digest they pass.
- **`tests/smoke.sh`** (274 → 300): by meaning against the linked binary, the relayed error on both paths, the host list. **`tests/agnos/`**: ranking by
  meaning on the released kernel, with daimon's arguments now passed as an argv (a line past 127 bytes answers -6).
- **Mutation**: 19 of 19 against the code as shipped. Another showed a check that could never fail, and it was removed.

### Performance

`BENCHMARKS.md`, 2.5.6. 27 of 36 rows within ±2.0% of 2.5.5, 10 interleaved runs, load 0.8–1.3. With a table of 100 dimensions over 41,200 files:
a question gains about 9 ms (`files_vector_stage_41k_100d` 8.62 ms), a walk 12.32 → 15.71 s, RSS 75 → 95 MB, and `/v1/health` during the walk stays at
p99 3.41 ms (3.35 without).

### Security

`docs/audit/2026-11-08-word-vectors-and-serving-audit.md`: the table as a parsed file (the GGUF CVE class), a symlink swapped in after the walk, a slow
reader, and URL parser disagreement. Residuals are listed there.

## [2.5.5] - 2026-11-06

**A question in words answered with ranked files; a consumer that accepts a tool definition for itself,
gated through t-ron.** Thoth's filing is closed and archived. Crab's stays open: every item it lists is
answered, but it asks for ranking by meaning, and this ranks by words. **1881 tests** across 20 suites, **274
HTTP smoke checks** (41 new) and 9 fuzz harnesses, all green on Linux. On a real aarch64 kernel: all 1881 checks and
the binary's 20-check smoke. The AGNOS guest test passes 117 checks on agnos 1.57.17 (61 + 56; eleven new), real t-ron
verdicts among them. fmt, lint and vet are clean; x86_64, aarch64 and agnos build; `cyrius.lock` verifies 93 of 93.

### Added — ranked file search (crab's item 5, ADR-010)

`GET /v1/files?q=paid+invoices+last+month`. It is local: no byte leaves daimon.
- ⛔ **It ranks by words, not by meaning, and every answer says so** (`cost.method`). `invoices` finds
  `invoice`, and `receipt` does not. No local embedding model exists to rank by meaning, and a hash of a
  word's bytes is not an embedding, so daimon did not ship one and call it that.
- ⛔ **Content is a second opt-in**, `serve --index-content`. `--index-root` alone searches names. With content,
  a local process can ask whether a file it could not open holds a word.
- **Each result carries** its rank and score, `why` as a sentence built from what matched, and the tags and
  smart folders it appears in. **The answer carries** facets (`kind`, `date`, `size`, `location`), each with a
  `query` to refine by, duplicates among the results, and `cost`: the time, the hits and the method.
- **New query keys**: `q`, `kind`, `max_size`. A window in words (`last week`) is understood. `POST
  /v1/files/smart` saves a question as a folder.
- **An inverted index in the generation**, BM25 in integers, with a name match worth more than saying a word
  often, and more of the question's words ranking first. A query costs what its words' postings cost, not the
  size of the disk. Like the walk it runs in slices and allocates nothing per file, and an unchanged file keeps
  its postings, so a re-walk reads only what changed. `index` is format 2: a 2.5.4 file is dropped and rebuilt.
- Content is the first 64 KB of a file with no NUL in its first 4 KB, so a PDF is found by name alone. 256
  distinct words are kept per file. Stemming is English.

### Added — a consumer accepts for itself (thoth's item 4, ADR-009's addendum)

- **`daimon consumer add|remove NAME`**: a token of 256 bits, shown once. Only its digest is kept, in
  `<data_dir>/mcp/consumers`, read for each use, so a removal takes effect at once.
- **`POST /v1/mcp/tools/{name}/accept` with `Authorization: Bearer`** and `{"definition_sha256":"…"}`. It moves no
  pin: the tool reads `accepted` for that consumer and `changed` for everyone else. It must name the digest it
  reviewed, so a swap landing in between answers 409, unread. It is audited `mcp.pin.accept.consumer`.
- **`GET /v1/mcp/tools` with the token** adds `accepted_sha256` and `accepted_at`. A wrong token is 401, never
  read as no token. Acceptances outlive a restart, in the store.
- **Every accept passes t-ron, and fails closed.** `serve --tron-policy FILE` names its policy, by consumer, over
  the action `mcp_accept.<tool>`. With none nobody may accept, a `FLAG` is not an accept, and a policy t-ron refuses
  stops `serve`. t-ron reads the definition as well: a description it takes for a prompt injection cannot be accepted.

### Changed — dependency pins

| dep | was | now |
|---|---|---|
| t-ron | not a dep | **2.2.5** |

- **t-ron 2.2.5** renames `agent_policy_new` and `policy_engine_new`, which collided with nein's in one global scope:
  a compile error by arity, and, for the second, a silent replacement of a hashmap by a vec. It also moves
  bote-core to 3.8.15, the same bote as daimon. Every other pin is still its repo's latest tag.

### Fixed before shipping

- **A check of a token allocated 64 KB** on an allocator that never frees, so a caller with no token could grow
  daimon by about 8 MB a minute. A kept buffer, and a refused token allocates nothing. (C-1)
- **A bad consumers file read as an empty one**, so adding one consumer to a symlinked or oversized file would have
  erased the others: an absent thing and a bad thing given one answer, again. (C-2)
- **`next_offset` was 0 when a page ran out of the heap**, so a client would have stopped at page one.
- **t-ron's prompt-injection check was not in `tron_check`**, whose scanner looks for SQL, shell, template and path
  injection: the attack this gate exists for would have passed it. `_pin_gate` calls `injection_detector_check` too.
- **A map lookup per word** cost more than the rest of tokenizing. A stop word is now checked the first time a file
  says it. **`--index-content`'s reserve** was 98% full at 41,200 files of 200 words, and is doubled on Linux.

### Tests

- **`tests/files_search.tcyr`** (new, 247): stemming and the hash against published vectors, names alone and with
  content, the order of a ranking and not only its members, windows, every facet's query against the count it shows,
  pages, a sort stopped at every chance, a re-walk that neither loses nor doubles a posting, a restart, and postings that
  lie under a passing digest. Mutation: a sort that drops a bit fails it; one that only rescans is equivalent, and survives.
- **`tests/mcp_pin.tcyr`** (159 → 237): consumers, 200 refused tokens allocating nothing, a file that is a link or too
  large, isolation between consumers, a stale review, and **real `tron_check` verdicts**: no policy, a consumer it does
  not name, a tool it denies, a prompt injection, a payload injection, a name it will not judge.
- **`fuzz/files_search.fcyr`** (new): noise as content and as a query, every question leaving no score behind, and corrupted
  postings, which must be refused or harmless.
- **Smoke** (233 → 274): 18 on consumers and the gate, and 23 on search, through the real routes and a real restart.
  **AGNOS guest** (+11): search on the real kernel, and the gate: a wrong token, a stale digest, an allow, and
  `accepted` read by that consumer alone.

### Sizes and performance

| target | 2.5.4 | 2.5.5 | |
|---|---:|---:|---:|
| x86_64 | 2,489,760 | 2,636,472 | +5.9% |
| aarch64 | 5,475,408 | 5,749,088 | +5.0% |
| agnos | 2,398,280 | 2,549,096 | +6.3% |

2.5.4 against 2.5.5, both on cyrius 6.7.18: 20 interleaved runs with the order alternating, medians, at a load average
of 1.6–3.6, which rose near the end. 28 of the 34 rows are within ±3%, and the binary under the tag is byte-identical to
the one measured. Of the other six:
- ⚠ `files_count_flags_41k` 740 → 798 µs (+7.9%) and `files_list_100_of_41k` 871 → 936 µs (+7.5%) are real: `_fx_match`
  gained two checks, for `max_size` and `kind`, on every record.
- `trace_id_hex` 45 → 50 ns (+11.1%, spreads 7% / 12%), one of the rows that has moved at each release, in code that did
  not change. `files_find_in_41k` −5.1%, `rag_chunk_5k_chars` +3.8% and `mcp_register_100_tools` +3.2% are inside their
  spreads.

New rows: a question with one hit over 41,200 files 11.5 µs, a word in most of them (35,000 hits) 10.7 ms, which is
the worst a question costs the loop at that size; 64 KB tokenized 653 µs; a refused token 7.5 µs.

**Under load**, in a scratch copy with only the rate limit lifted, on tmpfs: 41,200 files of 200 words each, 161 MB, read
to `fresh` in 3.13 s, with `/v1/health` at p99 3.02 ms and max 3.93 ms, against 0.21 and 2.21 with no index. 8.2M
postings and 103 MB of RSS. Questions with 1,300 to 2,600 hits answered in 3–6 ms. A restart serves that index in 358
ms. See BENCHMARKS.md.

## [2.5.4] - 2026-11-06

**Tool definition pins, a file index with tags, ratings and smart folders, bote 3.8.15 and agnos
1.57.17.** Items 1–3 of thoth's filing and M7 of crab's. **1556 tests** across 19 suites, **233 HTTP smoke checks** (80 new) and 8 fuzz harnesses, all green on
Linux. On a real aarch64 kernel: all 1556 checks and the binary's 20-check smoke. The AGNOS guest test
passes 106 checks on agnos 1.57.17 (61 + 45; eleven new). fmt, lint and vet are clean; x86_64, aarch64
and agnos build; `cyrius.lock` verifies 91 of 91.

### Added — tool definition pins (thoth's filing, ADR-009)

An MCP tool's description is read by a model as guidance, so swapping one after it was approved is
prompt injection with an approval already granted. A client that pins definitions had nothing to
repair from when it lost its pins. `GET /v1/mcp/tools` now gives it that.
- **Each entry carries** `definition_sha256`, `pin_state` (`pinned`, `changed`, `unpinned`),
  `pinned_sha256`, `pinned_at` and `pin_from_store`, builtins and externals alike. `pins` says what the
  store is (`loaded`, `new`, `rejected`, `unavailable`) and whether it lasts (`durable`).
- **The digest covers the bytes a client receives**: SHA-256 over `name \0 description \0 inputSchema`,
  which is thoth's form. bayan's compact text is a fixed point, so a client that re-serialises the
  schema gets the same bytes. `tests/mcp_pin.tcyr` holds vectors computed by Python's hashlib, the smoke
  checks the running binary against `sha256sum`, and `fuzz/tool_pin.fcyr` makes 80,000 draws of documents
  and numbers, of which none that bayan accepts moved.
- **A pin is the first definition daimon saw, and a registration cannot move it.** A later one that
  differs is served, marked `changed`, audited `mcp.tool.changed`, and the registrant is told (`201
  {"ok":true,"pin_state":"changed"}`). Deregistering keeps the pin, and so does a restart.
- **A registration now leaves a record**: `mcp.tool.register`, `mcp.tool.deregister`.
- **A builtin's pin follows the binary**, audited `mcp.pin.builtin.moved`.
- **`POST /v1/mcp/tools/{name}/accept` moves a pin, and is refused** (403, `mcp.pin.accept.deny`), as
  `nein_allow` and `libro_retention` are, unless the operator passes `serve --mcp-pin-accept`.
  Per-consumer acceptance through t-ron needs caller identity (roadmap 2.6.x), so thoth's item 4 stays open.
- **The store is `<data_dir>/mcp/toolpins`**, one JSON line per pin under a whole-file SHA-256. A file
  that fails any check is refused whole, left untouched as evidence, and never written over.
- Past 1,024 pins, or for a name over 256 bytes, a tool is served `unpinned`, not refused: the table
  fills through the same unauthenticated route, and refusing would let a flood deny tools across restarts.

### Added — the file index (crab's filing, items 1–4, ADR-010)

`/v1/files`: an index of the files under the operator's roots, with tags, ratings and smart folders,
surviving a restart. Item 5, ranked search, is crab's next release and is on the roadmap.
- ⛔ **It is off unless the operator passes `serve --index-root DIR`.** The API has no caller
  authentication until 2.6.x, so anything local can read what the index holds. With no root it is
  `none`, nothing is reserved and nothing is written. A path outside the roots is refused, and every
  route here refuses a browser, reads included.
- **The walk runs on the loop, in slices** of 3 ms or a count of steps, so no thread and no process slot.
  Numbers under *Performance*. It follows no symlink, and passes over hidden directories, `/proc`, `/sys`,
  `/dev`, `/run`, its own data directory, and any name that is not UTF-8, counting what it skips.
- **Two generations are reserved at open.** A walk fills the one not being served, so a query never sees
  half of one, and neither a walk nor a client polling allocates. `tests/files.tcyr` checks both with
  `alloc_used`. A re-walk runs at start, hourly and on request, for a path or everything.
- **Duplicates compare a whole SHA-256 of the whole content**, because crab offers to delete them. Only
  files sharing a size are read, and a digest is reused while path, size and mtime match.
- **`GET /v1/files/index`** tells apart `none`, `building`, `catching_up`, `paused` and `fresh`, with
  progress. A job pauses on battery on Linux. On AGNOS `power` is `unknown` and a walk runs: the kernel
  has no power source to read (filed with agnos, 2026-11-06).
- **Queries are query-string text**, shared by `GET /v1/files` and saved smart folders, and an unknown key
  is refused. Filters: `tag` (exact), `untagged`, `unrated`, `rating`, `duplicates`, `under`, `ext`,
  `min_size`, `newer_days`, `older_days`. Answers are paged and bounded, and built in a kept buffer.
- **Tags and ratings** per file, batched up to 256 paths a request, with counts and suggestions drawn from
  what a folder's files carry. **Six smart folders ship** as queries, with counts. Crab's canvas names them
  and defines none, so "Large & old" and "Raw only" are daimon's reading, and saving a query replaces one.
- **What a person gave is a journal** (`<data_dir>/files/meta`), synced per request: a line that cannot be
  read costs only itself, the file is then not rewritten, and a restart compacts it. **`index` is derived**,
  so one that fails a check is dropped and rebuilt, as is one holding anything outside today's roots.

### Added — flags

- `serve --data-dir DIR`: what outlives a restart (default `/var/lib/agnos`). The agent memory store
  follows it.
- `serve --index-root DIR` (repeatable), `--index-max N`, `--mcp-pin-accept`.

### Changed — dependency and kernel pins

| pin | was | now |
|---|---|---|
| bote | 3.8.9 | **3.8.15** |
| agnos, in the guest test | 1.57.14 | **1.57.17** |
| gnoboot, in the guest test | 0.7.2 | **0.9.0** |

Every other pin was already its repo's latest tag, and cyrius 6.7.18 is the latest. The lock moves by
two lines, re-resolved from an empty `lib/`.

- **bote 3.8.15** (3.8.10 – 3.8.15). JSON Schema keywords in bote's dispatcher, which daimon does not use.
  **Of the 114 bote functions reachable from what daimon calls, none changed.** 71 others did, 257 were
  added and 4 removed, and the binary grows by what comes in with them (see *Sizes*). nein 1.9.1 asks for
  bote-core 3.8.9, and daimon's root pin wins, as `cyrius deps` notes.
- **agnos 1.57.17**: `rename#31` replaces an existing file on ext2, crash-atomically. A store is written
  more than once, so it needs this: on 1.57.14 the guest test's second write failed, and the store said
  `unavailable`, as designed. daimon does not work around it with an unlink, which would give up crash
  atomicity. ⚠ **Tool pins and the index need agnos 1.57.17 to keep updating**; on an older kernel they
  say what will not last, and everything else runs as before. Both releases' hashes match their
  `SHA256SUMS`.

### Fixed before shipping

- **An empty pin store read as no store**, so truncating it reset every pin to a first sight and wrote
  over the evidence: the hole thoth filed, reopened by the fix for it. `tests/mcp_pin.tcyr` found it on
  its first run. (TP-1)
- **A snapshot offset near 2⁶³ wrapped its bounds check.** The first test used 2⁴⁰ and passed on the wrong
  code; review found it. (FX-1)
- **`meta` had no size bound**: re-tagging one file appends, so a local caller could grow it at about
  34 MB a minute. It stops at 64 MiB, answers 409, and a restart compacts it. (FX-2)
- **A file name that is not UTF-8 would have broken every page holding it** for a strict client. (FX-3)
- ⚠ **16 assertions in the new suites passed vacuously.** `strstr` answers an index or -1, and they tested
  `!= 0`. The file index's held. The pin suite's did not, because they passed a `Str` where a C string
  goes, which the vacuous check had hidden; the smoke had checked the same manifest through `grep`, so no
  shipped behaviour was wrong. All 16 are fixed, and a mutation in a scratch copy shows one failing.

### Security

See [the audit](docs/audit/2026-11-06-tool-pins-and-file-index-audit.md). Open by design until 2.6.x: any
local process can read and edit the index once an operator names a root (R-1, R-2).

### Tests

- **`tests/mcp_pin.tcyr`** (new, 159): the digest against hashlib's vectors, the schema's fixed point, a
  registration against its pin, a deregistration, a restart, a builtin, accepting, the limits, and each way
  a store is refused, with the file compared byte for byte to show nothing wrote over it.
- **`tests/files.tcyr`** (new, 303): a real tree with a real FIFO and symlinks, a name that is not UTF-8,
  duplicates, tags and exact matching, ratings, every query key and refusal, pages, smart folders, a restart,
  a re-walk, a scoped re-index, pausing on battery, the journal's bound, damaged journals and indexes
  including offsets that lie under a passing digest, a root narrowed by the operator, and `alloc_used`.
- **`fuzz/tool_pin.fcyr`** (new): the schema's fixed point over generated documents and numbers, two
  spellings of one schema, and `_pin_load` on noise, with guards that fail if a property ran on nothing.
- **Smoke** (153 → 233): 28 on pins, with `sha256sum` as the other client and a real restart of the process,
  and 52 on `/v1/files`, through every route. **AGNOS guest** (+11): both features on the real kernel,
  through its own `getdents#29`, `lstat#102` and `rename#31`.

### Sizes and performance

| target | 2.5.3 | with bote 3.8.15 alone | 2.5.4 | |
|---|---:|---:|---:|---:|
| x86_64 | 2,269,352 | 2,402,376 | 2,489,760 | +9.7% |
| aarch64 | 5,054,280 | 5,404,400 | 5,475,408 | +8.3% |
| agnos | 2,177,872 | 2,315,008 | 2,398,280 | +10.1% |

Most of it is bote: 133,024 of the 220,408 bytes on x86_64.

2.5.3 against 2.5.4, both on cyrius 6.7.18, `tests/daimon.bcyr` and `tests/rag_ingest.bcyr`: 20
interleaved runs with the order alternating, medians, at a load average of 1.6–2.7. 27 of the 29 rows
are within ±2.0%. The other two are the rows that moved at 2.5.1 – 2.5.3, in code that did not change:
- `config_default` 93 → 102 ns (+9.7%, spreads 22% / 11%);
- `trace_id_hex` 50 → 46 ns (−8.0%, spreads 8% / 7%).

Five new rows, among them `mcp_definition_sha256` at 973.5 ns, and over 41,200 records:

| query | cost |
|---|---:|
| by flags (`untagged=1&unrated=1`) | 762 µs |
| by 8 extensions | 3.14 ms |
| a page of 100, counting every match | 882 µs |

The extension row found its own fix: comparing a first byte first took it from 8.46 ms to 3.14 ms
(−63%; 7 interleaved runs, load 1.9–2.5, spreads 5% / 6%).

**The index under load**, in a scratch copy with only the rate limit lifted, on tmpfs, at a load average
of 2–4. `/v1/health` while a job ran, against p99 0.23 ms and max 1.88 ms with no index:

| job | to `fresh` | RSS | p99 | max |
|---|---:|---:|---:|---:|
| 41,200 small files | 0.69 s | 31 MB | 1.21 ms | 3.99 ms |
| one directory of 60,000 entries | 0.30 s | 29 MB | 3.81 ms | 7.51 ms |
| 1.3 GB read for digests | 4.55 s | 21 MB | 3.11 ms | 5.36 ms |

A restart serves the 41,200-file index in 92 ms. See BENCHMARKS.md.

## [2.5.3] - 2026-11-04

**bote 3.8.9 and nein 1.9.1.** **1094 tests** across 17 suites, **153 HTTP smoke checks** (two new)
and 7 fuzz harnesses, all green on Linux. On a real aarch64 kernel: all 1094 checks and the binary's
20-check smoke. The AGNOS guest test passes 95 checks on agnos 1.57.14 (61 + 34). fmt, lint and vet
are clean; x86_64, aarch64 and agnos build; `cyrius.lock` verifies 91 of 91.

### Changed — dependency pins

| dep | was | now |
|---|---|---|
| bote | 3.8.0 | **3.8.9** |
| nein | 1.9.0 | **1.9.1** |

Every other pin was already its repo's latest release. bote is 3.8.9 by choice, though a 3.8.10 tag
exists; 3.8.9 is also the bote that nein 1.9.1 pins. nein 1.9.1 pins the same 6.7.18 set as daimon
(bote-core 3.8.9, libro 2.11.3, majra 2.13.0, sigil 3.13.15, patra 1.16.6). The lock moves by four
lines, two commit pins and two bundle hashes. It was re-resolved from an empty `lib/`, and a second
resolve leaves it byte-identical.

- **bote 3.8.9** (3.8.1 – 3.8.9). Most of it is in bote's dispatcher, which daimon does not use:
  titles, icons and instructions, multi round-trip requests, input schemas compiled from JSON and
  judged (composition keywords, a work budget), output schemas on bote's own tools, and a request
  that names a key twice refused with `-32600`. What reaches daimon:
  - **A libro error result has no `structuredContent`** (3.8.5). It is
    `{"content":[{"type":"text","text":"{\"ok\":false,…}"}],"isError":true}`. Through 3.8.4 the error
    object was also its `structuredContent`, which the tool's new outputSchema refuses. A success
    still carries both. daimon passes the result through as it is.
  - **`jsonx_get_raw`'s key scanner**, which daimon uses to take `arguments` out of a call's body
    and to read a builtin result's `content`, now matches an escaped key of 256 bytes or more as it
    decodes, and allocates nothing (3.8.2). daimon has already parsed the body with bayan, which
    refuses a key named twice at any depth, so the two read the same members.
- **nein 1.9.1**: nein now validates only what nft can parse. No contract change: the gate, the
  tool classes and the tool table are as in 1.9.0. For `nein_validate`, the one nein tool daimon
  runs:
  - a `table` or `chain` that is an nft keyword (`fwd`, `log`, `ip`, …) or starts with a digit or
    `-` answers `invalid 'table' name` / `invalid 'chain' name`;
  - an IPv6 address of six groups and a dotted quad with no `::` is refused.

  Interface names are quoted where they render as values. Each of these failed at apply before;
  none was an injection.

### Changed

- `_mcp_wrap_builtin`'s comment (`src/api_mcp.cyr`) said libro's tools return bare JSON, which has
  not been true since bote 3.4.10. Every builtin returns a full MCP result, so the function wraps
  none of them. No code change.
- `docs/guides/api.md` said the same thing. Its `libro_verify` example showed `"isError":false`,
  where daimon answers `"structuredContent":{"ok":true}`. Both are corrected, and `nein_validate`'s
  row lists `table` and `chain`.

### Tests

- Two smoke checks (151 → 153), each of which fails on 2.5.2's binary:
  - `nein_validate` with `"table":"fwd"` answers `invalid 'table' name`. 2.5.2 answered `valid`,
    which nft would have refused at apply.
  - `libro_proof` past the chain's end answers bote's error result whole and once, with no
    `structuredContent`. 2.5.2's result carried it.

### Sizes and performance

| target | 2.5.2 | 2.5.3 | |
|---|---:|---:|---:|
| x86_64 | 2,177,168 | 2,269,352 | +4.2% |
| aarch64 | 4,912,960 | 5,054,280 | +2.9% |
| agnos | 2,089,800 | 2,177,872 | +4.2% |

2.5.2 against 2.5.3, both on cyrius 6.7.18, `tests/daimon.bcyr` and `tests/rag_ingest.bcyr`: 20
interleaved runs with the order alternating, medians, at a load average of 1.9–2.1. 26 of the 29
rows are within ±2.1%. The other three are the rows that moved at 2.5.1 and 2.5.2, the other way:
- `config_default` 86 → 94 ns (+9.3%, spreads 3% / 2%);
- `trace_id_hex` 46 → 50 ns (+8.7%, spreads 2% / 10%);
- `rag_chunk_only_5k` 565.5 → 528 ns (−6.6%, spreads 9% / 5%).

No benchmark calls bote or nein code, and no daimon code on a measured path changed.

## [2.5.2] - 2026-11-03

**nein 1.9.0 and bote 3.8.0; nein's live readers are gated with the rest; on AGNOS an agent's argv
passes as it is and a full process table is capacity; the roadmap is rewritten.** **1094 tests**
across 17 suites, **151 HTTP smoke checks** (four new) and 7 fuzz harnesses, all green on Linux. On
a real aarch64 kernel: all 1094 checks and the binary's 20-check smoke. The AGNOS guest test passes
95 checks on agnos 1.57.14 (61 + 34; three new). fmt, lint and vet are clean; x86_64, aarch64 and
agnos build; `cyrius.lock` verifies 91 of 91.

### Changed — dependency pins

| dep | was | now |
|---|---|---|
| nein | 1.8.1 | **1.9.0** |
| bote | 3.7.5 | **3.8.0** |

Both are pinned to cyrius 6.7.18 and agree with daimon's other pins: nein 1.9.0 pins bote-core
3.8.0, libro 2.11.3, majra 2.13.0, sigil 3.13.15 and patra 1.16.6. bote's full bundle still defines
every top-level name of its core one (572 names), so daimon still vendors it once.

- **bote 3.8.0** (3.7.6, 3.7.7, 3.8.0): output schemas, progress and cancellation, all in bote's
  dispatcher, which daimon does not use. The functions daimon calls (`libro_tool_*`, the web
  handlers, `jsonx_get_raw`) are unchanged, and so are their results.
- **nein 1.9.0** (1.8.2, 1.9.0): see *Security*. Once a tool is permitted, its arguments must be one
  JSON object with plainly spelled, unique keys and `port` a plain integer (1.8.2); `nein_diff`
  reconciles only the chains the target declares (it emptied other tenants' chains, 1.8.2); `nft`
  runs in a child that is killed after 60 s. No new tools; names and descriptions are unchanged.

### Security — nein's gate, migrated

- **nein 1.9.0 changed the gate's contract.** A tool runs only when the host's gate answers
  `NEIN_GATE_PERMIT`; any other answer denies. daimon's gate answered `1`, so on 2.5.2's first
  build every nein tool, `nein_validate` included, answered `access denied`. It fails closed, and
  **no test noticed**: nothing exercised a nein tool. With the old answer put back, a scratch build
  answered `nein_validate` with `access denied: tool gated by host policy`.
- **The live readers are refused too.** `nein_status`, `nein_list` and `nein_diff` run `nft` as
  root and return the live ruleset (set elements, allowed sources, comments). 2.1.8 – 2.5.1 answered
  them to any caller of the unauthenticated API as "read-only". nein 1.9.0's migration guide, which
  names daimon, says to permit them only to callers allowed to see the ruleset; daimon cannot tell
  callers apart. The gate now classifies with `nein_tool_class(nein_tool_index(name))`:
  `NEIN_TOOL_OFFLINE` (`nein_validate`) runs; `NEIN_TOOL_READS_LIVE` and `NEIN_TOOL_MUTATES` are
  refused and audited `nein.gate.deny`, until caller authentication (roadmap 2.6.x). An operator
  can reopen each, `_nein_live_reads_enabled` and `_nein_admin_enabled`. Measured: `nein_validate`
  with `{"protocol":"tcp","port":22}` answers `valid`; the other five answer the refusal.
- `nein_mcp_set_gate` answers 1 when nein refuses the gate (one per process, since 1.9.0); daimon
  warns and audits `nein.gate.install.fail`. nein then runs only offline tools.
- **New smoke checks**: `nein_validate` runs, `nein_status` and `nein_allow` are refused, and the
  refusals are on the audit chain (147 → 151).

### Changed — AGNOS: argv and the spawn's reason (agnos audit AG-10, AG-11)

- **An agent's argv passes as it is.** daimon starts an agent with `sys_spawn_argv`
  (`SPAWN_F_ARGV`, agnos 1.57.6): `<exe> --agent-id <id> --agent-name <name>` as five arguments,
  1024 bytes in all. A name with a space starts (the guest test's fixture prints `--agent-name two
  words (argc 5)`); a start over 1024 bytes answers 422. Through 2.5.1 the line was split on spaces
  and stopped at 127 bytes, so a name with a space answered 422.
- **A full process table is capacity.** Since agnos 1.57.6 `spawn_path`#43 says why it refused.
  `-SPAWN_E_NOPROC` (the machine's 16 slots) and `-SPAWN_E_NOMEM` answer **503** and the agent keeps
  its status, as a full channel table has since 2.4.1. Through 2.5.1 every refusal was 500 ("its
  process table is full, or it cannot load the executable") and the agent was left FAILED. The rest
  are the executable: 500, FAILED. Measured in the guest test: 12 agents run, and the start past the
  table is refused with code 9 (capacity), the agent still PENDING.
- Tests: the guest program's two-word agent starts and stops, an argument blob over 1024 bytes is
  refused, and the capacity refusal must be `AGENT_OP_CAPACITY`; the HTTP client's two-word agent
  answers 200 and stops (it answered 422). The fixture agent prints its argument count.

### Changed — roadmap

Rewritten: open work only, and the releases ahead renumbered, since 2.5.x became maintenance.
- **2.6.x** caller identity and MCP authentication (P1; was 2.5.x), with everything that waits on
  it: the gated tools, the memory API, registration ownership, task reporting, who may read the audit
  chain.
- **2.7.x** adopting agnos 1.57.7: limits, pause and resume, captured output, the writer's pacing.
- **2.8.x** serving hardening: the whole-answer write deadline, external callback URLs and relayed
  errors (bote's consumer audit), the agent-frame arena lead, the parse cost, detaching nein's live
  readers, `cyrius deps --locked`.
- **2.9.x** the modules without a route; **3.0.0** per-agent arena isolation.
The shipped 2.3.x and 2.4.x narratives and cyrius 6.7.6's pin-move note are gone (the CHANGELOG
holds them). Code and docs that said "roadmap 2.5.x" for identity say 2.6.x.

### Sizes and performance

| target | 2.5.1 | 2.5.2 | |
|---|---:|---:|---:|
| x86_64 | 2,126,880 | 2,177,168 | +2.4% |
| aarch64 | 4,842,200 | 4,912,960 | +1.5% |
| agnos | 2,039,536 | 2,089,800 | +2.5% |

2.5.1 against 2.5.2, both on cyrius 6.7.18, `tests/daimon.bcyr` and `tests/rag_ingest.bcyr`, 20
interleaved runs with the order alternating, medians, at a load average of 1.9–2.9. A first attempt
was discarded: another process took the load to 13 during it, and its spreads were 40–80%. Every row
is within ±2.6% except `trace_id_hex` 52.0 → 47.0 ns (−9.6%, spreads 6% / 4%), which returns 2.5.1's
+10.6% (code placement under dead-code removal), `config_default` 95 → 86 ns (−9.5%, spread 29%),
which moves between sessions, and `rag_chunk_only_5k` 547 → 572.5 ns (+4.7%, spreads 8% / 5%). No
daimon code on these paths changed; the bote and nein bundles move the layout.

## [2.5.1] - 2026-11-03

**`libro_retention` is gated shut, and cyrius 6.7.9 → 6.7.18 with every dependency at its latest
release** (nein 1.8.1 and bote 3.7.5 by choice: newer tags of each are in progress). **1094 tests**
across 17 suites (seven new), **147 HTTP smoke checks** (three new) and 7 fuzz harnesses, all green
on Linux. On a real aarch64 kernel: all 1094 checks and the binary's 20-check smoke. The AGNOS guest test passes
its 92 checks on agnos 1.57.14, and 6 runs of 6 with QEMU held to 30% of a CPU. fmt, lint and vet are clean; x86_64, aarch64 and agnos
build; `cyrius.lock` verifies 91 of 91. ⚠ **bayan 1.11's JSON parser makes daimon's request-body
read about 47% slower** (*Performance*).

### Security — `libro_retention` is refused

Through 2.5.0 any local caller of the unauthenticated API could empty daimon's audit chain: one call
to `libro_retention` with `{"policy":"keep_count","value":0}` answered `"archived":2,"retained":0`,
and `libro_export` then had no entries (measured on 2.5.0). Whoever could reach the API could erase
the record of what they did with it. bote 3.4.10 closed only the form with no `value`.

`libro_retention` is now handled as `nein_allow` / `nein_deny` are: still registered, so the manifest
lists it, and refused with nein's `"access denied: tool gated by host policy"` before bote's handler
runs, audited `libro.retention.deny` (`_mcp_libro_retention`, `src/mcp_builtin.cyr`). It reopens
when daimon has caller identity (roadmap 2.5.x), or for an operator who sets
`_libro_retention_enabled`, as with `_nein_admin_enabled`. The other four libro tools only read.
New smoke checks: the call is refused, the chain keeps its genesis entry, and the refusal is on it.

### Changed — toolchain and dependency pins

| dep | was | now | | dep | was | now |
|---|---|---|---|---|---|---|
| cyrius | 6.7.9 | **6.7.18** | | libro | 2.11.0 | **2.11.3** |
| sakshi | 2.5.8 | **2.5.10** | | majra | 2.12.0 | **2.13.0** |
| bayan | 1.5.13 | **1.11.1** | | bote | 3.4.10 | **3.7.5** |
| sigil | 3.13.11 | **3.13.15** | | samay | 1.2.0 | **1.5.1** |
| ai-hwaccel | 2.4.2 | **2.5.6** | | nein | 1.8.0 | **1.8.1** |

Every pin is at its newest tag except bote (3.7.6 is newer; nein 1.8.2, in progress, moves to it)
and nein (1.8.2 is in progress), and all of them name each other at exactly these versions: nein
1.8.1 pins bote-core 3.7.5, libro 2.11.3, majra 2.13.0, sigil 3.13.15 and patra 1.16.6; samay 1.5.1
pins bayan 1.11.1 and ai-hwaccel 2.5.6. sakshi, sigil and bayan's newest tags are also what cyrius
6.7.18 folds, byte-identical, so the rule to pin the fold's version costs nothing this time. The
toolchain brings sandhi 1.10.9 → **1.13.7**, and libro brings patra 1.16.0 → **1.16.6**. bote is still
vendored once, as `[deps.bote-core]` naming the full bundle (2.5.0).

- **The lock** has 91 entries (was 83): bayan 1.11's bundle includes `lib/unicode/*` (seven files)
  and `lib/ws.cyr`. 10 commit pins, as before. CI's `cyrius deps --no-lock` then `--verify` pass on a
  clean copy.
- **x86_64 and agnos builds now remove unreachable code** instead of NOPing it in place: "2016180
  bytes of dead code eliminated", where 6.7.9 declined ("more than 4096 dead-code runs, the repair
  registry cap"). The compiler audits every surviving function after compaction and refuses to emit
  a binary it corrupted; it emitted these. aarch64 has no compaction yet and grows with the new code.
What the moves carry for daimon:

- **bayan 1.11.1** (six minors; folded into cyrius 6.7.18).
  - **A duplicate key at any depth is refused** (1.11.1), not only at the top level, which is all
    daimon's own check covered. A body repeating a key inside a nested object, MCP `arguments`
    included, is now 400; an agent frame doing so gets `NACK_INVALID`. Measured: `{"name":"x",
    "metadata":{"a":1,"a":2}}` is 400, as is `{"name":"libro_verify","arguments":{"x":1,"x":2}}`.
  - **A number with a leading zero (`01`) is refused** (1.11.1; RFC 8259 §6). Measured: 400.
  - **The parser reads through bounds-checked slices** (cyrius 6.7.18's decision D1): a read past the
    input ends the process (exit 134) instead of reading past the buffer. bayan knows of no such
    read; it fuzzed 60,000 mutated documents. Its stated cost is about 1.5× the parse time
    (*Performance*). daimon's lookups, `obj_get_by_cstr` and the value readers, are unchanged.
  - Its bundle brings `lib/unicode/*` (its markdown parser, which daimon never calls, so DCE drops
    it). `lib/ws.cyr` comes from bote's `ws_server` leaf, which includes it since cyrius 6.7.12.
- **sandhi 1.13.7.** The request-framing checks daimon makes (`content_length`, the CL+TE and TE
  checks) no longer allocate on the global heap: before, 8–16 bytes per request with a body, for good
  (`alloc` frees nothing), and under heap exhaustion a failed copy read as "no such header", so the
  two smuggling guards answered no. A response header holding a NUL is now dropped rather than cut at
  it (`Content-Length\0x: 5` read as `Content-Length: 5`), which reaches the MCP forwards and
  `web_fetch`. The other functions daimon calls are unchanged.
- **bote 3.7.5.** The functions daimon calls keep their signatures and result shapes.
  - `web_fetch` / `web_search` run in a child of their own (3.6.5), with `PDEATHSIG`, and
    `BOTE_WEB_TIMEOUT_MS` (15 s) bounds the whole call: a stuck fetch is an `isError` result at 15 s
    instead of daimon's 504 at 60 s. On Linux that child is a grandchild of daimon's detached call;
    the smoke's "every call's child is reaped" still holds. Pages up to 2 MiB are read (256 KiB
    before). Invalid UTF-8 in a page becomes U+FFFD.
  - The SSRF guard reads a URL's authority as a client does (3.4.15): `http://a@b@127.0.0.1/` and
    `http://0x7f.0.0.1/` passed the literal check before (the resolved-address check still caught
    them, bote says).
  - The libro tools read integer arguments with bote's schema parser (3.4.15): `1e3` is 1000, and a
    non-number is 0. daimon skips bote's schema validation, so this is the only reading. Measured:
    `libro_query` with `"limit":1` returns one entry, with `"limit":"1"` every entry (0 is no limit).
  - The full bundle still defines every top-level name of the core one (536 of 536).
- **samay 1.5.1.** The functions daimon calls keep their signatures.
  - `scheduled_task_transition` stamps `started_at` and `completed_at` (1.4.3), keeping a requeued
    task's first start. daimon stamped `started_at` itself and overwrote it (*Fixed*).
  - Re-registering a node keeps its reservations (1.4.3), which `POST /v1/scheduler/nodes` could
    double-sell before; submitting an existing task id is `Err(1)`.
  - A task with no accelerator need (every daimon task) goes to nodes without an accelerator first
    (1.5.0), so placement changes on fleets that mix in GPU nodes.
- **sigil 3.13.15**, through sandhi's TLS client (https `web_fetch` and MCP forwards): X.509 name
  constraints are checked (CYRIUS-2026-0042, P2), and a CA's commonName is no longer read as a host.
- **sakshi 2.5.10, libro 2.11.3, majra 2.13.0, nein 1.8.1, patra 1.16.6, ai-hwaccel 2.5.6**: nothing
  on daimon's paths changes (sakshi's static data drops from 69 KB to 9 KB).
- **cyrius 6.7.10 – 6.7.18**: none of the meaning changes reaches daimon's code (they concern
  structs, generics, `Str` overload routing, f64 operators and declaration zones, which daimon does
  not use), and none of the new errors has a site. On agnos, a socket write goes through
  `sock_send_dl`#109 where the kernel has it (6.7.11). lint, fmt and vet behave as at 6.7.9 on
  daimon's files; lint still needs `CYRIUS_DCE=0`.

### Fixed

- **A requeued task's start time is kept.** samay 1.4.3 stamps `started_at` itself and keeps the
  first start when a task is preempted and placed again; `sched_task_start` stamped it as well, and
  overwrote it. daimon no longer stamps it. New test (`tests/sched.tcyr`, `sched_requeue`): it fails
  on the old code ("... keeping its first start", 5 ms later) and passes now.

### Changed — tests

- `tests/daimon.tcyr`'s flat-parser group calls bayan 1.11's `bayan_json_get_by_str` /
  `_int_by_str` (the old names are deprecated), and says it is the `json_parse` benchmark's
  baseline, not what the handlers use.
- `src/http.cyr`'s comment on `http_body_json` and the API guide say what bayan 1.11 refuses.
- README, CONTRIBUTING and the quickstart run the suites with `cyrius test tests`: `cyrius tests` was
  removed at cyrius 6.7.12 ("use `cyrius test <dir>`").

### Sizes

| target | 2.5.0 (6.7.9) | 2.5.1 (6.7.18) | |
|---|---:|---:|---:|
| x86_64 | 3,514,176 | 2,126,880 | −39.5% |
| aarch64 | 4,087,280 | 4,842,200 | +18.5% |
| agnos | 3,448,104 | 2,039,536 | −40.9% |

### Performance

2.5.0 (cyrius 6.7.9) against 2.5.1 (6.7.18), `tests/daimon.bcyr` and `tests/rag_ingest.bcyr`, 20
interleaved runs with the order alternating, medians, at a load average of 1.9. **Three JSON
benchmarks are much slower; the rest are within ±3% but for the rows shown.**

| Benchmark | 2.5.0 | 2.5.1 | change | spread 2.5.0 | spread 2.5.1 |
|---|---:|---:|---:|---:|---:|
| json_parse | 443.5 ns | 943.5 ns | **+112.7%** | 3% | 3% |
| http_body_read3 | 1.30 µs | 1.91 µs | **+46.7%** | 2% | 1% |
| mcp_extract_input_schema | 4.71 µs | 6.42 µs | **+36.3%** | 2% | 2% |
| trace_id_hex | 47.0 ns | 52.0 ns | +10.6% | 2% | 4% |
| config_default | 87.0 ns | 94.0 ns | +8.0% | 16% | 3% |
| ipc_frame_roundtrip | 12.36 µs | 12.91 µs | +4.4% | 6% | 5% |
| mcp_register_100_tools | 65.47 µs | 67.67 µs | +3.4% | 21% | 13% |
| scheduler_100_tasks | 336.51 µs | 327.64 µs | −2.6% | 6% | 2% |

- **The JSON rows are bayan 1.11's parser.** `http_body_read3` is daimon's request-body read
  (`http_body_json` and three fields): about 0.6 µs more per request with a body.
  `mcp_extract_input_schema` is a tool registration's. `json_parse` is bayan's flat parser, which
  daimon does not use. The same benchmark binary built with `CYRIUS_DCE=0` is as slow (939 ns), so it
  is not the new dead-code removal. bayan states the cost of its bounds-checked reads as about 1.5×
  the parse time; how much of the rest is its other changes was not measured. daimon cannot pin an
  older bayan on 6.7.18: the snapshot's file is kept whatever the pin.
- **`trace_id_hex` is the dead-code removal**: 47 ns with `CYRIUS_DCE=0`, 52 ns with it, in the same
  build. Code placement, not code. `config_default` moves between sessions without changing (2.4.2,
  2.4.3, 2.5.0).

## [2.5.0] - 2026-11-03

**cyrius 6.6.20 → 6.7.9, the 6.7 language line, and each dependency pin moved with it.** bote 3.4,
which needs 6.7, changes what daimon's web and audit tools do (below). **1087 tests** across 17 suites, **144 HTTP smoke checks** (one new) and
7 fuzz harnesses, all green on Linux. On a real aarch64 kernel: all 1087 checks and the binary's
smoke. The AGNOS guest test passes its 92 checks on agnos 1.57.14. fmt, lint and vet are clean;
x86_64, aarch64 and agnos build; `cyrius.lock` verifies 83 of 83.

### Changed — toolchain and dependency pins

| dep | was | now | | dep | was | now |
|---|---|---|---|---|---|---|
| cyrius | 6.6.20 | **6.7.9** | | libro | 2.10.8 | **2.11.0** |
| sakshi | 2.5.7 | **2.5.8** | | majra | 2.9.3 | **2.12.0** |
| bayan | 1.5.12 | **1.5.13** | | bote | 3.3.17 | **3.4.10** |
| sigil | 3.13.10 | **3.13.11** | | samay | 1.1.7 | **1.2.0** |
| ai-hwaccel | 2.4.2 | 2.4.2 | | nein | 1.7.1 | **1.8.0** |

libro, majra, bote, samay and nein are at their newest tag pinned at or below cyrius 6.7.9 (the
next of each pins 6.7.18), and agree with each other: nein 1.8.0 pins libro 2.11.0, majra 2.12.0,
bote-core 3.4.10, sigil 3.13.11 and patra 1.16.0, and bote 3.4.10 pins the same libro and majra.
ai-hwaccel has no release between 2.4.2 (pinned 6.6.20) and 2.5.0 (6.7.18). The toolchain brings
sandhi 1.10.8 → **1.10.9**, and libro brings patra 1.15.2 → **1.16.0**.

- **sakshi, sigil and bayan are pinned to the versions cyrius 6.7.9 folds**, as at 2.4.4: 2.5.8,
  3.13.11 and 1.5.13, byte-identical to the snapshot's files. Each has newer tags pinned at or below
  6.7.9 (sakshi 2.5.10, sigil 3.13.15, bayan 1.5.14), but `cyrius deps` keeps the snapshot's file
  over a dependency of the same name (`refusing to overwrite stdlib leaf`). Measured with sakshi
  pinned 2.5.10: the lock named 2.5.10's commit and `lib/sakshi.cyr` was still 2.5.8. A newer pin
  would only make the lock misstate the code. libro 2.11.0 asks for sigil 3.13.12, and 6.7.9 now
  says that the root's 3.13.11 wins (`note: sigil 3.13.12 (wanted by libro) not used`).
- **One packaging of bote** (`[deps.bote-core]`, vendored as `lib/bote-core_bote.cyr`). nein pulls
  bote's core bundle, `bote-core`, and daimon pinned the full one, `bote`. Through bote 3.3 the two
  only duplicated functions (249 `duplicate fn` warnings, the last definition winning). bote 3.4
  declares `const BOTE_LOG_LINE_BYTES` in both, and a duplicate `const` is an error: on 6.7.9 the
  build stopped at `lib/bote-core.cyr:88:7: const 'BOTE_LOG_LINE_BYTES' is declared twice`. daimon
  now declares `[deps.bote-core]` with `modules = ["dist/bote.cyr"]`: a root block naming its own
  `modules` replaces a transitive one's, as the `sigil` pin has since 1.4.2, so only the full bundle
  is vendored, and it defines all 321 of the core bundle's top-level names. The 249 warnings are
  gone (x86_64: 253 warnings → 4). `[deps.bote-core]` with `modules = []` did not work: it stops the
  root block vendoring, and nein's selection resolves anyway.
- **The lock**: 83 entries (was 84; one bote file instead of two), 10 commit pins (was 11).
- CI's `cyrius deps --no-lock` then `--verify` work unchanged on 6.7.9 (rehearsed in a clean copy).

What the moves carry for daimon:

- **bote 3.4.10.**
  - **`web_fetch` has an SSRF guard** (3.4.0, 3.4.4, 3.4.7). Through 3.3.17 it checked only the
    scheme, so daimon's unauthenticated API could fetch loopback, private and cloud-metadata
    addresses for any local caller; bote's consumer audit rated daimon's exposure High. It now
    refuses loopback, link-local, private, CGNAT (100.64/10) and metadata addresses, literal or
    resolved (`127.0.0.1.nip.io` is refused). Measured: `web_fetch` of `http://127.0.0.1:…`
    answers `web_fetch: refused (SSRF guard: loopback)`, `isError: true`. `web_search` is
    unguarded by design: its endpoint is the operator's `BOTE_SEARXNG_URL`.
  - **The `libro_*` tools answer a CallToolResult** (3.4.10): text, `structuredContent`, and
    `isError` when `ok` is false. daimon passes a result with `content` through, so clients gain
    `structuredContent`. Timestamps in `libro_query` / `libro_export` are RFC 3339 strings; they
    were heap addresses (an information leak, 3.4.10).
  - `libro_retention` with a `keep_*` policy and no `value` is an error; it archived the whole chain
    (3.4.10). Control bytes in a result are escaped (3.4.6).
- **sigil 3.13.11**: `sha256()` and `sha384()` wipe their context (LOW), which libro's entry hashes
  use; `pem_decode_privkey` wipes the decoded key (MEDIUM), on a TLS server path daimon does not use.
- **sakshi 2.5.8, bayan 1.5.13, libro 2.11.0, samay 1.2.0, nein 1.8.0**: toolchain releases. Their
  bundles differ in version headers or in constants that became `const` (same values); the functions
  daimon calls are unchanged.
- **majra 2.12.0** adds functions (no collision with daimon's names) and deprecates its bare `ERR_*`
  aliases, which daimon's `DAIMON_ERR_*` already avoid. **patra 1.16.0** and **sandhi 1.10.9**:
  nothing on daimon's paths changes.
- **cyrius 6.6.21 – 6.7.9, the 6.7 language minor.** It changes what some code that still compiles
  means. Each change was checked against daimon's `src/`, `tests/`, `tests/agnos/` and `fuzz/`, with
  comments and strings blanked before searching, and none reaches daimon. It has no lone `!` (a real
  operator since 6.7.3, which the lexer used to drop), no unary minus or `~` on a constant (binds
  tighter since 6.7.9: `-K + 10` was 15, is 5), no typed pointers, structs, `impl`s, generics,
  `for` loops or compound assignment. Its one overload pair, `secure_zero` / `secure_zero_str`, is
  never called with a `Str`; every `: stack` pair is bound with `var t, v`. The new hard errors
  (reserved words, an unmatched top-level `}`, forward-call arity) have no site. `cyrius lint`,
  `fmt` and `vet` behave as at 6.6.20 on daimon's files. `cyrius deps --locked` (6.7.6) could
  replace CI's `--no-lock` + `--verify` pair; not adopted here.

### Changed — tests

- **The smoke's detached web call is `web_search`.** It proved a web-tool call runs in a child with
  `web_fetch` of a slow local page, which the SSRF guard now refuses. daimon is started with
  `BOTE_SEARXNG_URL` pointing at the slow endpoint, which answers a SearXNG result list after 2 s.
- **New smoke check**: `web_fetch` refuses a loopback address (143 → 144 checks).

### Known issues

- **`libro_retention` can empty daimon's audit chain**, from any local caller of the unauthenticated
  API. Measured on 2.5.0: `keep_count` with `"value":0` answers `"archived":2,"retained":0`, and
  `libro_export` then has no entries. bote 3.4.10 closed only the missing-`value` form. The tool has
  been registered ungated since 1.3.0, unlike nein's mutating tools.
- `undefined function 'sys_dup2'` in the agnos build (unreachable there), and sigil's static
  `var buf[262144]`, as before.

### Sizes

| target | 2.4.4 (6.6.20) | 2.5.0 (6.7.9) | |
|---|---:|---:|---:|
| x86_64 | 3,512,024 | 3,514,176 | +0.1% |
| aarch64 | 4,085,144 | 4,087,280 | +0.1% |
| agnos | 3,450,104 | 3,448,104 | −0.1% |

### Performance

2.4.4 (cyrius 6.6.20) against 2.5.0 (6.7.9), `tests/daimon.bcyr` and `tests/rag_ingest.bcyr`, 20
interleaved runs with the order alternating, medians, at a load average of 1.9–2.4 (the benchmark
included). Every row is within ±1.2% except:

| Benchmark | 2.4.4 | 2.5.0 | change | spread 2.4.4 | spread 2.5.0 |
|---|---:|---:|---:|---:|---:|
| config_default | 98.0 ns | 87.0 ns | −11.2% | 4% | 9% |
| trace_id_hex | 50.0 ns | 47.0 ns | −6.0% | 2% | 6% |
| agent_reap_live | 518.0 ns | 500.5 ns | −3.4% | 5% | 10% |
| json_parse | 433.0 ns | 446.5 ns | +3.1% | 63% | 5% |
| mcp_find_tool_in_100 | 106.0 ns | 100.0 ns | −5.7% | 108% | 65% |

`config_default` has moved by this much before without its code changing (2.4.2, 2.4.3), and
measured 86 ns for 2.4.4 in 2.4.4's own A/B. Their cause was not measured.

## [2.4.4] - 2026-11-02

**cyrius 6.6.6 → 6.6.20, and each dependency pin moved to its latest release for that toolchain.**
daimon's own source moves off a deprecated bayan name and drops an agnos workaround the toolchain
made unnecessary. **1087 tests** across 17 suites, **143 HTTP smoke checks** and 7 fuzz harnesses,
all green on Linux. On a real aarch64 kernel: all 1087 checks and the binary's 20-check smoke. fmt,
lint and vet are clean; x86_64, aarch64 and agnos build; `cyrius.lock` verifies 84 of 84.
The AGNOS guest test passes its 92 checks on **agnos 1.57.14** (it ran 1.57.5), which daimon now needs
1.57.7 or later of: since cyrius 6.6.7 its 127.0.0.1 listener is loopback only there, as on Linux.
With QEMU held to 30% of a CPU it passes 9 runs of 9.

### Changed — toolchain and dependency pins

| dep | was | now | | dep | was | now |
|---|---|---|---|---|---|---|
| cyrius | 6.6.6 | **6.6.20** | | libro | 2.10.3 | **2.10.8** |
| sakshi | 2.5.2 | **2.5.7** | | majra | 2.9.1 | **2.9.3** |
| bayan | 1.5.6 | **1.5.12** | | bote | 3.3.13 | **3.3.17** |
| sigil | 3.12.18 | **3.13.10** | | samay | 1.1.3 | **1.1.7** |
| ai-hwaccel | 2.4.0 | **2.4.2** | | nein | 1.7.0 | **1.7.1** |

Each new tag is the dependency's last release pinned to cyrius 6.6.20 or earlier; every later one
needs 6.7.x. nein 1.7.1, cut for this release, pins the same set. The toolchain also brings sandhi
1.9.17 → **1.10.8** (from the stdlib snapshot), and libro brings patra 1.14.3 → **1.15.2**. The
pinned sakshi, bayan and
sigil are byte-identical to the copies cyrius 6.6.20 folds, so `cyrius deps` keeps the snapshot's file
and prints `refusing to overwrite stdlib leaf` for each, harmlessly. 2.4.3 printed it for bayan, sigil
and patra.

- **samay and nein resolve from their tags.** Their `path = "../samay"` / `"../nein"` lines are gone,
  as ai-hwaccel's went at 2.4.0. With a `path`, the tag is inert and `cyrius deps` copies the sibling
  checkout. `../samay` is at samay 1.5.1, built for cyrius 6.7.18, so a local build of 2.4.3's HEAD
  vendored it and failed: `refusing to emit binary with 1 reachable undefined function(s)`, because
  samay 1.5.1 calls `bayan_json_v_obj_get_by_cstr`, which bayan 1.5.6 does not have. CI, with no
  siblings, built the tag. A local build now compiles what CI compiles.
- **The lock was rebuilt from nothing**: 84 entries (was 83), and one commit pin for each of the 11
  git deps. Since cyrius 6.6.20 (its CVE-83) a lock write keeps the commit pins earlier resolves made,
  so `rm -rf lib && cyrius deps` left each old tag listed beside its new one. They were inert
  (`cyrius deps --verify` passed with them), but the lock should name only what is vendored. After a
  pin move, run `rm -rf lib cyrius.lock && cyrius deps` (CONTRIBUTING, CLAUDE.md).
- **One version of each library.** nein 1.7.1 pins bote-core 3.3.17, libro 2.10.8, majra 2.9.3,
  sigil 3.13.10 and patra 1.15.2, the versions daimon resolves. nein 1.7.0 pulled bote-core 3.3.13
  (and the 6.6.6 line's libro, majra, sigil and patra, which daimon's own pins overrode).

What the moves carry for daimon:

- **cyrius 6.6.7 – 6.6.20.**
  - agnos (6.6.7, its CVE-48): a socket bound to 127/8 listens on loopback only, through a listen
    class agnos has since 1.57.7. On an older kernel the listen is refused: it fails closed rather
    than listen on the network. See *Changed — AGNOS*.
  - agnos (6.6.7, daimon's filing): a blocking socket read is timed by `uptime_us`#95, else the RTC,
    and counts pauses only when no clock reads; a timeout answers -11, not 0. See *Changed — daimon*.
  - agnos (6.6.7, daimon's filing): `clock_now_ns` falls back to `uptime_ms`#40, latched, when `#95`
    answers -1. The vendored libraries' deadlines now end on a guest whose TSC calibration was
    refused. `daimon_now_ms` has the same shape and stays.
  - `file_write_atomic` opens its temp file `O_EXCL | O_NOFOLLOW` (6.6.20, its CVE-100);
    `src/memory.cyr` writes through it.
  - Codegen: two P0 miscompiles fixed (a `continue` in a `for` inside a `while` inside a `for`; `: f64`
    return paths), and aarch64 frame offsets past 64 KiB (its CVE-90).
  - Diagnostics: the new errors of 6.6.7 – 6.6.20 have no site in daimon. `return None();` no longer
    draws the pair-return warning (6.6.9), so `memory_store_get`'s false positive, carried since 2.1.4,
    is gone. A `#deprecated` function warns at every call (6.6.16).
- **sandhi 1.10.8.**
  - Its senders write the whole response through `sock_send_all` and return the write's result
    (1.10.6). daimon's Linux answers go through them. Through 1.10.5 a short write was ignored, so a
    response could be cut short of its own Content-Length. The bound on the loop changes with it: a
    client that stops reading still costs one `SO_SNDTIMEO` (`SERVE_IDLE_MS`, 5 s), but one that
    reads a trickle now holds the loop for as long as every write makes some progress within it,
    where one write and its one timeout used to end it. That needs an answer larger than the socket's
    send buffer, and daimon's own relay writer (`_srv_send_all`) already worked this way (roadmap).
    Two comments that said "one sock_send" are corrected.
  - Its client (1.10.7), behind the MCP forwards and `web_fetch`: a body shorter than its
    Content-Length is `SANDHI_ERR_PROTOCOL` (it was success), a `Connection: close` body is no longer
    cut at its first NUL byte, and HEAD, 204 and 304 end at their headers.
  - A DNS lookup is refused when `getrandom` fails, instead of using a clock-derived query id (1.10.3).
- **bayan 1.5.12.** `bayan_json_v_obj_get` is deprecated (1.5.10) for `_by_cstr` / `_by_str`; the
  answers are the same. The typed parser daimon reads bodies with is unchanged except that floats are
  correctly rounded (1.5.7): a double near a rounding tie can decode 1 ULP differently.
- **sakshi 2.5.7.** Timestamps count from the reference clock (`CLOCK_MONOTONIC_RAW` on Linux) since
  2.5.4, so absolute timestamps jump once across this upgrade and now agree between processes. The
  x86_64 calibration's −246 ppm bias is gone. The trace-id functions daimon uses are unchanged.
- **sigil 3.13.10.** daimon calls none of it; libro, bote and the native TLS do. ECDSA P-256 / P-384
  signing is constant-time (3.13.8, HIGH upstream), and verification is stricter (3.13.x).
- **nein 1.7.1.** Its four MCP handlers that passed `str_data(str_builder_build(sb))` to `_mcp_ok`
  go through one helper, so 6.6.13's wider Str → cstring check no longer warns on them. They were
  not a live bug: a fresh `str_builder_build` is NUL-terminated. Its `.deps` sidecars shrank to
  `syscalls`.
- **libro 2.10.8, majra 2.9.3, bote 3.3.17, samay 1.1.7, ai-hwaccel 2.4.2.** Nothing on the paths daimon
  calls changes beyond the `_by_cstr` renames in bote's web tools, samay and ai-hwaccel. Each bundle's
  `.deps` sidecar now lists only what it needs (cyrius 6.6.18's distlib); daimon builds without adding
  a module to its `[deps].stdlib`.

### Changed — daimon

- **bayan lookups by their current name.** The 13 calls in `src/` (`http.cyr`'s `http_json_*`,
  `ipc.cyr`, `mcp.cyr`, `api_agent.cyr`, `api_edge.cyr`) and one in `tests/mcp.tcyr` call
  `bayan_json_v_obj_get_by_cstr`, which the deprecated name forwarded to. Every key is a C-string
  literal. Each build loses 13 deprecation warnings.
- **agnos: `daimon_agnos_recv_bound` is gone** (agnos audit AG-15, ADR-007's 2.4.4 addendum). 2.4.2
  lifted the stdlib's 6000-pause read bound at `serve`'s start because it ran out in about a second.
  cyrius 6.6.7 resolved daimon's filing, and since then the pause count applies only when no clock
  reads at all, where lifting it made the wait unbounded.

### Changed — AGNOS: agnos 1.57.14, a loopback listener, and a stop that ends

daimon 2.4.4 needs **agnos 1.57.7 or later**, and the guest test moves from 1.57.5 to the latest
release, **1.57.14** (`tests/agnos/run.sh`, SHA-256 from its SHA256SUMS; gnoboot stays 0.7.2). agnos
1.57.6 and 1.57.7 closed every gap daimon filed at 2.4.0 – 2.4.3. This release takes what came with
the toolchain and the kernel; the rest is on the roadmap (limits, pause and resume, argv, captured
output, one write per answer).

- **The listener is loopback only, as on Linux** (agnos audit AG-2). Through cyrius 6.6.6 the agnos
  socket adapter ignored the bind address, so the 127.0.0.1 listener took the NIC's address, and
  `serve` warned and audited `http.listen.not_loopback`. Since 6.6.7 (its CVE-48) `sock_bind` keeps
  the address and `sock_listen`#56 asks for a loopback-only class, which agnos has since 1.57.7. On
  an older kernel the stdlib refuses the listen: "it FAILS CLOSED rather than listening on the
  network". The warning and audit are gone, and the banner names the address on agnos too.
  Measured on 2.4.4's first cut: on agnos 1.57.5 the guest program's 59 checks passed, the listener
  was refused, and every HTTP check read 0 bytes.
- **A listener that cannot open says so**, on both platforms: `daimon: cannot listen on
  127.0.0.1:8090` (on agnos, plus that it needs 1.57.7), exit 1. `serve` printed its banner first and
  returned 1 with no word of why (measured on Linux with the port taken).
- **A stop ends an agent that ignores SIGTERM** (AG-4). The SIGKILL daimon sends at the end of the
  grace period ends a process since agnos 1.57.7. Through 1.57.6 it set a pending bit, and the agent
  stayed Stopping.
- **`daimon_reap_code` decodes agnos's wait status.** Since 1.57.7 `waitpid`#4 answers a status word
  (265 for a SIGKILLed child), which daimon passed through as the exit code. It is now 128 + the
  signal, or the exit code, as on Linux; an older kernel's bare code decodes to itself.
- **A detached call no longer holds the loop.** Since agnos 1.57.8 a read with a4 = 0, which
  `sys_read` passes, waits on an empty pipe. The loop read a detached call's pipe that way, and
  every other client waited for the child's answer: the guest test's health check took 15,001 ms
  while a forwarded call waited. `_srv_pipe_read` reads with `sys_read_nb` (a4 = 1): 2 ms.
- **Tests**: the client dials 127.0.0.1 (it dialed the guest's own address); the stubborn agent's
  checks expect Stopped, a cleared pid and exit code 137 where they expected Stopping; the launcher
  calls `waitpid`#4 by number (below, *CI*).
- **Measured**: `sh tests/agnos/run.sh --release` on 1.57.14 passes 59 + 33 checks (83 s). With QEMU
  held to 30% of a CPU (three lanes, three runs each): 9 of 9, 208 – 219 s, the kernel's TSC
  calibrated in every run (3193 cycles/µs; 1.57.5 refused its calibration at 25%, AG-12).

### Fixed — CI's lint step

CI failed at *Lint* on the 6.6.20 tree with nothing printed but `Error: Process completed with exit
code 1`. Since cyrius 6.6.11 `cyrius lint` compiles each file alone for the host first, and exits
non-zero on a refusal. Under `bash -e`, `out=$(cyrius lint "$f")` ended the step before that file's
output was echoed, and the step looked only for `warn` lines anyway. Eight files were refused:
- seven (`src/main.cyr`, `src/api_agent.cyr`, `src/api_mcp.cyr`, `tests/daimon.tcyr`,
  `tests/ipc.tcyr`, `tests/agnos/guest.cyr`, `fuzz/scheduler_fsm.fcyr`) with `dead-code elimination
  corrupted N live function body/bodies; refusing to emit`, only under the job's `CYRIUS_DCE=1`. The
  compiler compacts dead code in each small one-file compile and audits the result; the full build
  declines compaction (more than 4096 dead-code runs). With `CYRIUS_DCE=0` all seven lint clean.
- `tests/agnos/launcher.cyr` with `'sys_waitpid' expects 3 arguments, got 1`: an agnos-only program,
  compiled for the host, where `sys_waitpid` takes Linux's three.

The step now runs `CYRIUS_DCE=0 cyrius lint`, fails on its exit status as well as on `warn`, and
names the file. The launcher calls agnos's `waitpid`#4 by number. Local lint loops that only grepped
for `warn` (the one 2.4.4's first cut was checked with) missed all eight.

### Known issues (carried, re-checked at 6.6.20)

- `duplicate fn` warnings between `lib/bote.cyr` and `lib/bote-core.cyr`, both bote 3.3.17 now, so
  the duplicates are the same definitions.
- `undefined function 'sys_dup2'` in the agnos build: the agnos syscall peer has none, and the call
  (`_agent_child`, Linux's fork path) is unreachable there. 2.4.3 on 6.6.6 printed it too.
- sigil's `var buf[262144]` gets static storage, as it always has.

### Sizes

| target | 2.4.3 (6.6.6) | 2.4.4 (6.6.20) | |
|---|---:|---:|---:|
| x86_64 | 3,313,248 | 3,512,024 | +6.0% |
| aarch64 | 4,209,992 | 4,085,144 | −3.0% |
| agnos | 3,242,848 | 3,450,104 | +6.4% |

The difference is the toolchain and the vendored code; daimon's own changes are a few dozen lines.

### Performance

2.4.3 (cyrius 6.6.6) against 2.4.4, `tests/daimon.bcyr` and `tests/rag_ingest.bcyr`, each tree built
by its own toolchain. **20 interleaved runs with the order alternating, medians**, at a load average
of 1.9–2.1 (the benchmark included). A first round of 10 agreed in direction on every row below.

| Benchmark | 2.4.3 | 2.4.4 | change | spread 2.4.3 | spread 2.4.4 |
|---|---:|---:|---:|---:|---:|
| mcp_register_100_tools | 63.84 µs | 66.87 µs | +4.7% | 15% | 21% |
| agent_reap_live | 496.0 ns | 514.0 ns | +3.6% | 4% | 3% |
| hashmap_1000_insert_lookup | 518.4 µs | 536.0 µs | +3.4% | 7% | 9% |
| supervisor_register_1000 | 2.565 ms | 2.611 ms | +1.8% | 4% | 5% |
| config_default | 88.0 ns | 86.0 ns | −2.3% | 5% | 6% |
| rag_chunk_only_5k | 533.0 ns | 521.5 ns | −2.2% | 8% | 4% |
| rag_chunk_5k_chars | 4.53 µs | 4.45 µs | −1.9% | 4% | 3% |

The other 22 are within ±1.6%, except `mcp_find_tool_in_100` (+5.5%, spreads of 54–56%). daimon's
code on these paths did not change, so the moves are the toolchain's and the vendored libraries'.
Their cause was not measured. Measured before nein moved to 1.7.1, whose change is confined to four
of its own MCP handlers, and before the AGNOS changes, which on Linux touch only `serve`'s start; no
benchmark calls either.

### Changed — documentation

A documentation sweep made after 2.4.3, checking every guide against the running 2.4.3 binary:

- **README** rewritten around what daimon does today:
  - the 13 builtin MCP tools (it named five), MCP resources and prompts, containment and tracing;
  - the security posture, the platforms and the release assets;
  - the sizes at 2.4.3 (it gave 2.3.1's);
  - that the federation, screen-capture and memory modules have no route.
- **The API guide**, checked route by route against the binary:
  - MCP: the builtins, `GET /v1/mcp/manifest`, and the eight resource and prompt routes (2.1.0),
    none of which it documented. A builtin's result is an MCP tool result: the guide showed libro's
    bare `{"ok":true}`.
  - Scheduler task ids are samay's UUIDs, not `"2"`. `GET /v1/scheduler/tasks` gives counts, not
    tasks. A schedule decision carries a `score`.
  - Health and metrics now show every field. `federation_nodes` is always 0.
  - Errors: 404, 405 and 429 carry no `code`, and a request refused before it is read (400, 413,
    501) has no body. The guide said every error carried both.
  - The rate limit's window is fixed, not sliding. On AGNOS every client shares one bucket, and 5
    connections are served at once, not 128.
  - The edge list gives a node's status as a number.
- **Quickstart**: the 6.6.6 pin (it said 6.3.43), `cyrius deps` alone, the health and start answers
  as they are, 28 benchmarks (it said 27) and the binary's size.
- **Architecture overview**: the module map lists the 29 modules `main.cyr` includes. It named
  `scheduler.cyr` and `cron.cyr`, gone since 2.0.0, and missed `syscalls.cyr`, `secmem.cyr` and
  `trace.cyr`. Its dependency paragraph named sandhi 1.7.0, sigil 3.10.0, sakshi 2.4.3 and 61 lock
  entries (there are 83), and it called a scheme check "SSRF protection".
- **ADRs**: ADR-002 is marked superseded by ADR-006. ADR-001, ADR-004, ADR-006 and ADR-007 say what
  later releases changed.
- **CLAUDE.md**: the sandhi row described the serve loops daimon left at 2.3.4, and said daimon uses
  none of sandhi's RPC module, whose MCP client forwards every external call. daimon does not use
  `lib/async.cyr`.
- **BENCHMARKS.md, CONTRIBUTING.md, the audits, the roadmap and `docs/doc-health.md`**:
  - counts: 44 routes, 30 benchmarks, 143 smoke checks, 33 audit findings, 92 guest checks at 2.4.1;
  - the lock workflow, and what the `path` pins of samay and nein do when a sibling checkout is present;
  - on the roadmap, routes for the federation and screen-capture modules.

## [2.4.3] - 2026-09-23

**QEMU found three things this round.** Every suite, and the daimon binary itself, now run on a real
aarch64 kernel in CI, and that found a suite that crashed. QEMU's monitor caught the AGNOS guest's
rare stall in the act: a send holding the CPU while a receiver that had only fallen behind could not
run to drain. Both daimon and the test's own client did it. And the guest test, when it times out,
now says where the guest is. ai-hwaccel 2.4.0.

**1087 tests** across 17 suites, **143 HTTP smoke checks**, 30 benchmarks and 7 fuzz harnesses, all
green on Linux. On a real aarch64 kernel: all 1087 checks, and a 20-check smoke of the binary (new).
The AGNOS guest test passes its 92 checks, and 9 runs of 9 with QEMU held to 30% of a CPU. fmt / lint
/ vet clean; x86_64, aarch64 and agnos build; CI's three jobs rehearsed in fresh `ubuntu:24.04`
containers.

### Added

- **The aarch64 binary is smoke-tested on a real aarch64 kernel** (`tests/aarch64/smoke.sh`, 20 checks,
  run in `tests/aarch64/run.sh`'s VM after the suites). It serves over TCP, driven with busybox's `nc`:
  health, an agent's start under its limits and in its own cgroup, its frame on fd 3 taken by an
  HTTP client, its stop and exit code, a System agent's exit 3, the Host check, metrics and a delete.
  Until now the aarch64 binary had only been run by hand under user-mode QEMU (2.3.4).
- **A guest test that does not finish says where the guest is.** `tests/agnos/run.sh` attaches QEMU's
  monitor. On a timeout, `tests/agnos/monitor.py` takes three samples of the vCPU (RIP, halted or
  not, ring, CR3) and follows the kernel stack's return addresses, before QEMU is stopped. CI keeps
  it with the serial log (`monitor.txt`). The 2.4.2 failure in CI said only that the run did not
  finish.

### Changed

- **The aarch64 VM runs every suite** (`tests/aarch64/run.sh`, CI's `aarch64-vm` job): 1087 checks
  under a real aarch64 kernel, all passing, then the smoke. 2.4.2 ran two suites there, agent and
  syscall portability. The other fifteen had never run on aarch64 in CI, whose user-mode QEMU step
  runs syscall portability only. The VM brings up loopback, and gives the suites a copy of `VERSION`.
- **On agnos, daimon writes 512 bytes at a time, 1 ms apart, and never two pieces back to back** (was
  1 KB with one pause; [ADR-007](docs/adr/007-daimon-on-agnos.md)'s addendum). `_srv_relay` waits the
  same gap between the reads it relays. An answer goes at 512 KB/s at most.
- **ai-hwaccel 2.4.0** (was 2.3.29): a GPU that both Vulkan and CUDA or ROCm report is listed once.
  daimon calls nothing in it. The binary grows 4,168 bytes on x86_64 and agnos, and 72 bytes on
  aarch64. No build warning changed on any target: the warning sets of both pins' builds were
  compared line by line.

### Fixed

- **On AGNOS, a local client that fell behind could leave the machine standing still, in daimon's
  send.** agnos's `sock_send`#48 holds the CPU while it waits for each segment's ACK, and a full
  receive ring means none comes until the receiver runs, which it cannot.
  - daimon's 1 KB pieces with one pause between gave the receiver one turn to drain. The relay sent
    the next pipe read's first piece straight after the last one's final piece.
  - With QEMU held to 30% of a CPU, a watchdog on the monitor caught it: the vCPU halted in ring 0,
    CR3 unchanged across six samples, the kernel stack `arch_wait` ← `net_wait_backoff` ←
    `tcp_send`'s ACK wait ← the `#48` arm, sending a 1 KB piece of a relayed answer.
  - Measured at 30%: with the old pacing the guest stood still in 1 run of 6; with this release's, 0
    of 9.

  Added to the agnos filing `2026-09-23-sock-send-and-connect-hold-the-cpu.md` (audit AG-14): the hold
  does not need a receiver that stops, only one that falls behind.
- **The guest test's own MCP server did the same** (`tests/agnos/http_client.cyr`): the monitor
  caught it sending the second 1 KB piece of its 9 KB answer to daimon's child. It now sends 512 bytes
  every 20 ms.
- **`tests/version_sync.tcyr` crashed when it could not read `VERSION`.** It recorded the failed read,
  then went on with the negative count, wrote before its buffer and died of SIGSEGV (exit 139), so
  it reported no failure count. The aarch64 VM found it, having run the suite in a directory without
  the file. It now fails its two checks and exits 2.

### Performance

- **Linux is unchanged.** 2.4.2 against 2.4.3, `tests/daimon.bcyr`, ten interleaved runs with
  the order alternating, medians, at a load average under 2. Everything is within ±1.5%, except
  `config_default` −4.5% (88 → 84 ns) and `trace_id_hex` −4.3% (47 → 45 ns), spreads 6–7%, in code
  this release did not change. What it changed in `src/` runs on agnos only.
- **No performance claim for AGNOS.** The pacing bounds an answer there at 512 KB/s (512 bytes per
  1 ms or more), traded for not stopping the machine. The guest test, builds included, took 82 s and
  93 s in two quiet runs, and 2.4.2's 82 s the same day; measuring daimon under QEMU would measure
  QEMU.

### Tests

- `tests/aarch64/run.sh`: every suite by default (`VM_SUITES` still picks), then `smoke.sh`
  (`VM_SMOKE=0` skips it).
- `tests/agnos/`: `monitor.py`, run on a timeout; the client's 512-byte, 20 ms pacing.
- The AGNOS guest test with QEMU held to 30% of a CPU, where the kernel refuses its TSC calibration
  and its tick runs at about a third of its rate: 9 runs of 9, as above.

## [2.4.2] - 2026-09-23

**2.3.x's last three items, closed.**
- **A stop reaches every process an agent started**, where daimon's cgroup is its own: each agent
  runs in a cgroup of its own. Through 2.4.1 a process that called `setsid` outlived its agent's
  stop.
- **One client can no longer hold every connection slot.** Through 2.4.1, 128 connections
  trickling in requests kept a health check waiting 28.6 s; it is now answered in 1 ms.
- **RLIMIT_AS on aarch64 is verified under a real kernel**, in a VM that CI now runs. User-mode QEMU
  never applied it.

On AGNOS, a forwarded MCP call no longer fails when its server takes more than about a second to
answer. CI's guest test failed on that, intermittently. ai-hwaccel 2.3.29.

**1087 tests** (was 1050) across 17 suites, **143 HTTP smoke checks** (was 131), 30 benchmarks (one
only where agents are contained) and 7 fuzz harnesses, all green on Linux. The AGNOS guest test
passes its 92 checks. The aarch64 VM passes all 212 agent checks and 46 portability checks. fmt /
lint / vet clean; x86_64, aarch64 and agnos build.

### Added

- **Agent containment** ([ADR-008](docs/adr/008-agent-containment-cgroup.md)). Where daimon's own
  cgroup (cgroup v2) is its to divide, each start of an agent runs in
  `<daimon's cgroup>/daimon-<pid>/agent-<id>-<run>`. That means a systemd service with
  `Delegate=yes`, anything the user's systemd runs (`systemd-run --user`), or a cgroup handed to
  daimon's user.
  - The agent moves itself in between fork and exec, so nothing it starts is ever outside. daimon
    then checks where it is from `/proc/<pid>/cgroup`, which still names the cgroup of an agent that
    has already exited.
  - A stop, pause or resume signals everything in the cgroup; SIGKILL is `cgroup.kill`.
  - When the agent's own process is collected, anything it left gets SIGTERM, the 5 s grace, then
    `cgroup.kill`. The cgroup is then removed, with any cgroups the agent made inside it.
  - The next daimon started in the same cgroup ends what a daimon killed outright left, and removes
    its cgroups.
  - The agent's JSON says `"contained":true|false` while it has a process.

  Where daimon cannot make cgroups, or may not move a process out of its own (a login session's
  scope is root's; cgroup v1; agnos), agents run as before. daimon warns and audits once at startup
  (`agent.cgroup.unavailable`). New audit events: `agent.cgroup.fail`, `agent.cgroup.leftover` and
  `agent.cgroup.kill`.

  Containment holds processes that detach (`setsid`, a double fork, a daemon). It is not a boundary
  against an agent: an agent runs as daimon's user, and may move its own processes to another cgroup
  that user may write.
- **When every connection slot is taken**, the oldest request still arriving gives way to a waiting
  connection, once it is 1 s old ([ADR-006's 2.4.2 addendum](docs/adr/006-own-event-loop.md)). It
  is closed unanswered, and counted in `/v1/metrics` as `http_evicted`. Deferred and detached answers
  never give way. On agnos too, at its 5 slots.
- **`tests/aarch64/run.sh`**: daimon's agent and syscall-portability suites, built for aarch64, run
  in a VM with a real aarch64 kernel. They run as `nobody`, in a cgroup handed to it, so the agent
  suite's containment checks take the contained path. The kernel is Alpine 3.24.2's netboot
  `vmlinuz-virt` (6.18.52) and the userland its minirootfs, both pinned by SHA-256. It runs under
  `qemu-system-aarch64`. CI runs it (the `aarch64-vm` job).
- **`tests/containment.sh`**: 10 checks, run by `tests/smoke.sh` in a cgroup daimon may divide. CI's
  smoke step makes one with sudo, and a failure to make it is a warning, not a silent skip.

### Changed

- **An agent's processes end with it** where it is contained: an agent that exits no longer leaves
  what it started running. This is systemd's `KillMode=control-group`.
- **ai-hwaccel 2.3.29** (was 2.3.27): integrated GPUs through Vulkan. daimon calls nothing in it. The
  binary grows 12.5 KB on x86_64 and agnos, and 216 bytes on aarch64. No build warning changed on any
  target, measured by building both pins (a build re-resolves deps first, so the old pin was built in
  a scratch copy).
- The agent handle grows from 120 to 136 bytes (its cgroup, and whether it is in it).
- CLAUDE.md: the agent-process rule names `_agent_spawn` and `_agent_signal_all`. A new rule: upkeep
  on the loop's tick must not allocate, since `alloc` has no free. Measured: `agents_tick` allocates
  nothing, idle or with a live agent.

### Fixed

- **A process that left its agent's process group (`setsid`) outlived the agent's stop.** Measured
  on 2.4.1: the stop answered status 5 with the `setsid sleep` still running. Now it is gone.
  `tests/containment.sh` checks this, and that a leftover ignoring SIGTERM is ended after the grace
  period.
- **One local client could hold every connection slot for 30 s.** A request may trickle in for 30 s,
  and every loopback client shares 127.0.0.1, so no per-IP cap could tell them apart. Measured on
  2.4.1: 128 connections each sending a byte every 2 s kept a new client's health check waiting
  28.6 s. Now 1 ms, and one held connection gave way.
- **On AGNOS, a forwarded MCP call whose server took more than about a second was answered 502.** It
  failed the AGNOS guest test in CI, intermittently, and one of three local runs.
  - A detached call's child reads its server through sandhi. On agnos that read is the stdlib's
    `_agnos_sock_recv_block`. It is bounded by the RTC (30 s), and by 6000 pauses, "a backstop for
    when the RTC is unreadable", which is applied whether the RTC reads or not.
  - An agnos pause halts only when nothing else is ready. So in the guest, 6000 pauses took 1.08 s,
    and a server that had not answered within that was taken for one that had closed.
  - After such a failure the guest could stand still: CI's step took 13.7 min against 1.3 min for
    2.4.1. Where it stood still was not captured.

  daimon now leaves the bound to the RTC where the RTC reads (`daimon_agnos_recv_bound`, at the start
  of `serve` on agnos). The guest test's MCP server answers after 5 s. Without the fix the call failed
  (502) both times it was run: with a 3 s server, and with this one. With the fix the test passed 9
  runs of 9, one of them CI's own job steps in a fresh container, and with QEMU held to half a CPU.
  Filed with cyrius (`2026-09-23-daimon-agnos-socket-read-gives-up-after-a-second.md`); agnos audit
  AG-15.

  Held to 30% of a CPU, where the kernel refuses its TSC calibration and its tick runs slow, one of two
  runs passed. The other stood still after the forwarded calls, idle, until the harness gave up.
  2.4.1 passed its one run there. Where it stood still was not captured; a send holding the CPU into
  a full receive ring (AG-14, filed with agnos) fits it.
- **RLIMIT_AS on aarch64 was unverified.** `qemu-aarch64` passes prlimit64's RLIMIT_AS through as a
  no-op. In the VM, all 212 agent checks pass, including RLIMIT_AS applied and an address-space limit
  that cannot be applied refusing the start. The same binary under `qemu-aarch64` passes 206, failing
  three RLIMIT_AS checks and three thread counts.

### Performance

- **A contained start costs 0.25 ms more.** `agent_spawn_reap_contained` (new) took 1.616 ms and
  `agent_spawn_reap` 1.362 ms: medians of five runs under `systemd-run --user --scope`, both in the
  same process each time, at a load average under 2. The difference is the `mkdir`, the move, the
  check of where the agent is, and the `rmdir`.
- **A new client is answered in 1 ms while 128 connections trickle in requests.** 2.4.1 took
  28.634 s.
- **The loop's upkeep allocates nothing on a tick.** Measured across 1000 ticks, idle and with a live
  agent: 0 bytes.
- **The rest of Linux is unchanged.** 2.4.1 against 2.4.2, ten interleaved runs of
  `tests/daimon.bcyr`, medians, at a load average under 2. What 2.4.2 reaches is within ±1%:
  - `agent_spawn_reap` −0.9%;
  - `agent_reap_live` +0.1%;
  - `ipc_frame_roundtrip` −0.2%;
  - `bus_broadcast_take_100` +0.2%.

  The rest are within ±3.5%, except `mcp_find_tool_in_100` (−15.8%, spreads 49–59%: noise) and
  `config_default`. That one is +8.9% (84.5 → 92.0 ns, spreads 8–10%) in code 2.4.2 did not change.
  It showed the same +8% in an earlier 20-run A/B, and its cause was not measured. See
  BENCHMARKS.md.

### Tests

- `tests/agent.tcyr` (212, was 175): containment. The parts are checked on plain directories and
  files standing in for cgroups, and the whole on real cgroups where agents are contained:
  - where a process is, from `/proc/<pid>/cgroup`, including one that has exited and is not yet
    collected;
  - SIGKILL to each member where there is no `cgroup.kill`;
  - the removal queue waiting for an empty cgroup, and removing the cgroups an agent made inside its
    own;
  - the queue's upkeep allocating nothing on a tick, past its three tries at that removal;
  - `contained` exactly when daimon can make cgroups.

  It passes both where agents are contained and where they are not. Review before release found
  three faults in the first version, and the checks for them fail on it:
  - an agent that exited before daimon checked where it was was taken for one that never entered.
    The check read `cgroup.procs`, which lists live processes only, and what the agent left was out
    of reach;
  - a cgroup holding cgroups the agent made inside it stayed queued for removal for good;
  - when that agent's process was collected, those empty cgroups were audited as processes left
    behind.
- `tests/smoke.sh` (143, was 131): the connection-slot check (2), and `tests/containment.sh` (10).
  Two of those failed once, when the shell running the script had the marker text in its own command
  line. A substring match counted that shell as the agent's process. The script now matches a
  process's whole command line.
- `tests/aarch64/run.sh`: the agent (212) and syscall-portability (46) suites in the aarch64 VM.
- `tests/daimon.bcyr`: `agent_spawn_reap_contained`, where daimon can make cgroups.
- `tests/agnos/`: the MCP server in the guest answers after 5 s (above).
  - A check that fails prints the first 240 bytes of the response and its length. In CI the whole
    9 KB answer was printed, at about 65 ms a console line, and that outlasted the launcher's wait.
  - The launcher prints each exit code once its wait is over. Printed before, CI's "-2" (the client
    still running after 120 s) landed after "response:" and read as the client's.

## [2.4.1] - 2026-09-23

**On AGNOS, a call to another server no longer holds daimon, and neither does a stopped clock or a
large answer. CI now boots the released agnos kernel on every push.** Four problems on agnos, fixed
here, the third as far as daimon can (the rest is filed with agnos):
- A forwarded MCP call, or a `web_fetch`, ran on daimon's loop there, holding every other client
  until its server answered. 2.4.0 put that down to agnos having no fork, and it has one.
- Every deadline in daimon stood still when the kernel refused its TSC calibration.
- One answer over 2 KB to a client on the same machine stopped the machine.
- A start with no room for its channel answered 500.

It now answers 503. CI also verifies the committed `cyrius.lock` now, which it never did.
ai-hwaccel 2.3.27. Three more agnos filings, and one with cyrius.

**1050 tests** (was 1038) across 17 suites, 131 HTTP smoke checks, 29 benchmarks and 7 fuzz harnesses,
all green on Linux. The AGNOS guest test passes all 92 of its checks (was 64), in CI and locally,
including with QEMU held to a quarter of a CPU. fmt / lint / vet clean; x86_64, aarch64 and agnos
build.

### Added

- **CI boots agnos**, in the `agnos-guest` job.
  - `tests/agnos/run.sh --release` downloads agnos 1.57.5 and gnoboot 0.7.2 from their GitHub
    releases. It refuses them unless they match the SHA-256 recorded in the script: the same bytes
    2.4.0 was measured on.
  - It runs the guest test under QEMU (TCG, no KVM needed).
  - Rehearsed in `ubuntu:24.04` with the job's own steps, under `sh` (dash): all 92 checks passed,
    in 80 s. The build job's new lock steps were rehearsed there too.
  - A failed run keeps the serial log as an artifact.
- **agnos: detached calls.** `server_detach` forks there too (`fork`#96, a `pipe`#25), so MCP forwards
  and `web_fetch` / `web_search` run in a child and the loop keeps serving. Measured in the guest:
  with a forwarded call waiting on its server, `GET /v1/health` is answered in 2 ms. Run in place,
  as through 2.4.0, it would have waited for that server: up to the peer's 30 s bound for each
  receive that gets nothing (read in the peer's code, not timed).
  - The child writes its answer whole (`http_answer_into_pipe`). An agnos pipe is a 4080-byte ring
    whose write returns short, and sandhi's single write dropped the rest: measured, a 9 KB answer
    now comes back whole.
  - A child cannot be killed at the 60 s deadline on agnos (filed with agnos at 2.4.0). The client
    still gets its 504, and the child runs until its upstream gives up.
  - At most 4 children are alive at once (`SERVE_DETACH_CHILDREN_MAX`); one more call answers 503
    (`http.detached.busy`). The machine has 16 process slots, and the agents need them.
- **agnos: a start with no room for its channel answers 503** ("no room for another agent"). `CH_MINT`
  answers `-CH_E_FULL` when the machine's 16 channels, or daimon's 32 fds, are all in use. The start
  is audited `agent.spawn.capacity` (`AGENT_OP_CAPACITY`), and the agent is left as it was.
- `daimon_now_ms`, the clock every deadline in daimon now reads, and `daimon_write_all` (see Fixed).
- `503 Service Unavailable` among the reason phrases.

### Changed

- **agnos: answers are written in pieces.** daimon writes each answer itself, the same bytes sandhi
  would send, at most 1 KB at a time with a yield between writes (`daimon_write_all`). See Fixed.
- **agnos: a failed `spawn_path` is answered "agnos could not create the agent's process: its process
  table is full, or it cannot load the executable"** (500). It used to say "the agent executable could
  not be run". `#43` gives the same -1 for both causes (filed), and daimon checks the executable exists
  first.
- **ai-hwaccel 2.3.27** (was 2.3.24): macOS total RAM and native Apple Silicon detection. daimon calls
  nothing in it. The binary grows 4.2 KB, and no build warning changed on any target. That was
  measured by building both pins: a `cyrius build` re-resolves deps first, so a straight swap of the
  bundle does not test the old one.
- **CI resolves deps with `--no-lock`,** so the verify step checks the committed `cyrius.lock`. See
  Fixed.
- **`cyrius.lock` drops 36 entries.** They were leftovers in a local `lib/`: 35 identical to cyrius
  6.6.6's own stdlib files, one an old bayan packaging, and none included by anything. The lock now
  matches what a clean checkout resolves.
- **The guest test waits for conditions, not for fixed times.** Each wait polls with a deadline far
  past what it needs, and the programs read their clock with the same fallback as daimon.
- The agnos cross-build step's comment named daimon's agent child as the source of the one
  `sys_dup2` warning. It is nein's bundle (`_child_redirect`). daimon's child has been Linux-only since
  2.3.0.

### Fixed

- **agnos: a call to another server ran on daimon's loop** (audit AG-13). An MCP forward, or a
  `web_fetch` / `web_search`, held every other client, every agent channel and every stop until its
  server answered. The peer bounds each receive at 30 s, so a silent server could hold the loop up to
  30 s for each receive that got nothing. ADR-007 said agnos had no fork for daimon's use. That was
  not checked and was wrong: agnos has had `fork`#96 since 1.56.54.
- **agnos: daimon's clock stood still when the kernel refused its TSC calibration** (AG-12). cyrius's
  `clock_now_ms` reads `uptime_us`#95, which answers -1 for the rest of the boot after a refused
  calibration, so every deadline in daimon waited forever. Measured: a guest booted with QEMU held to
  25% of a CPU logged `tsc: calibration REFUSED`, and hung in its first 10 ms wait. `daimon_now_ms`
  then reads `uptime_ms`#40, the 100 Hz tick. The same boot now passes the whole guest test.
- **agnos: an answer over 2 KB to a client on the same machine stopped the machine** (AG-14). A TCP
  receive ring there is 2048 bytes, and `sock_send`#48 holds the CPU while it waits for room. The
  receiver cannot run to make it. Measured: a `GET /v1/agents` with a 2389-byte body made no progress
  for 150 s. Written in 1 KB pieces, it arrives whole. A local client that stops reading can still
  stop the machine; only agnos can fix that (filed).
- **CI never verified the committed `cyrius.lock`.** `cyrius deps` rewrote the lock just before
  `cyrius deps --verify` ran, so the step checked a lock written a moment before. Measured in
  `ubuntu:24.04`, it rewrote the committed 119-entry lock to 83 entries. With `--no-lock`, a lock that
  names a file the resolution does not vendor fails (`cannot hash`), and so does a wrong hash.

### Decided

- **`max_agents` stays at 1000 on agnos.** It bounds registrations, and a registration costs the
  kernel nothing. The kernel's tables bound running agents. Measured in the guest: 4 processes are
  live before any agent, 12 agents then run at once, and the 13th start is refused. Every slot and
  channel comes back when they stop (ADR-007's 2.4.1 addendum).

### Filed

With agnos, in its repo's `docs/development/issues/`:
- `2026-09-23-spawn-path-failure-gives-no-reason.md`: `#43` answers -1 for a full process table and
  for a missing or broken executable alike, and `proclist` cannot tell them apart either.
- `2026-09-23-tsc-calibration-refused-stops-the-us-clock.md`: one calibration at boot, no retry, and
  `#95` at -1 for the rest of it.
- `2026-09-23-sock-send-and-connect-hold-the-cpu.md`: `#48` and `#47` hold the CPU while they wait,
  so a send over 2 KB to a local process never finishes.

With cyrius, `docs/development/issues/2026-09-23-daimon-agnos-clock-stands-still-when-tsc-calibration-refused.md`:
on agnos, `clock_now_ns` does not check `#95`'s -1.

### Performance

- 2.4.0 against 2.4.1 on Linux, `tests/daimon.bcyr`, ten interleaved runs with the order alternating,
  medians. What 2.4.1 changed there is within ±2%: `ipc_frame_roundtrip` −1.4%,
  `ipc_poll_100_idle` −0.6%, `bus_broadcast_take_100` −1.7%, `agent_spawn_reap` +0.2%,
  `http_body_read3` −1.1%.
- Four benchmarks in code 2.4.1 did not touch moved 3–7%: `cosine_128d` +5.4%,
  `mcp_register_100_tools` +6.7%, `edge_stats_500` +4.2% and `mcp_find_tool_in_100` +3.0%. Their own
  run-to-run spread in the same set was 12–22%, and another session was using the machine: noise, not
  a change.
- No AGNOS performance claim. Writing answers 1 KB at a time there trades speed for not stopping the
  machine, and a measurement under QEMU would measure QEMU.

### Tests

- `tests/agnos/guest.cyr` (59, was 44):
  - how many agents run at once;
  - that the refused start keeps no channel, in daimon or in the kernel: four more refusals answer
    the same;
  - that the same number start again once they stop;
  - that a start with every channel taken is refused as `AGENT_OP_CAPACITY` and succeeds once one is
    free.

  It reports which clock daimon found, and waits for conditions throughout.
- `tests/agnos/http_client.cyr` (33, was 20):
  - the 503;
  - a forwarded MCP call to a server inside the guest: a 9 KB answer back whole, and health
    answered while a call waits;
  - a 2 KB+ answer.
- `tests/http.tcyr` (98, was 90): the 503 phrase, and the pipe writer's bytes against sandhi's, for
  an answer bigger than an agnos pipe. Checked against a mutant that changes one header: it fails 2
  of them.
- `tests/syscall_portability.tcyr` (46, was 42): `daimon_now_ms`.

## [2.4.0] - 2026-09-23

**daimon runs its agents on AGNOS.** On agnos, starting, stopping and collecting an agent, its channel
to daimon, daimon's own event loop and the supervisor's readings now use the kernel's own primitives:
`spawn_path`, `kill`, `waitpid`, `chan_op`, `proclist`. A new guest test boots agnos 1.57.5 under
QEMU. It drives `src/agent.cyr` directly (44 checks) and the real daimon binary over HTTP (20
checks). What agnos cannot do yet has been filed with agnos, nine filings, rather than designed
around. daimon's interim behaviour there is documented and audited
([docs/audit/2026-09-23-agnos-platform-audit.md](docs/audit/2026-09-23-agnos-platform-audit.md)).

**1038 tests** (was 1033) across 17 suites, **131 HTTP smoke checks** (was 130), 29 benchmarks and 7
fuzz harnesses, all green on Linux. The agnos guest test (`sh tests/agnos/run.sh`) passes all 64 of
its checks. It runs by hand, since CI has no agnos kernel; CI builds its programs. fmt / lint / vet
clean; x86_64, aarch64 and agnos build.

### Added (agnos)

- **Agent processes.**
  - `spawn_path`#43 starts them: the argv is `<exe> --agent-id <id> --agent-name <name>`, and the
    environment is daimon's own, filtered by `--agent-env`, within the kernel's limits of 16 entries
    and 1024 bytes.
  - `waitpid`#4 collects them, and `kill`#16 sends SIGTERM to stop them.
  - An agent that reads its signalfd stops. One that ignores SIGTERM stays *Stopping*, because agnos
    cannot end a process yet (filed).
- **Agent channels** over `chan_op`#97. `CH_MINT` makes the pair. `CH_ENDOW` moves the agent's end
  into the child, and its fd is announced as `AGNOS_IPC_FD`. `CH_SEND` / `CH_RECV` carry the traffic.
  The frames are Linux's byte stream, carried in 64-byte records. There, a frame is at most 4092
  bytes: an inbox holds 64 records and drops its oldest when full.
- **daimon's own event loop on agnos**, polled: accept#57 and recv#49 never block, and nothing can
  wait on a socket with epoll. It yields with `pause`#14 between passes. Deferred stops, agents
  collected as they exit, and per-connection deadlines all work as on Linux. It replaces sandhi's
  sync loop there. That loop retries accept's `EAGAIN` at once, so it never gives up the CPU itself,
  and the agents daimon starts need it.
- **Supervisor readings** from `proclist`#99: resident memory (4 KiB pages) and CPU time (100 Hz
  ticks). `agent_is_alive` reads the process table: `kill`#16 checks ownership, not whether the
  process is alive.
- `limits_enforced` in an agent's JSON while it has a process. It is `true` on Linux, where a start
  whose limits fail is refused, and `false` on agnos, where each start is also audited
  (`agent.limits.unenforced`).
- `daimon_yield_ms`: a wait that leaves the CPU to others.
- `tests/agnos/`: the guest test, its launcher, an HTTP client and three fixture agents. `run.sh`
  boots the prebuilt agnos kernel (`AGNOS_KERNEL`, default `../agnos/build/agnos`) under QEMU and
  reads the verdict from the serial console.

### Changed

- On agnos:
  - pause and resume answer 501 (SIGSTOP/SIGCONT stop nothing there yet);
  - an agent whose name has a space, or whose command line is over 127 bytes, answers 422
    (`spawn_path` splits on spaces);
  - `serve --agent-output capture` exits 1. A child inherits daimon's whole fd table, so every agent
    would hold every other agent's output pipe;
  - the listener is on the NIC's address, because `sock_listen`#56 takes no address. daimon warns and
    audits (`http.listen.not_loopback`).
- The 501 message reads "this operation is not supported on this target yet".
- **ai-hwaccel is pinned to 2.3.24 from its tag, with no `path`.** With a `path`, the tag is inert
  (cyrius resolves from the local checkout), and every build re-resolves, so a sibling checkout
  mid-change leaked into the lock at 2.3.4. The lock now records the tag's commit (`a2cb2aa`).
- CI formats, lints and builds `tests/agnos/`.

### Fixed

- agnos: the cyrius peer's `sys_access` is a stub that always fails, so no agent executable was ever
  found there. `_agent_runnable` uses stat#33.
- agnos: daimon's own blocking waits held the CPU. These were `agent_stop`'s loop and
  `daimon_reap_within`, and `sleep_ms`#41 disables preemption for the whole sleep. The agent being
  stopped never ran, so the stop gave up. Measured in the guest: that stop now completes, exit code 0.

### Filed with agnos

In the agnos repo, `docs/development/issues/2026-09-23-*.md`:
1. **Inbound TCP**: a SYN drained in interrupt context is dropped. A server there accepted 0 to 9 of
   12 connections, depending on how it waits.
2. A parent cannot end, stop or continue its child: signals are pending bits.
3. No per-process resource limits.
4. `spawn_path` cannot pass an argument that contains a space.
5. `sleep_ms`#41 holds the CPU.
6. `sock_recv`#49 never reports the end of a stream the peer has closed.
7. A TCP server cannot be loopback-only. TCP to 127.0.0.1 is dropped, and accept gives no peer
   address.
8. **TCP connection ids have no owner**: any process can read, write or close any connection. On
   agnos, an agent can interfere with daimon's API.
9. A child inherits every fd its parent holds; `exec_redirect` arms one fd; a failed `spawn_path`
   leaves `CH_ENDOW` armed.

### Performance

- 2.3.4 against 2.4.0, six interleaved runs, medians. Everything is within ±3% except two benchmarks
  in code 2.4.0 did not change (`src/mcp.cyr`, `src/edge.cyr`):
  - `mcp_manifest_100_tools` +3.1%;
  - `edge_stats_500` +4.1%.
- The agent and IPC benchmarks stay within ±2% (`agent_spawn_reap` −2.1%, `ipc_frame_roundtrip`
  +0.1%, `bus_broadcast_take_100` −1.1%), with the agent handle grown to 120 bytes and the channel
  record to 104.

### Tests

- `tests/agnos/guest.cyr` (44, in the guest):
  - start;
  - reap;
  - stop by SIGTERM, and the blocking stop;
  - the channel: a two-record frame is published with the agent as its source;
  - the proclist readings;
  - the 422 refusals and the pause refusal;
  - an agent that ignores SIGTERM;
  - no executable.
- `tests/agnos/http_client.cyr` (20, in the guest, against the real daimon over TCP to the guest's own
  address):
  - health, register, start (`limits_enforced:false`);
  - taking the agent's channel message;
  - pause 501;
  - the deferred stop;
  - a crash collected as FAILED;
  - the 422.
- `tests/agent.tcyr` (175): `limits_enforced`. `tests/syscall_portability.tcyr` (42):
  `daimon_yield_ms`. `tests/smoke.sh` (131): `limits_enforced` over HTTP.

## [2.3.4] - 2026-09-22

**daimon runs its own event loop, and the 2.3.x follow-ups are fixed rather than deferred.** Through
2.3.3 daimon served HTTP from inside sandhi's serve loops, which give their caller no turn of its
own. 2.3.3 therefore put the agent channels on a thread, whose heap lock slowed every allocation
once an agent started. A stop held the server for its agent's grace period, and messages waited
for an HTTP request to be routed. 2.3.4 replaces those loops with daimon's own: one thread, one
epoll set ([ADR-006](docs/adr/006-own-event-loop.md)). With it come the message routes, freed
messages, a non-blocking stop, process groups, death with daimon, the Host allowlist, cross-site
writes refused everywhere, output capture, edge capabilities, and calls that wait on another server
moved off the loop into a child process.

**1033 tests** (was 917) across 17 suites, **130 HTTP smoke checks** (was 84), 29 benchmarks and 7
fuzz harnesses, all green. **25 mutation runs, all caught** (one only after a test was added for it).
fmt / lint / vet clean; x86_64, aarch64
and agnos build. On aarch64 under qemu, the loop served an agent start, its channel's frame, take,
captured output and a stop.

### Fixed

- **The allocation lock is gone.** No thread is started (`tests/ipc.tcyr` checks `_threads_active`
  stays 0), so allocations are lock-free again with agents running. Measured with 100 channels open,
  against 2.3.3 with an agent started (medians of three):

  | | 2.3.3 | 2.3.4 |
  |---|---:|---:|
  | `config_default` | 294 ns | 87 ns |
  | `json_parse` | 1.24 µs | 440 ns |
  | `http_body_read3` | 2.75 µs | 1.25 µs |
  | `mcp_manifest_100_tools` | 258 µs | 141 µs |

- **A stop no longer holds the server** (VULN-014). The stop route begins the stop and defers its
  answer; the loop sends SIGKILL at the deadline and answers when the agent is gone, with the same
  body as before. Measured with an agent that ignores SIGTERM: the stop answered after 5.01 s (exit
  137), and `/v1/health` during it took 0.001 s five times out of five. In 2.3.3 it waited 4.8 s. A
  GET in between shows the agent Stopping (4).
- **Messages are freed** (VULN-018). A message is one freelist block, freed when the last queue
  holding it lets go: taken, or its agent deleted. The bus holds at most 64 MiB
  (`IPC_BUS_BYTES_MAX`). A delivered frame no longer allocates on the never-freed heap: 1000
  messages through a queue leave it as it was, and `bus_bytes` returns to 0.
- **Messages reach the bus at once.** Frames are routed as the loop reads them, not at the next HTTP
  request.
- **DNS rebinding and cross-site writes** (VULN-012's remainder):
  - While daimon listens on loopback, a request must name a loopback host (`127.0.0.0/8`,
    `localhost`, `[::1]`), or it gets 403.
  - A POST / PUT / DELETE from another site's page gets 403 on every route; in 2.3.0 only agent and
    task control refused it. A page served from a loopback host may still write.
- **An agent's children are stopped with it.** Each agent leads its own process group, and stop,
  pause and resume signal the group.
- **Agents die with daimon** (`PR_SET_PDEATHSIG`). The registry is in memory, so a survivor could
  never be reached.
- **Agents are collected as they exit** (within one 100 ms tick), not at the next agent request.
  Measured: an agent that exited at once was gone from `/proc` within 0.05 s; under 2.3.3 it stayed
  a zombie until a request (still one after 1.5 s).
- **A slow HTTP client holds only its own connection.** Reads never block, so a request beside a
  stalled client was answered in 6 ms; in 2.3.3 one slow client blocked everyone. A connection is
  closed after 5 s with nothing sent or 30 s without a whole request, and a response write that
  stalls fails after 5 s. sandhi's loop set no send timeout.
- **A call that waits on another server no longer holds daimon.** An MCP call forwarded to a
  registered endpoint (`tools/call`, `resources/read`, `prompts/get`) and `web_fetch` /
  `web_search` run in a child process; the loop relays the child's answer and serves everyone else
  meanwhile. sandhi's client sets no timeout by default, so on 2.3.3 an endpoint that accepted and
  never answered held all of daimon: `/v1/health` got no answer 11 s into such a call, after its
  caller had given up. Measured during a 2 s call, on each of the three paths: `/v1/health` 1.70 s
  → 0.0004–0.0005 s. A call now ends at 60 s (the MCP TypeScript SDK's default request timeout) with 504
  and an audit entry. With the bound cut to 3 s in a scratch build, the client got 504 at 3.01 s
  and the child was killed and reaped. When no child can be made, the call runs inline as before.
- **Ids no longer use up agent ids.** Edge nodes, federation nodes and recordings each have their own
  counter. Edge ids interleaved with agent ids: after five agents the first node was `"6"`.
- **Edge nodes keep their capabilities.** `POST /v1/edge/nodes` read none, and recorded every node as
  x86_64 / 4 cores / 4096 MB. The duplicate-name check is a lookup, not a scan that allocated a key
  vector per registration (`edge_register_100` 930 → 282 µs).
- The rate limiter no longer allocates a key per request.

### Added

- `POST /v1/agents/{id}/messages` (queue a message for an agent; source `"api"`) and
  `POST /v1/agents/{id}/messages/take` (take its queued messages, oldest first). Both refuse
  browsers.
- **Names on the bus**, first registration wins. A later agent with the same name gets no name route;
  the Rust original let the last one take it over. An all-digit name never routes, and an id is
  resolved before a name.
- A channel reply for a target nobody has: **`NACK_NO_TARGET` (4)**.
- `serve --agent-output capture`: each agent's stdout and stderr in a 32 KiB ring, served at
  `GET /v1/agents/{id}/output`, with invalid UTF-8 shown as U+FFFD. The default stays `inherit`.
- `serve --agent-env minimal`: agents get only PATH, HOME, USER, LOGNAME, SHELL, TERM, TMPDIR, TZ,
  LANG, LANGUAGE, LC_*, XDG_RUNTIME_DIR and AGNOS_* (VULN-015). The default stays `inherit`.
- Edge capabilities: `arch`, `cpu_cores`, `memory_mb`, `disk_mb` and `has_gpu`, validated (422). They
  appear in `GET /v1/edge/nodes/{id}` and are totalled in `/v1/edge/stats`.
- `/v1/metrics`: `ipc_channels`, `bus_bytes`.
- **504 Gateway Timeout**: a forwarded MCP call or `web_fetch` / `web_search` that has not finished
  within 60 s. Audit actions `http.detached.timeout`, and `http.detached.noanswer` (502) for a call
  whose child ended without an answer.

### Changed

- **The HTTP loop is daimon's** (ADR-006). Requests are framed, smuggling-checked and answered with
  sandhi's public functions as before, and eight probes answered identically on 2.3.3 and 2.3.4.
  `serve --async` is accepted and runs the same loop; the banner says `event loop`. AGNOS keeps
  sandhi's loop.
- **daimon raises its own descriptor limit** to fit `max_agents` (4192 for the default 1000), warns
  at start when the hard limit is lower, and gives each agent back the limit it started with. Each
  running agent holds one of daimon's descriptors (two with `--agent-output capture`), and the loop
  keeps up to 128 connections open. With the limit pinned at 1024, systemd's default soft limit,
  capture mode's 507th start answered 500 while the API kept answering.
- **Channel replies say where the message went.** `ACK` means queued, `NACK_QUEUE_FULL` means the
  target's queue or the bus is full, and `NACK_NO_TARGET` is new. In 2.3.3 `ACK` meant only
  accepted, and an unknown target was dropped silently.
- **Library:** `msg_bus_publish` / `msg_bus_send_to` take the message, and free it if no queue does.
  They return the routing outcome: `Ok(n)`, `Err(DAIMON_ERR_AGENT_NOT_FOUND)` or
  `Err(DAIMON_ERR_IPC_FAULT)`. A message's id is `ipc_msg_id(m)`, an integer.
  `agent_spawn_with_limits` takes a seventh argument, the output pipe (`-1` for none), and
  `agent_stop` is now `agent_stop_begin` + `agent_stop_step` (the blocking `agent_stop` remains).
  `server_detach(work, arg)` runs a handler's work in a child; `server_defer(fp, arg)` answers
  later.

### Removed

- The channel service thread, its hand-off, `ipc_take` and `ipc_drain` (2.3.3).

### Performance

Three interleaved runs each, medians.
- **Sequential HTTP requests over fresh connections** (3000 × `GET /v1/health`, all answered 200):
  2.3.3's sandhi loop 111.9 µs, 2.3.4's loop 113.3 µs (+1.3%, higher in each of the three pairs).
  On the rate-limited path (429, each with an audit entry) an early version of the loop measured
  +6.7%; reading on accept (a local client has usually sent its whole request) removed an epoll
  round trip, and that path measured 133.8 µs against 134.6.
- The shared benchmarks, 2.3.3 against 2.3.4, agree within ±3%, except:
  - `edge_register_100`: 930 → 282 µs;
  - `edge_stats_500`: 58.6 → 63.6 µs (+8.4%; it now totals capacities);
  - `agent_reap_live`: −5.0%, on code 2.3.4 did not change.
- New or changed (still 27 + 2 benchmarks):
  - `ipc_frame_roundtrip` 12.1 µs (single-threaded; 2.3.3's thread: 11.6);
  - `ipc_poll_100_idle` 9.5 µs, the poll-based pass tests use (the loop uses epoll). It replaces
    `ipc_drain_empty`, whose hand-off is gone;
  - `bus_broadcast_take_100` 14.0 µs, a broadcast's whole life including the frees. It replaces
    `bus_broadcast_100`, which only published.
- A poll-based loop measured 92.7 µs per pass at 1000 open channels; that is why the loop uses epoll.
- A detached call costs a fork: a forwarded MCP call to an endpoint that answers at once took
  470.3 µs on 2.3.3 and 616.8 µs now (+146.5 µs; 300 calls a run, three runs each).

### Security

The 2.3.4 addendum to [docs/audit/2026-09-22-agent-lifecycle-audit.md](docs/audit/2026-09-22-agent-lifecycle-audit.md)
covers the new loop against the Slowloris class (CVE-2007-6750). It closes VULN-012's remainder,
VULN-014 and VULN-018, gives VULN-015 its option, and bounds calls to other servers (CWE-1088:
sandhi's client had no timeout, so one hung MCP endpoint held daimon). It also records what is left:
- a child that leaves its agent's process group is out of reach;
- one local client can take all 128 connection slots, each for up to 30 s.

### Tests

- `tests/ipc.tcyr` (146):
  - the channel tests drive the loop's channel pass (`ipc_poll_once`), with no thread and no
    timing races;
  - the bus: freeing (a freed block is reused), broadcast sharing, the byte cap, unsubscribe, names;
  - reply codes;
  - output rings.
- `tests/agent.tcyr` (173):
  - the non-blocking stop;
  - stop / pause / resume reaching an agent's child;
  - an agent dying with the daimon that started it;
  - the descriptor limit;
  - the minimal environment;
  - captured output.
- `tests/http.tcyr` (90): the Host allowlist and origin checks, and UTF-8 repair.
- `tests/edge.tcyr` (53), `tests/federation.tcyr` (82) and `tests/screen.tcyr` (33): the id counters
  and capabilities.
- `tests/smoke.sh` (130):
  - messages end to end;
  - detached calls: `/v1/health` during 2 s calls on the three paths, their answers, every child
    reaped (mutation-checked: run inline, the three health checks fail at 1.70 s);
  - a slow client and a 5 s stop not holding the server;
  - Host and Origin;
  - edge capabilities;
  - captured output.
- A fixture agent's own children write to `/dev/null`. One left running by a regression held the
  suite's output pipe for 300 s instead of failing it.

## [2.3.3] - 2026-09-22

**Agents can talk to daimon.** Every agent daimon starts now has a channel: one end of a socketpair,
open in the agent as **fd 3** and announced as `AGNOS_IPC_FD=3`. The agent writes length-prefixed
JSON frames and reads one reply byte for each. A service thread in daimon reads the channels, and
the messages it accepts go onto daimon's message bus at the next HTTP request. This is the last
2.3.x step of the lifecycle arc. Reading and sending messages over HTTP comes next.

**917 tests** (was 833) across 17 suites, **84 HTTP smoke checks** (was 70), **29 benchmarks** (was
26) and 7 fuzz harnesses, all green. Twelve mutation runs, all caught. fmt / lint / vet clean;
x86_64, aarch64 and agnos build.

⚠ **Once an agent has started, daimon's allocations are slower.** The channel service is daimon's
first thread. From the moment any thread exists, the stdlib allocator takes its shared-heap lock on
every call (`lib/alloc.cyr`: the lock-free path holds only while no thread has started, and the flag
never resets). Measured on the daimon benchmarks, three runs each, medians, thread up versus not:
`alloc(64)` 10 → 53 ns; `json_parse` 429 ns → 1.24 µs; `http_body_read3` 1.29 → 2.75 µs;
`mcp_manifest_100_tools` 141 → 258 µs. Paths that do not allocate are unchanged. A daimon that never
starts an agent never starts the thread and pays nothing. [ADR-005](docs/adr/005-agent-channels.md)
records the trade and the roadmap the ways out.

### Added — the agent channel

- **The channel** (`src/agent.cyr`, `agent_start`):
  - a close-on-exec socketpair per start;
  - the child moves its end to fd 3, closes every other descriptor above stderr, and gets
    `AGNOS_IPC_FD=3` added to daimon's environment (any `AGNOS_IPC_FD` daimon itself inherited is
    replaced);
  - daimon's end goes to the service thread, which owns it from then on;
  - stop and reap close it, after reading what the agent had already written.
- **The wire protocol** ([docs/guides/agent-ipc.md](docs/guides/agent-ipc.md)):
  - a frame is a 4-byte big-endian length, then at most 65536 bytes of JSON (length 0 is a
    keep-alive);
  - the body is an object with a required `target` (an agent id, a name, or `"*"`), an optional
    `type` (default `event`) and an optional `payload` of any JSON;
  - the reply is one byte: 1 ACK, 2 NACK_QUEUE_FULL, 3 NACK_INVALID;
  - **the source is always the channel's agent**, whatever the frame says.
- **The service thread** (`src/ipc.cyr`):
  - polls every channel and reassembles split and joined frames, with non-blocking reads;
  - validates with the same rules as HTTP bodies (`json_object_ok`, moved to `src/error.cyr`);
  - hands records to the main thread through a bounded queue.

  It closes a channel on:
  - a length over the limit;
  - a frame not finished within 5 s;
  - an agent that hangs up mid-frame.

  Each of these is audited (`ipc.frame.oversize` / `.timeout` / `.short`, with the agent's id).
- `ipc_drain` runs at the top of every HTTP request. It puts accepted messages on the bus (at most
  1024 a request) and channel faults on the audit chain. With nothing pending it costs 56 ns
  (`ipc_drain_empty`).
- **Every registered agent has a bus queue**, from `POST /v1/agents` until `DELETE`.
- `/v1/metrics`: `ipc_messages`, `ipc_refused`, `bus_dropped`.

### Fixed

- **daimon's exit left it running** once a thread existed. The epilogue called `sys_exit`, which is
  exit(2) and ends only the calling thread (`lib/syscalls.cyr` says to use `sys_exit_group`). A
  `serve` that returned after an agent had started would have left daimon up with its main thread
  gone. The ipc suite showed it: it printed its summary and never exited. Now `sys_exit_group`.
- **The bus was unbounded.** Subscriber queues now hold 100 messages (the Rust original's channel
  size). Messages past that are dropped and counted, and `msg_bus_send_to` a full queue is an `Err`.
- **Message ids used up agent ids**: `ipc_msg_new` drew from `_next_agent_id`. Messages have their
  own counter now.
- Found while building this release, before it shipped: a frame refused because the hand-off was
  full had already built its record, leaking 224 bytes of never-freed heap per refused frame. The
  room is now checked first, and a refused frame allocates nothing (tested).

### Removed

- **The socket-FILE endpoint**: `AgentIpc`, `agent_ipc_new` / `bind` / `accept_one` / `send` /
  `cleanup`. Nothing called it, and it carried the three defects 2.2.3 found and parked for this
  step, all gone with it:
  - its `SO_PEERCRED` check failed open ([CWE-636](https://cwe.mitre.org/data/definitions/636.html));
  - a message cut short was ACKed as whole ([CWE-130](https://cwe.mitre.org/data/definitions/130.html));
  - a silent peer held the accept loop.

  Every agent runs as daimon's own uid, so a uid check could not tell agents apart anyway. VULN-006
  is superseded.

### Security

The 2.3.3 addendum to [docs/audit/2026-09-22-agent-lifecycle-audit.md](docs/audit/2026-09-22-agent-lifecycle-audit.md)
checks the new surface against D-Bus's CVE-2014-3639 (incomplete connections) and CVE-2014-3638
(one client's volume), and journald's CVE-2018-16865 (allocation driven by socket input). It adds:
- **VULN-018** (MEDIUM, open): a delivered message costs 451 bytes of heap that is never freed. Its
  mitigations and the remaining exposure are measured there.
- **Frame parsing runs in the service thread's own arena**, reset per frame. The tree cost the
  shared heap 1,496 bytes a frame; a handed-over frame now costs 224, and a refused one 0.
- **One busy agent cannot starve the others**: at most 16 frames per channel per pass.

### Performance

- `bus_broadcast_100` (a broadcast to 100 subscribers): **11.18 → 3.37 µs**, because the broadcast
  walks the subscriber map in place (`map_iter`) instead of building a key vector per message.
  Measured three runs each in the same harness, built against 2.3.2 and 2.3.3.
- The other 24 shared benchmarks, 2.3.2 against 2.3.3 (three interleaved runs each, medians), agree
  within −2.8% … +1.1%, except for two:
  - `http_body_read3` read +4.0%. A focused re-run, five runs each, gave 1.301 µs against 1.305 µs
    (+0.3%);
  - `mcp_find_tool_in_100` swung between 94 and 154 ns within each build.
- New:
  - `ipc_frame_roundtrip`: 11.6 µs, one message from the agent's write to its ACK, through the real
    thread;
  - `ipc_drain_empty`: 56 ns;
  - `bus_broadcast_100`.
- The allocation cost with the thread running is at the top of this entry.

### Tests

- `tests/ipc.tcyr`: the socket-file tests are replaced by channel tests through the real service
  thread. They cover:
  - ACK;
  - each of 12 refusals, and a claimed source being ignored;
  - keep-alive, joined and split frames, exactly 65536 bytes;
  - oversize, short and timeout;
  - a full hand-off, including its zero heap cost;
  - drain and audit, remove-after-read and replace;
  - the arena's heap bound;
  - bounded queues.
- `tests/agent.tcyr`: a started agent sees `AGNOS_IPC_FD=3` and a socket on fd 3, and fds 4–9 closed.
  Its frame is ACKed and reaches daimon from its own id. daimon's end closes on stop and on reap even
  while the agent's child still holds fd 3, with no descriptor leaked.
- `tests/smoke.sh`: 14 checks over HTTP. 101 frames with 101 ACKs; the metrics; a deleted agent's
  queue gone; an oversize length closing the channel and reaching the audit chain. The lifecycle
  fixture now holds one socket (its channel), not none.
- Every unit that includes `src/agent.cyr` now includes `src/ipc.cyr` and `lib/thread.cyr`. cyrius
  makes an undefined call only a warning when nothing reaches it.

### Recorded (roadmap)

- Routes to read an agent's queue and to send to an agent; name registration on the bus.
- The allocation lock: a channel process instead of a thread, or a serve-loop hook to run the
  service on the main thread.
- VULN-018: a per-agent frame rate.

## [2.3.2] - 2026-09-22

**Request strings arrive as the client sent them.** Until now almost every handler read its body with
bayan's flat parser. bayan's own contract says that parser keeps the raw source bytes, escapes
undecoded, and tells callers who need decoded values to use its tree parser. daimon stored the
raw bytes as if they were decoded. The same scan also misread nested objects. 2.3.2 moves every
handler to the tree parser and checks each body once, at the boundary.

**833 tests** (was 797) across 17 suites, **70 HTTP smoke checks** (was 60), **26 benchmarks** (was
25) and **7 fuzz harnesses** (was 6), all green. The ten new smoke checks all pass here and all fail
on 2.3.1. Five mutation runs, all caught. fmt / lint / vet clean; x86_64, aarch64 and agnos build.

### Fixed — measured on 2.3.1, then on the fix

| Body | 2.3.1 | 2.3.2 |
|---|---|---|
| `{"name":"say \"hi\" \\o/ \u00e9"}` | stored `say \"hi\" \\o/ \u00e9`, escapes intact | `say "hi" \o/ é` |
| `{"meta":{"x":1,"name":"nested"},"name":"top"}` | name `nested` | `top` |
| `{"meta":{"x":1},"name":"after"}` | name missing (`unnamed`) | `after` |
| `POST /v1/mcp/call {"arguments":{"x":1,"name":"libro_export"},"name":"libro_verify"}` | ran **libro_export** | libro_verify |
| `{"callback_url":"http:\/\/127.0.0.1:9\/"}` | 400, "invalid callback_url" | 201 |
| a control byte in stored text | dropped on output | `\u0001` |

- **Every string field is affected.** That covers agent, task, MCP tool, resource and prompt names,
  descriptions and ids, RAG `text` and `query`, `callback_url`, `uri`, `node_id`, `agent_id` and a
  task's `reason`. Before, a stored name was also what an agent received as `--agent-name`.
- **The MCP line is a parser differential** (VULN-017, CWE-436). The flat scan ends an unquoted value at
  its first `,` or `}`, so a nested object's keys became top-level fields. daimon then ran a different
  tool from the one the forwarded body, or any JSON-aware proxy in front of it, names. The details are
  in the 2.3.2 addendum to [docs/audit/2026-09-22-agent-lifecycle-audit.md](docs/audit/2026-09-22-agent-lifecycle-audit.md).
- A decoded string is a fresh copy, never a view into the request buffer that sandhi reuses. That
  closes the 2.2.x retention-leak class at its source.
- `json_escape_str` writes control bytes other than `\n` `\r` `\t` as `\b`, `\f` or `\u00XX`. It
  used to drop them, which went unnoticed only while inputs kept their escapes.

### Changed — the request boundary (behaviour change)

A body is now **one JSON object**, checked once by `http_body_json`. A body is refused with **400**
when it:
- is not JSON (for example form-encoded), has trailing content, or is not an object. 2.3.1 accepted
  these and used defaults;
- repeats a **top-level key**. 2.3.1 kept the first. Parsers disagree on which one wins, which is
  the gap CVE-2017-12635 turned into CouchDB admin rights; Bishop Fox's JSON interoperability
  research recommends a fatal error;
- has **U+0000 in a top-level string**. Such a field is truncated wherever it becomes a C string
  (registry keys, argv, audit entries). Nested values are not inspected.

Field types:
- A string field takes a JSON string or a number, read as its text. `"agent_id": 3` still reads
  `"3"`, as it always did. true / false, objects and arrays are not strings.
- An integer field takes a number (a fraction is truncated), a numeric string as before, or true /
  false as 1 / 0. The flat reader read `"gpu_available": true` as 0.
- RAG `metadata` keeps any JSON value: a string as itself, anything else as compact JSON. The flat
  reader kept an object only up to its first comma.

**Migration**: a client sending real JSON needs no change, and now gets back exactly what it sent. A
client relying on non-JSON bodies or duplicate keys gets 400 with the reason in `error`.

### Removed

- `jget` / `jget_int` (`src/error.cyr`), the lookups over the flat parse. No handler uses them, and
  leaving them would keep the wrong reader looking like the usual one. The readers are
  `http_body_json` and `http_json_str` / `_int` / `_has` / `_text` in `src/http.cyr`. The prompt
  handlers' own typed reader, `_mcp_v_str`, folded into `http_json_str`.

### Tests

- `tests/http.tcyr`, 37 new assertions, all built from the bodies the flat reader got wrong:
  - decoding, including a surrogate pair;
  - nesting;
  - every refusal (non-JSON, non-object, trailing content, duplicate key, U+0000, an unknown escape,
    a lone low surrogate);
  - U+0000 left alone in nested values;
  - raw control bytes still accepted;
  - reuse of the request buffer;
  - every reader.
- `tests/daimon.tcyr`: `json_escape_str`'s output decodes, through bayan's independent decoder, back to
  every control byte 1..31, a quote, a backslash, DEL and a UTF-8 character.
- `fuzz/json_strings.fcyr`, new, 16,000 generated cases:
  - encode → read round trips;
  - random code points in every legal JSON form (literal, short escape, `\uXXXX` in either case,
    surrogate pairs) → read;
  - the U+0000 and duplicate-key refusals;
  - nested keys never surfacing.

### Performance

Reading a body the new way costs **1.31 µs** (`http_body_read3`: parse, boundary checks, three decoded
fields), against **0.46 µs** for the flat parse alone (`json_parse`, same body, kept as the baseline).
That is under a microsecond more per request. The committed 2.3.1 bench binary and this one, run back
to back (three runs each, medians), agree within −5.0% … +6.2% on the 23 shared benchmarks. The two
largest moves, `trace_id_hex` (+3 ns) and `mcp_register_100_tools` (+5.3%), are on code this release
did not touch, and earlier A/Bs saw `mcp_register_100_tools` swing between 58 and 70 µs from run to
run.

### Recorded (roadmap)

- Edge nodes take their ids from the agent counter (`_next_agent_id`, `src/edge.cyr`), so agent and
  edge ids interleave: after five agents, the first edge node is `"6"`. The ids stay unique. P3.
- The remainder of 2.3.x: IPC.

## [2.3.1] - 2026-09-22

**A scheduled task can now start and finish.** samay places tasks on nodes, but through the API every
task stopped at SCHEDULED. Nothing moved it to RUNNING, nothing could complete it, and it held its
node's capacity until someone cancelled it. 2.3.1 adds the routes an executor uses to report a task
running and then done, and a way for it to find its work. This is roadmap 2.3.x's third step.

**797 tests** (was 741) across 17 suites. **60 HTTP smoke checks** (was 43), **25 benchmarks** (was
24) and 6 fuzz harnesses, all green. The scheduler fuzz harness now drives daimon's start and complete
and checks the node's reservation accounting after every operation. Each fix has a test that fails
without it: five mutation runs on the unit suite and two on the fuzz harness, all caught. fmt / lint /
vet clean; x86_64, aarch64 and agnos build.

### Added

| Route | Does | Answers |
|---|---|---|
| `POST /v1/scheduler/tasks/{id}/start` | SCHEDULED → RUNNING, stamps `started_at` | 200 task; 404; 409 wrong status; 403 from a browser |
| `POST /v1/scheduler/tasks/{id}/complete` | RUNNING → COMPLETED, or FAILED with `{"status":"failed","reason":"…"}`; returns the node's capacity at once | 200 task; 400 status not completed/failed; 404; 409; 403 |
| `GET /v1/scheduler/nodes/{id}/tasks` | the node's SCHEDULED and RUNNING tasks: how an executor finds its work | 200 `{"node_id","tasks":[…],"count"}`; 404 unknown node |

- **No body, or no `status`, completes the task.** `status` accepts `completed` / `failed`, or
  the task JSON's `Completed` / `Failed`.
- A task's JSON gains `agent_id`, `node` (where it was placed) and `fail_reason`. `node` and
  `fail_reason` are null when unset. The existing fields are unchanged and still come first.
- `GET /v1/scheduler/stats` gains `average_wait_time_ms` and `average_run_time_ms`. samay has always
  computed both from `started_at`, and nothing set `started_at` until now, so both read 0.
- Audit events `task.start`, `task.complete` and `task.fail` name the task and record its agent.
- `src/sched.cyr` holds `sched_task_start` / `sched_task_complete`, the work the routes do. It is kept
  apart from the HTTP layer so `tests/sched.tcyr` (56 tests) and the fuzz harness drive it against a
  real samay scheduler.

### Security

- **Task start and complete refuse browser-originated requests**: 403 for any request carrying
  `Origin`, audited as `task.control.origin`. This is the rule 2.3.0 set for agent control, applied to
  two new routes, so no existing client changes.
- **VULN-016 (open, recorded)**: any client that reaches the API can report any task's state. It can
  complete a RUNNING task early, which returns its capacity while the work may still run, or mark
  one RUNNING that nothing runs. The loopback bind and the Origin guard limit who can do that.
  Executor identity arrives with roadmap 2.5.x. CWE-862; for the class, see CVE-2026-48592. The
  details are in the addendum to [docs/audit/2026-09-22-agent-lifecycle-audit.md](docs/audit/2026-09-22-agent-lifecycle-audit.md).
- `fail_reason` is cloned where it is kept. It arrives as a view into the request buffer, which the
  next request overwrites (the 2.2.1 agent-name leak class). A test reuses the buffer and checks the
  reason survives.

### Fixed

- **samay answers `Err(1)` both for an unknown task and for a refused transition.** So the complete
  route looks the task up first: an unknown id is 404 and a wrong status is 409. (The existing cancel
  route still answers 404 for both; see Recorded.)
- A task's status name was read from a 7-slot array indexed by the status, so a value outside 0..6
  would have read past it. It is now a lookup that answers `Unknown`.

### Performance

`sched_start_complete`, the work of one start plus one complete including the reservation release,
takes **3.49 µs** (`tests/daimon.bcyr`). **No regression**: the committed 2.3.0 bench binary and this
one, run back to back (three runs each, medians), agree within −5.0% … +3.5% on all 22 existing
benchmarks. None of the changed code is on their path.

### Recorded, not fixed (roadmap)

- **2.3.2 — request strings keep their JSON escapes.** daimon reads bodies with bayan's flat parser,
  whose contract (`bayan_json_parse`) says the values are the raw source bytes with escapes NOT
  decoded. daimon stores them as if decoded. Measured: an agent registered as `say "hi" \o/ é` comes
  back as `say \"hi\" \\o/ \u00e9`. Every string field is affected: names, RAG `text` / `query`,
  `callback_url`, `agent_id`, the new `reason`, and more. The fix is its own release, next.
- VULN-016 above.
- The cancel route still answers 404 for a task in the wrong status. That is left as it is: changing
  it would change an existing route's answer.
- The remainder of 2.3.x: IPC, after 2.3.2.

## [2.3.0] - 2026-09-22

**daimon can start, stop, pause, resume and delete agents through its API.** Until now it could
register an agent and read it back, and nothing else: the process code under the router existed and
had never run. 2.3.0 wires it up. That is the first two steps of roadmap 2.3.x (start/stop, then
signals and reaping). Running that code for the first time found eight defects in it, all fixed here.
Process control also made two older exposures serious, and both are fixed: the API listened on
every interface, and any web page could drive it.

**Upgrading — the bind address changed.** daimon now listens on `127.0.0.1`, the address config has
always named and the Rust original bound. Clients on other hosts (edge nodes, federation peers) need
`serve --listen 0.0.0.0`. See Security.

**741 tests** (was 645) across 16 suites, **43 HTTP smoke checks** (was 18), **24 benchmarks** (was
21) and 6 fuzz harnesses, all green. The tests run real child processes, and each lifecycle fix has
a test that fails when the fix is reverted (nine mutation runs, nine caught). fmt / lint / vet
clean. x86_64, aarch64 and agnos build, and the aarch64 binary was run under qemu-aarch64. The full
audit is [docs/audit/2026-09-22-agent-lifecycle-audit.md](docs/audit/2026-09-22-agent-lifecycle-audit.md).

### Added — the agent lifecycle on the API

| Route | Does | Answers |
|---|---|---|
| `POST /v1/agents/{id}/start` | runs the agent's process | 200; 409 wrong status; 422 no executable for its type; 501 on AGNOS (2.4.x) |
| `POST /v1/agents/{id}/stop` | SIGTERM, up to 5 s, then SIGKILL | 200, with the `exit_code` |
| `POST /v1/agents/{id}/pause` · `/resume` | SIGSTOP · SIGCONT | 200; 409 wrong status |
| `DELETE /v1/agents/{id}` | forgets the agent | 200; 409 while it has a process |

- **What runs is chosen by daimon, never by the request.** A registration may name a `type`
  (`System`, `User` or `Service`, agnostik's `AgentType`; default `User`). The start runs
  `agnos-agent-<type>-agent` from `/usr/lib/agnos/agents`, then `/opt/agnos/agents`, else
  `/usr/bin/agnos-agent-runner`, as the Rust original did. It passes the Rust original's argv,
  `--agent-id <id> --agent-name <name>`. The original's third directory, cwd-relative
  `./agents`, is dropped. `serve --agents-dir DIR` replaces the search, runner included.
- **The child is set up the way a supervisor's should be:**
  - every inherited descriptor above stderr is closed (see Security);
  - stdin is `/dev/null`;
  - SIGPIPE is back to its default;
  - the supervisor's quota becomes the rlimits: RLIMIT_AS 1 GiB and RLIMIT_CPU 3600 s, checked, so a
    limit that cannot be applied refuses the start (VULN-010);
  - the environment is daimon's own, as the Rust original passed it.
- **A start reports a failed exec as a failure.** Before, a missing executable looked like a running
  agent until it exited 127. The spawn uses a close-on-exec pipe, the one Rust's `Command::spawn`
  uses.
- **Exit status.** Agents that exit on their own are collected on every agent route. Exit 0 leaves
  the agent STOPPED; anything else, or death by a signal, leaves it FAILED. A FAILED agent can be
  started again directly. Responses gain `type` and `exit_code`, where `exit_code` is null until a
  process exits and 128 + the signal number if a signal killed it. `status` is still the integer it
  was.
- `config` `max_agents` (1000) is now enforced: registration answers 409 at the limit. It was never
  checked, and now every record can become a process.
- `serve --agents-dir DIR` and `serve --listen ADDR`. `help` lists both, and `--trace` too, which
  it had omitted.

### Security

- **VULN-011 — the HTTP API listened on every interface.** Both serve modes passed `INADDR_ANY()`.
  `config` has always said `127.0.0.1` and nothing read it. Measured: `ss -ltn` →
  `0.0.0.0:<port>`. Now `listen_addr` is bound, `--listen` widens it deliberately, a malformed value
  exits 1, and the banner names the address. (AGNOS ignores the address: its kernel binds the one
  NIC.) CWE-1327. For the class, see CVE-2023-48022 ("ShadowRay": an unauthenticated job API reachable
  from networks).
- **VULN-012 — web pages could drive agents.** A `text/plain` POST carrying
  `Origin: https://attacker.example`, which a browser sends from any page with no CORS preflight,
  **started an agent** (measured, 200). A foreign `Host` header is also answered, so DNS rebinding
  reaches the API. Start / stop / pause / resume / DELETE now answer **403** to any request carrying
  an `Origin`, and record it as audit event `agent.control.origin`. daimon's own clients send none.
  This is the class of CVE-2022-28108 / CVE-2022-28109 (Selenium Grid) and CVE-2024-28224 (Ollama).
  **Still open** (roadmap 2.5.x): the other mutating routes still accept a cross-site POST, and
  there is no Host allowlist.
- **VULN-013 — agents would have inherited daimon's sockets.** `tcp_socket` and `sock_accept` do not
  set close-on-exec, and the spawn never closed descriptors. Reverting the fix and running
  `tests/smoke.sh` shows the agent holding **2 sockets**: daimon's listener and the requesting
  client's connection. The child now closes every descriptor from 3 up (`close_range`, with a
  per-descriptor fallback before Linux 5.9). Fixed before any route could reach it. CWE-403; for the
  class, see CVE-2024-21626 (runc "Leaky Vessels").
- The pre-2.3.0 `agent_start(h, executable)` expected the route to pass it an executable from the
  request body. On an unauthenticated API that would have been remote code execution. The type
  lookup above replaces it.

### Fixed — in the lifecycle code, when it first ran

None of this had ever executed; each fix has a test that fails without it.

- **`agent_stop` SIGKILLed every agent.** It checked once, with a non-blocking wait, straight after
  SIGTERM, then sent SIGKILL. Now it waits out a grace period on a monotonic clock. A SIGTERM-ignoring
  agent took 5,008 ms to stop; with counted sleeps it had taken 5,359 ms. A **paused** agent also
  gets SIGCONT, because a stopped process cannot act on SIGTERM.
- **Agents started with SIGPIPE ignored.** daimon ignores it, and an ignore survives `execve`. The
  child now calls `signal_default(SIGPIPE)`, the stdlib's documented remedy.
- **A failed exec, or an rlimit that would not apply, was `Ok(pid)`.** Both are now `Err` before the
  start returns (see Added).
- **`waitpid(0)` and `kill(0)` were reachable.** An agent record with pid 0 would have reaped any
  child, or signalled daimon's own process group, daimon included. `daimon_reap_code` and
  `daimon_signal` refuse pid ≤ 0.
- **Exited agents were never reaped.** They stayed RUNNING with a pid the kernel may reuse, and
  their processes stayed zombies. An agent's pid is now cleared in the same step that reaps it, so it
  is never signalled again.

### Performance

The new work, measured against the real code (`tests/daimon.bcyr`):

| Benchmark | avg | min | iters |
|---|---:|---:|---:|
| agent_spawn_reap — fork, child setup, exec `/bin/true`, report, reap | 1.35 ms | 1.28 ms | 200 |
| agent_reap_sweep_100_idle — the sweep every agent route runs, no processes | 0.95 µs | 0.91 µs | 100000 |
| agent_reap_live — the sweep's cost per running agent (one `waitpid`) | 0.51 µs | 0.48 µs | 100000 |

At the 1000-agent limit with every agent running, the sweep adds about 0.5 ms to an agent request.
It walks the registry with `map_iter`, not `map_keys`, so it allocates nothing: every agent route
runs it, and daimon's heap does not free. **No regression elsewhere.** The committed 2.2.3 bench
binary and this one, run back to back (3 runs each, medians), agree within −4.7% … +2.9% on all 19
existing benchmarks, 16 of them faster. (Today's absolute numbers sit a few percent above the
2.2.3 table for both binaries. That is the machine, not the code: the 2.2.3 binary reads
`mcp_find_tool_in_100` at 102 ns now against its recorded 93 ns.)

### Changed

- Banner: `daimon v2.3.0 listening on port 8090 (sync, 127.0.0.1)`. The address is omitted on
  AGNOS.
- Internal signatures (no consumer links daimon's code, and crab reaches it over HTTP):
  - `agent_start(h, mem_limit, cpu_secs)`;
  - `agent_spawn_with_limits(exe, argv, envp, mem_limit, cpu_limit)`;
  - `agent_send_signal` is replaced by `daimon_signal` (`src/syscalls.cyr`), and the new
    `daimon_reap_code` keeps the exit status;
  - `DAIMON_REAP_TRIES` is now `DAIMON_REAP_BUDGET_MS`, a clock bound.
- AGNOS: a start answers 501 until 2.4.x maps `sys_spawn_path`. The agnos build's
  undefined-function warnings drop `sys_execve` and `sys_pidfd_open`.

### Recorded, not fixed (roadmap)

- A stop holds the single-threaded server for up to ~6 s. Measured: a request sent during a 5 s
  stop waited 4.8 s, in both serve modes. (VULN-014)
- Agents inherit daimon's environment, so any secret in it reaches them. This is Rust parity.
  (VULN-015)
- A stop signals the agent's own process only; its children are not signalled.
- Agents outlive a daimon crash.
- stdout and stderr are inherited, not captured.
- The remainder of roadmap 2.3.x: task start and complete, then IPC.
- **aarch64 RLIMIT_AS is unverified.** Under qemu-aarch64 every other check passed, but QEMU's
  user-mode `prlimit64` never applies RLIMIT_AS (`linux-user/syscall.c`). The call's effect on
  aarch64 hardware was not measured.

## [2.2.3] - 2026-09-22

**The 2.2.x test-integrity arc is finished: no test, benchmark or fuzz harness uses a copy of
daimon's code any more.** Moving the last ten modules onto their real source did what the arc said
it would — it found defects the copies had hidden. **Seven are live on the HTTP API** (one only
under `serve --trace`), among them a security hole — an external tool could take over a builtin;
the rest sit in code no route reaches yet, including a memory store that killed the process on its
first call. It also overturns one of
this project's own earlier conclusions (2.2.0's "stdlib procfs gap" was daimon's bug).

**645 tests** (was 368) across 16 suites, every one including the real `src/` module; **6 fuzz
harnesses**, property-based and now run by CI (~160,000 generated cases); **21 benchmarks** against
the real code; an HTTP smoke script (`tests/smoke.sh`) now run by CI. fmt / lint / vet clean, lock
verified, x86_64 + aarch64 + agnos build, and the agnos build boots on AGNOS 1.57.5 and listens.

### Security — an external MCP tool could take over a builtin

`POST /v1/mcp/call` sent a call to the external callback URL whenever the tool name had one — and
nothing stopped an external registration from using a **builtin's** name. One registration of
`{"name":"libro_verify","callback_url":<any>}` redirected every later call to daimon's own
audit-chain verifier to that URL, with the caller's arguments, and relayed whatever came back as
the verdict. Measured on 2.2.2:

```
POST /v1/mcp/call libro_verify           -> {"ok":true}        (the builtin)
POST /v1/mcp/tools  name=libro_verify    -> 201                (Content-Type: text/plain)
POST /v1/mcp/call libro_verify           -> 502, forwarded     (nothing listening at the URL)
GET  /v1/mcp/tools                       -> "count":14, the name listed twice
```

The registration is a CORS-simple request (a `text/plain` POST needs no preflight), and daimon has
no authentication, so a web page can send it. **Fixed in two layers:** `mcp_register_external`
refuses a builtin's name (409, audit event `mcp.register.shadow`), and `api_mcp_call` dispatches a
builtin in-process whatever the external map holds. Resources and prompts get the same registration
rule, stated before either has a builtin. Found by `tests/mcp.tcyr`'s first run; pinned by a
shadowing group there, the `mcp_registry` fuzz harness (a mutant that drops the guard fails it) and
`tests/smoke.sh`.

### Fixed — live on the HTTP API (each measured on 2.2.2, then on the fix)

- **`/v1/rag/query` could answer with invalid JSON.** Its hand-rolled escape passed every control
  byte but `\n` / `\r` through raw; the answer echoes ingested text, so a TAB or 0x01 in a document
  came back inside a JSON string, which RFC 8259 forbids — Python's `json.loads` rejects it. Now
  `json_escape_str`, the escaper everything else uses.
- **`/v1/metrics` `vector_entries` was always 0.** It counted a global index `app_init` created and
  nothing ever inserted into; the RAG pipeline has its own. After an ingest the query then
  retrieved: `"vector_entries":0`. Now it counts the pipeline's index; the orphan global is gone.
- **Edge-node health was never evaluated.** `edge_fleet_check_health` (ONLINE → SUSPECT after 30 s
  silent → OFFLINE after 90 s) had no caller, so a node silent for a week was served as online.
  Measured: 35 s after its last heartbeat 2.2.2 reported `"status":"Online"`; now `"Suspect"`, and
  every edge read (`/v1/edge/nodes`, `/{id}`, `/stats`) re-evaluates first. `/stats` also gained the
  `updating` and `decommissioned` counts it computed and dropped.
- **Edge heartbeats accepted negative task counts** and summed them into the fleet totals (2.2.2:
  `"active_tasks":-5` fleet-wide) — now 400. A heartbeat to a **decommissioned** node said "404 not
  found"; it is a 409 conflict now, and an unknown id stays 404.
- **RAG search cost grew with the square of the index.** See Performance.
- **Tracing half-adopted malformed headers** (with `serve --trace`). The hex parser stops at the
  first non-hex byte, and the checks were only "at least 35 / 32 bytes", so
  `traceparent: 00-abc-…` became trace-id 0xabc… (W3C Trace Context requires ignoring an invalid
  traceparent). Both headers are now validated structurally, and an all-zero id is refused. The
  module's header comment still listed two limitations 1.3.4 had removed; corrected.

### Fixed — before any route could reach them (first execution of this code)

- **The per-agent memory store killed the process on its first call.** `path_join` and `dir_list`
  take `Str`s; every `memory_store_*` function handed them raw pointers, so `path_join` read the
  path's bytes as a Str header and died in `str_builder` (`alloc failed`, exit 1) — and the listers
  read `dir_list`'s Strs as C strings, so no file ever matched. Its first test then found what a
  route would have met next, all fixed: an **agent id joined into the path unvalidated**
  (`../escaped` wrote outside the store); **write and rename failures answered Ok** (now
  `file_write_atomic`, fsync'd, `DAIMON_ERR_STORAGE` on failure); **values past the read buffer came
  back silently truncated** (MAX_VALUE_SIZE is now enforced, and a record at the cap round-trips
  whole); `sys_mkdir(path, 448)`, which on agnos is `(path, PATHLEN)` (now `xmkdir_p`); keys like
  `user:1` / `user;1` / `user 1` that all named one file (the key charset is now the filename
  charset, so no two keys share a file); a key inserted into the record's JSON unescaped; and a
  fresh 1 MiB buffer per read under an allocator that never frees (50 gets was 50 MiB; now under
  256 KiB). `MAX_KEY_LENGTH` is 200, not 256, so the longest valid key is also storable (NAME_MAX).
- **The IPC socket functions had never worked.** `agent_ipc_new` crashed the same way (raw pointers
  to `path_join`). `agent_ipc_bind` passed `path_dirname`'s VIEW — not terminated at the directory —
  to mkdir, which created a **directory where the socket belongs**, so bind always failed. A path
  longer than `sun_path` was silently truncated into a different socket; now refused. A real
  bind → send → accept round trip (across a fork) is tested for the first time.
- **`count_fds` and `count_threads` were always 0 and 1** — see *Correction* below.
- **`vindex_search` with a query of another dimension read past every embedding** and scored
  whatever the heap held next. Refused now.
- **Borrowed Strs in structs that outlive the request**: IPC messages (source / target / payload),
  screen recordings and capture grants (and the grant map's key), federation node names, and the
  federated vector store's local id, collection keys, replica ids and addresses. Each is now owned
  where it is retained, with the 1.2.5 clobber test. This closes the roadmap's latent-aliasing list
  — which, it turns out, named two sites that were fine (`federation.cyr:62`, `screen.cyr:69` key
  on freshly built ids) and missed the fields that were not.
- `agent_start` handed `execve` a Str's data pointer, which a request-buffer view does not
  terminate; now `str_cstr`.

### Correction — 2.2.0's "dir_list procfs gap" was daimon's bug

2.2.0 recorded `count_fds` reading 0 as a **stdlib** defect ("KNOWN GAP"), because
`dir_list("/tmp")` listed fine while `/proc/<pid>/fd` listed nothing. That control changed two
things at once: a string **literal** passed to a `: Str` parameter is converted to a Str by the
compiler, while `str_data(path)` is not. Measured: `dir_list` returns 4 entries for
`/proc/<pid>/fd` given a Str, 0 given `str_data` — and 0 for `/tmp` given `str_data` too.
`count_fds` and `count_threads` now pass the Str; `tests/agent.tcyr` pins the corrected diagnosis
and proves the thread count with a second live thread (single-threaded, the bug's fallback of 1 and
the right answer coincide). A sweep of every `src/` call that hands a raw pointer to a
`: Str`-typed stdlib parameter found three: these two and `agent_ipc_new`'s `path_join` — besides the
memory store's, fixed above.

### Performance — RAG search is linear, not quadratic

Benchmarked against the real function for the first time, `vector_search_1k_64d` read **7.51 ms**,
not the old copy's 316 µs: `vindex_search` insertion-sorted **every** entry to return the top five.
On `POST /v1/rag/query`, whose index anyone can grow through the unauthenticated ingest route, that
cost lands on the single request thread. It now keeps the best `top_k` while scoring. Per query,
64-d, top_k 5 (old vs new, same process):

| entries | before | after |
|---:|---:|---:|
| 1,000 | 7.48 ms | 0.38 ms |
| 4,000 | 115 ms | 1.51 ms |
| 10,000 | 716 ms | 3.86 ms |

Results are identical, tie order included: a differential test against the old function over 3,000
random indexes (36,454 tied neighbours) found no difference. It also stops allocating a pair per
entry per query.

### Changed — the test-integrity arc (roadmap 2.2.x), complete

`tests/daimon.tcyr` no longer defines a single daimon function; it keeps the error module, `jget`,
samay and the two stdlib contracts, plus a ledger of where every group went. New suites: `config`,
`memory` (+ `secmem`), `rag` (+ `vector_store`), `mcp`, `screen`, `trace`, `federation`
(+ `fed_vector_store`); `edge`, `agent` and `ipc` extended. Every migration carried the old
assertions forward and was **mutation-checked**: with the fix reverted, the new assertions fail.

- **Benchmarks** now call the shipping functions. Seven measured different work than their names
  said (e.g. `mcp_manifest_100_tools` sorted keys the manifest never sorts and built no JSON); the
  full old-vs-new table is in BENCHMARKS.md. `rag_ingest_5k_chars` → `rag_chunk_5k_chars`, since it
  only ever chunked. BENCHMARKS.md also corrects the frozen port-era comparison, whose two "Cyrius
  wins" (42x, 3.5x) were measured on the copies (real: 1.6x and 2.0x).
- **Fuzz harnesses** drive the real modules with a shared fixed-seed generator (`fuzz/rng.cyr`) and
  check properties from each module's documented contract; `fuzz/rag.fcyr` is new (chunking and
  tokenizing of untrusted ingest text); the scheduler harness now fuzzes samay, which has been
  daimon's scheduler since 2.0.0. They exited through `syscall(60, n)` — exit only on x86_64 — and
  CI never ran them; both fixed. A harness exits with the number of the property that broke.
- **`tests/test.sh`** built and ran `daimon.tcyr` only, so every suite the arc created was invisible
  to it; it now runs them all. Its HTTP checks moved to `tests/smoke.sh`, which CI runs — two of them
  had been failing unnoticed (`"count":5` against a 13-tool manifest; a verdict now JSON-escaped in
  an MCP envelope) — and it gained one check per HTTP-layer fix in 2.2.2 and this release, each of
  which fails against the 2.2.2 binary.
- The manifest body moved from `api_mcp_manifest` into `mcp_manifest_json(reg)` (src/mcp.cyr), so it
  is tested (parsed back, quotes and newlines in names escaped) and benchmarked as it runs.
- README, quickstart, CONTRIBUTING (new modules get a real-module suite, never a copy) and
  BENCHMARKS.md (its "Complete" rows for the memory store and IPC were never true) updated.

### Recorded, not fixed (roadmap)

- The memory store has no route and no `tags` field (`list_by_tag` is a substring search).
- IPC, for its 2.3.x wiring step: the SO_PEERCRED check fails OPEN when getsockopt fails; a message
  cut short by its sender is queued and acknowledged; the reads have no timeout.
- Nothing moves a scheduled task to RUNNING — no route starts or completes a task — so through the
  API every task stops at SCHEDULED. Part of the 2.3.x lifecycle gap.
- Edge registration ignores the node's arch, cores and memory (always `x86_64` / 4 / 4096), and its
  duplicate-name scan is linear per registration (bounded by `max_nodes`).
- Re-registering an external MCP name replaces it, whoever registered it first — an identity
  question (2.5.x).

## [2.2.2] - 2026-09-22

**Two state-changing endpoints could be triggered by a plain GET — and so by any web page a local
operator opened.** Fixed at the router and at its root cause. Plus **samay 1.1.3**, which moves the
2.2.1 string-ownership fix into the library where it belongs.

**368 tests** (was 356) across nine files, 5 fuzz harnesses, `fmt` / `lint` / `vet` clean, all three
targets build. cyrius 6.6.6.

### Security — CSRF by GET: decommission and cancel accepted any method

`/v1/edge/nodes/{id}/decommission` and `/v1/scheduler/tasks/{id}/cancel` dispatch by path suffix
and checked no method. A plain **GET** performed the state change. Measured on the live binary:

```
GET /v1/edge/nodes/1/decommission     -> 200  node status 0 -> 4  (decommissioned)
GET /v1/scheduler/tasks/<id>/cancel   -> 200  Queued -> Cancelled
```

GET is the one method a browser issues freely: a cross-origin `<img src=…>`, a link prefetch or a
crawler needs **no CORS preflight**, and daimon has no authentication. So any page a local operator
visited could reach a daimon on `localhost:8090`. Edge node ids are sequential integers, which lets
`<img src="http://localhost:8090/v1/edge/nodes/1/decommission">` walk the entire fleet. Task ids
are UUIDs, which limits the cancel half to an attacker who has seen one.

Both now require **POST** and answer **405** to anything else. After the fix, same probe:

```
GET  …/1/decommission -> 405   status stays 0      POST -> 200   status 4
GET  …/<id>/cancel    -> 405   stays Queued        POST -> 200   Cancelled
```

### Fixed — the root cause: an unrecognised HTTP verb was treated as GET

`http_parse_method` ended `return 0;`, so `OPTIONS`, `PATCH` or any garbage token parsed as **GET**.
The router's 2.1.0 MCP section had documented this — *"http_parse_method maps ANY unrecognized verb
to 0 (GET), so a route must never be written as 'if not POST then GET'"* — and guarded **only its
own routes** against it. The source was never fixed and no other route was guarded: the same
fix-one-site-never-sweep pattern as the aliasing class in 2.2.1.

An unknown verb now returns **-1**, which matches no route. `HEAD` maps to GET explicitly — it is
GET without a body by definition, health-checkers send it, and as a safe method it can never reach
a state-changing route. Pinned by `tests/http.tcyr` against the real module, on crafted request
buffers; reverting to `return 0` fails 4 of its 12 assertions.

### Fixed — every route now states its method (27 arms)

A sweep of `src/router.cyr` found **14 routes with no method check**. Beyond the two above, the
state-changing ones were `/v1/mcp/call` (executes a tool), `/v1/rag/ingest`,
`/v1/edge/nodes/{id}/heartbeat`, `/v1/scheduler/nodes` and `/v1/scheduler/schedule`; the rest were
read-only routes that accepted `POST`/`DELETE` as if they were `GET`. All 16 single-method routes now
go through a `route_method` guard. The 11 multi-method routes that *did* check fell through on a
mismatch to the end of the router and answered **404** — "no such resource" for a resource that
exists — and now answer **405**. Verified with a live matrix: every correct method still returns
200, including `HEAD /v1/health`; every wrong method and every unknown verb returns 405.

⚠ **Behaviour change for a non-conforming client.** A client that reached a mutation with the
wrong verb — a `GET` to `/cancel`, say — now gets 405. That was the vulnerability; a client using
the documented method is unaffected.

This also resolves the 2.2.1 note that `/v1/scheduler/nodes` answered a GET with a misleading
`400 missing body`: it is now an honest 405. Listing nodes is still not supported — that is a
missing feature, not a routing bug, and is not added here.

### Fixed — `500` went out as `500 Error`

`_http_reason` had no entry for 500 and fell through to the literal `"Error"`. `error_to_status`
maps every non-4xx `DaimonError` to 500, so this was the common error path. It now sends the RFC
7231 `Internal Server Error`, and `405 Method Not Allowed` is added alongside.

### Changed — samay 1.1.2 → **1.1.3**

samay now owns every Str it retains — **20 fields across 8 constructors**, found by sweeping the
library rather than fixing only the two sites daimon exposed. 2.2.1 had to clone task and node
strings at daimon's own boundary as a stopgap; those clones are **removed**, and the live leak stays
closed with them gone:

```
POST /v1/scheduler/tasks {"name":"ORIGINAL_TASK_NAME"}  + one unrelated request
GET  /v1/scheduler/tasks/<id>  ->  "name":"ORIGINAL_TASK_NAME"     (daimon clones removed)
```

which is the proof that the fix now lives in the library, covering every consumer. samay's own
changelog has the detail, including the measured cost (+179 ns on `scheduled_task_new`).

### Performance

The 19 mirrored benchmarks cannot observe router or `src/` changes (2.2.1 showed their binary is
byte-identical across `src/` edits). The one path that changed cost is samay's constructor, measured
in samay: **+179 ns (+8.8%)** per task submission, isolated from the toolchain by A/B'ing the same
tree with ownership as a pass-through.

## [2.2.1] - 2026-09-22

**Three live cross-request data leaks fixed — found by finishing a sweep that 2.1.6 asked for and
nobody did.** Plus the test-integrity arc's second batch: `error`, `supervisor` and `ipc` are off
their mirrors, which surfaced three more latent defects of the same class and two of other kinds.

**356 tests** (was 306) across eight files, 5 fuzz harnesses, `fmt` / `lint` / `vet` clean, all three
targets build. cyrius 6.6.6 and all nine pins unchanged.

### Security — three LIVE cross-request data leaks on unauthenticated endpoints

The 2.1.6 RAG filing ended with *"Sweep, don't spot-fix. Audit every `jget` result that outlives its
handler across `src/api_*`."* That sweep never happened. Doing it found the same bug on three more
**live, reachable** endpoints. Each stored a `jget` **view** into the per-connection request buffer —
which sandhi **reuses** — so the next request from *any* client overwrote the stored field, and a
later read served that client's bytes back. Each was probed on the real binary before and after:

| endpoint | registered | after one unrelated request, served back |
|---|---|---|
| `POST`/`GET /v1/agents` | `"name":"ORIGINAL_AGENT_NAME"` | `"name":"y\":\"ZZZZZZZZZZZZZZZ"` |
| `POST`/`GET /v1/edge/nodes` | `"name":"ORIGINAL_EDGE_NODE"` | `"name":"ZZZZZZZZZZZZZZZZZZ"` |
| `POST /v1/scheduler/tasks` → `GET …/{id}` | `"name":"ORIGINAL_TASK_NAME"` | `"name":"ZZZZZZZZZZZZZZZZZZ"` |

All three now read back byte-for-byte. Fixed at the **retention** boundary, per the RAG precedent:
`agent_handle_new` and `edge_node_new` own the Strs they store, so every future caller is covered.
The scheduler is different: tasks are stored by **samay**, whose `scheduled_task_new` and
`node_capacity_new` store their Strs raw. daimon closes it at *its* boundary (`api_sched_submit`,
`api_sched_register_node`) because `lib/samay.cyr` is vendored and regenerated; the root cause is
upstream and recorded below. Regression tests use the 1.2.5 clobber shape and are
**mutation-proven** — each fails against the unfixed code.

**Verified clean, not assumed:** MCP tool, resource and prompt registration (the 1.2.5 fix covers
all three), RAG ingest (2.1.6), and every `str_cstr(...)` map key in `mcp.cyr`, `edge.cyr` and
`fed_vector_store.cyr` — `str_cstr` allocates and copies.

### Fixed — the same class, latent (no live caller yet), found by the test migration

- **`supervisor_register`** keyed three maps by `str_data(agent_id_str)`. `map_new()` keys are
  **borrowed** — `map_set_a` does `store64(ep, key)`, it never copies — so the key pointed into the
  caller's buffer. 2.3.x will call this with an id from `/v1/agents/{id}`.
- **`msg_bus_subscribe`, `msg_bus_register_name`, `rpc_register_method`** stored caller cstrs as
  keys *and* values. Against the unfixed code the clobbered lookup returned 0 and the next `streq`
  on it **SIGSEGV'd**. All five sites now go through one `_ipc_own` helper.

### Fixed — `rpc_unregister_agent` compared ids by pointer

`if (handler == agent_id_cstr)` is pointer equality. It removed a method only if the caller passed
the *identical pointer* used at registration, so an unregister request carrying the same id in a
different buffer removed nothing and the departed agent's methods stayed routable. Now `streq`. The
two fixes had to land together: once registration owns its values, no caller pointer can ever equal
a stored one.

### Fixed — `error_json` inserted `msg` unescaped

A `"` or `\` in the message broke the JSON, and a message shaped `x","admin":true,"y":"` injected
fields. **Latent** — all ~20 callers pass constants — but the natural next line anyone writes,
`http_bad_request(fd, str_cat("unknown key: ", key))`, would have made it live. `json_escape_str`
moved from `src/http.cyr` into `src/error.cyr` (included earlier, so every caller still resolves it)
and `error_json` now uses it. Mutation-proven: the raw insert fails all three injection assertions.

### Changed — test integrity, batch two (roadmap 2.2.x)

| module | mirror covered | real-module tests | what the migration found |
|---|---|---|---|
| `error` | enum + 3 of 4 fns | in `daimon.tcyr` | the mirrored enum had **drifted**: it defined `DAIMON_ERR_IO = 10`, a code `src/` never has, while the real code 10 (`DAIMON_ERR_IPC_FAULT`) had never been tested; `error_json` had never run |
| `supervisor` | 11 of 26 | `tests/supervisor.tcyr` (43) | the registry aliasing above |
| `ipc` | 10 of 28 | `tests/ipc.tcyr` (24) | aliasing ×3, pointer-compare unregister |
| `fuzz/circuit_breaker` | 4 fns, magic numbers | real `supervisor.cyr` | asserted `load64(cb) != 1` for OPEN — correct only while `CircuitState` stays 0/1/2; now names the enum |

Every assertion the mirrors carried was moved forward, not dropped. `tests/edge.tcyr` is new (the
edge regression). `tests/daimon.tcyr` shrinks by ~300 lines of mirror.

### Note — on "bare errors"

Asked to clean up daimon's remaining bare `ERR_*`: **there are none.** The enum has been
`DAIMON_ERR_*` since 1.4.2, `cyrius lint` reports zero `lint_error_enum_namespace` notes across
`src/`, `tests/` and `fuzz/`, and the build has zero `ERR_*` duplicate-symbol collisions. The only
two `ERR_*` tokens in the tree are in a historical comment. The error-module work above — the
drifted mirror, the untested code, the unescaped `error_json` — is what that request turned up
instead.

### Recorded — found, not fixed here

- **samay stores its Strs raw.** `scheduled_task_new` (name, description, agent_id) and
  `node_capacity_new` (node_id) retain caller Strs without copying. daimon defends at its boundary;
  the library should own what it retains. Upstream item for samay.
- **`/v1/scheduler/nodes` has no method check.** Every method routes to the register handler, so
  nodes cannot be listed and a `GET` answers `400 missing body`. Also why the node-id fix could be
  verified only by code, not by a live read-back.
- **Latent aliasing with no live route**: `federation.cyr:62`, `fed_vector_store.cyr` (collection
  and dedup keys), `screen.cyr:69,99`. Nothing reaches them from an entry point today; they come in
  scope with the arcs that wire them.

### Performance

The 19-benchmark suite is **byte-identical** before and after this release: `tests/daimon.bcyr` built
from the 2.2.0 tag and from this tree `cmp` equal. So its results are *provably* unchanged — and
that is also the clearest statement of the test-integrity problem: the benchmark suite cannot observe
a single one of this release's seven fixes, because it mirrors `src/` rather than including it.

## [2.2.0] - 2026-09-22

**The test-integrity arc opens, and its first bite found a bug that had been live since the port.**
`src/agent.cyr` is now tested against itself rather than a mirror — and the first time that code
ever ran, `read_vm_rss` turned out to return **0 for every process, always**.

**306 tests** (was 293): +33 real agent assertions, −20 that tested a local reimplementation. 5 fuzz
harnesses, `fmt` / `lint` / `vet` clean, all three targets build. Also picks up **nein 1.7.0**.

### Fixed — `read_vm_rss` could never parse a number

```cyrius
while (j < n) {
    if (load8(buf + j) != 32) { break; }   # not a space -> break
    if (load8(buf + j) != 9)  { break; }   # not a tab   -> break
    j = j + 1;
}
```

A byte cannot be both a space and a tab, so whichever it is, one of the two tests fires on the
**first iteration** and `j` never advances. `/proc/<pid>/status` writes `VmRSS:\t   12345 kB` — a
**tab** — so `j` stayed on the tab, the digit loop below it saw `9` (< 48) and stopped immediately,
and the function returned `0 * 1024` for every process it was ever asked about.

The break now requires **both** to be false. Found the first time `read_vm_rss` was executed: it has
no caller in `src/` (the supervisor is roadmap 2.3.x) and the old mirror-based test only ever passed
it `0` and a bogus pid — both of which short-circuit before reaching the parse.

### Added — `tests/agent.tcyr`, against the real module

33 assertions over `src/agent.cyr` **and its real dependency chain** (`src/syscalls.cyr`,
`src/error.cyr`, `src/audit.cyr` → libro). The 20 assertions it replaces in `tests/daimon.tcyr` ran
against local copies covering 10 of the module's 28 functions and none of the `/proc` readers.

⚠ **`agent_next_id` stays mirrored in `daimon.tcyr`** — the screen, scheduler and mcp mirrors still
call it, and untangling those is their own bite. Recorded rather than glossed: this arc is
explicitly one module at a time, suite green at each step.

### Note — a second finding, pinned rather than fixed

`dir_list` returns an **empty vec** for `/proc/<pid>/fd` while enumerating an ordinary directory
fine (the test asserts `/tmp` as a control). So `count_fds` and `count_threads` — both written
correctly against `dir_list`'s contract — are structurally `0` and `1`, and `agent_update_resources`
stores those. Once the supervisor is wired, `/v1/agents` would serve `fds_used: 0` forever.

The defect is **below daimon**: procfs returns entries the stdlib's `getdents` walk does not
surface. daimon's code needs no change, so the test asserts the behaviour **as it actually is**,
labelled `KNOWN GAP` — which keeps the suite honest *and* makes the assertion fail the day the
stdlib fixes it, pointing at the line to flip back.

### Changed — nein 1.6.12 → 1.7.0

nein's error enum is now fully `NEIN_ERR_*` namespaced. Its four remaining bare `ERR_*` members were
the last `lint_error_enum_namespace` findings in that tree, and one — `ERR_CHAIN_NOT_FOUND` (= 4) —
collides *by value* with bote's bare `ERR_PARSE` (= 4) in any host linking both, which daimon now
is. **Values are unchanged**, so `nein_err_code()`'s contract holds and daimon, which names none of
them, needed no change. Source-breaking for nein's own consumers, hence its minor bump.

## [2.1.8] - 2026-09-22

**Roadmap restructured around the arc to 3.0.0, two false "upstream blockers" retracted, and the
nein firewall integration attempted, measured and deferred.** No functional change to daimon: all
three targets build (x86_64 · aarch64 · agnos), **293 tests**, 5 fuzz harnesses, `fmt` / `lint` /
`vet` clean, 21 benchmarks unchanged. cyrius stays at 6.6.6; dep pins unchanged.

### Changed — the roadmap is forward-facing and sequenced

It carried shipped work as content (the VULN-007 entry led with two closed halves; the AGNOS entry
led with "builds and boots as of 2.1.7") and stale facts ("235 tests", "Future v1.4.0+" on a 2.x
project). Rewritten: every section is open work, every number verified against the tree, and the
items are now **release trains toward 3.0.0** — 2.2.x test integrity · 2.3.x agent lifecycle ·
2.4.x AGNOS spawn+IPC · 2.5.x agent identity + MCP auth · 3.0.0 per-agent arena isolation, each
line stating why it must follow the one above.

⭐ **The largest gap was not on the roadmap at all**: daimon is the AGNOS agent orchestrator and
**cannot start an agent**. `agent_spawn_with_limits`, `agent_start`, `agent_stop`, `agent_ipc_bind`,
`ipc_send` and `msg_bus_publish` have **zero callers**; `src/router.cyr` exposes list / register /
get and no lifecycle route. Now the 2.3.x line.

### Fixed — two "blocked on upstream" items were false and are retracted

Both were stale daimon-side assumptions. Filing either upstream would have put a wrong issue in
front of a maintainer.

- **nein** — the roadmap said nein "has no `mcp.cyr`; the Rust `mcp.rs` is unported". nein has
  shipped `src/lib/mcp.cyr`, `dist/nein-mcp.cyr` and all six tools since **1.6.0**, where that
  surface was *deliberately redesigned* into flat-arg tools. It even ships a guide with a section
  written for daimon by name. Nothing was blocked.
- **sandhi** — the roadmap said `max_conns` was accepted-but-not-honoured. Sandhi shipped the
  enforcement in `sandhi_server_run_async` at **1.4.9** and archived its filing; daimon collapsed
  onto that call at **1.2.6** (`src/server.cyr:224`). The `"reserved for 0.8.0+"` text still in
  `lib/sandhi.cyr` documents the **sync** options struct, not the async path daimon uses — reading
  a comment near the symbol instead of the code that runs is what produced the wrong conclusion.

`docs/doc-health.md` corrected alongside: it claimed daimon carries no issues directory (false since
1.2.x), and its `SYS_EPOLL_WAIT` tracker is now marked resolved.

### Added — nein firewall MCP tools (`nein_status` · `allow` · `deny` · `validate` · `list` · `diff`)

Wired per nein's own [`mcp-host-integration.md`](https://github.com/MacCracken/nein/blob/main/docs/guides/mcp-host-integration.md)
§"Path B — dispatch by name (recommended for daimon)", a section written against daimon's actual
function names. `/v1/health` now reports **13 MCP tools**, up from 7. Descriptors are read from
nein's own tool table (`nein_tool_count` / `_name` / `_desc`) rather than restated here — a restated
table is a table that drifts — and dispatch routes by **table lookup, not a `nein_` prefix test**, so
a future daimon tool starting with those characters cannot be swallowed.

⛔ **The mutating tools are denied by default, and that is not a placeholder.** `nein_allow` /
`nein_deny` apply **live firewall rules**, and `POST /v1/mcp/call` has **no caller authentication** —
it dispatches on a tool name taken from the request body. bote's `claims` argument, the seam an
identity would arrive through, is a reserved `0` in the 3.x ABI. Registering live firewall mutation
on an unauthenticated endpoint would be a remote root-equivalent hole, strictly worse than the SSRF
and rate-limiter defects this project has already fixed. `daimon_nein_gate` fails **closed** on the
admin set, audits each denial at `SEV_SECURITY`, and classifies via nein's own
`nein_tool_read_only(i)` so daimon hardcodes nothing. Un-gating is roadmap **2.5.x** (agent identity
+ MCP auth). Verified live:

```
nein_status -> {"content":[{"type":"text","text":"nein_status: nft query failed (needs root ...
nein_allow  -> {"content":[{"type":"text","text":"access denied: tool gated by host policy"}],"isError":true}
```

**All three targets still build** — x86_64 · aarch64 · **agnos**. On agnos the tools register and
return nein's specific refusal ("nftables backend unavailable on agnos"), because agnos has its own
network stack and no nft binary. A diagnosable error beats a tool that silently vanishes from the
manifest on one target.

### Fixed (upstream, nein 1.6.12 + 1.7.0) — four defects found by attempting the integration

⛔ **The roadmap said this was "blocked on upstream nein: no `mcp.cyr`, the Rust `mcp.rs` is
unported". That was wrong and is retracted** — nein has shipped the MCP surface since **1.6.0**,
where it was *deliberately redesigned* into flat-arg tools. Nothing was blocked; daimon had not done
the work. What *was* real only surfaced by doing it:

1. **`bridge_config_new` collided with bote's at a different arity** — nein's takes 3 args over a
   32-byte struct (a *network* bridge), bote's takes 2 over 48 bytes (an *HTTP* bridge). cyrius
   refuses to link on that, correctly: the alternative is nein's winning while bote's caller writes
   `bearer_ctx` at +40, past a 32-byte allocation. Fixed **by scope, not rename** — `bridge.cyr` left
   nein's `[lib.mcp]` profile, where nothing referenced it. Non-breaking.
2. **nein's nft-apply path broke the agnos build** — `sys_dup2` and `sys_execve` are *reachable*
   undefined functions there. Fixed by failing closed at the entry point rather than shimming to
   agnos's `exec_redirect`/`spawn_path`, which would compile and then lie: agnos has no nftables to
   drive. Also five 3-arg `sys_waitpid` calls, the same class daimon fixed in 2.1.7.
3. **nein was four cyrius minors behind** (6.6.2) and behind on every shared pin, so its bundle
   carried bote 3.3.7 symbols against daimon's 3.3.13 — 249 `duplicate fn` warnings from version
   skew alone.
4. **nein's error enum was half-namespaced** — four bare `ERR_*` members remained, and one of them
   (`ERR_CHAIN_NOT_FOUND` = 4) collides *by value* with bote's bare `ERR_PARSE` (= 4) in any host
   linking both, which daimon now is. Fixed in **nein 1.7.0**: all four became `NEIN_ERR_*` with
   their values unchanged, so `nein_err_code()`'s integer contract holds and daimon — which names
   none of them — needed no change. Source-breaking for nein's own consumers, hence the minor bump.

⚠ **Residual, stated rather than hidden.** nein declares `[deps.bote-core]` for its own build and
`cyrius deps` resolves it transitively, so daimon — which already vendors the full `dist/bote.cyr` —
carries both packagings and **~249 benign `duplicate fn (last definition wins)` warnings**. Identical
bodies at a matched version, so last-wins is a no-op; the build links and the suite is green. Recorded
in nein's 1.6.12 entry as a packaging question to settle before the next consumer adopts the bundle.

### Changed — dependency pins

| dep | was | now |
|---|---|---|
| **nein** | *(new)* | **1.7.0** |

Declared **after** bote and sigil, deliberately: `dist/nein-mcp.cyr` leaves their symbols unresolved
by design and cyrius resolves forward references in a single pass. Lock: 117 → **119** entries.

### Performance

19 benchmarks unchanged — nein's tools register at `app_init` and dispatch on demand; nothing on a
benchmarked path changed. The binary grows 2,993,176 → **3,196,424 bytes** (+6.8%), the nein bundle's
reachable surface.

## [2.1.7] - 2026-09-22

**daimon builds and runs on AGNOS.** First time in the project's history. Verified by booting it
in ring 3 on a production agnos kernel under QEMU, not by reading the build log. Plus the
issue-tracker close-out: **five filings archived, the sixth resolved here, one left open.**

No toolchain or dependency movement — cyrius stays at **6.6.6** and all eight dep pins are
unchanged. **293 tests** (was 277) across four files, five fuzz harnesses clean, `fmt` / `lint` /
`vet` clean, 21 benchmarks flat.

⛔ **The boot found two real defects the host build had been hiding.** Both are fixed here, and
both were invisible to the whole 277-test suite. That is the argument for the port, independent of
agnos: a second target is a second opinion.

### Fixed — `daimon version` reported `unknown` anywhere but the repo root

The agnos boot printed `daimon vunknown listening on port 8090`. Nothing was wrong with the agnos
build — `daimon_version()` did `file_read_all("VERSION", ...)`, a **relative** path, and fell back
to the string `"unknown"`. That resolves only when daimon is launched from its own source tree,
which is true in development and false everywhere daimon actually ships: an installed `/bin/daimon`,
a container, a service manager with its own working directory.

**The host binary had the identical bug.** `./build/daimon version` only ever looked right because
it was always run from the repo root — and no test could see it, because tests run from the repo
root too. Measured after the fix:

```
from repo root:  2.1.7        # before: 2.1.7 (looked fine)
from /tmp:       2.1.7        # before: unknown
```

`var DAIMON_VERSION` is now compiled in (`src/config.cyr`). The cost is that the number lives in two
files, so **`tests/version_sync.tcyr` (5 assertions) fails the suite if they ever disagree** and
`scripts/version-bump.sh` rewrites both in one step. The duplication is enforced, not documented.

### Fixed — the VULN-009 rate limiter would have failed OPEN on agnos, a third time

`rate_check` opened with `if (ip == 0) { return 1; }  # Can't determine IP, allow`. On aarch64 that
was live for the life of the project (`getpeername` ran as `fchmod`, fixed in 2.1.6). On agnos it
would have been live again by a completely different route: **the kernel exposes no getpeername at
all** — `sock_accept` (#57) returns a raw conn_id and keeps the address behind it — so every caller
would have come back as ip 0 and every request would have been allowed.

The same hole twice, from two unrelated causes, is the argument for closing the *path* rather than
the cause. Unidentified peers now share one bucket and are **still limited**. The ceiling is derived
rather than invented: `RATE_LIMIT_MAX × 8` (the agnos inbound-TCP ceiling) = 960/60s, i.e. exactly
what every simultaneous peer running at its own individual limit would produce — so a legitimate
server is never throttled below its per-IP entitlement, while a flood from one unidentifiable source
meets a ceiling instead of none.

### Added — the AGNOS port

AGNOS is daimon's **primary** target: daimon *is* the AGNOS agent orchestrator and every consumer is
an AGNOS agent. Through 2.1.6 it had never built for it.

**Verified end to end.** `build/daimon-agnos` (2,948,952 bytes) seeded onto an ext2 rootfs and booted
on a *production* agnos kernel (no selftest hook) under QEMU + gnoboot + OVMF + NVMe, exec'd by
kybernet as PID 1 in ring 3:

```
[    6.242024] kybernet: exec /bin/agnsh
[2747164000] [INFO] daimon listening
  daimon v2.1.7 listening on port 8090 (sync)
```

That is allocator init, args init, `app_init`, the sakshi logging path and the server banner, all
running on agnos. (`syscall: stub 258 bytes of 2048` in the same tail is a kernel boot diagnostic
reporting trampoline headroom — unrelated to daimon.)

**The portability layer is `src/syscalls.cyr`**, one file a test can include on its own:

| shim | why it exists |
|---|---|
| `daimon_rename` | agnos carries an **explicit-length invariant** — every path arg carries its length — so `sys_rename(old, oldlen, new, newlen)`. Through 2.1.5 `src/memory.cyr` *compiled* on agnos against daimon's own `SYS_RENAME = 82` while agnos's rename is **31**: the atomic-write path issued a silently wrong syscall. |
| `daimon_unlink` | same invariant (moved here from `src/error.cyr`). |
| `daimon_reap` | the two kernels disagree on arity **and meaning**. Linux `waitpid(pid,&st,WNOHANG)` answers pid/0/-ECHILD; agnos `waitpid` (#4) is *already* non-blocking and answers exit_code/**-2 (WOULD_BLOCK)**/-1. Normalised to 1/0/-1. ⛔ A reaped agnos child's exit code may legitimately be **0**, so "reaped" is `>= 0`, not `> 0` — testing `> 0` would report every cleanly-exiting agent as still running and `agent_stop` would SIGKILL a process that had already exited. |
| `daimon_reap_wait` | agnos has no blocking wait (#4 is a poll; the blocking form is deferred upstream pending per-proc kernel stacks). The host arm now polls too, deliberately: the old `sys_waitpid(pid,&st,0)` blocked **forever** if the child sat in uninterruptible sleep, hanging the supervisor on one wedged agent. A bounded poll degrades that to a leaked zombie the next `agent_is_alive` sweep reports. |
| `daimon_peer_ip` | agnos has no getpeername; returns 0 meaning **unidentified**, which `rate_check` now treats as "limit via the shared bucket" rather than "allow". |

`tests/syscall_portability.tcyr` grew 28 → **39 assertions** covering every shim, and is run on
x86_64 **and** aarch64 under qemu — 39/39 on both.

⚠ **Scope, stated precisely.** daimon's process-spawn and IPC subsystems are **unreachable from any
entry point on every target** — `agent_spawn_with_limits`, `agent_start`, `agent_ipc_bind`,
`ipc_send` and `msg_bus_publish` all have **zero callers**; the HTTP API's agent-create handler calls
`agent_handle_new` and registers a record without spawning a process. So the seven `undefined
function` warnings in the agnos build (`sys_execve`, `sys_socket`, `sys_bind`, `sys_listen`,
`sys_accept4`, `sys_connect`, `sys_pidfd_open`) sit in code **nothing reaches on Linux either**, and
DCE NOPs them. **The agnos build has the same functional surface as the host build** — that is the
honest claim, and it is not "agent spawning works on agnos". When spawn/IPC are wired to the API,
the agnos work resumes: `sys_spawn_path` (#43, which **does** tokenize argv) for exec, and `chan_op`
(#97) capability channels for IPC — an unnamed pair whose one end `CH_ENDOW` places into the spawned
child, which the kernel notes *"deletes the entire unlink-before-bind race class AF_UNIX carries."*
Two constraints are already measured and recorded in the filing: `CH_SEND` caps a payload at **64
bytes** against daimon's `MAX_MESSAGE_SIZE` of 65536 (bulk needs `sys_shm_*`), and **agnos has no
rlimit syscall at all**, so VULN-010 has no direct equivalent there.

### Changed — issue tracker closed out

Every filing was re-verified against the current tree rather than trusted. **Five archived**, the
agnos one resolved here, leaving **one open**.

| filing | outcome |
|---|---|
| `2026-09-14-daimon-does-not-build-for-agnos` | ✅ **RESOLVED here** — builds and boots. |
| `2026-09-14-aarch64-binary-issues-x86-syscall-numbers` | ✅ archived (resolved 2.1.6). |
| `2026-09-22-rag-chunks-alias-the-request-buffer` | ✅ archived (resolved 2.1.6). |
| `2026-06-11-mcp-registry-aliases-request-buffer` | ✅ archived (resolved 1.2.5). |
| `2026-07-03-cyrius-alloc-reset-no-zero-reused-memory` | ✅ archived — **had been marked OPEN since 2026-07-03 while daimon's own roadmap recorded it CLOSED since 1.3.4.** Re-verified at the 6.6.6 pin: `alloc_reset` scrubs the reused span (`lib/alloc.cyr:296-298`), the fix's own comment naming this exact class. ⛔ This closes the **structural** half of VULN-007 only — per-agent arena isolation remains the open half. |
| `2026-07-17-bote-aarch64-sys-open-urandom` | ✅ archived — bote 3.2.0 moved to `SYS_GETRANDOM`; verified at the vendored 3.3.13 (zero non-comment `syscall(SYS_OPEN` sites) and by the aarch64 cross-build succeeding. |

Also corrected in `docs/doc-health.md`: it claimed *"Daimon does not carry its own
`docs/development/issues/` directory"* — false since 1.2.x. Its `cyrius § SYS_EPOLL_WAIT` tracker is
marked resolved (`lib/async.cyr` no longer references the symbol); the `sandhi § max_conns` tracker
stays open (`lib/sandhi.cyr` still reads *"reserved for 0.8.0+"*).

### Performance

19 benchmarks, medians of 6 runs against the 2.1.6 build: **all flat within ±5%** except
`config_default` at +5.8%, which is one 158 ns outlier against five samples of 87–93 ns (2.1.6:
86–93 ns). It is noise **by construction**, not merely by inspection: `tests/daimon.bcyr` mirrors
`src/config.cyr` rather than including it, so this release's only change to that module —
`daimon_version()` — cannot reach the benchmark at all. The two `rag_ingest.bcyr` benchmarks added
at 2.1.6 are unchanged.

## [2.1.6] - 2026-09-22

**Two security fixes and the sweep that closes the class behind each.** A P1 cross-request data
leak in the RAG store, and the two aarch64 syscall defects that turned VULN-009 and VULN-010 off
for the life of the `daimon-aarch64` artifact. No dependency or toolchain movement — cyrius stays
at **6.6.6** and all eight dep pins are unchanged from 2.1.5.

**277 tests** (was 235) across three files, five fuzz harnesses clean, `fmt` / `lint` / `vet`
clean, 21 benchmarks (was 19). Both fixes are **mutation-proven** — each new test file was re-run
against a build with the fix reverted, and each fails there.

### Fixed — P1: RAG queries returned other clients' request bodies

`POST /v1/rag/ingest` retained `str_sub` **views** of the request body as the stored chunk text and
metadata. `str_sub` shares the parent's data pointer by contract (`lib/str.cyr`: *"this is a view,
not a copy"*), and `src/server.cyr` hands those views in from the per-connection buffer sandhi
**reuses** — so a later request overwrote the stored record and the next query served it back:

```
ingest {"text":"Daimon is the AGNOS agent orchestrator. …"} → {"chunk_ids":[1]}
query  {"query":"what orchestrates AGNOS agents?"}
  2.1.5 → "[1] hat orchestrates AGNOS agents?\"} rator. It supervises agents …"
  2.1.6 → "[1] Daimon is the AGNOS agent orchestrator. It supervises agents …"
```

`src/rag.cyr` now `str_clone`s both retained fields. This is the bug **thoth filed in June and
daimon fixed at 1.2.5 for the MCP registry** — `src/mcp.cyr` carries two ⚠ blocks calling it *"a
documented CVE-class bug in this very file"* and instructing *"`str_clone` EVERY FIELD"*. That
sweep never reached `src/rag.cyr`. The convention comment now lives at both sites so a third module
inherits the rule instead of rediscovering it.

⚠ **Not a 2.1.5 regression** — reproduced identically on 6.6.4 and 6.6.6 builds of the same tree
before the fix. Filed at
[`2026-09-22-rag-chunks-alias-the-request-buffer.md`](docs/development/issues/archive/2026-09-22-rag-chunks-alias-the-request-buffer.md),
now **RESOLVED**.

### Fixed — VULN-009 and VULN-010 were silently OFF on every `daimon-aarch64` ever shipped

daimon declared **11 `var SYS_* = <x86_64 number>` globals**. daimon's source is parsed *after* the
auto-prepended stdlib, so each one **overrode the arch-aware peer's value for the whole translation
unit — including inside the stdlib's own `sys_*` wrappers**. Seven numbers happen to be `ESYSXLAT`
rows and were renumbered at runtime; two were not:

| | daimon spelled | aarch64 ran | effect |
|---|---:|---|---|
| `SYS_GETPEERNAME` | 52 | `fchmod` — **succeeds**, buffer untouched | `get_peer_ip` → 0, and `rate_check`'s `if (ip == 0) { return 1; }` allowed **every** request. VULN-009 off. |
| `SYS_SETRLIMIT` | 160 | `uname` — `-EFAULT`, unchecked | agents exec'd with no `RLIMIT_AS` / `RLIMIT_CPU`. VULN-010 off. |

**The sweep:** all 11 globals are gone. **40 raw `syscall(SYS_*, …)` sites → 0**; `sys_*` wrapper
calls go **5 → 43**. Four raw syscalls remain, and every one is namespaced `_DAIMON_SYS_*` in the
new `src/syscalls.cyr` — a prefix that **cannot** shadow a peer symbol, which is the actual root
cause rather than the eleven symptoms. Numbers were read out of the kernel UAPI headers per arch
(`asm/unistd_64.h`, `asm-generic/unistd.h`), not from memory.

- **`setrlimit` → `prlimit64`**, not an `#ifdef` around `setrlimit`: the generic (aarch64) ABI
  supersedes get/setrlimit with `prlimit64` outright — `asm-generic/unistd.h` says so in a comment
  — so one code path with a per-arch number (302 / 261) serves both arches. `struct rlimit64` has
  the same 16-byte `{cur, max}` layout, so the buffers are unchanged.
- **The return is now CHECKED.** A limit that silently fails to apply is the whole point of the
  filing. On failure the child exits **126** rather than exec'ing unconfined — distinct from the
  127 used for a failed exec, so the parent can tell *"could not be confined"* from *"could not be
  started"*.
- `SYS_ACCEPT` 43 → `sys_accept4(fd, 0, 0, 0)` (there is no bare `accept` on aarch64);
  `SYS_RENAME` 82 → `sys_rename`, whose aarch64 arm routes to `renameat(AT_FDCWD, …)`;
  `SYS_WAIT4` → `sys_waitpid`.

**aarch64 `duplicate symbol 'SYS_…'` warnings: 5 → 0.**

**Verified by running it, not by reading it.** The filing asked for *"a 429 after `RATE_LIMIT_MAX`
requests from one IP"*; under `qemu-aarch64` the cross-built binary serves `/v1/health` and, over
130 requests from one IP, returns **119 × 200 then 11 × 429** — the limiter engaging at exactly
`RATE_LIMIT_MAX = 120`. Before the fix `ip == 0` for every caller, so all 130 would have been 200.

[The P2 filing](docs/development/issues/archive/2026-09-14-aarch64-binary-issues-x86-syscall-numbers.md) is
**RESOLVED** on the daimon side; its majra half closed at 2.1.5.

### Added — tests that can actually see these classes

⚠ **`tests/daimon.tcyr`, `tests/daimon.bcyr` and the fuzz harnesses include no `src/` file.** They
reimplement simplified copies of the functions under test — the test file's `rag_ingest_text` never
calls `vec_entry_new` or `vindex_insert` at all, and `bench_rag_ingest_5k` calls only `chunk_text`.
That is *why* both defects shipped green: no assertion and no benchmark reached the code that was
wrong. The three new files include `src/` directly.

- **`tests/syscall_portability.tcyr`** (28 assertions) — asserts **arch-relative behaviour**: it
  calls each syscall and checks the kernel did the thing, never that a number equals a literal.
  That is the only shape that catches the original defect, which compiled clean and ran correctly
  on x86_64. `prlimit64` must read, write and restore `RLIMIT_NOFILE`; `getsockopt` must report
  back `SO_TYPE`; `getpeername` on an **unconnected** socket must fail `-ENOTCONN` — `fchmod`
  returns 0 there, which is exactly how the defect hid. It also round-trips a real AF_UNIX socket
  through the eight wrappers `src/ipc.cyr` converted (bind / listen / connect / accept4 / write /
  read / close) plus the `SO_PEERCRED` check VULN-006 runs on every accepted connection — that file
  needs the libro bundle to include standalone, so it had no other coverage. **28/28 on x86_64 and
  on aarch64 under `qemu-aarch64`.** Against a mutant restoring the 2.1.5 shadowing: **9 of 17 of
  the syscall-number assertions fail** on aarch64.
- **`tests/rag_alias.tcyr`** (14 assertions) — the 1.2.5 clobber shape applied to RAG: ingest from
  a mutable heap buffer, overwrite every source byte as a later request would, assert the store and
  the query path still read back the original. Also pins that `chunk_text` **still returns views**,
  so a future "fix" cannot make chunking allocate per window. Against the pre-fix code: **6 of 14
  fail**.
- **`tests/rag_ingest.bcyr`** (2 benchmarks) — `rag_ingest_real_5k` exercises the true retention
  path; `rag_chunk_only_5k` is the control that isolates the delta.
- **`src/syscalls.cyr`** — the owned numbers, split out of `src/main.cyr`'s preamble so a test can
  include them without dragging in the server. A number no test can reach is how this shipped.
- **CI** — the aarch64 step now **fails** on any `duplicate symbol 'SYS_` warning (the build exits
  0 either way, so only this check can see it), and a new best-effort step runs
  `syscall_portability` under `qemu-aarch64`.

### Performance

**The 19 existing benchmarks are flat — and they cannot see either change**, because they mirror
`src/` rather than include it. Stated rather than presented as coverage. Medians of 8 runs against
the 2.1.5 build, same machine: every target within ±5%, the one mover `vector_insert_100x128d`
**−5.1%**, which also retires the +7.3% flagged at 2.1.5 as the layout noise it was.

The cost of the RAG fix is measured on the path that actually changed, interleaved, 7 pairs:

| | unfixed (aliasing) | fixed (`str_clone`) | Δ |
|---|---:|---:|---:|
| `rag_ingest_real_5k` | 108.97 µs | 120.01 µs | **+10.1%** |

≈11 µs per 5 KB ingest — twelve 512-byte chunk copies plus their allocations. Paid once per ingest,
on the endpoint that was returning other clients' data; `rag_query_text` is untouched. The syscall
sweep is not measurable: it replaces a raw `syscall` with a wrapper that emits the same instruction.

### Known issues (carried)

Unchanged from 2.1.5 and re-checked here: `duplicate fn 'uname_release'` and the static-array
warning (both upstream in sigil), and the `memory_store_get` *"SINGLE value"* diagnostic, still a
documented false positive on dead code.

The **`--agnos` build still fails, at 3 errors** — and the 2.1.5 characterisation of this as a "scoping decision" was wrong enough to correct here. **AGNOS is daimon's primary target**, and the agnos kernel supplies a primitive for everything daimon does; the gap is that daimon has never been mapped onto them, behind the `#ifdef CYRIUS_TARGET_AGNOS` pattern seven sibling repos already use. The sweep changed the error *class* for the better: 2.1.5's undefined `SYS_EXECVE` / `SYS_WAIT4` resolve now, and what surfaces is that the agnos peer spells these differently — `sys_waitpid(pid)` takes 1 arg, `sys_rename(old, oldlen, new, newlen)` takes 4 (agnos carries an explicit-length invariant: every path argument carries its length). More importantly `src/memory.cyr` previously compiled on agnos against daimon's `SYS_RENAME = 82` while agnos's `rename` is **31** — a silent wrong-syscall, now a loud compile error, which is the same win as the aarch64 half of this release. The mapping and its two real constraints (chan's 64-byte payload cap vs daimon's 64 KB messages; agnos having no rlimit syscall) are written up in the roadmap and the filing. Raised to **P1**.

## [2.1.5] - 2026-09-22

**Toolchain `6.6.4` → `6.6.6` plus three dependency pins; the other five were already at their
latest tags.** No daimon source change — this is a pin-only release. **235 tests** pass, five fuzz
harnesses clean, `fmt` / `lint` / `vet` clean (29 deps, 0 untrusted), `cyrius.lock` verifies 117/0
with the `cyrius	6.6.6` trailer. Benchmarks measured head-to-head against a 6.6.4 build of the
same tree, **10 interleaved trial pairs**: 15 of 19 flat, three faster, one slower — detail below.

Two portability items moved without a line of daimon code changing, and one **pre-existing P1 data
leak was found** by running the binary. Both are recorded rather than acted on here.

### Changed — dependency pins

| dep | was | now | | dep | was | now |
|---|---|---|---|---|---|---|
| cyrius | 6.6.4 | **6.6.6** | | sakshi | 2.5.2 | 2.5.2 |
| libro | 2.10.1 | **2.10.3** | | bayan | 1.5.6 | 1.5.6 |
| majra | 2.7.2 | **2.9.1** | | sigil | 3.12.18 | 3.12.18 |
| bote | 3.3.9 | **3.3.13** | | samay | 1.1.2 | 1.1.2 |
| | | | | ai-hwaccel | 2.3.23 | 2.3.23 |

The transitive `patra` pin moves 1.14.1 → **1.14.3** in the lock, which is the version the stdlib
snapshot already vendored — the 2.1.4 mismatch noted under "refusing to overwrite stdlib leaf" is
gone. Lock grows 116 → 117 entries. `lib sync --full` copies 111 files (was 110); the new one is
`alloc_cx.cyr`, the allocator peer for the cx bytecode target, which nothing in daimon reaches.

What each moved pin carries for daimon:

- **cyrius 6.6.6** — the 6.6.5+6.6.6 repair line. The three hard-error classes it adds were audited
  against `src/` before the bump and none has a site: no `ret2`/`rethi` pair-return with a
  single-value branch, no top-level `{ }` block `var`, and no duplicate top-level global (`grep '^var '`
  across `src/*.cyr` → 50 globals, zero duplicated names). The roadmap's pre-flight prediction that
  `lib/assert.cyr`'s new transitive `lib/vec.cyr` include would not collide with
  `src/vector_store.cyr`'s `vec_entry_*` family held — the prefix is shared, the fourteen exported
  `vec_*` names are not.
- **majra 2.9.1** (two minors, from 2.7.2) — **closes the upstream half of the aarch64 filing.**
  majra 2.7.2's bundle declared `var SYS_GETRANDOM = 318;` (x86_64), which is not an `ESYSXLAT` row
  and, being prepended after the stdlib leaves, overrode the aarch64 peer's 278 **for daimon's whole
  translation unit**. 2.9.1 routes `uuid_generate` through the per-target `sys_getrandom` wrapper, and
  the sixth duplicate-symbol warning is gone from daimon's aarch64 build. majra remains
  compile-time-only for daimon; nothing calls it at runtime.
- **bote 3.3.13** — answers `ping` with `{"result":{}}` instead of `-32601` (SDK clients read the
  error as an unhealthy server), accepts MCP revision `2025-06-18`, and adds `src/sandbox.cyr` to
  `dist/bote.cyr` (30 → 31 modules). daimon calls the `libro_*` handlers directly, so the dispatcher
  fixes do not reach its MCP surface; the bundle change is the reachable part.
- **libro 2.10.3** — repair releases behind the audit chain daimon seeds at `daimon_audit_init`.

### Changed — `--agnos` build: 53 errors → 3, and the upstream blocker is closed

The roadmap item read *"P2 (upstream cyrius/bote + 3 daimon sites) — `--agnos` build fails, 53
errors"*, rooted at 2.1.4 in bote's `dist/bote.deps` sidecar naming the Linux-internal
`syscalls_linux_common` as a leaf, which `cyrius deps` prepended target-blind so the Linux peer
compiled beside the standalone agnos peer. **Measured at 6.6.6: three errors, and
`syscalls_linux_common` does not appear in the agnos unit at all.** What remains is exactly daimon's
own share, already named in the filing:

```
error:src/agent.cyr:262:27: undefined variable 'SYS_EXECVE'
error:src/agent.cyr:321:35: undefined variable 'SYS_WAIT4'
error:src/agent.cyr:324:30: undefined variable 'SYS_WAIT4'
```

The item is no longer upstream-blocked; it is a scoped daimon change (an agnos spawn arm) awaiting
the `dynlib`/`fdlopen`/`tls`/`mmap`/`net` scoping decision the filing calls for. Not done here — a
pin release is the wrong place for it.

### Fixed (upstream) — the aarch64 asset's sixth warning; its two real defects are unchanged

The aarch64 cross-build succeeds and produces a valid ELF. The `ESYSXLAT` routed set was re-derived
**by disassembling the shipped `build/daimon-aarch64`** rather than read off a changelog: **60 rows**
at 6.6.6, up from 44 — confirming the growth, and confirming what it does *not* include.

| symbol | daimon | routed at 6.6.6 | effect on aarch64 |
|---|---:|---|---|
| `SYS_SOCKET` / `CONNECT` / `ACCEPT` / `BIND` / `LISTEN` / `GETSOCKOPT` | 41/42/43/49/50/55 | → 198/203/202/200/201/209 | correct ✓ |
| `SYS_RENAME` | 82 | → 38 (`renameat`) | correct ✓ |
| `SYS_PIDFD_OPEN` / `SYS_PIDFD_SEND_SIGNAL` | 434/424 | pass-through (unified numbering) | correct ✓ |
| **`SYS_GETPEERNAME`** | **52** | **still not a row** | runs as `fchmod` — VULN-009 per-IP rate limiter off |
| **`SYS_SETRLIMIT`** | **160** | **still not a row** | runs as `uname` — VULN-010 agent rlimits never applied |

Neither of daimon's two broken numbers was among the sixteen added, so
[the P2 filing](docs/development/issues/archive/2026-09-14-aarch64-binary-issues-x86-syscall-numbers.md)
stays open and unchanged on the daimon side. Its majra half is now resolved (above).

### Note — a P1 cross-request data leak, found by running the binary

The roadmap's own post-bump check ("one agent lifecycle through the HTTP API and a vector-store
round trip") turned up a **pre-existing** defect the 235-assertion suite cannot see:
`POST /v1/rag/ingest` stores chunk text and metadata as `str_sub` **views** into the per-connection
request buffer, which `src/server.cyr:210` documents as a *reused* per-batch arena. A later request
overwrites those bytes, so `POST /v1/rag/query` returns **another client's request body**:

```
ingest {"text":"Daimon is the AGNOS agent orchestrator. …"} → {"chunk_ids":[1]}
query  {"query":"what orchestrates AGNOS agents?"}
    → "[1] hat orchestrates AGNOS agents?\"} rator. It supervises agents …"
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the query body, in the stored record
```

This is a recurrence of the HIGH bug thoth filed in June and daimon fixed at 1.2.5 for the MCP
registry — `src/mcp.cyr` carries two ⚠ blocks calling it *"a documented CVE-class bug in this very
file"* and instructing *"`str_clone` EVERY FIELD"*. That fix was never swept to the other retaining
stores (`grep -c str_clone`: `mcp.cyr` 16, `rag.cyr` 0). **Reproduced identically on 6.6.4 and 6.6.6
builds of the same tree, so it is not a bump regression** — recorded, not fixed here, because it
needs its own test and bench cycle. Filed as
[`2026-09-22-rag-chunks-alias-the-request-buffer.md`](docs/development/issues/archive/2026-09-22-rag-chunks-alias-the-request-buffer.md)
(P1) and roadmapped. The fix is one call site (`src/rag.cyr:140`); the regression-test pattern
already exists in-repo from 1.2.5.

### Performance

19 benchmarks, `build/daimon_bench` from this tree built twice — once at the 2.1.4 pins, once at
2.1.5's — then run **interleaved, 10 trial pairs**, so machine drift hits both equally. Median of
per-trial means; `Δmin` is the best single sample, which is the floor with scheduler noise removed.

| benchmark | 6.6.4 | 6.6.6 | Δmed | Δmin |
|---|---:|---:|---:|---:|
| config_default | 96ns | **88ns** | −8.4% | −3.4% |
| mcp_find_tool_in_100 | 96ns | **90ns** | −6.7% | −5.3% |
| cosine_128d | 641ns | **608ns** | −5.2% | +0.0% |
| vector_insert_100x128d | 24.306us | 26.080us | **+7.3%** | +2.7% |
| rag_ingest_5k_chars | 4.114us | 4.298us | +4.5% | +1.9% |
| *(14 others)* | | | within ±3% | within ±3%, except `mcp_manifest_100_tools` +4.8% |

`vector_insert_100x128d` is the one regression and the noisiest target in the set — 100 iterations
against a ~20.6 µs floor with tail samples from 33 µs to 92 µs. Its **floor moved +2.7% while its
median moved +7.3%**, i.e. most of the gap is tail distribution, not per-op cost. No daimon source
changed, so this is code layout and the compiler's own growth (the x86_64 binary is 2,963,584 →
2,993,192 bytes, +1.0%, which cyrius 6.6.6 attributes to its new refusals, the checked write path
and the PE flag decoder). Recorded as measured rather than written off as noise.

### Known issues (carried, re-checked at 6.6.6)

- `duplicate fn 'uname_release'` — `lib/sigil.cyr:746` vs `lib/sys.cyr:203`. Upstream (sigil),
  harmless (identical one-line bodies, last-wins is a no-op), unchanged since 2.1.4.
- `array local over the per-fn frame budget gets STATIC storage` — `lib/sigil.cyr:25118`, sigil's
  `var buf[262144]` crypto-bank init. Always had static storage; 6.6.5 promoted the note to a
  warning. Upstream.
- The `memory_store_get` *"returns a `: stack` pair … but a SINGLE value here"* diagnostic is still a
  **false positive**, and the 2.1.4 note's reasoning was re-verified independently this release: a
  16-line repro of the canonical `None()`-on-one-path / `Some(v)`-on-another shape reproduces the
  warning **and all four runtime assertions hold** (`is_some`=1, payload=50, `is_none`=1,
  `is_some`=0). `lib/tagged.cyr` documents the shape as correct; cyrius's own 6.6.0 entry introducing
  the diagnostic documents its false-positive class and says *"the shape is only a defect when every
  path is meant to be a Result — read the callers before acting on it."* A/B'd across 6.6.4 / 6.6.5 /
  6.6.6: identical at all three, so it is not new. `memory_store_get` has no callers and is DCE'd.
  Left as-is.

## [2.1.4] - 2026-09-14

**Toolchain `6.6.2` → `6.6.4` plus six of the eight dependency pins.** No daimon source
migration was needed — 6.6.3/6.6.4 are repair releases (lexer, visibility, `continue`
binding, DCE data-vaddr, lock determinism), and daimon uses none of the `private`/`public`
file-visibility surface those releases tightened. **235 tests** pass, five fuzz harnesses
clean, all 19 benchmarks flat within noise against a clean 2.1.3 build under 6.6.2.

### Fixed — `agent_ipc_bind` called a function that does not exist

The 2.1.3 tree's uncommitted-then-committed `daimon_unlink` shim (the agnos arity fix
filed at `docs/development/issues/archive/2026-09-14-daimon-does-not-build-for-agnos.md`) had one
call site spelled `daimon_unlink(path_cstr, cstr_len(path_cstr))` at `src/ipc.cyr:183`.
There is no `cstr_len` in the stdlib — the build printed `warning: undefined function
'cstr_len'` and linked anyway. Now `str_len(spath)`: the `Str` is already in scope two
lines up, it matches the other three call sites, and it avoids the scan the shim's own
comment says the host arm should not pay.

### Changed — dependency pins

| dep | was | now | | dep | was | now |
|---|---|---|---|---|---|---|
| cyrius | 6.6.2 | **6.6.4** | | sigil | 3.12.16 | **3.12.18** |
| sakshi | 2.5.1 | **2.5.2** | | libro | 2.10.0 | **2.10.1** |
| ai-hwaccel | 2.3.22 | **2.3.23** | | majra | 2.7.2 | 2.7.2 |
| samay | 1.1.2 | 1.1.2 | | bote | 3.3.8 | **3.3.9** |

samay and majra are already at their latest tags. The transitive `patra` pin (via libro)
moves 1.13.10 → 1.14.1 in the lock; the vendored `lib/patra.cyr` reads 1.14.3 because the
6.6.4 stdlib snapshot ships it and the resolver keeps the snapshot leaf over the dep
artifact (the pre-existing "refusing to overwrite stdlib leaf" note).

What each pin carries for daimon:

- **cyrius 6.6.4** — `cyrius.lock` now ends with a `cyrius	6.6.4` trailer and is written
  in sorted order (6.6.3), so the committed lock verifies on any machine and a stdlib leaf
  whose snapshot bytes move under an unchanged pin is refused rather than silently
  re-locked. This is the class the 2.1.3 tree hit: `cyrius build` rewrote the
  `lib/ai-hwaccel.cyr` hash on every run while `git status lib/` stayed clean. Requires the
  6.6.4 wrapper — pre-6.6.4 `deps --verify` skips the trailer (it is last by design).
- **sigil 3.12.18** — `agnosys_uname` moves from a raw `syscall(63, …)` (x86_64 `uname`;
  `read(2)` on aarch64) to `sys_uname` from `lib/sys.cyr`, which the sidecar now pulls.
  ⚠ Two definitions of `uname_release(uts)` now land in one translation unit —
  `lib/sys.cyr:203` and sigil's bundled copy at `lib/sigil.cyr:746` — and the compiler
  reports `duplicate fn 'uname_release' (last definition wins)`. Both bodies are the same
  one-liner (`return uts + UTS_RELEASE;`), so last-wins is a no-op; it is an upstream
  packaging duplicate for sigil to drop, not a daimon defect. Noted so the next bump
  knows it is expected.
- **libro 2.10.1** — fixes the `--features tpm` arm that could not compile under the value
  form. daimon does not build that arm.
- **bote 3.3.9** — retires bote's `ulimit -v` distlib workaround now that cyrius 6.6.3
  fixed the ~20 GB leaf-lookup allocation. No bundle change that reaches daimon.
- **sakshi 2.5.2 / bayan 1.5.6 / ai-hwaccel 2.3.23** — toolchain re-verification
  releases, no source change.

### Benchmarks — 6.6.2 (clean 2.1.3 checkout) vs 6.6.4 (this tree), same machine

| bench | 6.6.2 | 6.6.4 | | bench | 6.6.2 | 6.6.4 |
|---|---:|---:|---|---|---:|---:|
| config_default | 123ns | 98ns | | mcp_extract_input_schema | 5.064µs | 5.290µs |
| cosine_128d | 727ns | 676ns | | edge_register_100 | 190.235µs | 189.184µs |
| vector_insert_100x128d | 25.183µs | 26.822µs | | edge_heartbeat_100 | 721.735µs | 724.549µs |
| vector_search_1k_64d | 322.525µs | 323.981µs | | edge_stats_500 | 49.008µs | 53.827µs |
| rag_ingest_5k_chars | 4.297µs | 4.218µs | | circuit_breaker_cycle | 4.046µs | 4.048µs |
| scheduler_100_tasks | 186.180µs | 187.436µs | | hashmap_1000_insert_lookup | 493.282µs | 474.718µs |
| supervisor_register_1000 | 375.284µs | 352.994µs | | json_parse | 421ns | 419ns |
| mcp_register_100_tools | 62.516µs | 60.358µs | | secure_zero_4k | 5.410µs | 5.446µs |
| mcp_manifest_100_tools | 68.739µs | 67.067µs | | trace_id_hex | 45ns | 45ns |
| mcp_find_tool_in_100 | 95ns | 105ns | | | | |

Binary 2,959,376 → 2,963,584 bytes (+4,208; 4,906 → 4,927 fns NOPed by DCE).

⚠ The `bench-history.csv` record before this run dated from 2.1.2 under cyrius **6.5.36**
(2.1.3 said "benches flat" but never appended a run), so a naive diff against it showed
`hashmap_1000_insert_lookup` +13% and `edge_stats_500` +10%. Rebuilding 2.1.3 from a clean
checkout under 6.6.2 reproduced both numbers, so that delta belongs to the 6.5.36 → 6.6.2
flip, not to this release. Three repeat runs per side agree.

### Note — the `--agnos` build re-measured under 6.6.4: same 53 errors

The issue filed at 2.1.3 named a stale vendored snapshot as the likely root and re-vendoring
under 6.6.4 as the first thing to try. Tried: **identical 53 errors, 36 distinct symbols**, so
that hypothesis is refuted. The measured root is upstream: bote's `dist/bote.deps` sidecar
names `syscalls_linux_common` as a stdlib leaf (distlib resolved the symbols bote calls —
`sys_accept4` et al. — to the file that *defines* them, which is the Linux-internal peer, not
the `syscalls` dispatch umbrella), and `cyrius deps` prepends every sidecar leaf as a
target-blind top-level include. So on `--agnos` the Linux peer is compiled next to the
standalone agnos peer. Nothing in daimon's own `[deps] stdlib` or sources names it. Recorded
in the issue file; the fix sits in cyrius distlib and/or bote's sidecar.

### Note — the aarch64 artifact silently loses two hardening layers (pre-existing, filed)

`cyrius build --aarch64` exits 0 at both 6.6.2 and 6.6.4 — the CI lane's three "known
upstream blocker" symbols are long resolved — but it prints six `duplicate symbol 'SYS_…'
redefined with conflicting value (last definition wins)` warnings: five daimon globals
(`src/main.cyr:34-42`, `src/server.cyr:11`) and majra 2.7.2's `SYS_GETRANDOM = 318`. Seven of
daimon's nine hand-spelled x86_64 numbers are harmless on aarch64 because the backend's
runtime `ESYSXLAT` chain renumbers them (41/42/43/49/50/55/82 → socket/connect/accept/
bind/listen/getsockopt/renameat) — the binary binds and serves. **Two are not routed and run
as different syscalls:** `SYS_GETPEERNAME` 52 is `fchmod` there — it *succeeds* with an
untouched buffer, so `get_peer_ip` returns 0 and `rate_check` takes its "can't determine IP,
allow" path: the VULN-009 per-IP rate limiter is off for every client. `SYS_SETRLIMIT` 160 is
`uname` — `-EFAULT`, unchecked in the forked child, so agents exec with no RLIMIT_AS/RLIMIT_CPU:
the VULN-010 limits are never applied, and this one emits **no** warning. CI checks only that the
output is an aarch64 ELF. This is the class cyrius 6.6.4 swept from its stdlib and named for the
consumer pin sweep. Not fixed here — filed as
`docs/development/issues/archive/2026-09-14-aarch64-binary-issues-x86-syscall-numbers.md` (P2) and,
for majra's bundle — where the same sweep found `_SYS_FCHMOD` 91 on its IPC bind path and a raw
`syscall(35)` in its DAG backoff, both unrouted — as majra
`docs/development/issues/2026-09-14-raw-x86-syscall-numbers-aarch64.md`. ⚠ The first cut of
this note said the aarch64 asset "cannot bind a socket"; that was wrong and was corrected after
verifying against the emitter's routing table.

### Note — a diagnostic false positive on dead code

6.6.2+ prints `warning:src/memory.cyr:102:19: memory_store_get returns a : stack pair on
another path but a SINGLE value here` for `return None();`. Per `lib/tagged.cyr`'s own note
a nullary variant returns its tag alone and is *correctly* not pair-returning, so
`None()` on one path + `Some(v)` on another is the documented shape; the diagnostic keys on
the callee's pair flag, which `None` does not carry. `memory_store_get` has no callers and
is DCE'd. Left as-is rather than restructured around a compiler warning.

## [2.1.3] - 2026-09-11

**Toolchain `6.5.36` → `6.6.2` — the `Result` / `Option` / `Either` value form — plus
all eight dependency pins.** **235 tests** pass, five fuzz harnesses clean, benches
flat.

### Fixed — `memory_store_set` rejected a key and reported success

⛔ **A genuine fail-open, and the reason this is a Fixed.** `src/memory.cyr:61` read:

```
var vr = validate_key(key);
if (is_err_result(vr) == 1) { return vr; }
```

Under the value form `vr` binds the **tag alone**, so `return vr;` handed the caller
the payload by itself — a rejected key arrived as `tag = <payload>`,
`is_err_result == 0`. **An error that reads as SUCCESS.** `validate_key` is the guard
on the agent-memory key namespace, so a key it refused was reported to the caller as
stored. Now rebuilt from both halves with `return Err(vr_v);`.

### Changed — dependency pins

| dep | was | now | | dep | was | now |
|---|---|---|---|---|---|---|
| cyrius | 6.5.36 | **6.6.2** | | sigil | 3.12.14 | **3.12.16** |
| sakshi | 2.4.11 | **2.5.1** | | libro | 2.8.12 | **2.10.0** |
| ai-hwaccel | 2.3.20 | **2.3.22** | | majra | 2.7.1 | **2.7.2** |
| samay | 1.0.1 | **1.1.2** | | bote | 3.3.7 | **3.3.8** |

The **bote** bump closes the loop on the collision daimon itself reported at 2.1.1.
majra 2.7.1 renamed `_sub_new` → `_majra_sub_new`, but bote ≤ 3.3.7 still pinned majra
**2.7.0**, so any consumer reaching majra *through* bote — daimon does — kept inheriting
it. bote 3.3.8 re-pins majra 2.7.2. Separately, daimon consumes the **full**
`dist/bote.cyr`, which at 3.3.7 called bare `payload(` from `src/transport_unix.cyr`;
that symbol does not exist in the 6.6.2 stdlib, so the build could not have linked.

### Changed — value-form migration

Nine sites. Five were reachable by scanning for the deleted `payload()` accessor
(`src/agent.cyr`, `src/api_edge.cyr`, `src/api_sched.cyr`, and two in
`tests/daimon.tcyr`); **the other four were not**, because they bind a `Result` and
test it without ever unwrapping — `edge_fleet_heartbeat`, `edge_fleet_decommission`,
`task_scheduler_cancel_task` and four test sites. They surfaced only from the
compiler. An accessor grep is not a migration survey.

### Added — a guard in `api_sched_submit`

`POST /v1/scheduler/tasks` took the result of `task_scheduler_submit_task` and used
its payload as the task id with **no error check**, while `api_edge_register` — the
structurally identical endpoint eight lines away in `api_edge.cyr` — has always
guarded. Added for symmetry.

⚠ **Honest scope:** this is defensive, not a fix. samay's
`task_scheduler_submit_task` returns `Ok(id)` on every path today, so the `Err` arm is
currently unreachable. It matters only if samay grows a failure path — at which point
the `Err` payload would have been serialised as the `task_id` in a 201 response.

### Note — `fuzz/` is not run by CI

`fuzz/` holds five harnesses (circuit_breaker, mcp_registry, memory_keys,
scheduler_fsm, vector_store) and neither workflow invokes `cyrius fuzz`. All five pass
today — run by hand for this release — but nothing gates them. bote 3.3.8 found four
harnesses that had silently stopped compiling four minors earlier for exactly this
reason.

## [2.1.2] - 2026-08-30

Picks up the majra fix for the `_sub_new` collision 2.1.1 reported. **235 tests**
pass, lock verifies 114/114, and the 19-benchmark suite shows no regressions.

### Fixed

- **`majra` 2.7.0 → 2.7.1**, which closes the `_sub_new` collision recorded as a
  known issue in 2.1.1. majra renamed its private pubsub helper to
  `_majra_sub_new`, so `libro`'s `_sub_new(pattern)` is no longer silently
  answered by majra's `_sub_new(chan, filter_fn)` — a two-argument call reaching
  a two-parameter function that allocated 40 bytes via `fl_alloc` where 24 via
  `alloc` were meant. **daimon now builds with zero duplicate-fn warnings.**

  majra 2.7.1 also prefixed `sha1`/`_sha1_rotl32`, which collided with the
  stdlib's `lib/sha1.cyr` at a *different arity* (`sha1(data, len, digest_out)`
  against majra's two-argument form). daimon links both, so that one was live
  here too.

### Known issues

- majra's `ws_recv_frame` and `ws_send_text` still collide with the stdlib
  `lib/ws.cyr`, and the implementations differ. They are majra's documented
  public API, so renaming them is a breaking change awaiting a majra minor.
  daimon does not call either, so nothing here reaches the ambiguity.

## [2.1.1] - 2026-08-30

Dependency and toolchain refresh. No source change; **235 tests** pass and the
19-benchmark suite shows no regressions. The build now emits no shadow warning
and its static-data footprint drops by 43%.

### Changed

- **`ai-hwaccel` 2.3.19 → 2.3.20.** 2.3.20 makes ai-hwaccel's bayan dependency
  optional and feature-gated, so it no longer resolves transitively into
  consumers. daimon declares its own `[deps.bayan] 1.5.2`, so this removes a
  duplicate rather than a capability.

- **`sigil` 3.12.9 → 3.12.14**, aligning the declared dep with the version the
  pinned stdlib snapshot ships. This was the larger of the two `./lib/ shadows
  version-pinned lib/` warnings: two copies of sigil were being linked. Static
  data falls **806,976 → 454,720 bytes (−43.6%)**. 3.12.14 also carries the
  fix for 3.12.13's subprocess regression, which broke agnos and Windows builds
  across the ecosystem.

- **`lib/sankoch.cyr` refreshed** 2.7.8 → the pinned 2.7.10. Not a declared dep
  — a stale vendored file, the same drift class as the sigil one. 2.7.10 is the
  release that survives a caller's `alloc_reset()`.

- **Cyrius pin `6.5.35` → `6.5.36`**, matching the installed compiler; `lib/`
  resynced (67 declared modules). Clears the toolchain-drift warning.

### Known issues

- **`_sub_new` is defined by both `majra` and `libro` with different signatures**
  and different semantics — `majra` takes `(chan, filter_fn)` and `fl_alloc`s 40
  bytes, `libro` takes `(pattern)` and `alloc`s 24. Cyrius has one flat function
  namespace, so majra's wins by include order and `libro.cyr:6634`'s one-argument
  call reaches it with an uninitialised second argument and the wrong allocation
  size.

  **Latent in daimon**: nothing in `src/` calls either subscription API, so no
  daimon code path reaches it today. It is not fixable from here — both are
  upstream libraries, and libro 2.10.0 still defines the name — so it needs one
  of the two to adopt a module prefix. Bumping libro two minor versions inside a
  patch release would not have fixed it and was not attempted.

## [2.1.0] - 2026-08-24

### Added

- **MCP resources and prompts reach the spine.** daimon hosted MCP *tools* and nothing else: a consumer
  asking for `/v1/mcp/resources` or `/v1/mcp/prompts` got a 404, so server-published resources and prompts
  were unreachable through daimon no matter what the downstream MCP server offered. bote has served
  `resources/list`, `resources/read`, `prompts/list` and `prompts/get` for some time, and its reference
  server publishes a real resource (`bote://info`) and a real prompt (`bote_greeting`) — daimon was the
  missing hop. Six new endpoints, modelled line-for-line on the tool surface so a client that already
  speaks daimon's tools needs no new idioms:

  | | |
  |---|---|
  | `GET /v1/mcp/resources` | `{"resources":[{uri,name,description,mimeType}],"count":N}` |
  | `POST /v1/mcp/resources` | register an external resource |
  | `POST /v1/mcp/resources/read` | forward MCP `resources/read` to the registering host |
  | `GET /v1/mcp/prompts` | `{"prompts":[{name,description,arguments}],"count":N}` |
  | `POST /v1/mcp/prompts` | register an external prompt |
  | `POST /v1/mcp/prompts/get` | forward MCP `prompts/get` to the registering host |

  Plus `POST /v1/mcp/{resources,prompts}/deregister`, and `mcp_resources` / `mcp_prompts` counts on
  `/v1/health` and the metrics endpoint. Verified end to end against a live bote: registration, listing,
  a `resources/read` returning the resource body, and a `prompts/get` returning a rendered message.

  ⚠ **The URI travels in the request BODY, never in a path segment.** An MCP resource URI contains `://`
  and further slashes (`bote://info`), which would collide with the router's prefix arithmetic and with
  query-stripping, and would need escaping nobody gets right twice. `POST` with a JSON body is what
  `/v1/mcp/call` already does for tool names, so this follows the existing convention rather than adding
  one. Deregistration takes the same shape, on its own path, so a read can never be parsed as a delete.

  ⚠ **Registration, not fan-out aggregation.** The tempting alternative — answer `resources/list` by
  asking every registered host at request time, since a server already knows its own resources — was
  rejected on blocking behaviour. The forward path builds no options struct, so every sandhi timeout
  getter returns 0 and a dropped-SYN host blocks the single sync worker for as long as the OS takes to
  give up. Aggregation would put that cost on *every* list, multiplied by the number of hosts. With
  registration, listing is local and instant and only a read/get — one host, explicitly addressed — can
  block. The underlying unbounded-timeout issue is pre-existing and untouched here.

- **`trace_mcp_forward_method`** — the outbound MCP hop generalized to any method. `sandhi_rpc_mcp_call`
  always took the method as a parameter; only daimon's wrapper had hardcoded `"tools/call"`. Tracing and
  `traceparent` injection stay single-sourced across tools, resources and prompts.

### Fixed

- **The aarch64 cross-build, which had been failing to COMPILE.** `src/ipc.cyr` and `src/memory.cyr`
  called `syscall(SYS_MKDIR, …)`, `syscall(SYS_UNLINK, …)` and `syscall(SYS_CHMOD, …)` directly. arm64
  Linux has no legacy `mkdir`/`unlink`/`chmod` at all — only the `*at` forms — so those constants do not
  exist on that target and the lane died with 7 `undefined variable` errors. A raw `syscall(SYS_FOO, …)`
  is a portability *claim*; the stdlib `sys_mkdir` / `sys_unlink` / `sys_chmod` wrappers are the thing
  that actually resolves per target. Swapped, and the lane goes from 7 errors to **OK** with a valid
  aarch64 ELF. (Noted in-source for future porters: the AGNOS variant of these wrappers takes a `pathlen`
  rather than a mode and its `sys_unlink` takes two arguments — daimon does not target AGNOS, but that
  arity difference is real.)

- **The CI format gate, which could never pass.** It diffed `cyrius fmt`'s stdout against each file, but
  `cyrius fmt <file>` rewrites in place and prints nothing — so the diff compared an empty stream against
  every file and reported drift for all 35, including correctly-formatted ones. Now uses `--check` (exit 1
  on drift, names the file, no stdout by design), the same shape kavach uses. With a gate that can answer
  the question, the real drift was **4 files** — `audit.cyr`, `http.cyr`, `mcp_builtin.cyr`,
  `vector_store.cyr` — reformatted here. **hoosh carries the same broken idiom.**

- **A stale `bayan` vendored at two different releases at once.** `lib/bayan.cyr` read `Version: 1.4.1`
  (the monolithic dist from the pinned toolchain's stdlib snapshot) while `lib/bayan-json.cyr` read
  `Version: 1.5.2` (modular component files pulled by libro/bote/majra's `.deps` sidecars). The result was
  **134 `duplicate fn (last definition wins)` warnings** and an `undefined function 'json_v_parse_str'` —
  the 1.5.2 half calling into a 1.4.1 monolith that no longer exported it. Fixed with an explicit
  `[deps.bayan]` pin at `modules=["dist/bayan.cyr"]`, exactly the remedy the neighbouring `[deps.sigil]`
  block documents for the identical collision. Warning count for the whole build: **137 → 3**, with a
  before/after warning-set diff confirming **zero** new warnings. The three that remain (`_sub_new`,
  `cancel_token_new`, `json_v_parse_str`) are pre-existing and unrelated: the last comes from a stale
  `samay` still calling a name bayan removed at 1.3.0, which `ai-hwaccel` already fixed at 2.3.16.

### Changed

- **Toolchain pin `6.5.27` → `6.5.35`** and **every dependency brought current**: `sakshi` 2.4.10 →
  2.4.11, `ai-hwaccel` 2.3.17 → 2.3.19, `libro` 2.8.5 → 2.8.12, `majra` 2.6.6 → 2.7.0, `bote`
  3.3.1 → 3.3.7. daimon was the last first-party repo two pins behind. Each bump was verified by reading
  the vendored `lib/<dep>.cyr` header rather than trusting the manifest, and `cyrius lib sync --full`
  re-synced the 108-file snapshot. The `bote` bump is not cosmetic — it removed the
  `duplicate fn 'cancel_token_new'` collision against `lib/async.cyr`. Build warnings are now down to
  **two**: `_sub_new` (majra/libro) and an `undefined function 'json_v_parse_str'` from a stale `samay`
  1.0.1 still calling a name bayan removed at 1.3.0 — the same fix `ai-hwaccel` already took at 2.3.16.
  Both are upstream and pre-existing.

### Notes

- Suite **215 → 235**. Per house convention the test file mirrors each new registry function; the added
  group covers URI-with-`://` round-tripping, callback-URL storage, deregistration, and the nested
  `arguments` array — including the two cases that must never emit invalid JSON (absent, and present but
  not an array).
- ⚠ **`cyrius check <file>` REWRITES SOURCE IN PLACE.** Running it here reformatted four files this cut
  never touched (`audit.cyr`, `http.cyr`, `mcp_builtin.cyr`, `vector_store.cyr`) using the *installed*
  6.5.35 formatter rather than the pinned one; the changes were reverted. It is also the wrong gate for a
  manifest project — it does not prepend the manifest's includes, so it reports ~92 phantom
  "reachable undefined function" errors. Use `cyrius vet` + `cyrius build` + `cyrius test`, which is what
  CI runs.
- ⚠ **The nested-JSON trap this cut hit twice, recorded because it is not obvious.** The flat
  `json_parse`/`jget` scanner stops at the first `,` or `}`, so *any* field positioned after a nested
  value is invisible to it — registering a prompt whose body carried `"arguments":[…]` before
  `"callback_url"` failed with "missing callback_url" while the field was plainly present. And
  `bayan_json_v_parse` takes a **`Str`**, not a cstr: handing it `str_cstr(body)` reads a char pointer as
  a `Str` header and **segfaults the server**. Both were caught by live testing, not by review.

## [2.0.2] - 2026-08-18

### Changed

- **Dependency set brought current: `sakshi` 2.4.6 -> 2.4.10, `ai-hwaccel` 2.3.15 -> 2.3.17,
  `sigil` 3.12.1 -> 3.12.9, `libro` 2.8.2 -> 2.8.5, `majra` 2.5.1 -> 2.6.6.** All five were held
  back from the 2.0.1 cut so daimon would take one edit rather than two while ai-hwaccel 2.3.17 was
  still unpublished. The 2.0.1 release moved only `bote` 3.1.4 -> 3.3.1, which was forced (bayan's
  `bayan_json_v_parse_str` -> `_buf` rename left the old bote dist calling a symbol that no longer
  exists). Verified each bump took rather than merely built — every vendored `lib/<dep>.cyr` header
  confirmed at the new version. Suite **215/215**, unchanged.

## [2.0.1] - 2026-08-17

### Changed

- **Cyrius pin `6.4.69` -> `6.5.27`** (2026-08-17, ecosystem-wide ML/AI-arc realign ahead of
  the arc reopening). `cyrius lib sync --full` re-vendored the version-matched stdlib snapshot.
- **`[deps.bote]` `3.1.4` -> `3.3.1`** — required by the pin bump, and overdue on its own.
  bayan 1.3.0 (shipped in cyrius 6.5.0) renamed the cstr+len JSON entry
  `bayan_json_v_parse_str` -> `bayan_json_v_parse_buf`, so re-vendoring the 6.5.27 stdlib left
  bote 3.1.4's dist calling a symbol that no longer exists — one *reachable* undefined
  function, and `tests/daimon.tcyr` stopped compiling. bote fixed it upstream; 3.3.1 is the
  head of that line, and it also carries the two auth-bypass fixes called out in bote's own
  3.3.1 entry. Vendored `lib/bote.cyr` header confirmed moved to `# Version: 3.3.1`; suite
  back to **215/215**, the same count as before the bump.

### Known issues

- **`samay` 1.0.1's dist still calls the removed `json_v_parse_str`** (`src/json.cyr:33`
  upstream). It links today only because that call site is unreachable from daimon — the
  build reports it as a warning, not the hard error bote's reachable call produced. Anything
  that reaches samay's `Str`-taking JSON entry will fail to link until samay migrates to
  `bayan_json_v_parse_buf`. Not fixable from here ([[feedback_never_fix_in_materialized_libs]])
  — it needs a samay release, then a `[deps.samay]` tag bump.

## [2.0.0] - 2026-07-21

**Scheduler extracted to samay.** daimon's `src/scheduler.cyr` and `src/cron.cyr` were a
duplicate of the samay task-scheduler library (samay is literally samay's extraction of
this code). daimon 2.0.0 **deletes both** and consumes samay (`[deps.samay]`,
`dist/samay.cyr`) instead — the single source of truth for scheduling, now with real cron
expressions, ai-hwaccel-aware placement, deterministic tie-breaks, JSON snapshot/restore,
and a security-audited surface that daimon's local copy never had.

### Changed — BREAKING
- **`src/scheduler.cyr` + `src/cron.cyr` removed.** The scheduler API is now samay's:
  `task_scheduler_*` / `scheduled_task_*` / `node_capacity_*` / `ResourceReq` /
  `SchedulingDecision`. `src/api_sched.cyr` is rewired onto it — the HTTP `/v1/scheduler/*`
  endpoints are behaviour-compatible except task IDs are now UUIDs (was a sequential
  counter) and `POST /schedule` emits samay's `SchedulingDecision` JSON.
- **Cyrius pin `6.4.66` → `6.4.69`** (samay's `#derive(Serialize)` f64 codec requires it).
- `[deps]`: added `[deps.samay]` (1.0.1) + `[deps.ai-hwaccel]` (2.3.15) and the stdlib
  `atomic`. samay's `uuid_v4` was renamed to `samay_uuid_v4` upstream (samay 1.0.1) to
  resolve a last-def-wins collision with libro's incompatible `uuid_v4(buf)`.

### Removed
- daimon's duplicated scheduler/cron implementation and its local test copies. Scheduler
  correctness is now covered authoritatively by samay's 296-assertion suite; daimon keeps
  a `samay_integration` smoke test proving the wiring. Suite: **215 assertions**, green.

## [1.4.3] - 2026-07-17

### Security
- **Process-wide `SIGPIPE` guard installed at startup (`signal_ignore(SIGPIPE)` in `main`).** A
  flagsless socket write to a peer that closed mid-response raises `SIGPIPE`, whose default
  disposition **terminates the process** — an unauthenticated remote DoS (cyrius `6.4.51` CHANGELOG).
  Investigation of the 1.4.2 dep-bump review confirmed the **live HTTP path is already covered**:
  daimon delegates both serve modes to sandhi `1.9.0`, and `sandhi_server_run_opts` /
  `sandhi_server_run_async` each install `SIG_IGN` for `SIGPIPE` at the top of their accept loop
  (`_sandhi_server_ignore_sigpipe`, sandhi 1.6.6), so the acute HTTP DoS was **not** present. This
  adds a daimon-owned belt-and-braces layer as the first statement of `main`, which (a) uses the new
  `6.4.51` stdlib `signal_ignore` / `Signal` helper directly rather than a raw `rt_sigaction`, (b)
  covers daimon's **own** flagsless `SYS_WRITE`s to sockets that do not route through sandhi (the
  `src/ipc.cyr` control-socket path), and (c) keeps the guarantee independent of sandhi's internal
  guard placement. Idempotent, no allocator/args dependency, no-op on Windows/agnos. Build clean;
  240 unit assertions pass.

## [1.4.2] - 2026-07-17

**Toolchain + dependency refresh to the cyrius `6.4.66` matrix, and a project-wide
error-constant namespacing (`ERR_*` → `DAIMON_ERR_*`).** The dependency set moves to exactly the
versions bote `3.1.4` was cut and retested against (cyrius `6.4.66`, libro `2.8.2`, majra `2.5.1`,
sakshi `2.4.6`, sigil `3.12.1`), and every daimon error constant is prefixed to satisfy cyrlint's new
`lint_error_enum_namespace` rule. No daimon runtime source change was needed for the dep bumps; 240
unit assertions pass, `cyrlint` reports 0 warnings, and `cyrius build --check-lib-sync` is clean.

### Changed
- **cyrius pin `6.4.34` → `6.4.66`.** Carries, among many fixes: the aarch64 epoll reactor fix
  (`6.4.42` — the reactor had never worked on aarch64), close-on-exec for reactor fds across
  fork/exec (`6.4.43`), a `net.sock_accept` bump-heap leak fix (`6.4.61`), and folds the bundled
  sandhi to `1.9.0` + bayan to `1.2.0`. It is also the required floor (`≥ 6.4.65`) for
  `thread_local_alloc`, which libro `2.8.2`'s transitive sigil `3.12.1` / patra `1.12.12` call.
- **Dependencies bumped to bote `3.1.4`'s tested matrix:** `[deps.sakshi]` `2.4.4` → `2.4.6`,
  `[deps.libro]` `2.7.10` → `2.8.2`, `[deps.majra]` `2.5.0` → `2.5.1`, `[deps.bote]` `3.1.1` →
  `3.1.4`. No daimon `.cyr` change was required — every symbol daimon calls is unchanged across the
  range (libro `chain_new` / `chain_append` / `chain_append_with_agent` / `SEV_*`; bote
  `libro_tools_init` / `libro_tool_*` / `web_fetch_handler` / `web_search_handler`). libro and bote
  each namespaced their *own* `ERR_*` → `LIBRO_ERR_*` / `BOTE_ERR_*` upstream, which also removes
  latent collisions from daimon's flat single-pass link.
- **All daimon error constants namespaced `ERR_*` → `DAIMON_ERR_*`** (`src/error.cyr`'s `DaimonError`
  enum + every reference across `src/` and `tests/daimon.tcyr`). **Numeric values and the HTTP `code`
  response field are unchanged** — this is a source-symbol rename, not a wire-contract change. It
  satisfies cyrlint's new `lint_error_enum_namespace` rule (cyrius `6.4.51`: leaf projects must
  namespace their `ERR_*` set; the canonical unprefixed set is sakshi's) and structurally retires the
  earlier per-name workaround (`ERR_IPC_FAULT`, added at 1.3.0 to dodge majra's `ERR_IPC = 4`; now
  `DAIMON_ERR_IPC_FAULT`).
- **`sigil` moved from `[deps].stdlib` to an explicit `[deps.sigil]` git pin (`3.12.1`,
  `modules = ["dist/sigil.cyr"]`)**, mirroring bote/libro/majra. See **Fixed** below.

### Fixed
- **227 `duplicate fn (last definition wins)` build warnings eliminated.** sigil `3.12.x` ships a
  *modular* dist bundle (`dist/sigil-mldsa.cyr`, `dist/sigil-sha.cyr`, …) that libro `2.8.x`'s
  `.deps` sidecar pulls; this collided with the monolithic `dist/sigil.cyr` the stdlib snapshot
  vendored — two packagings of the *same* sigil release double-defining sha256 / ML-DSA / hex / … .
  The explicit `[deps.sigil]` pin at `modules = ["dist/sigil.cyr"]` (self-contained umbrella)
  overrides the transitive modular selection, so exactly one packaging is vendored. Build duplicate-fn
  warnings drop **229 → 2** (the remaining two are unrelated cross-bundle majra/bote overlaps).

## [1.4.1] - 2026-07-09

**Native HTTPS large responses fixed via a toolchain bump — no daimon source change.** The `web_fetch` /
`web_search` tools hosted in 1.4.0 call the sandhi client over its default **native** TLS backend, which had a
size-dependent record-layer bug in the stdlib: any response whose body arrived in a full 16 KB TLS record
failed (small pages like `example.com` slipped through). Fixed in the toolchain's stdlib TLS module and picked
up here by the pin bump.

### Changed
- **cyrius pin `6.4.20` → `6.4.34`** — carries the native TLS record-layer fix (decrypt-buffer off-by-one +
  `tls_native_read` partial-record delivery). `web_fetch` now works over the sovereign native backend against
  real hosts (anthropic.com / cyriusb.com / secureyeoman.ai / robertmaccracken.com), byte-identical to libssl.
- **`[deps.bote]` `3.1.0` → `3.1.1`** — bote re-cut onto the same toolchain (its web-tools source is unchanged;
  a local libssl-fallback workaround for this now-fixed root cause was dropped, never released).

## [1.4.0] - 2026-07-09

**Web tools hosted (`web_fetch` / `web_search`).** daimon now registers bote's new web tool family (bote
`3.1.0`) as built-in MCP tools, so an MCP client (thoth, via its agentic loop) can fetch pages and search the
web through the spine — t-ron-gated, no reimplementation in the consumer. The handlers live in bote; daimon
hosts + dispatches them (the same in-process builtin path as `libro_*`). Verified end-to-end: `web_fetch
http://example.com` returns clean readable text; `web_search` degrades honestly with no `BOTE_SEARXNG_URL`.

### Added
- **`mcp_web_init`** (`src/mcp_builtin.cyr`) registers `web_fetch` + `web_search`; `mcp_dispatch_builtin`
  routes them to bote's `web_fetch_handler` / `web_search_handler`; `app_init` calls it after `mcp_libro_init`.
- `[deps.bote]` bumped to `3.1.0` (the release carrying `src/web_tools.cyr`).

### Fixed
- `_mcp_wrap_builtin` no longer double-wraps an already-conformant result: a builtin that returns a full MCP
  content block (bote's `fs_*` / `web_*` tools) now passes through verbatim, while bare builtin JSON (libro's
  `{"ok":...}`) is still wrapped. Previously a web result came back as a content block nested inside another.

## [1.3.5] - 2026-07-07

**Built-in `libro_*` tools now return MCP-conformant results, plus a toolchain refresh to cyrius `6.4.20`.**
The five built-in audit tools (`libro_query` / `libro_verify` / `libro_export` / `libro_proof` /
`libro_retention`) dispatched in-process and returned their bare daimon JSON (`{"ok":true,...}` /
`{"ok":false,"error":...}`) straight out of `/v1/mcp/call` — which is NOT a conformant MCP `tools/call`
result. A strict MCP client that reads `content[0].text` (e.g. thoth's `/call` and its agentic tool loop)
found none and rendered "no text content could be parsed", so the tools appeared to return nothing.
Externally-hosted tools were unaffected (they already return conformant results and pass through verbatim).
240 unit assertions + the libro/tracing smokes pass on the new toolchain.

### Fixed
- **Built-in tool results are wrapped in an MCP content-block envelope** (`src/api_mcp.cyr`, new
  `_mcp_wrap_builtin`): `POST /v1/mcp/call` for a built-in tool now returns
  `{"content":[{"type":"text","text":"<raw result JSON>"}],"isError":<bool>}`, with `isError` derived from
  the result's `ok` field (`ok:false` → `isError:true`). The `libro_tool_*` functions (vendored
  `lib/bote.cyr`) are unchanged — the wrapping happens at the dispatch site, so the audit-chain output is
  preserved verbatim inside the text block. Verified live: `libro_query` → `isError:false`,
  `libro_retention` (missing arg) → `isError:true`.

### Changed
- **Toolchain pin `6.4.1 → 6.4.20`** (`cyrius.cyml` + `cyrius lib sync` — 64 floor modules; `cyrius deps`
  re-locked the 6 git deps). Clears the drift warning; the binary builds and the full suite passes.

### Release
- VERSION `1.3.4 → 1.3.5`; `cyrius.cyml` tracks it via `${file:VERSION}`. The zugot marketplace recipe
  pin (`marketplace/daimon.cyml`) and the git tag are the user's release steps.

## [1.3.4] - 2026-07-03

**Toolchain → cyrius `6.4.1` + sakshi `2.4.4`, which land the two upstream fixes
daimon was waiting on — the VULN-007 structural fix and 128-bit trace-ids — so
the 1.3.2 gate and both 1.3.3 tracing limitations close.**

### Changed

- **cyrius pin `6.3.43` → `6.4.1`** (`cyrius.cyml`); **`[deps.sakshi]` `2.4.3` →
  `2.4.4`**. `cyrius lib sync` + `cyrius deps` re-vendored (`cyrius.lock` 72
  deps). No daimon source breakage from the 6.4.0 `CYRIUS_MONOMORPH` default-on
  flip (daimon uses no generics; it was decoupled from general inlining +
  verified byte-identical upstream). 240/240 tests.
- **Full 128-bit trace-id adoption** (`src/trace.cyr`). Now that sakshi 2.4.4
  ships `sakshi_trace_set_128` / `_hi` / `_lo`, daimon adopts the **whole** W3C
  `traceparent` trace-id (high 64 bits at offset 3, low at 19) instead of
  folding to the low half; `X-Trace-Id` accepts 32-hex (128-bit) or 16-hex
  (64-bit). The `X-Trace-Id` response echo is now the full 32-hex id. Closes the
  1.3.3 "i64-only" limitation. (+3 test assertions; 237 → 240.)
- **Outbound trace-context propagation** (`src/trace.cyr`, `api_mcp.cyr`). The
  external MCP forward now injects a W3C `traceparent` header (active trace id +
  a fresh span id) via `sandhi_rpc_mcp_call_with_headers`, so the downstream
  endpoint joins the trace. Closes the 1.3.3 "no outbound propagation"
  limitation. (The header API already existed in sandhi 1.7.0 — the 1.3.3 note
  had misread the API; no sandhi change was needed.)

### Security

- **VULN-007 structural half — CLOSED upstream.** cyrius 6.4.1 landed
  zero-on-reset in `alloc_reset()` across all four allocator backends (the
  `_alloc_zero` scrub before the bump-pointer rewind), which daimon now vendors.
  The bump-allocator reuse channel is closed at the source. daimon's 1.3.2
  consumer-side secret-hygiene stands as defense-in-depth; **per-agent arena
  isolation remains the only open half**, still gated for multi-tenant.

### Verified

- `cyrius build`: OK. `cyrius tests`: **240 / 240**. `cyrius fmt --check` +
  `cyrius lint`: clean. `test.sh`: libro smoke 6/6, tracing smoke passes now
  asserting the **full 128-bit** `traceparent` round-trips through `X-Trace-Id`,
  5/5 fuzz. Vendored `alloc.cyr` confirmed carrying the zero-on-reset scrub.

## [1.3.3] - 2026-07-03

**Distributed tracing over sakshi.** daimon now participates in a distributed
trace: it adopts an inbound trace id, correlates its sakshi spans under it,
spans key operations, and echoes the id back so a caller can stitch daimon's
work into its own trace. Opt-in (`serve --trace`); off by default and a no-op
when off.

### Added

- **`src/trace.cyr`** — trace context over sakshi's span stack + i64 trace id.
  - **Inbound adoption**: at the request boundary, extract the trace id from a
    W3C `traceparent` (the trace-id's low 64 bits) or `X-Trace-Id` header, else
    generate a random one (`random_bytes`). Set via `sakshi_trace_set`.
  - **Spans**: a root `http.request` span per request (single balanced
    enter/exit around routing) + nested `mcp.builtin` / `mcp.forward` spans
    around MCP dispatch. Timed and emitted by sakshi.
  - **Outbound echo**: `X-Trace-Id: <16 hex>` on every response (added centrally
    in `http_send_response` via sandhi's `extra_headers` slot).
  - `--trace` flag on the `serve` command toggles it; when off, every helper is
    a cheap guard-and-return and no header is emitted.
  - New `trace_id` test group (+5 assertions; 232 → 237: hex parse/format
    round-trip, traceparent low-64 extraction, non-hex stop) and a `test.sh`
    integration smoke (traceparent adopted → echoed). `trace_id_hex` benchmark
    (~1.4 µs).

### Notes

- **Limits (honest).** sakshi holds a single **i64** trace id, so a W3C 128-bit
  trace-id is folded to its low 64 bits — correlation within a daimon-rooted
  trace is exact, but a full 128-bit round-trip is not preserved. And
  `sandhi_rpc_mcp_call` takes **no custom request headers**, so daimon cannot
  inject `traceparent` on external MCP forwards — the `mcp.forward` span is
  local-only until sandhi's rpc gains header support.

### Verified

- `cyrius build`: OK. `cyrius tests`: **237 / 237**. `cyrius fmt --check` +
  `cyrius lint`: clean. `test.sh` tracing smoke passes (W3C `traceparent`
  adopted and echoed as `X-Trace-Id`); span emission verified live.

## [1.3.2] - 2026-07-03

**VULN-007 (bump-allocator memory reuse) — consumer-side secret-hygiene
mitigation, plus the structural fix filed upstream.** Investigation confirmed
the reuse channel lives entirely in vendored stdlib (the cyrius bump allocator's
`alloc_reset()` rewinds without zeroing, and it is *sandhi* — not daimon — that
resets between request batches). daimon's own global allocator is never reset
during operation, so daimon-allocated data is never handed to a new owner via
address reuse. What daimon *can* own is secret hygiene: scrubbing sensitive
buffers so they don't linger in the never-freed bump heap (core-dump /
`/proc/<pid>/mem` exposure). Full multi-tenant isolation remains gated on the
upstream fix + per-agent arenas.

### Added

- **`secure_zero(ptr, len)` / `secure_zero_str(s)`** (`src/secmem.cyr`) —
  DSE-resistant zeroing of sensitive bytes at end-of-life. Cyrius has no
  `volatile` keyword and does no cross-function dead-store elimination, so the
  scrub gets its resistance from function-boundary opacity plus a sink read-back
  (belt-and-suspenders / future-proofing). ~6.7 µs to scrub 4 KiB
  (`secure_zero_4k` benchmark). New `secure_zero` test group (+7 assertions;
  225 → 232).

### Changed

- **Memory store scrubs its transient value buffers** (`src/memory.cyr`).
  `memory_store_list_by_tag` and `memory_store_usage_bytes` each read an agent's
  full memory value into a heap buffer, examine it (tag match / byte count), and
  discard it — leaving the value resident in the never-freed heap. Both now
  `secure_zero` the buffer once the value is consumed. Negligible cost (one pass
  over already-file-read bytes).

### Security

- **VULN-007 upstream fix filed** —
  [`docs/development/issues/archive/2026-07-03-cyrius-alloc-reset-no-zero-reused-memory.md`](docs/development/issues/archive/2026-07-03-cyrius-alloc-reset-no-zero-reused-memory.md)
  (mirrored to the cyrius repo). `alloc_reset()` rewinds the bump pointer to the
  first chunk without zeroing the reclaimed span, so reset-then-reallocate reuses
  addresses holding the prior occupant's bytes (CVE-2026-34988 / Wasmtime class).
  daimon can't fix it (vendored stdlib; the reset is driven by sandhi); proposed
  fix is zero-on-reset (`memset` the used span, or `MADV_DONTNEED`).
- **Scope is honest defense-in-depth, not a complete VULN-007 fix.** It does not
  close the reuse channel (upstream) and does not provide multi-tenant isolation
  (still requires per-agent arenas — gated). It reduces how long sensitive agent
  data is resident in the heap. IPC message payloads (fanned out to multiple
  subscriber queues) and external MCP response data (sandhi-owned) are
  deliberately NOT scrubbed — doing so would corrupt live/shared memory.

### Verified

- `cyrius build`: OK. `cyrius tests`: **232 / 232**. `cyrius fmt --check` +
  `cyrius lint`: clean. `secure_zero_4k` benchmark added.

## [1.3.1] - 2026-07-03

**Documentation sweep.** Roadmap trimmed to open-work-only; README expanded; the
doc surface reconciled to the 1.3.x state.

### Changed

- **`docs/development/roadmap.md` trimmed to open work only** — all completed
  (`[x]`) sections removed (that history is the CHANGELOG's job) and the met
  v1.0-criteria block dropped; consolidated to the VULN-007 security gate, the
  nein firewall-MCP upstream blocker, and the v1.4.0+ backlog under a lean status
  header.
- **`README.md` expanded** — intro notes the libro audit trail; deps example
  lists sakshi/bote/libro/majra; benchmark count corrected; added an "MCP audit
  tools" section and a "Documentation" link block.
- **`SECURITY.md`** supported-versions rolled `1.0.x` → `1.3.x` (+ `< 1.3`
  unsupported). **`docs/guides/api.md`** documents the built-in libro tools
  alongside the external-tool examples. **`docs/doc-health.md`** ledger rolled to
  the 1.3.1 sweep.

## [1.3.0] - 2026-07-03

**Toolchain to latest (`6.2.11` → `6.3.43`), VERSION established as the single
source of truth for daimon's version, the doc surface refreshed to the current
pins, and bote's libro audit tools wired into the MCP host as builtin,
in-process-dispatched tools.**

### Added

- **bote libro audit tools hosted as builtin MCP tools** (`src/mcp_builtin.cyr`).
  daimon owns a single hash-linked libro audit chain (`chain_new`, seeded with a
  genesis entry at startup) and exposes bote's five `libro_*` tools —
  `libro_query` / `libro_verify` / `libro_export` / `libro_proof` /
  `libro_retention` — as builtins in its own MCP registry. `POST /v1/mcp/call`
  now dispatches builtin tools **in-process** (previously **501 Not
  Implemented**): it extracts the raw MCP `arguments` object and calls bote's
  handler, returning the handler JSON verbatim (bote's own `resp_success(id,
  result)` convention). `/v1/mcp/tools` advertises the five tools alongside
  daimon's existing builtin + external tools. `mcp_dispatch_builtin` returns 0
  for an unregistered builtin, preserving the 501 path for tool kinds with no
  in-process handler.
- **daimon's own audit events feed the libro chain** (`src/audit.cyr`). The
  chain owned by `audit.cyr` (genesis-seeded at `daimon_audit_init`) is the same
  one the libro_* tools read, so `query`/`verify`/`export`/`proof`/`retention`
  operate on a live audit trail. Instrumented events: `agent.spawn` /
  `agent.stop` (INFO, agent-scoped), `ipc.auth.deny` (SECURITY — SO_PEERCRED UID
  mismatch), `http.ratelimit` (WARNING — per-IP 429), `mcp.register.reject`
  (SECURITY — SSRF-guard rejection), and `mcp.call` (INFO — external tool
  forward). `daimon_audit*` is a no-op until the chain is up, so instrumented
  paths are safe in unit contexts. Security-sensitive/attacker-controlled data
  is kept out of the entry `details` field (libro's tool JSON emits
  severity/source/action/agent_id, not details).
- **Dependencies added** for the above: `bote 3.0.0` (the `dist/bote.cyr`
  bundle), its transitive `libro 2.7.10` (audit chain) and `majra 2.5.0` (event
  sink, present for compile-time resolution only), plus the stdlib modules they
  require (`ct`, `keccak`, `random`, `slice`, `thread_local`, `sync`,
  `ws_server`). `cyrius.lock` grew to 71 deps.
- **Integration smoke** in `tests/test.sh` — starts the server and asserts the
  manifest advertises the five tools and that `libro_export` / `libro_verify` /
  `libro_query` dispatch correctly over the seeded chain (the `.tcyr` unit suite
  is self-contained and can't reach the linked bundle code).

### Changed

- **`DaimonError.ERR_IPC` (=5) renamed `ERR_IPC_FAULT` (=10)** across `error.cyr`
  + the 13 `ipc.cyr` call sites. majra (via the bote bundle) defines its own
  `ERR_IPC = 4`; cyrius's constant-collision guardrail flags a same-name /
  different-value redefinition. Same class as the `ERR_IO` note in 1.2.9.

- **cyrius pin `6.2.11` → `6.3.43`** (`cyrius.cyml`) — latest toolchain; drift
  between the pin and the installed wrapper is cleared (`cyrius --version` now
  reports `manifest-pin: 6.3.43`, no drift warning). Vendored stdlib resynced
  from the 6.3.43 snapshot: **sandhi `1.6.2` → `1.7.0`**, **sigil `3.7.13` →
  `3.10.0`**. `sakshi` git-pin `2.3.0` → `2.4.3`. `cyrius.lock` re-resolved to
  61 deps.
- **`sigil` added to `[deps].stdlib`.** 6.3.43's `tls_native_lowlevel` (pulled
  in transitively by sandhi's bundle for compile-time symbol resolution) now
  references `sha384_init_into`, which is defined in `sigil`. `cyrius lib sync`
  vendors the *declared* stdlib subset, so sigil was left at its stale 3.7.13
  copy (lacking the symbol) → a reachable-undefined build error until sigil was
  declared. This is the same transitive-closure requirement already documented
  for `tls`/`mmap`/`dynlib`/`fdlopen`; sigil is the next such entry. daimon
  calls nothing in sigil directly — present for compile-time resolution only;
  the crypto path is unreachable at runtime.
- **VERSION is the single source of truth for daimon's version.** New
  `daimon_version()` helper (`config.cyr`) is the only code path that produces
  the version string, reading the `VERSION` file (the same file `cyrius.cyml`
  reads via `${file:VERSION}` for `[package].version`). The two duplicated
  read-`VERSION`-then-fall-back sites (`main.cyr` `version` command,
  `server.cyr` banner) collapse to one call each. The stale, duplicated
  `"1.1.0"` fallback literal is replaced by a single `"unknown"` sentinel —
  deliberately not a real number, so a missing VERSION file can never
  masquerade as a stale release. No daimon-version literal remains anywhere but
  `VERSION`.
- Documentation refreshed to the 6.3.43 / sandhi 1.7.0 / sakshi 2.4.3 / sigil
  3.10.0 pins (quickstart, architecture overview, README, CONTRIBUTING,
  guides/api, doc-health ledger); the v1.2.x doc-refresh backlog drained.

### Verified

- `cyrius build`: OK. `cyrius tests`: **225 / 225** pass. `cyrius fmt --check`
  + `cyrius lint`: clean. `daimon version` and the serve banner both render the
  VERSION-sourced string live. The `tests/test.sh` libro integration smoke
  passes (manifest lists 5 tools; `libro_export`/`verify`/`query` dispatch over
  the seeded chain) and all 5 fuzz harnesses build + pass. Two cross-bundle
  duplicate-fn warnings (`_sub_new`, `cancel_token_new` — majra/bote both bundle
  shared code; "last wins", harmless).

## [1.2.9] - 2026-06-15

**Toolchain + stdlib refresh: cyrius `6.2.2` → `6.2.11`, vendored sandhi
`1.4.10` → `1.6.2`.** Routine dependency bump that also clears a latent
cross-module constant collision newly surfaced by 6.2.11's guardrail.

### Changed

- **cyrius pin `6.2.2` → `6.2.11`** (`cyrius.cyml`). Picks up the
  constant-collision guardrail (warns on data symbols redefined with a
  conflicting compile-time value), the aarch64-Linux INET/`poll`→`ppoll`
  syscall fix, and the Darwin IPv6 socket surface.
- **Vendored stdlib resynced to the 6.2.11 snapshot** — `lib/sandhi.cyr`
  `1.4.10` → `1.6.2` (composes the new `net` IPv6 + non-blocking surface,
  drops its hand-rolled Darwin socket shims) and the `tls_native` module
  split into per-concern peers (`tls_native_conn/ctx/hs12/hs13/keysched/
  lowlevel`). `cyrius.lock`'s reachable closure grew 52 → 60 entries
  accordingly (gitignored `lib/` repopulated by `cyrius deps`). `sakshi`
  stays at `2.3.0` (already latest).

### Fixed

- **`DaimonError.ERR_IO` removed — name-collided with sigil's
  `SigilError.ERR_IO`.** sigil (pulled in transitively via `tls`) defines
  `ERR_IO = 6` and returns it from four internal I/O-failure paths; daimon's
  enum defined `ERR_IO = 10`. Under cyrius's flatten-to-one-scope model this
  is a "last definition wins" collision (newly flagged by the 6.2.11
  guardrail) that could silently corrupt sigil's error code. daimon never
  referenced `ERR_IO`, so the slot was dropped; reintroduce only under a
  non-colliding name (e.g. `ERR_IO_FAULT`).

## [1.2.8] - 2026-06-12

**Codebase refactor — the 4.1k-line `src/main.cyr` monolith split into 25
per-domain modules.** Pure structural change: behavior-preserving, no API / wire
/ runtime change.

### Changed

- **`src/main.cyr` (4,132 LOC) → 26 files**, none over ~350 LOC. `main.cyr` is now
  a 132-line composition entry point (syscall-constant preamble + module
  `include`s + the `main` serve loop). The domain modules: `error`, `config`,
  `agent`, `supervisor`, `memory`, `vector_store`, `rag`, `mcp`, `screen`,
  `scheduler` + `cron` (interval triggers split out), `federation` +
  `fed_vector_store` (replica merge/dedup split out), `edge`, `ipc`, and the HTTP
  layer broken into `app` (global state + `app_init` composition root), `http`
  (constants, JSON escaping, request/response helpers), the route handlers grouped
  by domain (`api` = health/metrics, `api_agent`, `api_mcp`, `api_rag`,
  `api_edge`, `api_sched`), `router` (`http_route` dispatch), and `server` (rate
  limiting, per-request dispatch, sync/async serve). Largest file is now
  `scheduler.cyr` / `agent.cyr` / `ipc.cyr` at ~345 LOC (were 421 / 345 / 341).
- **Behavior-preserving by construction.** cyrius flattens `include`s into one
  global scope. Contiguous splits (most modules, the federation and cron splits)
  are sliced at existing section banners in original source order → the
  preprocessed token stream is **byte-identical** (verified by `md5sum` /
  `diff`). The HTTP route handlers were regrouped by domain (pure functions, no
  top-level state — verified `grep`), so order changed but the **sorted set of
  code lines is identical** to the original `api.cyr` (verified by `diff`), and
  every endpoint was exercised live.
- CI needs no change — its fmt/lint/security steps already glob `src/*.cyr`, and
  the build entry (`src/main.cyr`) pulls in every module. `docs/architecture/
  overview.md` module map updated to the multi-file layout.

### Verified

- `cyrius build`: OK. `cyrius test`: **225 / 225** pass. `cyrius fmt --check` +
  `cyrius lint`: clean across all 26 `src/*.cyr`. Live smoke across every endpoint
  domain (health, metrics, mcp, edge, scheduler, rag) after the handler regroup.
  Benchmarks unchanged (byte-identical binary behavior).

## [1.2.7] - 2026-06-12

**MCP per-tool input schemas + cyrius 6.2.2 toolchain / element-typed-array
adoption.** Closes the last gap blocking high-fidelity model-driven tool calling
(filed by thoth,
`docs/development/issues/archive/2026-06-11-mcp-manifest-omits-tool-input-schema.md`)
and adopts cyrius 6.2.1's language-level fix for the 1.2.6 fixed-local-array
footgun.

### Added

- **`inputSchema` on MCP tool registration + manifest.** `POST /v1/mcp/tools`
  now reads an optional `inputSchema` (accepting the `input_schema` snake_case
  alias) — a nested JSON Schema object — and stores it verbatim on the tool;
  `GET /v1/mcp/tools` emits it as raw JSON per tool. The `McpToolDescription`
  struct already carried the slot (`input_schema`, accessor `mcp_tool_schema`);
  it was write-once-empty (`mcp_tool_new(name, desc, str_from("{}"))`) and never
  exported. Consumers (thoth → hoosh) can now pass real `function.parameters`
  schemas to the model instead of a permissive `{"type":"object"}` guess.
  - **Nested-object extraction.** The flat `json_parse`/`jget` path scans a value
    to the first `,`/`}` and so mangles nested objects; `mcp_extract_input_schema`
    instead uses bayan's typed engine (`bayan_json_v_parse` →
    `bayan_json_v_obj_get` → `bayan_json_v_build`), requiring a JSON object and
    re-emitting it compactly into fresh heap (not aliased to the request buffer —
    consistent with the 1.2.5 deep-copy fix). ~1 µs per registration body
    (`mcp_extract_input_schema` bench).
  - **Manifest fallback.** `mcp_manifest_schema` emits the stored schema verbatim,
    falling back to a permissive `{"type":"object"}` for any tool with no schema
    (builtins register none today) so the emitted `inputSchema` is always valid
    JSON.
  - **Backward-compatible.** Absent `inputSchema` still defaults to `{}`; the
    change is an additive response field + a new optional request field. No
    route/contract change.

### Fixed

- **Daimon-class slot-array sweep — every address-taken fixed local array sized
  to its real footprint** (`src/main.cyr`). cyrius 6.2.1 gave bare `var a[N]`
  explicit per-scope semantics (**N bytes in a function**, N i64 slots only at
  top level) and added element-typed `var a: T[N]` (full `N * sizeof(T)` bytes in
  any scope). Under that rule daimon's address-taken slot/byte arrays were
  under-reserved (a function-local `var a[4]` is 4 bytes, not 32) — latent,
  layout-sensitive corruption on exec / IPC / edge-status paths (the 1.2.6
  `parts[4]` routing-404 bug was the first symptom). Converted:
  - `argv_buf: i64[4]` (execve argv — 4 pointer slots), and the two edge/scheduler
    `status_names: i64[5]` / `i64[7]` status tables (store64 string slots).
  - Syscall scratch buffers to exact widths: `status_buf: i32[1]` (wait4 status
    int), `cred_len: u32[1]` (SO_PEERCRED socklen_t), `len_buf: u8[4]` +
    `hdr: u8[4]` (4-byte big-endian IPC length prefixes). The genuine 1-byte
    buffers (`ack_buf`, two `cbuf`) stay bare `[1]` — now idiomatically 1 byte.
  - `ip_to_cstr` keeps its inline-octet form (allocates no array; clearest for
    the rate-limiter hot path); stale "compiler-bug workaround" comment updated.

### Changed

- **`cyrius.cyml` pin `6.1.40` → `6.2.2`** (frontend annotation-token fix for
  aarch64/macOS + ecosystem stdlib fold-in; `cyrius.lock` 52 deps). The 6.2.1
  fix was a **language change**, not a silent codegen patch — see the cyrius
  6.2.1 CHANGELOG ("element-typed arrays + daimon-class slot-array sweep").
- **Sakshi pin `2.2.10` → `2.3.0`** — the re-folded release carrying sakshi's own
  daimon-class fix (`ts[2]` timespec hot path); requires pin ≥ 6.2.1.

### Verified

- `cyrius lint`: 0 warnings (src + tests + bench + fuzz). `cyrius fmt --check`:
  clean. `cyrius test`: **225 / 225** pass (+8). Build clean (pin matches cycc
  6.2.2). Live: register with a nested `inputSchema` → manifest round-trips it as
  raw JSON, register without → `"inputSchema":{}`; edge-node GET renders
  `"status":"Online"` (exercises `status_names: i64[5]`); element-typed
  `var parts: i64[4]` reproducer returns exit 32 (no corruption) under 6.2.2,
  confirming the upstream fix.
- Resolved compiler-bug issue archived
  (`docs/development/issues/archive/2026-06-11-cyrius-addr-taken-local-array-static-overlap.md`).

## [1.2.6] - 2026-06-11

**Async server collapse + aarch64 unblock + a HIGH-severity compiler-bug
workaround uncovered along the way.** Toolchain pin moves **6.1.39 → 6.1.40**.

### Fixed

- **HIGH — every HTTP route silently 404'd in certain build layouts (static
  memory corruption).** Root cause is a **cyrius compiler bug**: an address-taken
  fixed local array `var a[N]` is placed in static storage but under-reserved by
  one slot (`(N-1)*8` bytes), so a write to its last element corrupts the
  adjacent static object. daimon's `ip_to_cstr` wrote `store64(&parts + 24, octet)`
  on `var parts[4]`; for a `127.0.0.1` peer the `.1` octet landed on sandhi's
  single-space `" "` string literal. `sandhi_server_get_path` then searched the
  request line for byte `1` instead of `0x20`, found no space, returned an empty
  path → **all `/v1/*` routes 404'd, sync and async**. Latent and layout-sensitive
  — it surfaced only because the serve_async refactor below shifted static layout
  so `parts` landed 24 bytes before that literal.
  - **Workaround (this release):** `ip_to_cstr` now computes each octet inline
    (`(ip >> (pi*8)) & 255`) instead of staging through an address-taken
    `var parts[4]` — no `&`-of-local-array, no static placement, bug avoided.
  - **Root fix is upstream (cyrius).** Reported with a ~20-line standalone
    reproducer in `docs/development/issues/archive/2026-06-11-cyrius-addr-taken-local-array-static-overlap.md`.

### Changed

- **Collapsed `serve_async` onto `sandhi_server_run_async`.** The hand-rolled
  epoll accept loop (1.1.0–1.2.5) is replaced by sandhi's epoll-cooperative loop,
  unblocked upstream by sandhi 1.4.9's `max_conns` enforcement. Wins over the old
  loop: a **bounded, reused per-batch arena** for recv buffers (the old path
  alloc'd 64 KiB/connection from the never-freeing global bump — leaked every
  batch) and an **enforced concurrency cap** (`SERVE_MAX_CONNS = 128`, was an
  implicit `max_batch = 64`). Per-connection `SO_RCVTIMEO` and CL/TE +
  duplicate-header smuggling rejection now come from sandhi on both paths; the
  shared `handle_request(ctx, cfd, buf, len)` contract is unchanged. Removed the
  now-dead `server_bind` / `set_recv_timeout_ms` / `async_handle_client` helpers
  and the `SYS_SETSOCKOPT` constant. Verified: sync + async both serve correctly;
  100 concurrent async requests all return 200.
- **aarch64 cross-build unblocked** — `agent_spawn_with_limits` now calls
  `sys_fork()` instead of raw `syscall(SYS_FORK)`. x86_64 wraps `SYS_FORK`;
  aarch64 (no `fork(2)`) wraps `clone(SIGCHLD)` via `SYS_CLONE`, the shim cyrius
  6.1.x ships. This was the last aarch64-absent syscall after the epoll gap was
  fixed upstream at 6.1.24.
- **`cyrius.cyml`** — `cyrius = "6.1.40"` (was `"6.1.39"`).

### Verified

- `cyrius lint`: 0 warnings. `cyrius fmt --check`: clean. `cyrius test`:
  **217 / 217** pass. `cyrius build`: OK; sync + async routing verified live
  (`/v1/health`, `/v1/metrics`, `POST /v1/mcp/tools`), 100/100 concurrent async.

## [1.2.5] - 2026-06-11

**Security fix + toolchain bump.** Closes a HIGH-severity registry-aliasing bug
reported by thoth (consumer), and moves the language pin **6.1.24 → 6.1.39**.

### Fixed

- **MCP host registry aliased the transient request buffer (HIGH).** `mcp_register_external`
  stored the `name` / `description` / `callback_url` `Str`s produced by `json_parse(body)`
  directly into the registry. Those `Str`s point into the per-connection request buffer,
  which sync mode reuses for later requests — so every subsequent request overwrote the
  bytes the registry pointed at. Symptoms: `GET /v1/mcp/tools` rendered tool names/descriptions
  as fragments of *later* requests' bytes, and `POST /v1/mcp/call` returned `502 {"upstream":""}`
  because the stored `callback_url` was clobbered. Worse than availability: a clobbered URL is
  *whatever bytes a later request left at that offset*, which could steer an external tool call
  to an attacker-influenced URL **after** registration, sidestepping the `validate_callback_url`
  SSRF guard that runs only at registration time.
  - **Fix:** `mcp_register_external` now deep-copies (`str_clone`) the tool's `name` /
    `description` / `schema` and the `callback_url` into registry-owned (bump-allocated,
    process-lifetime-stable) storage before storing. `api_mcp_call` re-validates the stored
    URL with `validate_callback_url` at dispatch time (defense-in-depth; returns `502` if a
    stored URL is ever non-http(s)).
  - **Verified:** new `mcp_registry` regression test registers an external tool from a mutable
    buffer, overwrites every source byte (as a later request would), and asserts the registry
    still resolves the original name + URL. Live repro from the issue now passes — a tool
    registered with a 1-byte description survives arbitrary intervening requests.
  - Reported in `docs/development/issues/archive/2026-06-11-mcp-registry-aliases-request-buffer.md`
    (thoth 0.3.0, M4). Consumer-side padding workaround is no longer needed.

### Changed

- **`cyrius.cyml`** — `cyrius = "6.1.39"` (was `"6.1.24"`). The `json` stdlib module was folded
  into the **`bayan`** distribution bundle in the 6.1.x line (`json_parse` / `json_get` /
  `json_get_int` ship as compat shims from `bayan.cyr`); `[deps].stdlib` swaps `"json"` → `"bayan"`,
  and the two test files' `include "lib/json.cyr"` become `include "lib/bayan.cyr"`. Daimon's own
  `json_escape_str` (src/main.cyr) is unaffected. `cyrius.lock` re-resolved: **52 deps locked**.

### Verified

- `cyrius lint src/main.cyr`: 0 warnings. `cyrius fmt --check`: clean. `cyrius test`:
  **217 / 217** assertions pass (was 213 — +4 from the registry regression test).
- `cyrius build src/main.cyr`: OK. Binary boots clean: `daimon v1.2.5 listening on port 8090 (sync)`.

## [1.2.4] - 2026-06-10

**Major toolchain bump + dependency refresh.** Moves the language pin from cyrius **5.10.44 → 6.1.24** (first 6.x pin) in `cyrius.cyml`, bumps the `sakshi` git-pin **2.2.3 → 2.2.10**, and picks up the bundled **sandhi 1.3.3 → 1.4.10** that rides in with the 6.1.24 toolchain. No daimon source changes — the sandhi/sakshi call surfaces daimon uses are unchanged.

### Changed

- **`cyrius.cyml`** — `cyrius = "6.1.24"` (was `"5.10.44"`); `[deps.sakshi].tag = "2.2.10"` (was `"2.2.3"`).
- **`cyrius.lock`** — re-resolved under 6.1.24; **53 deps locked** (was 37). The version-pinned stdlib snapshot grew (new modules: `bigint`, `ct`, `keccak`, `sigil`, `thread_local`, `tls_native`, `*_agnos`/`*_win` arch variants).
- **`./lib/` snapshot refreshed** — the gitignored local snapshot carried stale 5.10.44 stdlib (sandhi 1.3.3) that shadowed the 6.1.24 version-pinned lib. Deleted and re-resolved via `cyrius deps` so the snapshot tracks the new toolchain (sandhi now 1.4.10).
- **`CLAUDE.md`** — project-identity line `Cyrius: 6.1.24`; sandhi-stdlib table cell + transitive-deps row `sandhi 1.3.3 → 1.4.10` / `5.10.44 → 6.1.24`; sakshi row `(2.2.3) → (2.2.10)`.

### Fixed (CI/release)

- **Toolchain install migrated to the upstream `install.sh`** (`.github/workflows/{ci,release}.yml`). The 6.x toolchain renamed the compiler binary `cc5` → `cycc`, so the pre-6.x hand-rolled two-tarball extraction (release tarball for `bin/`, source archive for `lib/`) failed its sanity gate with `FAIL: bin/cc5 missing — release tarball extraction failed`. Both workflows now pipe `https://raw.githubusercontent.com/MacCracken/cyrius/main/scripts/install.sh` with `CYRIUS_VERSION` read from the `cyrius.cyml` pin, matching bote / patra / agnosys on the 6.x toolchain. The redundant "Clean toolchain artifacts" release step (which `rm`'d the no-longer-downloaded `cyrius-*.tar.gz`) was dropped.
- **`cc5 --version` verify → `cyrius --version`** in both workflows (the `cyrius` wrapper is the stable entrypoint across the rename).
- **aarch64 cross-build lane updated for 6.x** — `cc5_aarch64` → `cycc_aarch64` (binary rename), and the known-upstream-blocker grep generalized from `SYS_EPOLL_WAIT` to `SYS_(FORK|EPOLL_WAIT)`. The async-epoll gap was fixed upstream by 6.1.24, so the next aarch64-absent syscall — `SYS_FORK` (aarch64 Linux is clone-only, no `fork(2)`) — is now the surfaced blocker. The lane stays best-effort warn-and-continue; the x86_64 build remains authoritative.

### Changed (docs, folded from Unreleased)

- **`docs/development/roadmap.md`** — refreshed two stale upstream version references after the 2026-05-11 first-party-set bump: (1) "Blocked on Upstream Ports" line for MCP tool hosting bumped `2.7.1 (as of 2026-05-10)` → `2.7.2 (as of 2026-05-11)` and adds a note that the `dist/bote-core.cyr` opt-in transport-free profile landed in bote 2.7.2 (t-ron 2.1.3 is the trigger consumer); (2) `README.md` footprint refresh todo bumped `cyrius 5.10.34` → `cyrius 5.10.44`.

### Verified

- **`TLS_EARLY_DATA_ACCEPTED` rationale still holds** — sandhi 1.4.10's bundle still references it (3 sites), so the transitive `tls`/`mmap`/`dynlib`/`fdlopen` stdlib deps (present since 1.2.0 for compile-time symbol resolution) stay required.
- **Daimon's sandhi API surface intact in 1.4.10** — `sandhi_server_run`, `sandhi_server_run_opts`, `sandhi_server_options_idle_ms`, `sandhi_server_recv_request`, `sandhi_rpc_mcp_call` all present.
- `cyrius lint src/main.cyr`: 0 warnings. `cyrius test`: **213 / 213** assertions pass (no test additions — a toolchain/dep bump touches no daimon source).
- `cyrius build` (DCE): **1,466,136 bytes** (~1.43 MB) statically-linked, stripped ELF. **Up from ~624 KB at 1.2.2** — this is a 6.x codegen change, not a daimon regression: 6.1.24's DCE NOPs the 1,797 unreachable fns (511,548 bytes) in place but keeps them in the section layout, where the 5.x toolchain stripped them. Binary boots clean: `daimon v1.2.4 listening on port 8090 (sync)`.

### Known issues

- **`serve_async` collapse — upstream resolution path now exists (1.4.9+), still a deferred follow-up.** Bundled sandhi 1.4.9 introduced `sandhi_server_run_async`, an epoll-cooperative accept loop that **does honor `sandhi_server_options_max_conns`** (the sync `sandhi_server_run` / `sandhi_server_run_opts` stay single-flight by design). This unblocks the long-deferred "collapse `serve_async` into a sandhi-driven accept loop" item — but the migration is a behavioural change (daimon's hand-rolled async epoll loop → `sandhi_server_run_async`) that earns its own work-loop cycle with tests + benchmarks, out of scope for this toolchain bump. Roadmapped.

## [1.2.3] - 2026-05-11

**Cyrius toolchain pin bump.** Moves the language pin from 5.10.34 → 5.10.44 in `cyrius.cyml` (and the mirrored line in `CLAUDE.md`). No daimon source changes; bundled sandhi version unchanged.

### Changed

- **`cyrius.cyml`** — `cyrius = "5.10.44"` (was `"5.10.34"`).
- **`CLAUDE.md`** — Project-identity line synced to `Cyrius: 5.10.44`.

## [1.2.2] - 2026-05-10

**Slowloris bound, on both sync and async.** Lowers the per-connection idle timeout from sandhi's 30 000 ms default to **5 000 ms** on the sync path (via `sandhi_server_run_opts` + `sandhi_server_options_idle_ms`), and **closes a pre-existing async-path slowloris gap** by applying `SO_RCVTIMEO` to async-accepted cfds (async had no per-connection timeout since 1.1.0). Second of the two 1.1.5 sandhi follow-ups; the third (`serve_async` collapse into `sandhi_server_run_opts`) stays deferred — upstream sandhi's `max_conns` is still accepted-but-not-honored, see Known issues.

### Added

- **`SERVE_IDLE_MS = 5000`** — centralized idle-timeout constant in `src/main.cyr`. Used by both `serve` (sync, via sandhi opts) and `serve_async` (async, via direct `SO_RCVTIMEO` syscall). One source of truth; keeps both paths in lock-step.
- **`set_recv_timeout_ms(fd, ms)`** — daimon-side helper that applies `SO_RCVTIMEO` via `syscall(SYS_SETSOCKOPT, fd, SOL_SOCKET=1, SO_RCVTIMEO=20, &tv, 16)`. `tv` is a 16-byte `struct timeval` `{tv_sec, tv_usec}`. Mirrors what `sandhi_server_run_opts` does internally for the sync path. Daimon-side rather than calling the underscore-prefixed `_sandhi_conn_set_timeout_ms` because that's a private sandhi internal.

### Changed

- **`serve` (sync)** — replaces `sandhi_server_run(addr, port, &handle_request, 0)` with `sandhi_server_run_opts(addr, port, &handle_request, 0, opts)` where `opts = sandhi_server_options_new()` + `sandhi_server_options_idle_ms(opts, SERVE_IDLE_MS)`. sandhi's `sandhi_server_run_opts` accept loop applies `SO_RCVTIMEO = SERVE_IDLE_MS` per accepted connection (lib/sandhi.cyr:11629-11631) — same enforcement mechanism the previous default went through, just with a tighter bound.
- **`serve_async`** — calls `set_recv_timeout_ms(cfd, SERVE_IDLE_MS)` immediately after a successful `syscall(SYS_ACCEPT, sfd, 0, 0)`, before `async_spawn`. Async-handler structure unchanged.

### Security

- **VULN-async-slowloris (newly classified) — closed at 1.2.2.** Pre-1.2.2, daimon's async path had **no** per-connection timeout: `async_await_readable(cfd)` in `async_handle_client` would block indefinitely on a slow sender, and `sandhi_server_recv_request` ran without an `SO_RCVTIMEO` set on the fd. The 1.1.4 sandhi-migration audit noted the sync-path bound ("the worst case is now a 30 s `SO_RCVTIMEO` per malicious connection") but did not surface the async-path asymmetry. 1.2.2 closes this — async accepted fds now carry the same 5 000 ms `SO_RCVTIMEO` the sync path does.
- **VULN-001 / VULN-008 trade-off (carried forward from 1.1.4 audit) — improved.** The 1.1.4 ship documented the worst case as a 30 000 ms hold per malicious connection (sandhi's default `SO_RCVTIMEO`). 1.2.2 lowers that to 5 000 ms uniformly. Sandhi's `HSV_REQ_BUF_SIZE = 65 536` memory cap remains the orthogonal bound. No regression in legitimate-client behaviour expected — daimon's request handler is in-memory (no network egress in the happy path), so legitimate P99 sits well under 1 s.

### Verified

- `cyrius check --with-deps`: ok.
- `cyrius build` (DCE): **624 KB** statically-linked ELF (was 623 KB at 1.2.1; +352 bytes from the helper + opts wiring).
- `cyrius test`: **213 / 213** assertions pass (no test additions — both wirings exercise sandhi/syscall paths that aren't reachable from unit tests; integration verification is via running the binary against curl with slow-sender simulation in 1.2.x doc cleanup).
- `cyrius lint`: 0 warnings across src/ + tests/.
- `cyrius fmt`: stable.
- aarch64 cross-build: still blocked on the upstream `SYS_EPOLL_WAIT` gap (tracked upstream at [cyrius/docs/development/issues/2026-05-10-daimon-async-aarch64-sys-epoll-wait.md](https://github.com/MacCracken/cyrius/blob/main/docs/development/issues/2026-05-10-daimon-async-aarch64-sys-epoll-wait.md), severity **P2**); CI warn-on-detect path triggers cleanly.

### Known issues

- **`serve_async` collapse into `sandhi_server_run_opts` — still deferred upstream.** Bundled sandhi 1.3.3 (at cyrius 5.10.34) accepts `sandhi_server_options_max_conns(opts, n)` but does not honor it — the accept loop in `sandhi_server_run_opts` remains single-flight regardless of the configured value. Full write-up + auto-resolve mechanism tracked upstream at [sandhi/docs/issues/2026-05-10-daimon-server-max-conns.md](https://github.com/MacCracken/sandhi/blob/main/docs/issues/2026-05-10-daimon-server-max-conns.md) (severity **Low**). Re-checked at every cyrius pin bump; collapses to a small follow-up patch when upstream wires the enforcement (worker pool or epoll-cooperative).

## [1.2.1] - 2026-05-10

**External MCP forwarding lights up.** Replaces the `api_mcp_call` `"tool dispatch not available in sync mode"` stub at `src/main.cyr:3393` with a real `sandhi_rpc_mcp_call` dispatch path. Carryover from the 1.1.5 roadmap, sequenced as the first behavioural change of the 1.2.x arc.

### Added

- **`mcp_find_external_url(reg, name_cstr)`** — sibling lookup to `mcp_find_tool`. Returns the callback URL registered for an external tool, or `0` for builtin / not-found. Lets the dispatch site decide builtin vs external routing without re-parsing the wrapper.
- **HTTP 502 ("Bad Gateway")** added to `_http_reason` — emitted by `api_mcp_call` on upstream transport failure.

### Changed

- **`api_mcp_register`** — now requires a `callback_url` field and validates it via `validate_callback_url` (SSRF guard: http:// or https:// only). Missing/empty/non-http(s) URLs return 400 with a specific message. Pre-1.2.1 silently registered tools with empty URLs (which would then be impossible to dispatch); rejecting at the boundary surfaces the error at registration time.
- **`api_mcp_call`** — full implementation, replaces the sync-mode stub:
    - Tool not found → 400 (unchanged).
    - Tool found but builtin (no callback URL) → **501 Not Implemented** with `"builtin tool dispatch not implemented"`. Distinct from "not found" — the route exists but daimon has no in-process dispatcher for builtin tools today.
    - Tool found + external → forward to `sandhi_rpc_mcp_call(url, "tools/call", body)`. The inbound `/v1/mcp/call` body shape (`{name, arguments}`) is already the MCP `tools/call` params shape, so the body is passed through verbatim as JSON-RPC params. Sandhi wraps with `{"jsonrpc":"2.0","id":N,"method":"tools/call","params":…}`.
    - Transport failure (connect / TLS / timeout / non-2xx HTTP) → **502 Bad Gateway** with the sandhi error message embedded as JSON-escaped `upstream`.
    - JSON-RPC error envelope (`error.code != 0`) → **200 OK** with the MCP `{"content":[{"type":"text/plain","text":"…"}],"isError":true,"code":N}` shape, so MCP clients see a normal MCP error rather than a transport error.
    - Success → **200 OK** with the upstream `result` value passed through. Empty result (neither error nor result envelope) returns `{"content":[],"isError":false}`.

### Security

- **VULN-mcp-register-url (new) — closed.** `api_mcp_register` previously accepted any string (or no string at all) as `callback_url`. With `sandhi_rpc_mcp_call` now wired, an attacker who could register a tool could have caused daimon to fetch arbitrary URL schemes (`file://`, `gopher://`, internal-network HTTP — classic SSRF surface). The `validate_callback_url` allow-list (http:// + https:// only) is now enforced at the boundary. The validator was always present in `src/main.cyr:1323`; 1.2.1 wires it in.
- **No new HTTP attack surface from the dispatch path** — daimon never echoes the inbound body to the upstream; it parses the JSON for routing and hands the original cstr to sandhi as params, which sandhi wraps in a JSON-RPC envelope. JSON injection on the upstream side requires already-tampered tool registration, which now goes through the URL validator.

### Tests

- **+13 assertions** (200 → **213**). New coverage in `tests/daimon.tcyr` mcp_registry group:
    - External tool registration + name lookup + URL roundtrip.
    - `mcp_find_external_url` returns 0 for builtin and missing tools.
    - `validate_callback_url` boundary cases: null, empty, `file://`, `ftp://`, `javascript:` rejected; `http://` + `https://` accepted.

### Verified

- `cyrius check --with-deps`: ok.
- `cyrius build` (DCE): **623 KB** statically-linked ELF (1.2.0 was 622 KB; +1 360 bytes from the new dispatch path + 502 reason phrase).
- `cyrius test`: **213 / 213** assertions pass.
- `cyrius bench`: 16 microbenchmarks within noise of 1.2.0 (no benchmark touches the HTTP / MCP path).
- `cyrius lint`: 0 warnings across src/ + tests/.
- `cyrius fmt`: stable.

### Deferred (still in v1.2.x)

- **End-to-end roundtrip test** against a fake MCP server — requires a localhost listener fixture that's out of scope for tcyr unit tests. Will land alongside the v1.2.2 sandhi tuning work or as a v1.2.x rolling addition once the fixture pattern is settled.
- **Builtin tool dispatcher** — `api_mcp_call` returns 501 for builtin tools today. No in-tree consumer registers builtins through the HTTP path; if one shows up, builtin dispatch lands as its own slot.

## [1.2.0] - 2026-05-10

**Toolchain modernization + CI/release rewrite.** Bumps Cyrius 5.7.12 → 5.10.34 and sakshi 2.0.0 → 2.2.3, gitignores `/lib/`, and rebuilds CI/release on the libro/bote/agnosys 5.10.x shape. No public-API changes; same 24 endpoints, same wire shape. Internal tightening from 15 patch slots of Cyrius improvements between 5.7.12 and 5.10.34.

### Changed

- **Cyrius pin**: `5.7.12` → `5.10.34`. Covers 15 patch slots of upstream improvements (struct-by-value ABI completion, `lib/tls.cyr` early-data accessors, sandhi 1.3.3 fold-in, hashmap key-type variants, `cyrius distlib` profile bundles, `#derive(accessors)` + `#derive(Serialize)` on structs). Daimon's source compiles unchanged under the new pin — the 4 long-line lint warnings + 1 false-positive `unclosed braces` warning from 5.7.12 are all gone (no source change required).
- **Sakshi pin**: `2.0.0` → `2.2.3`. Picks up arch-portable syscalls (x86_64 + aarch64 dispatched at compile time via `_SK_SYS_*`), `sakshi_clock_recalibrate()` for long-running processes, and the 5.8.65 stdlib fold-in patch. No daimon source change — the `msg_len`-required call surface from 2.0.0 is unchanged.
- **`cyrius.cyml` stdlib deps**: added `tls`, `mmap`, `dynlib`, `fdlopen`. Required at compile time because sandhi 1.3.3's bundle unconditionally references `TLS_EARLY_DATA_ACCEPTED` for its TLS 1.3 0-RTT client-write path (`sandhi_rpc_*`). Daimon doesn't use sandhi's HTTP client today — server only — so the runtime cost is zero (DCE drops the unused paths); the deps just have to be on disk for the bundle to compile.
- **`/lib/` is now gitignored**. Repopulated by `cyrius deps` from the version-pinned stdlib snapshot + the `[deps.sakshi]` git pin. Matches the libro / bote / agnosys / patra / yukti convention. Removes 35 vendored stdlib files from the repo (binary `git diff` size shrinks substantially).
- **`src/main.cyr`** — formatter-applied: 9 continuation-line indentation fixes (4 → 8 spaces) on lines 1034-1038, 2825-2827, 3057. Cosmetic; no behavioural change. `cyrius fmt` is stable on 5.10.34 (the 5.7.12 truncation-at-line-4168 bug is fixed upstream).
- **`tests/daimon.tcyr`** — 3 long-line lint warnings cleared: dedup `else` branch split into `elif`; rag-pipeline ingest string extracted to a local; merge dup-result comment moved above the `vec_push` instead of trailing it.

### CI / Release

CI and release workflows rewritten on the **libro / bote / agnosys 5.10.x shape**:

- **Toolchain installer** — versioned layout (`~/.cyrius/versions/<V>/{bin,lib}/` + symlinks + `~/.cyrius/current`). Required by cc5 5.10.9+ which resolves arch-peer includes (`syscalls_x86_64_linux.cyr`, etc.) through this path. Pulls both the release tarball (binaries + first-party deps cache) **and** the GitHub source archive at the version tag (for the `lib/` stdlib snapshot — 5.10.x release tarballs ship `bin/` + `deps/` only).
- **`cc5_aarch64` top-level pickup** — moved out of `bin/` to the tarball top level at Cyrius 5.7.48; explicit copy step picks it up so the aarch64 cross-build keeps working.
- **Workflow env** — `CYRIUS_NO_WARN_SHADOW_LIB=1` silences the post-5.10.x `./lib/ shadows version-pinned ...` informational note across all steps; `CYRIUS_DCE=1` set at workflow level (was per-step).
- **`cc5 --version` verify** — added between install and dep-resolve.
- **`cyrius fmt` re-enabled** — `diff -q <(cyrius fmt $f) $f` per file (5.9.x+ `--check` is a no-op). Covers src/ + tests/ + bench/ + fuzz/. Daimon is clean on first run; gate fires on drift.
- **Lint flipped fail-on-warn** — `continue-on-error: true` removed. Daimon is clean under 5.10.34 (was 6 standing warnings on 5.7.12, all resolved upstream or by the cosmetic edits above).
- **Docs job** — adds `docs/doc-health.md` to the required-files list.
- **Release workflow** — mirrors agnosys release.yml: split into `ci` → `build` → `release` jobs; ships `daimon-<tag>-src.tar.gz` + `daimon-<tag>-x86_64-linux` + `daimon-<tag>-aarch64-linux` (when `cc5_aarch64` is present **and** the cross-build clears the upstream stdlib aarch64 gap — see Known issues below) + `cyrius.lock` + `SHA256SUMS`; pre-release detection on both `0.x` and `v0.x` tag styles.
- **aarch64 cross-build is tolerant of upstream stdlib gaps** — known-blocker symbols (currently `SYS_EPOLL_WAIT`) downgrade to a `::warning::` and exit 0. Any other failure still fails the step. Same posture as sakshi 2.2.2's aarch64 lane. Tracked upstream at [cyrius/docs/development/issues/2026-05-10-daimon-async-aarch64-sys-epoll-wait.md](https://github.com/MacCracken/cyrius/blob/main/docs/development/issues/2026-05-10-daimon-async-aarch64-sys-epoll-wait.md) (severity **P2**).

### Known issues

- **aarch64 cross-build blocked on upstream stdlib gap.** `lib/async.cyr` references `SYS_EPOLL_WAIT` unconditionally, but `lib/syscalls_aarch64_linux.cyr` only defines `SYS_EPOLL_PWAIT` (aarch64 has no plain `epoll_wait` syscall). Reproduces on both cyrius 5.10.34 and 5.10.47. Daimon's source is portable — the gap is in the cyrius stdlib. CI / release downgrade this specific error to a warning so the x86_64 ship is unblocked; aarch64 binaries return automatically when upstream patches `lib/async.cyr` or adds an arch-dispatch shim. Full write-up + workaround mechanism tracked upstream at [cyrius/docs/development/issues/2026-05-10-daimon-async-aarch64-sys-epoll-wait.md](https://github.com/MacCracken/cyrius/blob/main/docs/development/issues/2026-05-10-daimon-async-aarch64-sys-epoll-wait.md) (severity **P2**).

### Added

- **`docs/doc-health.md`** — living ledger of doc currency (fresh / stale / read-through / evergreen / archive / open-question buckets per tier). Pattern lifted from agnosys / cyrius. Refresh discipline documented at the foot.

### Verified

- `cyrius check --with-deps src/main.cyr`: ok (one expected `shadow lib/` note silenced by `CYRIUS_NO_WARN_SHADOW_LIB=1`).
- `cyrius build src/main.cyr build/daimon` (DCE on): **622 KB** statically-linked ELF. Size delta vs 1.1.4 (452 KB) is the tls/mmap/dynlib/fdlopen modules dragged in by sandhi 1.3.3's unconditional 0-RTT constant refs — DCE drops most of the body, the headers + symbol tables account for the +170 KB.
- `cyrius test tests/daimon.tcyr`: **200 / 200** assertions pass across 26 test groups. No test changes required for the toolchain bump.
- `cyrius lint`: 0 warnings across `src/`, `tests/`, `bench/`. Was 6 warnings on 5.7.12.
- `cyrius fmt`: stable across `src/`, `tests/`, `bench/` (`diff` returns no drift).

### Roadmap

- 1.1.5 sandhi follow-ups rescoped to 1.2.1 / 1.2.2 — see `docs/development/roadmap.md`.
- "Future (v1.2.0+)" items (jnana / gRPC / WebSocket / distributed tracing / agent migration) renamed to "Future (v1.3.0+)".

## [1.1.4] - 2026-04-27

### Changed

- **HTTP server migrated to `lib/sandhi.cyr`** (Cyrius 5.7.12 stdlib). The pre-1.1.4 hand-rolled HTTP layer in `src/main.cyr` (≈580 LOC of `http_*` parse + send fns + the body-recv loop in `handle_request`) is replaced. Endpoint handlers (`api_*`) are unchanged — daimon-named shims (`http_send_response`, `http_parse_method`, `http_parse_path`, `http_parse_content_length`, `http_has_transfer_encoding`, `http_parse_query_param`, `http_parse_body`) preserve the call surface and delegate to `sandhi_server_*`.
- **Sync server (`serve`)** now delegates to `sandhi_server_run(INADDR_ANY(), port, &handle_request, 0)` — sandhi owns bind / listen / accept / recv / smuggling rejection (CL+TE conflict per RFC 7230 §3.3.3, Host.Host / CL.CL / TE.TE duplicates per §3.3.2 + §5.4) and closes the connection after the handler returns.
- **Async server (`serve_async`)** keeps its epoll-cooperative accept loop but uses `sandhi_server_recv_request`, `sandhi_server_request_has_cl_te_conflict`, and `sandhi_server_request_has_dup_smuggling_header` inline before dispatching to the same shared `handle_request`. Fresh per-call buffer (sandhi's process-global `_hsv_req_buf` is safe under the sync single-threaded loop but the async path explicitly allocates per call to keep the no-interleave invariant explicit).
- **`handle_request` is now sandhi-shape**: `(ctx, cfd, buf, blen)`. Sync caller is `sandhi_server_run`; async caller is `async_handle_client`. Same code runs under both modes.
- **CLI banner fixed** (pre-existing bug surfaced by the migration's smoke test): six `sakshi_info` / `sakshi_warn` / `sakshi_error` call sites in `src/main.cyr` were missing the required `msg_len` argument since the sakshi 2.0.0 stdlib bump. The startup banner emitted random buffer contents under sakshi as a result. Fixed by passing explicit byte lengths; the banner now reads `daimon vX.Y.Z listening on port N (mode)` cleanly.
- **`lib/http.cyr` dep dropped** from `cyrius.cyml` `[deps] stdlib`. Daimon never used the HTTP client; sandhi covers any future need.
- **CLAUDE.md** sandhi note updated from "recommended for new HTTP server work" to "in use".

### Security

Re-audited all 10 VULN findings from `docs/audit/2026-04-13-security-audit.md` against the new code path. Full report at `docs/audit/2026-04-27-sandhi-migration.md`.

- **VULN-001 (request smuggling): strengthened.** Two layers cover this end-to-end: sandhi's accept-loop rejection (CL+TE conflict, duplicate Host / CL / TE per RFC 7230) before the handler, plus daimon's continued `Transfer-Encoding` rejection inside the handler. Sandhi's `sandhi_server_content_length` is RFC 7230 §3.3.2 strict (rejects any non-digit in the value), closing the loose-digit CL.CL sub-vector that the old `http_parse_content_length` accepted (`"10, 20"` parsed as 10).
- **VULN-008 (oversized request DoS): bounded with a different latency profile.** Sandhi caps the buffer at `HSV_REQ_BUF_SIZE = 65 536` regardless of declared `Content-Length` — memory bound is preserved. The pre-1.1.4 fast-413 (parse CL on first recv, reject before reading body) is no longer reachable; the worst case is now a 30 s `SO_RCVTIMEO` per malicious connection. Net trade-off is favourable: the old path had **no** SO_RCVTIMEO, so a slowloris attacker could tie up a worker indefinitely under 1.1.3.
- **VULN-009 (per-IP rate limiting): unchanged.** `rate_check(cfd)` still runs at the top of `handle_request`, before any sandhi-side parsing.
- **VULN-002, VULN-004, VULN-005, VULN-006, VULN-010: unchanged** — none touch the HTTP path.

### Observed

- Binary size **263 KB → 452 KB** (DCE on). The reachable subset of sandhi (server fns, request parsing, header checks, smuggling rejection) is what shipped; HTTP/2, SSE, TLS, and JSON-RPC modules ride along but don't bloat (no dead-fn warnings against them in `cyrius build` output).
- 200 / 200 unit tests pass. End-to-end smoke (`/v1/health`, `/v1/agents` GET + POST, `/v1/missing`, `/v1/edge/nodes?status=online`, `/v1/metrics`) passes against both `serve` and `serve --async`. Smuggling tests via raw socket: dup-Host → 400, CL.CL with full body → 400, TE-only → 501.
- Benchmarks (16 internal microbenchmarks) within noise of 1.1.3 — none of them exercise the HTTP server, so the migration shouldn't move them and didn't.

### Deferred (tracked in `docs/development/roadmap.md` § v1.1.5)

- **External MCP forwarding** via `sandhi_rpc_mcp_call` — replaces the `"tool dispatch not available in sync mode"` stub. Needs `McpToolDescription.endpoint_url`.
- **Lower sandhi `idle_ms`** below the 30 s default once a 1.1.4 production soak surfaces a baseline P99.
- **`serve_async` collapse to `sandhi_server_run_opts`** once a Cyrius stdlib patch wires up `sandhi_server_options_max_conns` enforcement. The hook is already public — sandhi 1.0.0 (folded into Cyrius 5.7.0 stdlib, sandhi repo now in maintenance mode) deliberately landed HTTP/2 + client connection pool at 0.8.0 in favour of nailing single-server hardening first; the 0.9.x P0/P1 sweep validated that call. Wire-up is straightforward when scheduled.

## [1.1.3] - 2026-04-27

### Added

- **`[release]` table** in `cyrius.cyml` — declares `bins = ["daimon"]` + `cross_bins = ["daimon-aarch64"]` as the canonical distribution list. `release.yml` continues to drive GitHub releases directly, but future tooling (`cyrius package`, ark) reads from this single source instead of duplicating the binary list.

### Changed

- **Lint warnings reduced 6 → 2** in `src/main.cyr`. Fixed long lines:
    - `rag_config_default` prompt template extracted to a `prompt_tmpl` local (was a 119-char `str_from(...)` inline at L1075).
    - `agent_ipc_accept_one` big-endian u32 length parse wrapped across 4 lines (was a single 119-char chained `load8 * 16777216 + ...` at L2823).
    - `api_mcp_call` inline JSON literal split into 3 `str_builder_add_cstr` calls (was a single 122-char literal at L3393).
    - `ip_to_cstr` dotted-decimal print block reformatted with one statement per line (the `if (val >= 100) {...}` and `elif (val >= 10) {...}` were single 120/123-char lines at L3918-3919).
- Remaining 2 warnings are confirmed cyrius 5.7.12 linter false positives — see "Known issues" below. CI lint step stays `continue-on-error: true` until upstream fixes land.

### Known issues

- **`cyrius lint` false positive: `unclosed braces at end of file`**. The linter doesn't track string-literal state, so daimon's str-builder JSON pattern (`"{\"id\":\""` openings paired with `"}"` closings across separate calls) registers as 30 `{` vs 37 `}` overall and triggers the EOF brace warning. File parses cleanly (`cyrius check --with-deps` ok; 200/200 tests pass).
- **`cyrius lint` false positive: `trailing whitespace` at line 4177**. Comment line `# Parse remaining args: port number or --async` has zero trailing whitespace under `cat -A`, `git diff --check`, and `owl -A`. Persists after editing the comment text. Most likely a linter line-counter bug after multi-line replacements earlier in the file. Reproduces on cyrius 5.7.12.
- **`cyrius fmt` truncates `src/main.cyr`** mid-string at line 4168 on cyrius 5.7.12. Discovered when piping `cyrius fmt | cyim --write src/main.cyr` produced a 4134-line truncated file (was 4210). Hence `cyrius fmt --check` is not gated in CI; reverted via `git checkout` and unaffected since.

### Deferred (Tier 2 — separate release)

- `lib/sandhi.cyr` adoption to replace daimon's hand-rolled HTTP server (`http_parse_method`, `http_send_response`, etc., L2979-3556). Sandhi brings HTTP/2, SSE, JSON-RPC + MCP-over-HTTP (`sandhi_rpc_mcp_call`) — would also unstub daimon's external MCP forwarding in sync mode (currently returns the "tool dispatch not available in sync mode" error reformatted in this patch).
- `lib/atomic.cyr` for circuit-breaker counters in `cb_*` (L477-548): reviewed and explicitly skipped — both sync and async (epoll-cooperative) HTTP modes are single-threaded, so there is no concurrent reader/writer to atomicize. Adding atomics would solve a non-problem.
- `lib/sankoch.cyr` for memory-store compaction: deferred to its own release with a benchmark cycle.

## [1.1.2] - 2026-04-27

### Changed

- **Cyrius toolchain bump**: `4.5.0` → `5.7.12`. Build remains clean (`cyrius check --with-deps`), test suite holds (200 passed / 0 failed), binary builds (`build/daimon`, ~263 KB statically linked).
- **Manifest migration**: `cyrius.toml` → `cyrius.cyml` (5.0.0 breaking; `cyrius update` semantics). `version` now resolves from the `VERSION` file via `${file:VERSION}`. `output` moved under `build/` to match the modern layout used by vidya 2.3.0.
- **`sakshi` is no longer stdlib**: dropped from `[deps] stdlib`, added as `[deps.sakshi]` git pin (`tag = "2.0.0"`). After `cyrius deps`, `lib/sakshi.cyr` is a symlink into `~/.cyrius/deps/sakshi/2.0.0/dist/sakshi.cyr`.
- **`math` added to stdlib deps**: `f64_sqrt` (used by `vector_normalize` and `cosine_similarity`) needed `lib/math.cyr` registered explicitly so `cyrius vet` resolves it; build was implicitly pulling it in via stdlib auto-prepend, vet now reports `2 deps, 0 untrusted, 0 missing`.
- `cyrius.lock` now committed (5.7.8 made lockfile-on-by-default).
- CLAUDE.md: updated Cyrius pin reference (4.2.0 → 5.7.12), added note that `lib/sandhi.cyr` is the recommended HTTP path for new server work, documented `hashmap` key-type variants and external sakshi dep.

### CI / Release

- **CI overhauled** (`.github/workflows/ci.yml`) modeled on the modern agnostik 5.7.x shape: toolchain version pulled from `cyrius.cyml` (was `.cyrius-toolchain`); added `cyrius deps --verify`, `cyrius vet`, DCE build (`CYRIUS_DCE=1`), ELF magic check, best-effort aarch64 cross-build, per-test loop with discrete failure visibility, `cyrius bench` step, security-scan job (no `sys_system`, no writes to `/etc|/bin|/sbin`, no ≥64 KB stack buffers — comment-aware), and a docs job that checks 12 required files + version-in-CHANGELOG consistency.
- **`cyrius lint` runs as advisory** (`continue-on-error: true`) — daimon has 6 standing warnings (4 long lines + 1 false-positive brace from JSON-in-string-literal at line 3393). Tier-3 cleanup will eliminate them and flip lint to fail-on-warn.
- **`cyrius fmt --check` not gated**: cyrius 5.7.12 fmt has a truncation bug on daimon's `src/main.cyr` (cuts mid-string at line 4168). Skipping the gate until the upstream fix lands.
- **Release workflow rewritten** (`.github/workflows/release.yml`) to mirror agnostik: accepts both `v1.2.3` and `1.2.3` tag styles, semver-shape verification, source tarball + cross-arch binaries + `SHA256SUMS` archive, per-version changelog extraction via awk, pre-release detection for `0.x` tags.
- **`scripts/version-bump.sh`** simplified — only writes `VERSION` now, since `cyrius.cyml` resolves `[package].version` from it via `${file:VERSION}`.
- **README.md / CONTRIBUTING.md** updated for `cyrius.cyml` + new pin.

## [1.1.1] - 2026-04-13

### Changed

- Roadmap: unblocked nein-core firewall work. [nein](https://github.com/MacCracken/nein) v0.1.0 Cyrius port shipped 13 modules (rule/table/chain/set/nat/bridge/engine/mesh/geoip/policy/builder/firewall/validate) — daimon can now depend on nein directly. Nein's own `mcp` module stays gated on bote.

## [1.1.0] - 2026-04-13

### Added

- **Async HTTP server** — `serve --async` flag enables epoll-based cooperative concurrency via `lib/async.cyr`. Handles multiple connections per accept cycle with batched async_run. Both sync and async modes share the same request handler and security controls.
- Documentation: architecture overview, API guide with all 24 endpoints, quickstart guide, 3 ADRs (port rationale, HTTP mode, security process).
- Vendored `lib/async.cyr` (epoll cooperative runtime), `lib/http.cyr` (HTTP client), `lib/thread.cyr`, `lib/callback.cyr` via updated `cyrius.toml` deps.

### Changed

- Removed `rust-old/` directory (16 GB, 9,724 LOC Rust source + build cache). Rust history available in git pre-v0.7.0 tags.
- Refactored serve loop: request handling extracted to `handle_request(cfd)`, server setup to `server_bind(port)` — shared by both sync and async modes.
- SECURITY.md updated for v1.x supported versions, Cyrius-specific scope.
- CLI: `serve [port] [--async]` — async mode optional, sync remains default.

## [0.7.0] - 2026-04-13

Complete rewrite from Rust to Cyrius. 9,724 LOC Rust → 4,141 LOC Cyrius. Binary: 181 KB (was 4.0 MB). Zero external dependencies.

### Added

- **15 modules ported** with full API parity: error, config, agent, supervisor, memory, vector_store, rag, mcp, screen, scheduler, federation, edge, ipc, api, logging.
- **24 HTTP API endpoints** — synchronous TCP server on port 8090:
  - `/v1/health` — service health
  - `/v1/agents` (GET/POST), `/v1/agents/{id}` (GET) — agent lifecycle
  - `/v1/mcp/tools` (GET/POST), `/v1/mcp/tools/{name}` (DELETE), `/v1/mcp/call` (POST) — MCP tool dispatch
  - `/v1/rag/ingest` (POST), `/v1/rag/query` (POST) — RAG pipeline
  - `/v1/edge/nodes` (GET/POST), `/v1/edge/nodes/{id}` (GET), `…/heartbeat` (POST), `…/decommission` (POST), `/v1/edge/stats` — edge fleet
  - `/v1/scheduler/tasks` (GET/POST), `…/{id}` (GET), `…/{id}/cancel` (POST), `/v1/scheduler/nodes` (POST), `/v1/scheduler/schedule` (POST), `/v1/scheduler/stats` — task scheduling
  - `/v1/metrics` — aggregate metrics
- **Scheduler**: NodeCapacity with resource fitting + bin-packing, schedule_pending with assignment decisions, preempt_check, tasks_for_node, CronScheduler with interval-based entries + validation, stats aggregation.
- **Federation**: cluster management, heartbeat health tracking (online/suspect/dead), Raft-like election (start_election, receive_vote_request, receive_vote, become_coordinator, step_down), 4-factor weighted node scoring (resource/locality/load/affinity), agent placement, cluster stats.
- **Edge fleet**: register with validation (empty name, duplicate, fleet-full), heartbeat, health check (suspect/offline thresholds), decommission, list with status filter, stats.
- **FederatedVectorStore**: collection/replica management, cross-node search merge with dedup + re-ranking, remove_node, stats.
- **IPC**: Unix domain socket AgentIpc (bind/accept/send, length-prefixed wire protocol, ACK/NACK, connection limits), message bus (named routing + broadcast + direct send), RPC registry.
- **Memory store**: CRUD with atomic write (tmp+rename), list_keys, list_by_tag, clear, usage_bytes, key validation + sanitization.
- **RAG pipeline**: ingest_text (chunk + embed + index), query_text (embed + search + format context).
- **Vector store**: cosine similarity, brute-force search with ranking, normalize_vec.
- **Agent lifecycle**: start/stop/pause/resume with race-free pidfd signal delivery, /proc resource monitoring (VmRSS, CPU time, fd count, thread count), resource limits on spawned processes.
- **Supervisor**: circuit breaker (Closed→Open→HalfOpen), output capture ring buffer, resource quotas, health tracking.
- **MCP**: tool registry (builtin + external) with manifest, register, deregister, validate_callback_url.
- **Screen capture**: permission manager with rate limiting, recording sessions (active/paused/stopped).
- CLI: `serve [port]`, `version`, `help`.
- Test suite: 200 assertions / 26 test groups.
- Benchmark suite: 16 benchmarks with Rust comparison (BENCHMARKS.md).
- Fuzz harnesses: 5 (circuit_breaker, memory_keys, scheduler_fsm, vector_store, mcp_registry).
- Security audit: docs/audit/2026-04-13-security-audit.md — 10 findings, 9 fixed, 1 accepted risk.

### Security

- **VULN-001**: Content-Length validation, Transfer-Encoding rejection (501), 413 Payload Too Large. Prevents request smuggling.
- **VULN-002**: `json_escape_str()` on all user-controlled strings in JSON responses. Prevents JSON injection.
- **VULN-004**: `pidfd_open()`/`pidfd_send_signal()` with `kill()` fallback. Prevents PID reuse race.
- **VULN-005**: Agent memory directories 0700 (was 0755).
- **VULN-006**: `SO_PEERCRED` UID verification on Unix socket accept. Prevents unauthorized IPC.
- **VULN-008**: `MAX_REQUEST_SIZE=65536`, Content-Length body reads. Prevents oversized request DoS.
- **VULN-009**: Per-IP rate limiting — 120 req/min sliding window, 429 Too Many Requests.
- **VULN-010**: `agent_spawn_with_limits()` with `RLIMIT_AS` + `RLIMIT_CPU`. Prevents agent resource exhaustion.
- HTTP query parameter bounds checking. Prevents buffer over-read.
- Empty path segment handling (`/v1/agents/` → 404).

### Changed

- **Language**: Rust → Cyrius. Rust source removed in v1.0.1.
- **Toolchain**: Cyrius 4.2.0 (pinned in `.cyrius-toolchain`).
- **Build**: `cargo build` → `cyrius build src/main.cyr build/daimon`.
- **HTTP**: Async (tokio/axum) → synchronous (raw TCP sockets).
- **Dependencies**: 193 crate dependencies → 17 Cyrius stdlib modules + 0 external.
- **Binary**: 4.0 MB → 181 KB (96% smaller).

### Breaking

- Language changed from Rust to Cyrius. Consumers must use Cyrius 4.2.0+ to build.
- HTTP server is synchronous (single-threaded). No concurrent request handling.
- MCP tool call forwarding returns error stub — blocked on bote Cyrius port.
- Firewall MCP tools not available — blocked on nein Cyrius port.

## [0.6.0] - 2026-04-03

### Added

- `http-forward` feature gate — external MCP tool forwarding via reqwest is now opt-in.
- `Serialize`/`Deserialize` on 8 previously non-serializable types.
- Input validation: positive CPU/memory on scheduler node registration, cron bounds.
- 13 new tests (305 total), 4 new benchmarks (19 total).

### Fixed

- **Security**: External MCP tool-not-found → 400 (was leaking 404).
- **Security**: Firewall table filter exact match (was substring).
- **Safety**: `setrlimit` return values checked, scheduler `.get()` instead of index, RpcRouter mutex handling.

### Changed

- Binary size: 12 MB → 4.0 MB (−64%) default, 8.2 MB (−32%) with http-forward.
- Dependencies: 354 → 193 (−45%). Dropped anyhow, async-trait.
- `Supervisor::check_health` now generic.

## [0.5.0] - 2026-03-26

### Added

- Full axum HTTP API router with 20+ endpoints.
- Integration test suite (28 tests), benchmark suite (15 benchmarks).

### Fixed

- Restrictive CORS, timestamp correctness, cron time matching, socket permission logging.

## [0.1.0] - 2026-03-25

### Added

- Initial scaffold — all modules extracted from agnosticos monorepo.
