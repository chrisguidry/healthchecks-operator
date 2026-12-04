# 05, The runtime

Built on 2026-09-27. Reading the cluster from watch stores was built on
the same day, and asking the API server only for what each decision needs
was built on 2026-11-07. Recorded on 2026-12-04 from `plans/00-design.md`,
where it described the system as built. The test results were not
recorded.

## Runtime

The operator follows the patterns of the liken-sh operators
(`equipment-operator`, `media-operator`).

- One module, one flat `package main`. Files are grouped by prefix:
  `project_*.go`, `check_*.go`, `probe_http_*.go`, `probe_tls_*.go`,
  `probe_cronjob_*.go`. Each source file has a `_test.go` file.
- The Healthchecks management API client and the ping sender are the
  package `healthchecks/`, with a fake Healthchecks server for tests in
  `healthchecks/healthcheckstest/`. equipment-operator keeps each protocol
  driver in its own directory in the same way.
- No client-go and no controller-runtime. A small `net/http` Kubernetes
  client reads the in-cluster service account, lists, watches with
  `?watch=true&allowWatchBookmarks=true`, and applies status. A watch
  that ends resumes from the last version it delivered, with no list.
  Only a `410 Gone` lists again at once, and a second `410` in a row waits
  out the backoff first. An `ERROR` event of another code, or an event
  that does not decode, waits out the backoff and then lists. A watch
  that ran for a second after its `200` resets the backoff, and one that
  ended sooner grows it. These are the rules of liken's operator guide,
  and `kube_watch_scenarios_test.go` runs each scenario in its table.
- Each watch keeps its collection in a store in memory, keyed by
  namespace/name. The first list fills the store, and every list
  replaces it, so an object deleted while the watch could not resume is
  gone from it. `ADDED` and `MODIFIED` replace an object, and `DELETED`
  removes it, in the order the events arrive. A `BOOKMARK` moves only
  the resume version. Every store has its first list before the first
  pass.
- A store holds each object trimmed to the operator's Go type for its
  collection, so a Job keeps its metadata, owner references, and status,
  and drops its pod template and managedFields. An object that does not
  decode stays out of the store, and an older copy under its key leaves
  it. The rest of the list or the stream applies. The operator writes one
  line for each object and error.
- Every event changes its store. It wakes the reconcile loop, through a
  channel with a buffer of one, only when the trimmed object differs from
  the stored copy in more than its `resourceVersion` and the status the
  operator itself last wrote, so the echo of the operator's own status
  write and a Job's count of ready pods wake nothing. A Job wakes the loop
  only in a namespace that holds a `cronJob` `Check`, because no pass
  reads the others. Each pass reads `ClusterProject`s,
  `Check`s, CronJobs, Jobs, and the operator's ConfigMaps from the stores, with no request to the
  API server, reconciles each one, and stops the probes of `Check`s that
  are gone. A 30-second ticker also wakes the loop, for the parts of a
  pass that time moves: a backoff that ends, and the heartbeat. A pass
  calls the Healthchecks management API only when a spec, a CronJob
  schedule, or a channel list changed.
- A pass reads a `ClusterProject`'s API-key Secret by name from the API
  server every 5 minutes, at once when the `ClusterProject`'s generation
  changes, and on the pass after Healthchecks answers `401` to the key. A
  watch would need list and watch on Secrets whose names each
  `ClusterProject` chooses. A read that may clear, such as one that timed
  out, keeps the key that worked, so a slow API server does not make
  every `Check` of the project not Ready. The pass writes
  finalizers, status, and a `ping` check's ConfigMap there. A finalizer patch states the
  `resourceVersion` from the store. When the store is behind, the patch
  gets `409 Conflict`, and the pass leaves the object alone. The newer
  version's event wakes the next pass, which reads it from the store.
- The operator watches Jobs in all namespaces and matches each Job to a
  `Check` by owner reference.
- The operator watches ConfigMaps in all namespaces with the label selector
  `app.kubernetes.io/managed-by=healthchecks-operator`, so its memory holds
  the ConfigMaps it wrote and no others.
- `http`, `tls`, `tcp`, and `dns` probes run from one timer heap in one goroutine. Each
  probe is an entry at its next due time. There is no goroutine and no
  requeue for each `Check`.
- In steady state, the only outbound traffic is probes and pings.
- One Event for each transition of a condition, a new status or a new
  reason, posted once the status that holds it is written. A recorder
  writes them from its own goroutine, and at shutdown, after every pass
  and probe has stopped, sends each one still queued.

## Restarts and missed runs

- On start, and after a watch drops, the operator lists every `Check` and
  every Job before it watches again.

## RBAC

- `ClusterProject`, `Check`: get, list, watch, and patch, and patch on
  `status`.
- `cronjobs`, `jobs`: get, list, watch.
- `secrets`: get only, in all namespaces. The operator reads each Secret by
  name when it needs one, and it does not list or watch Secrets, so it does
  not keep every Secret in memory. A changed Secret takes effect on the next
  probe.

## Project conventions

Taken from the liken-sh operators:

- CRDs are YAML written by hand in `deploy/`, with CEL rules,
  `subresources.status`, and printer columns. Go types mirror the YAML by
  hand. Go tests load the YAML and check the schema, the CEL cost estimate,
  printer columns, and example objects.
- Tests use `httptest` servers for the Kubernetes API, the Healthchecks API,
  and probe targets. No mocks, no envtest, no fake clientset. The clock is an
  injectable field.
- `.testcoverage.yml` sets a coverage floor that only rises, checked by
  `go-test-coverage`.
- `make test` runs gofmt, a check for packages without tests, `go vet`,
  `go test -race`, and coverage. pre-commit runs the same, plus
  `go mod tidy -diff` and shellcheck.
- The image is built `FROM scratch` with `CGO_ENABLED=0`, and published to
  `ghcr.io/chrisguidry/healthchecks-operator`. A calendar tag
  (`2026.09.27-001`) is a release. A push to `main` publishes a dev build
  that does not move `:latest`.
- Metrics use a private Prometheus registry with the prefix `healthchecks_`,
  on port 9200. Logs are one line on stderr for each operation a person
  caused. Probes and steady passes log nothing.
- `deploy/` is a kustomize base that names the image `:latest`. A cluster
  owner takes it through their own GitOps, for example a Flux
  `GitRepository` at a release tag, and adds their own patches and image
  pin. `deploy/monitoring/` is a kustomize Component with the PodMonitor.
- Documentation is the README. There is no docs site.

Corrected on 2026-12-04: the usage documentation is the Agent Skills
in `skills/`, and `README.md` is the front page. There is still no
docs site.
