# Working on healthchecks-operator

`README.md` says what healthchecks-operator is and how to install it,
`skills/` says how to use it, and `plans/00-design.md` is the design.

Plans are in `plans/`. Read `plans/README.md` before you add, build, or
close one.

## Commands

```sh
make test              # gofmt, a check for packages with no test file, go vet, go test -race, and the coverage gate
make coverage-report   # coverage.html from the gate's profile
make e2e               # the operator in a k3s cluster in Docker, against the official Healthchecks image
prek run --all-files   # the pre-commit hooks: make test-go, go mod tidy -diff, shellcheck, and file checks
claude plugin validate .
docker buildx bake --load   # the release image, built locally
```

`make test` runs every check that CI runs. The tests run against fake
Kubernetes and Healthchecks API servers built on `httptest`, so they
need no cluster.

`make e2e` takes about two minutes and needs only
[Docker](https://www.docker.com/) and `kubectl`. It is not part of
`make test`, and CI runs it as its own job.

The `Makefile` says why the coverage gate pins a [Go](https://go.dev/) toolchain, and
`.testcoverage.yml` sets the floor.

## Layout

The operator is one flat `package main`, with files grouped by prefix
into the parts that `plans/00-design.md` names:

- The resources: `api_*.go`, the Go types that mirror the CRDs in
  `deploy/*-crd.yaml`. The CRD YAML is written by hand, and the
  `api_*_test.go` files check it.
- The control loop: `reconcile*.go`, `project*.go`, `check*.go`, and
  `events*.go`, with the Kubernetes API client in `kube_*.go`, written
  against the HTTP API with no client-go.
- The probes: `probe*.go`. A probe returns a pass or a failure with a
  reason, and it never calls Healthchecks.
- The Healthchecks client: `healthchecks/`, the API client and the ping
  sender, with a fake Healthchecks server for tests in
  `healthchecks/healthcheckstest/`.
- Holds: `hold*.go` and `check_hold.go`.
- The heartbeat: `heartbeat.go`.
- Leader election: `leader.go`.

Other directories:

- `deploy/` is the [kustomize](https://kustomize.io/) base.
  `deploy/monitoring/` is a `Component` with a `PodMonitor`, and
  `deploy/examples/` contains example objects that the tests load.
- `e2e/` is the end-to-end test that `make e2e` runs.
- `skills/` contains the [Agent Skills](https://agentskills.io/),
  written by hand from the code.
- `.claude-plugin/` makes the repository a plugin marketplace for
  [Claude Code](https://claude.com/product/claude-code) and
  [Codex](https://github.com/openai/codex). `plugin.json` is the
  [portable manifest](https://developers.openai.com/codex/plugins/build)
  that Codex prefers. Run `claude plugin validate .` after a change to
  the manifests.

## Conventions

- A change that alters a field, a reason, a default, or a command that a
  skill states changes that skill in the same commit.
- Tests run against fakes of the real servers: `kube_server_test.go`
  for the Kubernetes API, and `healthcheckstest` for Healthchecks. Use
  them, and `httptest` servers for probe targets. Do not add mocks.
- This repository is public. Use `example.com` and `example.net` in
  examples and tests, and keep the names of real hosts and services out
  of it.

## How work lands

Work lands on `main` with a linear history. The repository's ruleset
requires the CI job "All checks passed" on `main`, and lets the
repository's admins push straight to `main`.
[Dependabot](https://docs.github.com/en/code-security/dependabot)'s
pull requests for patch and minor updates merge on their own, by
squash, once that job passes. A major update waits for a person.

## Releases

Versions are calendar versions, `yyyy.mm.dd-nnn`, where `nnn` is a
three-digit serial within the day, starting at `001`. List today's tags
and take the next number:

```sh
git tag -l "$(date +%Y.%m.%d)-*"
```

A tag is the bare version, lightweight, not annotated.

A pushed tag is a release. `release.yaml` waits for the `ci.yaml` run
of the same commit to pass, then runs `docker buildx bake --push`. That
builds `ghcr.io/chrisguidry/healthchecks-operator` and pushes it under
the version and under `:latest`, with provenance and an SBOM.

`docker-bake.hcl` sets the platforms, the tags, and the OCI labels and
annotations of the image, so `docker buildx bake --load` on a
workstation builds the same image. A change to a label or an annotation
goes in that file, not in the `Dockerfile`.

Each version also publishes `deploy/` as the OCI artifact
`ghcr.io/chrisguidry/healthchecks-operator-deploy`, with the image set
to that version.

A push to `main` is a development build, versioned from the most recent
release tag plus a suffix: `2026.09.27-001-dev-003-abcdef01` is three
commits past `2026.09.27-001`, at commit `abcdef01`. A development build
never moves `:latest`. To run one, pin the manifests to the full commit
sha and the image to the build's version. The run's step summary prints
both lines.
