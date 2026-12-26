# Security Policy

## Supported Versions

| Version | Supported |
|---------|-----------|
| 2.4.x   | Yes       |
| < 2.4   | No        |

## Reporting a Vulnerability

Please report security vulnerabilities through
[GitHub Security Advisories](https://github.com/MacCracken/daimon/security/advisories/new).

**Do not** open a public issue for security vulnerabilities.

Include:
- Description of the vulnerability
- Steps to reproduce
- Potential impact assessment

## Response Timeline

| Stage | Target |
|-------|--------|
| Acknowledgement | 48 hours |
| Initial assessment | 5 business days |
| Critical severity fix | 14 days |
| High severity fix | 30 days |
| Moderate/Low severity | Next scheduled release |

## Scope

This policy covers the daimon binary and its HTTP API. Security concerns include:

- **Authentication/authorization bypass**: Accessing agent operations without proper credentials
- **Agent isolation**: Escaping sandbox or accessing other agents' data
- **Input validation**: Malformed HTTP requests causing crashes or exploitation
- **IPC security**: an agent's channel (its fd 3, since 2.3.3) — frames that crash, stall or flood daimon's event loop, that are attributed to another agent, or that grow its memory
- **Browser reach**: requests a web page can make — DNS rebinding past the Host allowlist, cross-site writes past the Origin rules (2.3.4)
- **Agent containment** (2.4.2): a process an agent starts that outlives the agent's stop, or survives it exiting, where daimon reports the agent `"contained":true` (a cgroup of its own, ADR-008). Two cases are known and recorded. Where daimon reports `false`, a process that leaves the agent's process group is out of reach. And an agent runs as daimon's user, so one that writes its own processes into another cgroup that user may write takes them out: containment holds what detaches (`setsid`, a double fork, a daemon), not an agent acting against daimon.
- **Connection slots** (2.4.2): a way for one client to keep others from being served that the oldest-request-gives-way rule does not cover (a flood of new connections is known, and recorded)
- **On AGNOS** (2.4.0): daimon's agnos arms (spawn, signals, channels, its polled loop, and since 2.4.1 its detached calls). The kernel gaps that `docs/audit/2026-09-23-agnos-platform-audit.md` lists were closed by agnos 1.57.6 and 1.57.7, and the last of daimon's interims went in 2.6.0. Three known differences from Linux remain: a process whose own parent has exited is out of a stop's reach (daimon reports `"contained":false`), a program an agent waits for in the foreground runs on while the agent is paused (audited as `agent.pause.partial`), and a file read through a directory swapped for a link after the walk can lie outside an index root. A report that goes beyond them is in scope.
- **Denial of service**: Inputs that cause excessive computation or memory usage
- **Request smuggling**: Ambiguous HTTP parsing behind reverse proxies
- **Memory safety**: Buffer overflows, use-after-free, or information leaks via bump allocator

Security audit reports are published in `docs/audit/`.

## What the API exposes by design

The HTTP API has no caller authentication until roadmap 2.7.x. Two surfaces added in 2.5.4 hold state
that outlives a restart, under `serve --data-dir` (default `/var/lib/agnos`, created 0700):
- **`mcp/toolpins`**, the pinned digest of each tool definition. A pin is trust on first use: whoever
  registers a name first sets it. It is protected against corruption, not against daimon's own uid.
- **`mcp/consumers`** (2.5.5), a digest of each consumer's token, never the token. Treat a token as a
  password: daimon speaks plain HTTP, so one sent past loopback can be read. A consumer's accept also
  needs a t-ron policy to allow it (`serve --tron-policy`); with none, nobody may accept.
- **The file index**, off unless an operator passes `serve --index-root`. Any local process can then
  read the names, sizes and times of the files under that root, which are identical, and their tags,
  as the user daimon runs as. With `--index-content` it can also ask whether a file holds a word, even
  one it could not open. Do not name a root that crosses a trust boundary, such as `/home` on a
  shared machine with daimon running as root. See
  [the 2.5.4 audit](docs/audit/2026-11-06-tool-pins-and-file-index-audit.md).
- **A table of word vectors** (`serve --index-vectors`, 2.5.6) is a file daimon parses and trusts no further than its
  checks. It is not signed: whoever can replace it can change how files rank, and read nothing. Keep it where only
  the operator can write. No byte of a file leaves daimon because of it. See
  [the 2.5.6 audit](docs/audit/2026-11-08-word-vectors-and-serving-audit.md).
- **External MCP servers.** With no `serve --mcp-callback-host`, a caller can register any http or https address,
  loopback and private ones included, and daimon relays what it answers. List your servers where that matters.

## Disclosure

We follow coordinated disclosure. Reporters will be credited in the release
notes unless they prefer to remain anonymous.
