# healthchecks-operator

healthchecks-operator creates checks on [Healthchecks](https://healthchecks.io/)
from [Kubernetes](https://kubernetes.io/) resources, then runs most of
the probes and sends their pings itself. It works with healthchecks.io and with a
[self-hosted](https://github.com/healthchecks/healthchecks) Healthchecks.

You declare each check as a `Check` in the namespace of the workload it
monitors:

```yaml
# check.yaml
apiVersion: healthchecks.guid.foo/v1alpha1
kind: Check
metadata:
  name: website
  namespace: example
spec:
  projectRef: { kind: ClusterProject, name: hosted }
  grace: 15m
  http:
    interval: 5m
    requests:
      - url: https://example.com/
        expect: { status: [200] }
```

The operator creates the check in Healthchecks, requests the URL every
five minutes, and pings the check with the result. When the site keeps
failing for five minutes plus `grace`, Healthchecks alerts you. A new
check that fails its first request alerts at once. The
failure reason shows in the check's log in Healthchecks and in the
`Check`'s `Passing` condition.

A `Check` can also probe a TLS certificate, a TCP port, or a DNS answer,
or report each run of a `CronJob`. For a workload that pings Healthchecks
on its own, the operator writes the ping URL into a `ConfigMap`.

## Install

You need:

- A Kubernetes cluster with two nodes. With one node, the operator runs,
  and its second replica stays `Pending`.
- [`kubectl`](https://kubernetes.io/docs/reference/kubectl/) with
  `cluster-admin` rights.
- A project on healthchecks.io or on your own Healthchecks server.

Write a [kustomization](https://kustomize.io/) that installs one release
of the operator and its image, and apply it:

```yaml
# healthchecks-operator/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - https://github.com/chrisguidry/healthchecks-operator//deploy?ref=2026.11.28-001
images:
  - name: ghcr.io/chrisguidry/healthchecks-operator
    newTag: 2026.11.28-001
```

```sh
kubectl create namespace healthchecks-operator
kubectl apply -k healthchecks-operator/
kubectl -n healthchecks-operator rollout status deployment/healthchecks-operator
```

Releases are git tags named by date, such as `2026.11.28-001`. The
[`install`](skills/install/SKILL.md) skill updates to new releases with
[Flux](https://fluxcd.io/), adds metrics and a heartbeat, and removes the
operator.

## First use

In your Healthchecks project's settings, make a read-write API key. Put
it in a `Secret` in the operator's namespace:

```sh
kubectl -n healthchecks-operator create secret generic hosted-healthchecks \
  --from-literal=api-key=<key>
```

Declare the project. `channels` names the integrations that each check
notifies, such as an email address. The names must match the integration
names in Healthchecks. Create and name each integration in the web UI,
because the Healthchecks API cannot create one.

```yaml
# project.yaml
apiVersion: healthchecks.guid.foo/v1alpha1
kind: ClusterProject
metadata:
  name: hosted
spec:
  url: https://healthchecks.io
  apiKeySecret: { name: hosted-healthchecks, key: api-key }
  channels: [Email]
```

Apply it and the `Check` above, then look at both:

```sh
kubectl create namespace example
kubectl apply -f project.yaml -f check.yaml
kubectl get clusterprojects
kubectl get checks -A
```

The project shows `Ready` as `True` once the key works and each channel
name matched. The check shows `Ready` once it exists in Healthchecks, and
`Passing` after the first request. The check appears in Healthchecks as
`example/website`.

## Skills

[`skills/`](skills/) holds a guide for each task, as
[Agent Skills](https://agentskills.io/):

- [`install`](skills/install/SKILL.md): install the operator, pin a
  release, add a heartbeat and metrics, and remove it.
- [`connect-a-project`](skills/connect-a-project/SKILL.md): connect a
  Healthchecks project with an API key and its integrations.
- [`declare-a-check`](skills/declare-a-check/SKILL.md): write an `http`,
  `tls`, `tcp`, `dns`, `cronJob`, or `ping` check.
- [`adopt-an-existing-check`](skills/adopt-an-existing-check/SKILL.md):
  take over a check made by hand or by [Terraform](https://www.terraform.io/),
  and keep its ping URL and history.
- [`hold-during-a-disruption`](skills/hold-during-a-disruption/SKILL.md):
  pause a project's checks during planned work, such as a rolling
  reboot.
- [`troubleshoot`](skills/troubleshoot/SKILL.md): read a resource that is
  not `Ready`, a check that went down, and the operator's log and metrics.

The repository is its own plugin marketplace. In
[Claude Code](https://claude.com/product/claude-code):

```sh
claude plugin marketplace add chrisguidry/healthchecks-operator
claude plugin install healthchecks@healthchecks-operator
```

The skills are named for the plugin, so the install guide is
`/healthchecks:install`. In [Codex](https://github.com/openai/codex):

```sh
codex plugin marketplace add chrisguidry/healthchecks-operator
codex plugin add healthchecks@healthchecks-operator
```

Any other agent that reads Agent Skills can take `skills/` directly, for
example with `npx skills add https://github.com/chrisguidry/healthchecks-operator`.

## More

The design is in [`plans/00-design.md`](plans/00-design.md).

MIT. See [LICENSE](LICENSE).

Report a problem at <https://github.com/chrisguidry/healthchecks-operator/issues>.
