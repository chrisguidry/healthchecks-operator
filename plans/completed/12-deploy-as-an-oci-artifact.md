# 12, `deploy/` as an OCI artifact

Built on 2026-11-04. Recorded on 2026-12-04 from `README.md`. The test
results were not recorded.

## Install

With Flux, follow the OCI artifact
`oci://ghcr.io/chrisguidry/healthchecks-operator-deploy`. Each version
of the operator publishes `deploy/` there after its image, with the image
already set to the same version, so the manifests and the image move in
one revision. The artifacts start at release 2026.11.04-001:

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

A Kustomization that takes the base from a git tag and sets the image in
`images` can apply a new image with the old base: the image changes the
moment the Kustomization does, and the base only when the source fetches
the new tag. A release that needs a manifest change then fails to start.
