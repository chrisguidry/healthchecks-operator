---
name: declare-a-check
description: "Declare a Check that makes one check in Healthchecks and feeds it: an http, tls, tcp, or dns probe on a timer, the runs of a CronJob, or a ping URL written into a ConfigMap for a workload that pings itself. Use when something in the cluster or on the network should alert when it stops working, when choosing which probe fits, or when setting grace, tags, channels, slug, or display name."
---

Before the first command, run `kubectl config current-context` and confirm that it names the cluster the person means.

# Declare a check

A `Check` is one check in [Healthchecks](https://healthchecks.io/) and
the probe that feeds it. Put it in the namespace of the workload it
watches. It names a `ClusterProject` that is `Ready` (see the
`connect-a-project` skill) and exactly one probe block. The operator
sets the check's period in Healthchecks from the probe, so you never
write the period twice.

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

`grace` is how long a failure may last before anyone hears about it.
When it is absent, it is `1h`, the web UI's default. The check goes
down when no probe passes within its interval plus `grace`.

The slug identifies the check in Healthchecks. The operator creates or
updates by slug, so a reinstall finds the checks it made before. When
you change `slug`, the operator deletes the check at the old slug, with
its history, and makes a new one. When you change `projectRef`, the
operator deletes the check from the old project before it creates it in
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

Requests do not follow redirects, so you expect a redirect like any
other status. `followRedirects: true` follows them and checks the last
response.

- A header takes `value`, or `valueFrom` to read a `Secret` in the
  `Check`'s namespace.
- `tlsVerify: false` skips certificate verification.
- `name` labels the request in the failure reason in place of its URL.

The operator sends every request even when one fails. The check passes
only when every request gets the status, headers, and body text it
expects. The failure reason names every request that failed and every
expectation it missed. The check's timeout in Healthchecks is
`interval`.

A followed redirect keeps a `Host` header only when its `Location` is
relative. The probe sends none of the request's headers to another
host, and it never follows a redirect from https to http. When a
response sets a cookie, the next request sends it back, so a sign-in
page that sets a cookie and redirects back works.

## tls

```yaml
  tls:
    interval: 24h
    host: example.com        # port 443 when absent
    minRemaining: 336h
```

The check fails when the certificate does not verify, or when less than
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

With no expectation, the port must accept the connection.
`bannerContains` reads the first bytes the server sends, for a protocol
where the server speaks first, such as SSH or SMTP. `closed: true`
passes when the port refuses or does not answer. You cannot combine it
with `bannerContains`.

A host name that does not resolve fails, even with `closed: true`,
because it says nothing about the port. The probe opens every connection even when one
fails, and the reason names every connection that failed.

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
domains and no hosts file. `type` is `A` by default, or `AAAA`,
`CNAME`, `NS`, `PTR`, or `TXT`. A `PTR` lookup takes an address, the
way `dig -x` does.

With no expectation, the answer must have at least one record of the
type. `answers` is the exact set, in any order. Addresses match in any
spelling, and names match in any case, with or without the final dot.
A `TXT` record's strings are joined.

A failure names the response code, such as `NXDOMAIN`, or the records
that are missing and unexpected. The probe asks over UDP up to three
times. It asks again over TCP when the answer is truncated.

## cronJob

```yaml
  cronJob:
    name: database-backup
```

The `CronJob` must be in the `Check`'s namespace, and the operator does
not change it. The operator pings `/start` when a `Job` starts, and
success or `/fail` when the `Job` finishes, so Healthchecks records how
long each run takes. The check's schedule and time zone in Healthchecks
come from the `CronJob`, translated as "Cron schedules" below shows.

Keep the `CronJob`'s `successfulJobsHistoryLimit` and
`failedJobsHistoryLimit` at 1 or more. The operator reads the finished
`Job`s to report a run that ended while the operator was not running.
When a limit is 0, `Ready` is `False` with the reason `CronJobHistory`.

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

Use a `ping` check for a workload that pings Healthchecks itself, such
as a `Deployment` that pings after its own backup, a script that sends
`/start` and `/fail` with a log as the body, or an application whose
settings take a ping URL. The operator creates the
check and writes its ping URL into the `ConfigMap`. It sends no ping and
runs no probe.

Set exactly one of `schedule` or `timeout`:

- `schedule` is a cron expression. It becomes the check's schedule in
  Healthchecks, translated the same way as a `CronJob`'s schedule.
  `timeZone` goes only with `schedule`, and is UTC when absent.
- `timeout` is a duration of at least `1m`, and it becomes the check's
  timeout.

The workload reads the URL from the `ConfigMap`:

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

Without `configMap`, the operator writes nothing. Read the URL from the
`Check`:

```sh
kubectl -n <namespace> get check <name> -o jsonpath='{.status.pingURL}'
```

The operator writes the `ConfigMap` in the `Check`'s namespace with
server-side apply. It labels it
`app.kubernetes.io/managed-by: healthchecks-operator` and gives it an
owner reference to the `Check`, so deleting the `Check` deletes it. The
operator takes over a `ConfigMap` that already exists the same way, for
example one that [Terraform](https://www.terraform.io/) wrote. To keep
that `ConfigMap`'s ping URL, see the `adopt-an-existing-check` skill.

- **Renaming the `ConfigMap`.** When `configMap` names another
  `ConfigMap`, or none, the operator writes the new one first, then
  deletes the one it wrote before. When the old one has keys the
  operator did not write, the operator removes only its own key, label,
  and owner reference.
- **Sharing a `ConfigMap`.** The operator does not write a `ConfigMap`
  that another object controls. The `Check` is not `Ready`, and the
  message names that object. So two `Check`s cannot share one
  `ConfigMap`.
- **Deleting the `Check`.** Deleting a `ping` `Check` deletes its check
  in Healthchecks. It also deletes its `ConfigMap` through the owner
  reference, even when the `ConfigMap` has keys that other writers set.
- **Recreating the `Check`.** A `Check` made again under the same name
  creates a new check with a new ping URL. Pods that are already running
  keep the old URL, and their pings go nowhere. Deleting the old `Check`
  deleted its `ConfigMap`, so a new pod that reads the `ConfigMap`
  cannot start until the operator writes the new one. To change a
  `ping` `Check`, edit it in place.

The operator does not see the workload's pings, so a `ping` check has
no `Passing` condition. Healthchecks shows whether the check is up.

## Cron schedules

Healthchecks parses cron with [cronsim](https://github.com/cuu508/cronsim).
It rejects every `@` macro and the `?` wildcard, which a `CronJob`
accepts. The operator translates them before it copies a `CronJob`'s
schedule or a `ping` check's `schedule`:

| `CronJob` | Healthchecks |
| --- | --- |
| `@yearly`, `@annually` | `0 0 1 1 *` |
| `@monthly` | `0 0 1 * *` |
| `@weekly` | `0 0 * * 0` |
| `@daily`, `@midnight` | `0 0 * * *` |
| `@hourly` | `0 * * * *` |
| `?` in a day field | `*` |

When Healthchecks rejects a schedule after translation, `Ready` is
`False`, and the message is the text that Healthchecks returned.

## When a probe fails

The operator pings the check's `/log` endpoint with a failed probe's
reason. Healthchecks records the reason and leaves the check up. The
check goes down only when no probe passes within its interval plus
`grace`, so a failure that the next probe recovers from never notifies.

A new `Check` is different. When its first result is a failure, the
operator pings `/fail`, and the check goes down at once. Healthchecks
does not time a check that has never had a success, so a `/log` ping
would leave the check in its `new` state for good.

Either way, the reason is the ping's body, and Healthchecks shows it in
the check's log:

```
https://proxy.example.net/: status 502, want 200
ssh: banner does not contain "SSH-2.0-", got "220 example.com ESMTP\r\n"
www.example.com A @192.0.2.53: missing 192.0.2.11; unexpected 192.0.2.12
example.com:443: certificate expires 2026-10-03T00:00:00Z, 6d left, want at least 14d
backup-29842019: BackoffLimitExceeded: Job has reached the specified backoff limit
```

When more than one request fails, the reason starts with a count and
gives each failed request its own line. A request that misses several
expectations lists them all:

```
2 of 3 requests failed
https://example.com/: status 500, want 200; body does not contain "Welcome"
the site through the proxy: status 502, want 200; body does not contain "Welcome"
```

The same reason is the message of the `Check`'s `Passing` condition.
For a `cronJob` check, `Passing` follows the last run that the operator
reported.

## Confirm it works

```sh
kubectl get checks -A -o wide
```

The `Reason` column shows only with `-o wide`. `Ready` is `True` with
the reason `Synced` once the check exists in Healthchecks, and
`status.slug` and `status.pingURL` name it. `Passing` shows the last
probe's result, with the failure reason as its message. For a check
that is not `Ready`, see the `troubleshoot` skill.
