---
name: install
description: "Install healthchecks-operator from its kustomize base, pin it to a release, give it a heartbeat check, and watch a leader take the Lease. Use when a cluster has no ClusterProject or Check resources yet, when upgrading the operator or running a development build, or when removing it."
---

Before the first command, run `kubectl config current-context` and confirm that it names the cluster the person means.

# Install the operator

The `deploy/` directory is a [kustomize](https://kustomize.io/) base that
installs:

- the `ClusterProject` and `Check` CRDs, in the group
  `healthchecks.guid.foo`;
- the `healthchecks-operator` `ServiceAccount`, `ClusterRole`, and
  `ClusterRoleBinding`, and a `Role` for the leader `Lease`;
- the `healthchecks-operator` `Deployment`, with two replicas that must
  run on different nodes, so a cluster of one node leaves one replica
  `Pending`;
- the `healthchecks-operator` `PodDisruptionBudget`, which lets a drain
  stop one replica at a time.

The base sets the namespace `healthchecks-operator` and does not create
it, so removing the operator never deletes a namespace that other
workloads share. Create the namespace yourself, or set `namespace` in
your kustomization to one you already run. The `ServiceAccount` and the
binding's subject follow it.

You need [`kubectl`](https://kubernetes.io/docs/reference/kubectl/) with
`cluster-admin` rights, because the base creates CRDs and a
`ClusterRole`.

## Pick a release

A release is a calendar version, `YYYY.MM.DD-NNN`, and each one is a
git tag and an image tag of the same name. List them:

```sh
git ls-remote --tags https://github.com/chrisguidry/healthchecks-operator
```

Pin the base and the image to the same version. The base names
`ghcr.io/chrisguidry/healthchecks-operator:latest`, and that tag moves
on every release.

## Apply the base

In your own kustomization:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - https://github.com/chrisguidry/healthchecks-operator//deploy?ref=<version>

images:
  - name: ghcr.io/chrisguidry/healthchecks-operator
    newTag: <version>
```

With [Flux](https://fluxcd.io/), install from the OCI artifact
`oci://ghcr.io/chrisguidry/healthchecks-operator-deploy` in place of the
git tag. Each release from `2026.11.04-001` on publishes `deploy/` there
after its image, with the image already set to that version. Point an
`OCIRepository` at the release's tag, and a `Kustomization` at `./` with
no `images` entry:

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: OCIRepository
metadata:
  name: healthchecks-operator
spec:
  interval: 12h
  url: oci://ghcr.io/chrisguidry/healthchecks-operator-deploy
  ref:
    tag: 2026.11.04-001
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: healthchecks-operator
spec:
  interval: 1h
  prune: true
  sourceRef:
    kind: OCIRepository
    name: healthchecks-operator
  path: ./
```

The artifact brings the manifests and the image in one revision. A Flux
`Kustomization` that takes the base from a git tag and sets `images`
can apply the new image with the old base. The image changes as soon as
the `Kustomization` does, and the base changes only when the source
fetches the new tag. A release that needs a manifest change then fails
to start.

For a one-time install from a checkout of the tag:

```sh
kubectl create namespace healthchecks-operator
kubectl apply -k deploy
```

Watch it start, and see which pod leads:

```sh
kubectl -n healthchecks-operator rollout status deployment/healthchecks-operator
kubectl -n healthchecks-operator get lease healthchecks-operator
```

One replica leads and does all the work, and the other waits. When the
leader stops for a rollout or a drain, the standby takes over in about
three seconds. When the leader's node fails, the standby takes over
about fifteen seconds later. The `healthchecks_leader` metric is 1 on
the leader, and each pod logs when it waits, leads, or loses the
`Lease`.

The operator does nothing until a `ClusterProject` exists. Next, follow
the `connect-a-project` skill.

## Metrics

Each pod serves [Prometheus](https://prometheus.io/) metrics on port
9200, named `metrics`. When the cluster runs the
[Prometheus Operator](https://prometheus-operator.dev/), add the
`PodMonitor` component:

```yaml
components:
  - https://github.com/chrisguidry/healthchecks-operator//deploy/monitoring?ref=<version>
```

## Add a heartbeat

A heartbeat check tells a stopped operator apart from an outage. When
the operator stops, every check it pings goes down one grace period
later, as if everything failed at once. Patch two environment variables
onto the `operator` container:

- `HEARTBEAT_PROJECT`: the name of a `ClusterProject`.
- `HEARTBEAT_SLUG`: the slug of the heartbeat check in that project.

```yaml
patches:
  - target:
      kind: Deployment
      name: healthchecks-operator
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/env/-
        value: {name: HEARTBEAT_PROJECT, value: external}
      - op: add
        path: /spec/template/spec/containers/0/env/-
        value: {name: HEARTBEAT_SLUG, value: healthchecks-operator}
```

The operator creates that check and pings it every minute while its
reconcile loop runs. A hold never pauses the heartbeat. Put the check in
a project on a [Healthchecks](https://healthchecks.io/) instance outside
the cluster, so it still alerts when the cluster is down.

## Run a development build

Every push to `main` publishes an image versioned from the latest
release plus a suffix, such as `2026.09.27-001-dev-003-abcdef01`. It
never moves `:latest`. Pin the base to the full commit sha and the
image to that version. The build's step summary in
[GitHub Actions](https://github.com/features/actions) prints both lines.

## Remove the operator

Delete every `Check` first, while the operator runs:

```sh
kubectl delete checks --all -A
kubectl delete -k deploy
```

Each `Check` has the finalizer `healthchecks.guid.foo/check`. The
operator removes it only after it deletes the check, with its history,
from Healthchecks. To keep the checks in Healthchecks, delete the
`Check`s while the operator is not running: remove the `Deployment`,
then remove the finalizer from each `Check` by hand before you delete
the CRDs.

The operator creates its `Lease` itself, so the base does not include
it. Delete it, or delete the namespace if nothing else runs there:

```sh
kubectl -n healthchecks-operator delete lease healthchecks-operator
```
