# 01, ClusterProject and Check

Built on 2026-09-27. Recorded on 2026-12-04 from `plans/00-design.md`,
where it described the system as built. The test results were not
recorded.

## Resources

The API group is `healthchecks.guid.foo`, version `v1alpha1`.

### ClusterProject

A `ClusterProject` is one project on one Healthchecks instance. It is
cluster-scoped. Every Healthchecks v3 API key belongs to exactly one project,
and there are no account-wide keys, so the project is the unit the operator
talks to.

```yaml
apiVersion: healthchecks.guid.foo/v1alpha1
kind: ClusterProject
metadata:
  name: internal
spec:
  url: https://healthchecks.example.com
  apiKeySecret:
    name: internal-healthchecks
    key: api-key
  channels: [Pushover]
```

- `apiKeySecret` names a Secret in the operator's namespace. A cluster-scoped
  resource has no namespace of its own, so the operator reads its Secrets
  from one fixed namespace. cert-manager's `ClusterIssuer` uses the same
  rule.
- The key must be a read-write key. A read-only key does not return
  `ping_url`, and it cannot create checks.
- `channels` lists the default integrations for every check in the project,
  by name. The operator resolves each name to an ID with
  `GET /api/v3/channels/`. A name that matches no channel sets `Ready` to
  `False` with the name in the message. Names are used because channel IDs
  differ between instances and change when a channel is made again.
- The operator does not create channels. The v3 API has no endpoint to
  create, update, or delete an integration.

The name `ClusterProject` leaves `Project` free for a namespaced kind later.
A namespaced `Project` would let each namespace hold its own API key, for
clusters where a namespace is a team or a customer. The operator does not
have it yet.

### Check

A `Check` is one Healthchecks check and the probe that feeds it. It is
namespaced.

```yaml
apiVersion: healthchecks.guid.foo/v1alpha1
kind: Check
metadata:
  name: website
  namespace: example
spec:
  projectRef:
    kind: ClusterProject
    name: internal
  displayName: example.com        # optional; default is "<namespace>/<name>"
  slug: example-website           # optional; default is "<namespace>-<name>"
  description: Public website
  tags: [internet, website]
  grace: 15m
  channels: [Pushover]            # optional; replaces the project's list
  http: { ... }                   # exactly one of http, tls, tcp, dns, cronJob, ping
```

- `projectRef.kind` has one legal value today, `ClusterProject`. The field
  exists so that `Project` can be added without a schema change. When
  `Project` exists, a `Check` can name a `Project` only in its own namespace.
- A CEL rule (`x-kubernetes-validations`) requires exactly one of `http`,
  `tls`, `tcp`, `dns`, `cronJob`, and `ping`. The Kubernetes volume source uses the same
  pattern.
- An `http`, `tls`, `tcp`, `dns`, or `cronJob` `Check` does not set a Healthchecks
  schedule. The operator derives the schedule from the probe, so the check
  and the thing it watches cannot disagree. A `ping` `Check` states its own,
  because the operator does not see the workload that pings.

## Identity

The slug identifies a `Check`'s check in Healthchecks. Every reconcile of a
`Check` spec is one call to `POST /api/v3/checks/` with `unique: ["slug"]`.
Healthchecks updates the check with that slug if one exists, and creates it
if not. The reconcile needs no stored state, so a lost status, a reinstall,
or a cluster rebuilt from git finds the same check instead of making a
second one.

The operator writes the returned `uuid` and `ping_url` into `.status`. Probes
ping the `ping_url` from status and do not call the management API. If
status is empty, the next reconcile fills it in.

Changing `slug` on a `Check` makes a new check in Healthchecks. The operator
deletes the check at the old slug, which it reads from `.status.slug`.

## Deletion

A `Check` has the finalizer `healthchecks.guid.foo/check`. When the `Check`
is deleted, the operator deletes its check in Healthchecks, then removes the
finalizer. The operator adds and removes the finalizer with a merge patch
pinned to the `resourceVersion` it read, and the finalizer comes off last.
Deleting a namespace deletes its checks and their history.

If the `ClusterProject` is gone or its key does not work, the finalizer
stays, and the `Check` reports why. The operator does not remove a
finalizer while the check still exists in Healthchecks.

## Status

Status is written with server-side apply on the `/status` subresource,
field manager `healthchecks-operator`. Each condition has
`observedGeneration`, and `lastTransitionTime` changes only when the
condition's status changes. The operator does not write a status that is
the same as the current one.

`Check` status:

- `slug`, `uuid`, `pingURL`: the check in Healthchecks.
- `probe`: which probe block the spec sets, `http`, `tls`, `tcp`, `dns`, `cronJob`, or
  `ping`, so `kubectl get checks` can show it in a column.
- `lastReportedJob`: the name of the last Job the operator pinged for, for
  a `cronJob` check.
- `lastReportedJobCreated` and `lastReportedJobOwner`: the
  `creationTimestamp` of `lastReportedJob`, and the uid of the CronJob
  that owns it.
- `configMap`: the name of the ConfigMap the operator wrote the ping URL
  into, for a `ping` check.
- Conditions:
  - `Ready`: the check exists in Healthchecks and matches the spec.
  - `Passing`: for `http`, `tls`, `tcp`, and `dns`, the last probe passed. For `cronJob`,
    the last run the operator reported succeeded. When it is `False`, the
    message is the failure reason, the same text as the ping body. A
    `cronJob` check has no `Passing` until the operator reports its first
    finished run. A `ping` check has no `Passing`.

The operator writes status only when it differs from the copy the API
server holds, as the watch last delivered it. A probe that gets the same
result as the one before writes nothing, so a steady check makes no API
writes, and a status that another writer changed is written back.

`ClusterProject` status has a `Ready` condition, and the list of resolved
channels.

## Not in v1

- A namespaced `Project`.
- Channel management. It needs a channel API in Healthchecks first.
- Adoption of existing checks. Cutover creates new checks and deletes the
  old ones, so ping history does not carry over.

Corrected on 2026-12-04: the last item is stale. A `Check` whose slug
matches a check that already exists in the project takes that check
over, with its ping URL and its history, because every reconcile
upserts by slug (see Identity). An `http`, `tls`, `tcp`, or `dns` probe
runs at once on a check it takes over.

## Sources

- Healthchecks Management API v3, <https://healthchecks.io/docs/api/>, read
  2026-09-27: project-scoped keys, `unique` on create, the read-only
  `GET /api/v3/channels/`, and the fields that read-only keys omit.
- Healthchecks API routes, `hc/api/urls.py` on `master` (v4.5-dev),
  <https://github.com/healthchecks/healthchecks/blob/master/hc/api/urls.py>,
  read 2026-09-27: `channels/` is the only channel route.
- cert-manager cluster resource namespace,
  <https://cert-manager.io/docs/configuration/#cluster-resource-namespace>:
  the rule for where a cluster-scoped issuer reads its Secrets.
