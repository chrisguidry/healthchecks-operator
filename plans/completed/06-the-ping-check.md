# 06, The ping check

Built on 2026-09-27. Recorded on 2026-12-04 from `plans/00-design.md`,
where it described the system as built. The test results were not
recorded.

## ping

The workload pings the check itself: a Deployment that pings after its own
backup, a script that sends `/start` and `/fail` with a log as the body, or
an application whose settings take a ping URL. The operator manages the
check, and writes its ping URL into a ConfigMap when the spec names one. It
sends no ping and runs no probe.

```yaml
ping:
  configMap:                        # optional; without it, nothing is written
    name: database-backup-healthcheck
    key: HEALTHCHECK_URL            # optional; default HEALTHCHECK_URL
  schedule: "0 3 * * *"             # exactly one of schedule and timeout
  timeZone: America/New_York        # optional, with schedule only; default UTC
  timeout: 24h                      # Go duration, at least 1m
```

- CEL rules require exactly one of `schedule` and `timeout`, allow
  `timeZone` only with `schedule`, and hold `timeout` to at least `1m`.
- `schedule` and `timeZone` become the check's `schedule` and `tz`, with the
  same translation as a CronJob's schedule (see Cron syntax in
  [03](03-the-cronjob-probe.md)). `timeout`
  becomes the check's `timeout`.
- The ConfigMap is in the `Check`'s namespace. The operator writes it with
  server-side apply, field manager `healthchecks-operator` and `force`, so it
  takes over a ConfigMap that Terraform or a person created. The apply states
  one key, the ping URL from `.status.pingURL`, the label
  `app.kubernetes.io/managed-by: healthchecks-operator`, and an owner
  reference to the `Check` with `controller: true` and
  `blockOwnerDeletion: false`. The garbage collector deletes the ConfigMap
  after the `Check` is gone. `blockOwnerDeletion: true` would need RBAC on
  the `Check`'s finalizers, and nothing needs the `Check` to wait.
- The operator watches only the ConfigMaps with that label. It applies the
  ConfigMap when the store does not hold one with the ping URL under the key
  and an owner reference from the `Check`, so a steady pass writes nothing. A
  ConfigMap that another tool created has no label, so the store does not
  hold it, and the first pass applies it. The store takes the apply's answer
  at once, so the pass after it does not write again while the watch event
  is on its way.
- The operator does not write a ConfigMap that another object controls,
  and the `Check`'s `Ready` is `False` with a message that names the
  controller. Every `Check` applies as the same field manager, so two
  `Check`s on one ConfigMap would each replace the other's owner reference
  on every pass.
- The operator does not write a ConfigMap while `.status.pingURL` is
  empty, and `Ready` is `False`.
- `.status.configMap` names the ConfigMap the operator wrote. When
  `spec.ping.configMap` names another ConfigMap, or none, or the `Check`
  changes to another kind, the operator writes the new ConfigMap first,
  then releases the one status names. A failed write leaves the old one as
  it is. The operator releases a ConfigMap only when the store holds it
  with this `Check` as its controller. One that holds a key the operator
  did not write gets an apply that states no fields, which removes the
  key, the label, and the owner reference that the operator owns, and
  leaves the rest. Any other one is deleted with `preconditions.uid` set to
  the uid in the store, so an object made again under the name stays.
- The operator does not see the workload's pings, so a `ping` check has no
  `Passing` condition. A `Passing` condition that an earlier kind left is
  removed.

## RBAC

- `configmaps`: list, watch, create, patch, and delete, in all namespaces.
  patch is the server-side apply of a `ping` check's ConfigMap, and the API
  server authorizes an apply to a ConfigMap that does not exist as create.
  delete removes the one it wrote before when the name changes. RBAC cannot limit a list or
  a watch to a label, so these verbs reach every ConfigMap. The label
  selector on the watch keeps the others out of memory.
