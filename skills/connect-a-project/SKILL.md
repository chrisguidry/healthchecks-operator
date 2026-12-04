---
name: connect-a-project
description: "Connect healthchecks-operator to one Healthchecks project with a ClusterProject: make a read-write API key, store it in a Secret, name the project's integrations, and read the Ready condition. Use when a cluster needs its first ClusterProject, when adding another Healthchecks project or instance, when rotating an API key, or when a ClusterProject is not Ready."
---

Before the first command, run `kubectl config current-context` and confirm that it names the cluster the person means.

# Connect a Healthchecks project

A `ClusterProject` connects the operator to one project on one
[Healthchecks](https://healthchecks.io/) instance, either healthchecks.io
or a self-hosted one. Every Healthchecks API key belongs to one project,
so the operator connects to projects, not to accounts. The
`ClusterProject` is cluster-scoped, so a `Check` in any namespace can
name it.

## Make the API key

In the Healthchecks web UI, open the project's **Settings**, and create
a read-write key under **API Access**. A read-only key cannot create
checks, and it omits fields that the operator reads.

Store the key in a `Secret` in the operator's namespace,
`healthchecks-operator` by default. The operator reads keys from its own
namespace only.

```sh
kubectl -n healthchecks-operator create secret generic internal-healthchecks \
  --from-literal=api-key=<key>
```

Do not put the key in a manifest that goes into git. Write the same
`Secret` with the cluster's secret tooling, such as
[SOPS](https://getsops.io/) or
[External Secrets](https://external-secrets.io/).

## Name the integrations

`channels` names the integrations that every check in the project
notifies, such as email, [Pushover](https://pushover.net/), or
[Slack](https://slack.com/). The operator finds each one by its name,
because channel IDs differ between instances and change when a channel
is made again.

The Healthchecks API has no endpoint that creates an integration. Make
each one first in the web UI, under the project's **Integrations**, and
copy its name exactly.

A `Check` may set its own `spec.channels`, which replaces the project's
list for that check.

## Declare the project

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

`url` is the instance's base URL, which is `https://healthchecks.io` for
the hosted service. Every `Check` names the object in its `projectRef`,
so choose the name once.

## Confirm it connected

```sh
kubectl get clusterprojects -o wide
```

The `Reason` column shows only with `-o wide`. `Ready` is `True` with
the reason `Connected` when the key works and every channel name
matched. `status.channels` lists each name with the ID it resolved to.
Otherwise `Ready` is `False`, and the reason says what failed:

| Reason | Meaning | Fix |
|---|---|---|
| `SecretUnreadable` | The `Secret` or its key is missing from the operator's namespace. | Create the `Secret` in that namespace with the key that `apiKeySecret.key` names. The operator reads it again with a backoff from 5 seconds to 5 minutes, or at once after an edit to the `ClusterProject`. |
| `HealthchecksError` | The call to list channels failed: a wrong URL, a rejected key, or an instance that does not answer. The message has the error. | Check `url`, and check that the key is read-write and belongs to this project. The operator retries with a backoff from 5 seconds to 5 minutes. |
| `ChannelNotFound` | A name in `channels` matches no integration. Names match exactly, and the message names the one that failed. | Make the integration in the web UI, or fix the name. The operator lists the channels again on its next pass, within 30 seconds. |

A project whose only fault is a channel name can still delete checks.
No `Check` that names it creates or updates its check until the project
is `Ready`.

## Rotate the key

Make a new key in the project's settings, write it into the same
`Secret`, and then revoke the old key. The operator reads the `Secret`
every 5 minutes and at once when the `ClusterProject` changes. It also
reads it on the next pass after Healthchecks refuses the old key, so
revoking the old key moves the operator to the new one. No `Check`
changes, because the operator finds checks by slug.

When a read of the `Secret` fails for a reason that may clear, such as
a slow API server, the operator keeps the key that worked and logs
`keeping the API key that worked`. When the `Secret` or its key is gone,
the project is `SecretUnreadable` on the next read.

## Next

Make the first check in the project with the `declare-a-check` skill.
