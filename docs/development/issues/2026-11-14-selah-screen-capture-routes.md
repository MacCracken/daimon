# selah needs the screen-capture routes: `POST /v1/screen/capture` and `GET /v1/screen/monitors` — open

**Status:** 🟡 **OPEN** — verified against daimon 2.5.6 on 2026-11-14. `src/router.cyr` has no `/v1/screen` route.
`src/screen.cyr` has the module (capture permissions, rate limits, recording sessions), but no route reaches it.
**2026-12-24 (daimon 2.6.0, cyrius 6.7.24):** still open, and nothing in either release changes it. It waits for two things: aethersafha
answering a capture request from another process (its 0.18.3 roadmap lists that as future work), because daimon has no pixels of
its own; and caller identity, now planned as daimon 2.7.x where this file says 2.6.x.
**Placement:** daimon's to place. The roadmap already holds a slot for it: 2.9.x *Modules without a route*,
"Routes for the federation and screen-capture modules" (`docs/development/roadmap.md:117`).
**Discovered:** 2026-11-14, planning the selah Rust → Cyrius port (`selah/docs/development/selah-port-plan.md`,
decision D2).
**Reporter:** selah (Rust 0.29.x → Cyrius 1.0.0 port).
**Severity:** Medium. selah's screen capture (`CaptureClient` and the MCP tool `selah_capture`) has no other path.
The rest of selah (annotation, redaction, PII detection, history, the other four MCP tools) does not need daimon.
**Affects:** daimon 2.5.6, and every Cyrius daimon so far.

## Summary

selah captures the screen through daimon. Rust selah calls `POST /v1/screen/capture` and `GET /v1/screen/monitors`.
The Cyrius daimon ported the screen module but not its routes, so both calls get a 404 today.

These two routes are the only daimon routes selah truly needs. To keep this filing honest about what is **not**
needed:

- **Agent registration needs nothing new.** selah moves from Rust's `POST /v1/agents/register` to daimon's
  `POST /v1/agents` (`{"name", "type": "Service"}`), and reads the integer `id` from the response.
- **No agent heartbeat route.** selah has no internal caller for its heartbeat, and daimon keeps no liveness record
  for API-registered agents. Sending a `"heartbeat"` message through `/v1/agents/{id}/messages` would only fill the
  agent's own queue. selah 1.0.0 drops `heartbeat` and will ask again if daimon gains agent liveness.
- **No window capture.** selah already refuses a window target itself (`InvalidRegion`), because the Rust contract had
  no window selector. `CAP_WINDOW` in `src/screen.cyr` can grow a route later; selah would follow it then.

## The contract selah uses

This is the Rust selah 0.29.x contract, which the Cyrius port keeps unless daimon designs the routes differently. The
routes are daimon's to design. selah adapts to whatever ships, and this shape is only a starting point.

`POST /v1/screen/capture`

```json
{
  "region":  {"x": 0, "y": 0, "width": 640, "height": 480},
  "monitor": "HDMI-A-1",
  "format":  "png",
  "agent_id": "selah"
}
```

- `region` is optional; when it is absent the whole screen is captured. selah sends whole pixels: it normalizes the
  rect, clips it to the non-negative quadrant, rounds the edges outward, and refuses anything under 1×1.
- `monitor` is optional and never sent together with `region`.
- `format` is the file extension: `"png"`, `"jpg"` or `"bmp"`. selah 1.0.0 drops WebP, so `"webp"` is no longer
  needed.
- `agent_id` was the constant `"selah"` in Rust. See the agent identity note below.

The response is `200`:

```json
{"image_data": "<base64>", "width": 1920, "height": 1080, "format": "png"}
```

`GET /v1/screen/monitors` answers `200` with:

```json
[{"id": "HDMI-A-1", "name": "…", "width": 1920, "height": 1080, "x": 0, "y": 0, "primary": true}]
```

selah handles errors like this: any non-2xx status is an API error that carries the body's text. A capture response
may be up to 256 MiB, and any other response up to 16 MiB.

## Notes for the design

- **Agent identity.** daimon's capture permissions are keyed by agent id (`cap_mgr_check`). Over HTTP a caller can't
  prove an id until 2.6.x ties callers to agents; this is the same reason `/messages` doesn't believe a body that
  names its source. The Cyrius selah will send the id it got from `POST /v1/agents`. How the permission check reads
  that id, and what it trusts, is daimon's decision.
- **Where the pixels come from.** The grab itself lives in the compositor, in
  `aethersafha/src/screen_capture.cyr`: `scap_capture_full_screen`, `scap_capture_region` and `scap_mgr_capture`.
  How daimon gets frames from it is part of designing the route.
- **Rate limits** already exist in `src/screen.cyr` (`cap_perm_new(agent_id, max_per_minute)`). A refusal as `429`
  with a JSON body is enough for selah, which reports it as an API error.

## Reproduction

```sh
daimon &   # 2.5.6, listening on 127.0.0.1:8090
curl -s -o /dev/null -w '%{http_code}\n' -X POST http://127.0.0.1:8090/v1/screen/capture \
  -H 'Content-Type: application/json' -d '{"format":"png","agent_id":"1"}'      # 404
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8090/v1/screen/monitors  # 404
```

## Consumer-side workaround

None. The selah port builds `CaptureClient` against this contract and tests it against a mock server. Until the
routes ship, a capture against a live daimon returns an API error (404), and the selah port plan marks capture as
waiting on this issue.
