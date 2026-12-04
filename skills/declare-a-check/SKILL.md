---
name: declare-a-check
description: "Declare a Check that makes one check in Healthchecks and feeds it: an http, tls, tcp, or dns probe on a timer, the runs of a CronJob, or a ping URL written into a ConfigMap for a workload that pings itself. Use when something in the cluster or on the network should alert when it stops working, when choosing which probe fits, or when setting grace, tags, channels, slug, or display name."
---

Before the first command, run `kubectl config current-context` and confirm that it names the cluster the person means.

# Declare a check

A `Check` is one check in [Healthchecks](https://healthchecks.io/) and the probe that feeds it. Put
it in the namespace of the workload it watches. It names a
`ClusterProject` that is `Ready` (the `connect-a-project` skill) and
exactly one probe block. The operator sets the check's period in
Healthchecks from the probe, so it is never written twice.

## Choose the probe

| Block | Use it for | The operator |
|---|---|---|
| `http` | A web endpoint, its status, headers, and body. | Sends each request in order every `interval`. |
| `tls` | A certificate that must not expire. | Connects to `host` every `interval` and checks the time left. |
| `tcp` | A port that must be open, or must stay shut, or a server banner. | Opens each connection in order every `interval`. |
| `dns` | What one DNS server answers for a name. | Asks each server every `interval`. |
| `cronJob` | A `CronJob` in the same namespace. | Pings `/start` when a `Job` starts and success or `/fail` when it ends. |
| `ping` | A workload that pings Healthchecks itself. | Creates the check and writes its ping URL to a `ConfigMap`. It sends no ping. |

Every `interval` is at least `1m`. The API server rejects a `Check` that
names no probe or more than one.

## Fields on every check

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
  tags: [website]
  grace: 15m
  # channels: [Email]     # replaces the project's channels for this check
  # description: ...
  # slug: example-website # default <namespace>-<name>
  # displayName: ...      # default <namespace>/<name>
  http: ...
```

`grace` is how long a failure may last before anyone hears about it,
and it is `1h` when absent, the web UI's default. A
failed probe goes to the check's `/log`, which records the reason and
leaves the check up. The check goes down only when no probe passes
within its interval plus `grace`, so a failure the next probe recovers
from never notifies. A check's very first result goes to `/fail`
instead, so a new check that fails from the start goes down at once.

The slug identifies the check in Healthchecks. The operator creates or
updates by slug, so a reinstall finds the checks it made before.
Changing `slug` later deletes the check at the old slug, with its
history, and makes a new one. Changing `projectRef` moves the check:
the operator deletes it from the old project before it creates it in
the new one.

Deleting a `Check` deletes its check in Healthchecks, with its history.

## http

```yaml
  http:
    interval: 5m
    requests:
      - url: http://example.com/
        expect:
          status: [301, 308]
          headers:
            Location: https://example.com/
      - name: the site through the proxy
        url: https://proxy.example.net/
        headers:
          - name: Host
            value: example.com
          - name: Authorization
            valueFrom:
              secretKeyRef: { name: probe-token, key: header }
        expect:
          status: [200]
          bodyContains: "Welcome"
```

Requests do not follow redirects, so a redirect is something to expect.
`followRedirects: true` follows them and checks the last response. A
header takes `value` or `valueFrom`, which reads a `Secret` in the
`Check`'s namespace. `tlsVerify: false` skips certificate verification.
`name` labels a request in the failure reason in place of its URL. The
operator sends every request even when one fails, and the check passes
only when all of them get the status, the headers, and the body text
they expect. The failure reason names every request that failed and
every expectation it missed. The check's timeout in Healthchecks is
`interval`.

A followed redirect keeps a `Host` header only when its `Location` is
relative, sends none of the request's headers to another host, and is
never followed from https to http. Cookies set along the way come back
on the next hop, for a sign-in page that sets a cookie and redirects
back.

## tls

```yaml
  tls:
    interval: 24h
    host: example.com        # port 443 when absent
    minRemaining: 336h
```

Fails when the certificate does not verify, or when less than
`minRemaining` is left before it expires.

## tcp

```yaml
  tcp:
    interval: 5m
    connections:
      - name: ssh
        address: example.com:22
        expect:
          bannerContains: "SSH-2.0-"
      - address: example.com:443
      - name: the old ssh port stays shut
        address: example.com:2222
        expect:
          closed: true
```

With no expectation, the port must accept. `bannerContains` reads the
first bytes the server sends, for protocols where the server speaks
first, such as SSH or SMTP. `closed: true` passes when the port
refuses or does not answer, and it cannot be combined with
`bannerContains`. A host name that does not resolve fails either way,
because it says nothing about the port. Like an `http` check, a `tcp`
check opens every connection even when one fails, and its reason names
every connection that failed.

## dns

```yaml
  dns:
    interval: 5m
    queries:
      - server: 192.0.2.53     # host or host:port, port 53 when absent
        lookup: www.example.com
        expect:
          answers: [192.0.2.10, 192.0.2.11]
      - name: the public answer
        server: 9.9.9.9
        lookup: www.example.com
        type: AAAA
      - server: 192.0.2.53
        lookup: 192.0.2.10
        type: PTR
        expect:
          answers: [www.example.com]
```

The probe asks the server exactly what is written, with no search
domains and no hosts file, so the check sees what that server answers. `type` is `A` (the default), `AAAA`, `CNAME`,
`NS`, `PTR`, or `TXT`; a `PTR` lookup takes an address, the way
`dig -x` does. With no
expectation, the answer must hold at least one record of the type. `answers` is
the exact set, in any order. Addresses match in any spelling, names
match in any case, with or without the final dot, and a `TXT` record's
strings are joined. A failure names the response code, such as
`NXDOMAIN`, or the records that are missing and unexpected. The probe
asks over UDP up to three times, and asks again over TCP when the
answer is truncated.

## cronJob

```yaml
  cronJob:
    name: database-backup
```

The `CronJob` is in the `Check`'s namespace and does not change. The
operator pings `/start` when a `Job` starts, and success or `/fail` when
the `Job` finishes, so Healthchecks records how long each run takes. The
check's schedule and time zone in Healthchecks are copied from it, with
the translation in "Cron schedules" below. Keep
its `successfulJobsHistoryLimit` and `failedJobsHistoryLimit` at 1 or
more: the operator reads the finished `Job`s to report a run that ended
while it was not running, and `Ready` is `False` with the reason
`CronJobHistory` when a limit is 0.

## ping

```yaml
  grace: 1h
  ping:
    configMap:
      name: database-backup-healthcheck
      key: HEALTHCHECK_URL     # the default
    schedule: "0 3 * * *"
    timeZone: America/New_York
```

Use a `ping` check for a workload that pings Healthchecks itself: a
`Deployment` that pings after its own backup, a script that sends `/start`
and `/fail` with a log as the body, or an application whose settings
take a ping URL. The operator creates the check and writes its ping URL
into the `ConfigMap`. It sends no ping and runs no probe.

Set exactly one of `schedule`, a cron expression, and `timeout`, a
duration of at least `1m` that becomes the check's timeout. `schedule`
becomes the check's schedule in Healthchecks, with the same translation
that a `CronJob`'s schedule gets. `timeZone` goes only with `schedule`,
and is UTC when absent. The workload reads the URL from the `ConfigMap`:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: database-backup
  namespace: example
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: backup
          image: registry.example.com/database-backup
          command: [sh, -c, 'backup.sh && curl -fsS "$HEALTHCHECK_URL"']
          envFrom:
            - configMapRef:
                name: database-backup-healthcheck
```

Without `configMap`, the operator writes nothing, and you read the URL
with
`kubectl -n <namespace> get check <name> -o jsonpath='{.status.pingURL}'`.

The `ConfigMap` is in the `Check`'s namespace. The operator writes it with
server-side apply, labels it
`app.kubernetes.io/managed-by: healthchecks-operator`, and gives it an
owner reference to the `Check`, so it is deleted when the `Check` is
deleted. A `ConfigMap` that already exists, for example one that [Terraform](https://www.terraform.io/)
wrote, is taken over the same way; the `adopt-an-existing-check` skill
covers keeping its ping URL.

- **Renaming the `ConfigMap`.** When `configMap` names another `ConfigMap`,
  or none, the operator writes the new one first, then deletes the one
  it wrote before. If that one holds keys the operator did not write,
  the operator removes only its key, its label, and its owner reference.
- **Sharing a `ConfigMap`.** A `ConfigMap` that another object controls is
  not written: the `Check` is not `Ready`, and the message names that
  object. So two `Check`s cannot share one `ConfigMap`.
- **Deleting the `Check`.** Deleting a `ping` `Check` deletes its check in
  Healthchecks and its `ConfigMap`, through the `ConfigMap`'s owner
  reference, even when the `ConfigMap` holds keys other writers set.
- **Recreating the `Check`.** A `Check` made again under the same name
  creates a new check with a new ping URL. Pods that are already running
  keep the old URL, and their pings go nowhere. A new pod that reads the
  `ConfigMap` does not start until the operator writes the new `ConfigMap`.
  To change a `ping` `Check`, edit it in place.

The operator does not see the workload's pings, so a `ping` check has no
`Passing` condition. Healthchecks shows whether the check is up.

## Cron schedules

Healthchecks parses cron with [cronsim](https://github.com/cuu508/cronsim),
which rejects every `@` macro and the `?` wildcard that a `CronJob`
accepts. Before it copies a `CronJob`'s schedule or a `ping` check's
`schedule`, the operator translates them:

| `CronJob` | Healthchecks |
| --- | --- |
| `@yearly`, `@annually` | `0 0 1 1 *` |
| `@monthly` | `0 0 1 * *` |
| `@weekly` | `0 0 * * 0` |
| `@daily`, `@midnight` | `0 0 * * *` |
| `@hourly` | `0 * * * *` |
| `?` in a day field | `*` |

If Healthchecks rejects a schedule after translation, `Ready` is `False`,
and the message is the text Healthchecks returned.

## When a probe fails

A failed probe goes to the check's `/log`, and the check goes down only
when no probe passes within its interval plus `grace`. A `Check`'s first
result goes to `/fail` instead, and takes the check down at once:
Healthchecks does not time a check that has never had a success, so a
log would leave a new check that fails from the start in its `new` state
for good.

Either way, the reason is the ping's body. Healthchecks shows it in the
check's log:

```
https://proxy.example.net/: status 502, want 200
ssh: banner does not contain "SSH-2.0-", got "220 example.com ESMTP\r\n"
www.example.com A @192.0.2.53: missing 192.0.2.11; unexpected 192.0.2.12
example.com:443: certificate expires 2026-10-03T00:00:00Z, 6d left, want at least 14d
backup-29842019: BackoffLimitExceeded: Job has reached the specified backoff limit
```

When more than one request fails, the reason starts with a count and
gives each failed request a line of its own. One request that misses
several expectations lists them all:

```
2 of 3 requests failed
https://example.com/: status 500, want 200; body does not contain "Welcome"
the site through the proxy: status 502, want 200; body does not contain "Welcome"
```

The same reason is the message of the `Check`'s `Passing` condition. For
a `cronJob` check, `Passing` follows the last run the operator reported.

## Confirm it works

```sh
kubectl get checks -A -o wide
```

The `Reason` column shows only with `-o wide`. `Ready` is `True`
with the reason `Synced` once the check exists in
Healthchecks; `status.slug` and `status.pingURL` name it. `Passing`
shows the last probe's result, and its message is the failure reason
the check's log in Healthchecks also shows. The `troubleshoot` skill
covers a check that is not `Ready`.
