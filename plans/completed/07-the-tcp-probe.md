# 07, The tcp probe

Built on 2026-10-10. Recorded on 2026-12-04 from `plans/00-design.md`,
where it described the system as built. The test results were not
recorded.

## tcp

The operator opens each connection in order on every interval. The check
pings success only if every connection meets its expectations, and it opens
every connection even after one fails.

```yaml
tcp:
  interval: 5m
  connections:
    - name: ssh
      address: example.com:22
      expect:
        bannerContains: "SSH-2.0-"
    - address: example.com:2222
      expect:
        closed: true
```

- `address` is `host:port`. A CRD pattern requires the port, and the
  prober refuses an address that `net.SplitHostPort` cannot split.
- With no expectation, the port must accept the connection.
- `bannerContains` is text that the server's first bytes must contain. The
  probe reads until the text appears, the server stops sending, 4 KiB
  arrive, or the probe timeout passes. A failure quotes the first 120 bytes
  of what arrived, so the reason tells one server's greeting from another's.
- `closed: true` passes a port that refuses the connection or does not
  answer, the two ways a firewall keeps a port shut. A host name that does
  not resolve fails, because it says nothing about the port. A CEL rule
  keeps `bannerContains` off a connection that expects the port closed.
- `name` labels a connection in a failure reason in place of its address.
- The Healthchecks timeout is `interval`, at least `1m`.

## Sources

- Go `net`, `avoidDNS` in `src/net/dnsclient_unix.go`, Go 1.27, read
  2026-10-10: the resolver refuses every `.onion` name without asking DNS,
  per RFC 7686, which the tcp probe's tests rely on.
