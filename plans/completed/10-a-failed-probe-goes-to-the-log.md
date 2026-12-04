# 10, A failed probe goes to the log

Built on 2026-10-24. Recorded on 2026-12-04 from `README.md`. The test
results were not recorded.

The problem, from the commit that built it: a probe pinged `/fail` on
every failed run, and Healthchecks marks a check down on `/fail` whatever
its grace. One timed-out request, such as a minute-long network blip
between the probe and its target, took the check down and notified, and
the next probe brought it back up.

## When a probe fails

A failed probe does not take the check down at once. The operator sends
the reason to the check's `/log` endpoint, which records it in the
check's log and leaves the check's status alone. The check goes down
only when no probe passes within its interval plus its `grace`, so a
brief failure that the next probe recovers from never notifies. Set
`grace` to how long a failure may last before you want to hear about
it.

A Check's first result goes to `/fail` instead, and takes the check
down at once. Healthchecks does not time a check that has never had a
success, so a log would leave a new check that fails from the start in
its `new` state for good. After a hold, the operator times the check
itself (see [09](09-holds.md)).

Either way, the reason is the ping's body. Healthchecks shows it in the
check's log:

```
https://proxy.example.net/: status 502, want 200
ssh: banner does not contain "SSH-2.0-", got "220 example.com ESMTP\r\n"
www.example.com A @192.0.2.53: missing 192.0.2.11; unexpected 192.0.2.12
example.com:443: certificate expires 2026-10-03T00:00:00Z, 6d left, want at least 14d
backup-29842019: BackoffLimitExceeded: Job has reached the specified backoff limit
```

When more than one request fails, the reason starts with a count and gives
each failed request a line of its own. One request that misses several
expectations lists them all:

```
2 of 3 requests failed
https://example.com/: status 500, want 200; body does not contain "Welcome"
the site through the proxy: status 502, want 200; body does not contain "Welcome"
```

The same reason is the message of the `Check`'s `Passing` condition. For a
`cronJob` check, `Passing` follows the last run the operator reported. A
`ping` check has no `Passing` condition.
`kubectl get checks -A` lists every check with its probe kind and its `Ready`
and `Passing` state.
