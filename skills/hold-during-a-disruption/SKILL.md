---
name: hold-during-a-disruption
description: "Pause every check in a ClusterProject while a condition on another Kubernetes object matches, such as a rollout that reboots each node, and resume them when it stops: write spec.hold, grant the operator read access to the object, and read the Holding condition. Use when planned work fails checks on purpose and should not notify, or when checks stay paused or resume as down after a hold."
---

Before the first command, run `kubectl config current-context` and confirm that it names the cluster the person means.

# Hold checks during a disruption

A `hold` on a `ClusterProject` pauses the project's checks while one
condition on one object matches, and resumes them when it stops
matching. It pauses only the checks that the operator makes from
`Check` resources, and never the heartbeat.

## Find the condition

Pick an object whose condition is true exactly while the work runs, and
read its conditions:

```sh
kubectl get <resource> <name> [-n <namespace>] -o jsonpath='{range .status.conditions[*]}{.type} {.status} {.reason}{"\n"}{end}'
```

Name the `reason` when the status alone does not show that the work is
under way. An absent `reason` matches any reason. For example, a
`Deployment` keeps `Progressing` at `True` with the reason
`NewReplicaSetAvailable` after its rollout finishes, so a hold on
`Progressing=True` with no reason would match for good.

## Write the hold

```yaml
apiVersion: healthchecks.guid.foo/v1alpha1
kind: ClusterProject
metadata:
  name: internal
spec:
  # url, apiKeySecret, and channels as before
  hold:
    while:
      apiVersion: example.com/v1
      resource: rollouts
      # namespace: example   # for a namespaced object
      name: fleet
      condition: {type: Progressing, status: "True", reason: RollingOut}
    maxDuration: 3h
```

`while` names the object by its resource, the plural that an RBAC rule
uses, not by its kind. `maxDuration` is required. When the hold has
matched that long, the operator resumes the checks. The next hold starts
only after the condition stops matching and matches again. Set
`maxDuration` a little longer than the work ever takes.

## Grant read access

The operator's `ClusterRole` does not cover the object that a hold
names. The operator lists and watches only that object, selected by
`metadata.name` in the object's namespace. So a rule may name the
object in `resourceNames`, and for a namespaced object a `Role` in its
namespace is enough. A `ClusterRole` works in every case. Put the
operator's namespace in the subject:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: healthchecks-operator-hold
rules:
  - apiGroups: [example.com]
    resources: [rollouts]
    verbs: [get, list, watch]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: healthchecks-operator-hold
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: healthchecks-operator-hold
subjects:
  - kind: ServiceAccount
    name: healthchecks-operator
    namespace: healthchecks-operator
```

## Read the Holding condition

```sh
kubectl get clusterprojects -o wide
```

The `Holding` column and condition show what the hold does now. While
`Holding` is `True`, its `lastTransitionTime` is when the hold started.
While it is `False`, `lastTransitionTime` is when the hold last ended or
failed.

| Status, reason | Meaning |
|---|---|
| `True`, `Matched` | The condition matches, and the project's checks are paused. |
| `False`, `NotMatched` | The condition does not match. Nothing is paused. |
| `False`, `Expired` | The hold matched for `maxDuration`, and the checks resumed. It stays `Expired` until the condition stops matching. |
| `False`, `TargetNotFound` | The object does not exist. Nothing is paused. |
| `False`, `TargetUnreadable` | The operator cannot read the object, usually for want of the RBAC above. Nothing is paused. |
| `False`, `InvalidHold` | `maxDuration` does not parse. |

When the operator restarts, it keeps the `Holding` condition as it was
until it reads the object again. A restart neither releases a hold nor
starts its `maxDuration` again.

A hold that cannot read its object pauses nothing, so test the hold
before the work starts. The condition should read `NotMatched`, not
`TargetUnreadable` or `TargetNotFound`.

## What happens to the checks

While the hold matches, the operator pauses each check in the project
that is not already down or paused. It sets `manual_resume` on the check
first, so [Healthchecks](https://healthchecks.io/) records every ping as
ignored and sends no alert. Probes go on during the hold.

When the hold ends, the operator clears `manual_resume` and resumes each
paused check with a ping. A success resumes the check with no
notification. A failure makes it down, which notifies.

- An `http`, `tls`, `tcp`, or `dns` check runs its probe at once. The
  first pass from a probe that started after the hold resumes the check
  quietly. A probe from inside the hold does not count, because it
  often ran while the thing it watches was still coming back.
- A failure from that probe goes to `/log`, and the check stays paused,
  because the restarted workloads may still be starting. When no probe
  passes within the check's interval plus its `grace`, the next failure
  goes to `/fail`. The check goes down and notifies, as it would have
  with no hold. When the operator restarts during that wait, the wait
  starts again.
- A `cronJob` check gets its latest `Job`'s result.
- A `ping` check gets a success, because its workload pings it. Its
  timer starts again, so a workload that stopped during the hold makes
  it down at its next deadline.

A check that stays paused after a hold has not passed a probe yet. Read
its `Passing` condition for the reason. The hold neither pauses nor
resumes a check that was already down or paused when the hold started.

`manual_resume` is the setting "Ignore the ping, stay in the paused
state" under "Pinging a Paused Check" in a check's filtering rules in
Healthchecks. Without it, any ping, such as the next passing probe,
takes a paused check out of the paused state. The operator does not
change it on a check that a hold does not pause. To pause a probe check
by hand and keep it paused, choose that setting when you pause it.

A check that the hold paused ends the hold with the setting cleared,
which is Healthchecks' default. If you had chosen the setting before
the hold, choose it again.
