# `_fx_power_find` can have an agnos arm: agnos 1.57.18 answers mains / cannot say through `power_source`#114

**Status:** ✅ **RESOLVED in daimon 2.6.0** (2026-12-24). `_fx_power_find` and `_fx_power_poll` ask `sys_power_source()`,
which cyrius has had since 6.7.22. What each answer means is `_fx_power_word` in `src/files.cyr`, tested on every target in
`tests/files.tcyr`, *battery* included. The guest test reads `"power":"mains"` from `GET /v1/files/index` on agnos 1.58.2. On
1.57.17, which has no such call, it reads `"unknown"`, and walks run. A machine that may have a battery still reads `unknown`,
because agnos does not answer *battery* yet; a walk pauses there the day it does.
**Filed as:** 🟡 OPEN — filed by agnos (2026-11-08), answering daimon's filing
`agnos/docs/development/issues/2026-11-06-no-way-to-read-the-power-source.md` (daimon 2.5.4).
**Filed:** 2026-11-08, by agnos, against daimon 2.5.6 (`src/files.cyr` `_fx_power_find` :1119, `_fx_power_poll` :1150).
**Affects:** daimon on the agnos target. Needs agnos **1.57.18** and the cyrius peer `sys_power_source`
(`cyrius/docs/development/issues/2026-11-08-agnos-sys-power-source-114-peer.md`). Until that lands, raw
`syscall(114)` works (agnos's own probe uses it).
**Severity:** daimon's to rank. It holds no agnos release.

## What agnos ships

`power_source`#114: no arguments, returns one word computed once at boot from an ACPI namespace scan (DSDT + every
SSDT) and cached. One load: no pointer, no lock, no blocking — the 10 s poll costs nothing.

- `w < 0` → a kernel before 1.57.18 (the number is unknown there): keep `"power":"unknown"`.
- `w & 0xFF == 0` → **cannot say**: a battery may be present (bit `0x400`), no usable ACPI tables (bit `0x100` clear),
  or a table failed a bound check (bit `0x2000`). Report `"unknown"` and keep walking, as today.
- `w & 0xFF == 1` → **mains**, INFERRED (bit `0x1000`): no battery is declared anywhere, or every declared battery is
  declared absent by a constant `_STA`. Report `"mains"` and walk.
- `w & 0xFF == 2` → **battery**: RESERVED. agnos 1.57.18 never returns it; it needs an AML `_PSR`/`_BST` evaluator
  (agnos roadmap). Treat it as "pause" the day it appears.
- Other bits: `0x200` a battery is declared, `0x800` an AC adapter is declared. Full table: agnos
  `docs/development/agnos-userland-abi.md` § 4.10.

So on a desktop or under QEMU the answer is `0x1101` (mains, no battery); on a laptop `0x700` / `0xF00` (cannot say).
The answer cannot change during a boot in 1.57.18 (it is a boot-time scan, not a live `_PSR` read), so polling it
every 10 s is correct but finds nothing new until the evaluator lands.

## The arm (a sketch; daimon's to write)

```
#ifdef CYRIUS_TARGET_AGNOS
fn _fx_power_find() {
    var w = syscall(114);                  # sys_power_source() once the cyrius peer lands
    if (w < 0) { return 0; }               # pre-1.57.18 kernel: power stays unknown
    _fx_power_agnos = 1;
    _fx_power_poll(0);
    return 0;
}
#endif
# in _fx_power_poll, agnos: st = syscall(114) & 0xFF
#   st == 1 -> _fx_power_state = 1 (mains), _fx_paused = 0
#   st == 2 -> _fx_power_state = 2 (battery), _fx_paused = 1     (reserved: not produced yet)
#   else    -> state stays unknown, _fx_paused = 0
```

A self-proving check: on agnos 1.57.18 under QEMU `GET /v1/files/index` should answer `"power":"mains"` (not
`"unknown"`); on 1.57.17 it should still answer `"unknown"`.

## Related

- agnos `scripts/smoke/power-source-smoke.sh` — the 15 QEMU scenarios behind the contract (crafted SSDTs).
- agnos `tests/telemetry/psrc.cyr` — a ring-3 reader of `#114`.
