# 08, The dns probe

Built on 2026-10-10. Recorded on 2026-12-04 from `plans/00-design.md`,
where it described the system as built. The test results were not
recorded.

## dns

The operator asks each question in order on every interval. The check
pings success only if every answer meets its expectations, and it asks
every question even after one fails.

```yaml
dns:
  interval: 5m
  queries:
    - server: 192.0.2.53
      lookup: www.example.com
      expect:
        answers: [192.0.2.10, 192.0.2.11]
    - server: 192.0.2.53
      lookup: 192.0.2.10
      type: PTR
```

- The probe builds each message with `golang.org/x/net/dns/dnsmessage`
  and sends it to `server` itself. Go's `net.Resolver` would add the
  pod's search domains to a name and read `/etc/hosts` first, so its
  answer could differ from the server's.
- `server` is `host` or `host:port`, and the port is 53 when it is absent.
  A host name in `server` resolves through the operator's own resolver.
- The probe asks over UDP, sends again after each third of the probe
  timeout, and reads past a reply with another message id. A reply with the
  truncated bit set makes it ask again over TCP, with each message's length
  in two bytes first.
- `type` is one of `A`, `AAAA`, `CNAME`, `NS`, `PTR`, and `TXT`, and the
  default is `A`. A `PTR` lookup that is an address becomes its reverse name
  under `in-addr.arpa` or `ip6.arpa`.
- The probe compares only the answer records of the question's type, so a
  CNAME on the way to an address is not an answer to an `A` question.
- With no expectation, the answer must hold at least one record of the
  type. `expect.answers` is the exact set. The probe writes addresses in
  their standard spelling, names in lower case with no final dot, and a
  `TXT` record's strings joined, and it writes the expected answers the same
  way, so `2001:0db8::0001` matches `2001:db8::1`.
- A response code other than `NOERROR` fails with its name as `dig` prints
  it, such as `NXDOMAIN` or `SERVFAIL`. A wrong set fails with the records
  that are missing and the ones that are unexpected.
- `name` labels a query in a failure reason in place of its lookup, type,
  and server.
- The Healthchecks timeout is `interval`, at least `1m`.

## Sources

- RFC 1035 section 4.2.2, <https://www.rfc-editor.org/rfc/rfc1035#section-4.2.2>,
  and RFC 7766, <https://www.rfc-editor.org/rfc/rfc7766>: a DNS message on
  TCP carries its length in two bytes first, and a client asks again over
  TCP when a UDP answer is truncated.
