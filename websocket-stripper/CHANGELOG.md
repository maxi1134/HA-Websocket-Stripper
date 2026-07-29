# Changelog

## 0.2.3 — 2026-07-29

**An empty allowlist is no longer forwarded as "no filter".** Found the hard way on a live
instance: HA reads `set(msg["entity_ids"]) or None`, so an *empty* `entity_ids` doesn't mean
"subscribe to nothing" — it means **no filter at all**. Any condition that produced an empty
allowlist therefore inverted the add-on's entire purpose, relaying every entity on the
instance until the process hit the 2 GB heap limit and the Supervisor restarted it, over and
over.

The condition that triggered it was a plain misconfiguration, made likely by this add-on's
own defaults:

- **`dashboards` no longer defaults to the author's own dashboards** (`fridge-status`,
  `home-status`, `dashboard-deck`). On anyone else's instance those resolve to nothing, so a
  fresh install — or a reinstall, which resets options to their defaults — went straight to
  the empty-allowlist firehose. The default is now `[]`.
- **`/api/websocket` is refused whenever the allowlist is empty**, not just before the first
  build, with the reason named in the log. A second guard in the relay drops the connection
  rather than ever sending an empty `entity_ids`.
- **A failed dashboard fetch now logs the dashboards that *do* exist**, so
  `config_not_found` answers its own question instead of repeating forever.
- **No dashboards configured no longer exits** (that just moved the restart loop into the
  Supervisor). The add-on stays up, refuses to strip, and says which option to set.

The rest is follow-up hardening to 0.2.2, from a review pass before sending the fix upstream.
A restarting HA does not come back all at once, and 0.2.2 still handled the in-between states
badly:

- **A rebuild after reconnect now merges instead of replacing.** Core answers `auth_ok` and
  `get_states` before lovelace serves configs and before the state machine has finished
  loading, so a rebuild in that window legitimately comes back short — and since no dashboard
  edit follows a restart, nothing would ever rebuild it. Cards would have stayed "unavailable"
  indefinitely. Over-including is harmless by design here; under-including breaks cards. An
  actual dashboard/registry edit still replaces, so removals still take effect.
- **`buildAllow()` bails when *every* dashboard config fails** — an HA that authenticates but
  isn't serving lovelace yet — so the caller retries instead of committing an empty allowlist.
  A *single* dashboard failing is still tolerated: that's a typo'd `url_path`, and it must not
  stop the others from being served.
- **A wedged HA is covered too**: the control connection has a handshake timeout, so a core
  that accepts the TCP connection but never completes the ws handshake still triggers a
  reconnect rather than hanging silently.
- **A misconfiguration no longer hides.** Never exiting means a host that genuinely can't be
  resolved would look like a healthy add-on that is merely waiting. After six failed attempts
  the log now names the `ha_base` / `allow_ws_url` options, DNS errnos are excluded from the
  process-level guard, and a malformed `allow_ws_url` exits with a message instead of a stack.
- **`auth_invalid` retries on a ≥60s floor.** In dev/CLI mode the control connection
  authenticates against HA directly, and a faster retry loop would walk into HA's
  `login_attempts_threshold` / `ip_ban`.
- The `503` sent while the allowlist is still building uses `end()` rather than
  `write()`+`destroy()`, which gave no flush guarantee — the client could see a bare
  connection drop instead of the status.

Test suite: `waitForLog` never cleared its reject timer on success, pinning the event loop for
the full timeout; and the mock's `close()` only tore down sockets in its own bookkeeping, so a
connection it didn't track made `server.close()` wait forever. Together these took the suite
from ~45s to ~11s and removed a real hang. 42/42 pass.

## 0.2.2 — 2026-07-29

**Survive a Home Assistant restart.** Rebooting HA killed the add-on and left it in a
crash-restart loop that never recovered on its own. Three separate causes:

- **Unhandled socket error on an in-flight ws upgrade.** A raw upgrade socket arrives with
  no `'error'` listener, and `http-proxy` only attaches one after HA answers `101`. When HA
  goes down it resets every in-flight stream at once (camera / Assist sockets), and a reset
  in that window reached Node as an unhandled `'error'` event — `throw er` /
  `read ECONNRESET` — taking the whole process down. The upgrade handler now claims the
  socket's errors first, and network errnos anywhere else are caught process-wide instead of
  being fatal.
- **`process.exit(2)` when the first allowlist couldn't be built.** The add-on and HA core
  restart together, and core takes minutes to answer, so the restarted add-on exited within
  ~300 ms — over and over, until the Supervisor gave up. The control connection now retries
  with the same backoff it already used for later drops, and never exits for a transient
  failure. A bad token is reported loudly and retried rather than crash-looped.
- **The proxy now listens before HA is reachable**, so it is already serving the moment core
  comes up. Until the first allowlist exists, `/api/websocket` upgrades are refused with a
  `503` (the frontend retries on its own) rather than answered with an *empty* allowlist,
  which would have shown every card as "unavailable" until a manual kiosk reload.

Also: repeated failures are collapsed in the log (one line, then a periodic count) instead of
flooding hundreds of identical `ECONNREFUSED` lines per second while HA is down.

## 0.2.1 — 2026-07-19

- Remove the inert `ports:` / `ports_description` mapping from `config.yaml`. Under
  `host_network` a Docker port map does nothing, so it only duplicated (and could drift
  from) the functional `port` option. The `port` option is now the single source of truth
  for the listen port. No behavior change — the add-on still binds `8099` by default.

## 0.2.0 — 2026-07-18

- **auto-entities `area` / `label` / `device` / `integration` filters now resolve** (#4).
  The proxy fetches the area/device/entity/label registries and expands these filters the
  way HA's frontend does, instead of silently forwarding nothing — so cards filtered by
  label/area no longer show entities as "unavailable" and you don't have to hand-list them
  in `always_forward`. Volatile filters (`state` / `attributes`) now over-include (an
  entity that doesn't match right now is still forwarded so the card can show it when it
  does). The allowlist also rebuilds on registry changes, not just dashboard edits.
- **Configurable `port` option** (#6) — move the add-on off `8099` when it collides with
  another add-on (e.g. Zigbee2MQTT). Needed because `host_network` makes the Network tab
  unable to remap the port.
- **Allowlist recompute now logs the added/removed entity diff** (#7), not just the total,
  so you can see exactly what a dashboard edit changed.
- **Defensive egress filter** (PR #1): `subscribe_entities` event payloads (`a`/`c`/`r`)
  are re-filtered to the allowlist on the way to the browser — a no-op today, but a
  guarantee the firehose can't leak if a future HA ignored the `entity_ids` subscription.
- Added a test suite (`npm test`, `node --test`): unit tests for the extractor + registry
  resolver, and integration tests that spawn the real proxy against a mock HA.

## 0.0.1 — 2026-06-19

Initial public release.

- Reverse proxy that serves the real Home Assistant frontend but trims the entity
  websocket (`subscribe_entities` / `get_states`) to each dashboard's allowlist, so
  kiosk / wall-panel dashboards load fast on large instances — with full fidelity.
- Runs with `host_network: true` so trusted-network (password-less) kiosk login works
  through the proxy; `X-Forwarded-For` is normalized to plain IPv4 (strips IPv4-mapped
  IPv6 `::ffff:` so it matches IPv4 `trusted_networks` subnets).
- Options: `dashboards`, `always_forward`, `never_forward`, `strip_entities`, plus
  `ha_base` / `allow_ws_url` to pin the HA / supervisor URLs to IPs if host networking
  breaks the internal DNS names.
