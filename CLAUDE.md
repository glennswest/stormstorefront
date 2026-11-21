# CLAUDE.md — stormstorefront

The owner's [openshift-storefront-example](https://github.com/glennswest/openshift-storefront-example)
on stormcos: one project (`storefront`), edge/web/api/postgres/cache pods,
every pod more than one container, restricted, offline, all Rust. It is the
workload every test machine runs to prove projects, multi-container pods,
storage, networking and `sc` behave like OpenShift (issue #1).

## Version

`0.1.0` — defined in `Cargo.toml` (root package) and `test/Cargo.toml`;
`VERSION` mirrors it. All three must match.

## Build, test, ship

Never build on the stormcentral VM. Push, then:

```bash
sc-build                         # cargo build --locked && cargo test --locked
sc-build deploy/check.sh         # + clippy -D warnings, validate, test crate
```

One image, `stormstorefront` (component kind `binaries`: `/bin/stormstorefront`,
the role by argument). Pods say `image: stormstorefront` and
`command: ["/bin/stormstorefront", "<role>"]`: a registry image carries no
image config, so `command` is required.

When an issue's work is pushed and sc-build passes:
`stormcentral component build stormstorefront --no-wait --url http://stormcentral.g8.lo`.

## Layout

```
src/main.rs        role dispatch (edge, reloader, validate-config, web, content-sync,
                   content-init, exporter, api, access-log, cache-warmer, wait-for-deps,
                   store, backup, cache, sleep, validate)
src/http.rs        minimal HTTP/1.1 server + client (std only, thread per connection)
src/edge.rs        L7 edge: path routing, per-pod balancing over headless DNS, health checks, reload
src/web.rs         static site + /api/ proxy + loopback stub_status
src/content.rs     renders the site (content-init / content-sync)
src/api.rs         the API (src/api/api.py's endpoints, plus orders backed by the store)
src/store.rs       the "postgres" tier: a durable JSON store on the PVC
src/cache.rs       the "redis" tier: a RESP key-value server; src/resp.rs is the client
src/exporter.rs    loopback stats -> Prometheus text
src/sidecars.rs    access-log, cache-warmer, wait-for-deps, backup, reloader helpers
src/validate.rs    the offline manifest checks (scripts/validate.sh runs them)
manifests/         numbered for apply order; kustomization.yaml ties them together
test/              stormstorefront-test: /test short|medium|long (test standard)
docs/              ARCHITECTURE.md, CONFIGURATION.md, STORMCOS-NOTES.md, research/
```

## Work plan

### #9 — cache outage unreadies the API (major, finding 6f5fbdd58e00)
- [x] readyz on the store only, cache as "degraded" + storefront_api_cache_reachable; cache-restart asserts zero failed reads; unit tests; docs (e978796, a5b3fc6)
- [x] sc-build deploy/check.sh green at a5b3fc6 (job 8692dd1122: 37 unit tests, clippy -D warnings, validate, test crate); image not built — no `stormstorefront` component in the registry yet (#1 item)

### #8 — apply -k deploys placeholder passwords (P1, finding 1bcf68f63658)
- [ ] kustomization lists the generated 03-secrets.local.yaml, never the placeholders; validate enforces it (and no CHANGEME in the local file); deploy.sh/make apply refuse without real secrets; make-secrets never overwrites; tests (ced8e85, pushed)
- [ ] BLOCKED (proposed --after stormcentral#1646, 2026-11-21): sc-build deploy/check.sh unverified — 2× exit 75 (no VM in the hour), 3rd hung in the failure-syslog dump. Rerun, then image + close #8.
- [ ] 2026-11-21: sc-build deploy/check.sh green at a5b3fc6 (includes ced8e85; job 8692dd1122, validate's kustomization/secret tests pass); image waits on the registry entry (#1); close #8 next.

### #7 — store order-id reuse (P1, finding 0f9a8d59a92b)
- [ ] reserve id before publishing, no-clobber order files, recover sequence on open; tests; sc-build deploy/check.sh

### #1 — the storefront on stormcos (P0)
- [x] Rust binary with every role (src/), 29 unit tests
- [x] manifests (same topology as the original, stormcos substitutions)
- [x] validate (Rust) + scripts/validate.sh, smoke-test.sh, deploy.sh, make-secrets.sh, Makefile
- [x] test container: short, medium, long (test/)
- [x] docs: README diagram, ARCHITECTURE, STORMCOS-NOTES, what the test proves
- [x] sc-build green with `deploy/check.sh` (clippy -D warnings); Cargo.lock committed
- [x] UID decision (master, 2026-11-18): A — the platform assigns UIDs as restricted-v2
      (rustkube#321, P0). The app pins nothing; the test names rustkube#321 as the gap
      when pods are refused as root, and passes as written once a release carries it.
- [x] stormlb as the edge (master, 2026-11-18; stormlb#37; 4a3d07d, sc-build deploy/check.sh green): LoadBalancer address from stormlb,
      HTTPRoute as the backend config (`/` → web, `/api/` → api, weights, readiness as health),
      test proves spread over both edge pods and every web/api pod (LB address and route),
      a web pod killed with no failed request on either, the route's pool following 3→6→3,
      the route's status read back; where stormlb is not there the test names stormlb#37.
- [ ] BLOCKED (item proposed --after rustkube#321 and stormlb#37, 2026-11-18): the medium test cannot pass on a node until a
      release carries rustkube#321 (UID) and stormlb#37 (address, route rules); it reports them as gaps.
- [ ] registry entry `stormstorefront` (kind binaries) — asked of the master (note, 2026-11-18; re-sent with the exact command); proof wording: test report, not namespaces/storefront (asked too)
- [ ] image build, test run on pvetest, shipped with proof
