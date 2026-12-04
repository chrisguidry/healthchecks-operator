# 02, The http and tls probes

Built on 2026-09-27. A failure reason that names every failed request and
every missed expectation was built on 2026-10-10. Recorded on 2026-12-04
from `plans/00-design.md`, where it described the system as built. The
test results were not recorded.

## http

The operator sends each request in order on every interval. The check pings
success only if every request meets its expectations. The operator sends
every request even after one fails, and checks every expectation of a
request even after one misses, so the reason tells "only the proxy path
fails" from "every path fails".

```yaml
http:
  interval: 5m
  requests:
    - url: http://example.com/
      expect:
        status: [301, 308]
        headers:
          Location: https://example.com/
    - url: https://example.com/
      expect:
        status: [200, 401]
        bodyContains: "Welcome"
    - url: https://proxy.example.net/
      tlsVerify: false
      headers:
        - name: Host
          value: example.com
        - name: Authorization
          valueFrom:
            secretKeyRef: { name: probe-token, key: header }
      expect:
        status: [200, 401]
        bodyContains: "Welcome"
```

- Requests do not follow redirects, so a redirect is something a request can
  expect. A request with `followRedirects: true` follows them, and holds
  the last response to its expectations, for a page that redirects to a
  sign-in page.
- `headers` is a list, in the shape of a container's `env`. Each entry has a
  `value` or a `valueFrom.secretKeyRef`. The Secret must be in the `Check`'s
  namespace.
- Go's `net/http` client takes the `Host` header from `Request.Host`, not
  from `Request.Header`. The prober copies a `Host` entry into
  `Request.Host`, so that `Host` is written like any other header.
- `name` labels a request in a failure reason in place of its URL, for a
  request whose URL does not say what it probes.
- The Healthchecks timeout is `interval`.
- `interval` must be at least `1m`. Healthchecks asks clients not to ping one
  check more than 5 times a minute.

## tls

The operator connects, completes a TLS handshake, and reads the leaf
certificate's expiry.

```yaml
tls:
  interval: 24h
  host: example.com:443
  minRemaining: 336h
```

`host` is `host` or `host:port`, and the port is 443 when it is absent.
The check fails if the certificate does not verify, or if less than
`minRemaining` remains before it expires. The Healthchecks timeout is
`interval`.

## Failure reasons

When a probe fails, the ping body is the reason, for example
`https://proxy.example.net/: status 502, want 200 or 401`. One target that
misses several expectations lists them all, joined with semicolons. When
more than one target fails, the reason starts with a count, such as
`2 of 3 requests failed`, and gives each failed target a line of its own.
Healthchecks keeps the first 100 kB of each ping body and shows it in the
check's log. The same text is the message of the `Passing` condition.

## Restarts and missed runs

- An `http`, `tls`, `tcp`, or `dns` probe that was due while the operator was down runs as
  soon as the operator starts.

## Probe interface

Each probe kind returns pass or fail with a reason. A probe does not call
Healthchecks. The `check_*.go` files send the pings. A new probe kind is a
new `probe_<kind>_*.go` group, one field on `Check`, and one entry in the
CEL rule.

## Sources

- Healthchecks Pinging API, <https://healthchecks.io/docs/http_api/>, read
  2026-09-27: `/start`, `/fail`, ping bodies up to 100 kB, and the limit of 5
  pings a minute for one check.
- Go `net/http`, `Request.Host` doc comment, Go 1.27: "For client requests,
  Host optionally overrides the Host header to send."
