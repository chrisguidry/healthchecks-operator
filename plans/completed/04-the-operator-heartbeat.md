# 04, The operator heartbeat

Built on 2026-09-27. Recorded on 2026-12-04 from `plans/00-design.md`,
where it described the system as built. The test results were not
recorded.

## Operator heartbeat

The operator pings a check of its own every minute. The heartbeat names a
`ClusterProject` and a slug in the operator's settings, and it does not use
a `Check`. The heartbeat pings only if the reconcile loop finished a pass in
the last two minutes. The 30-second ticker starts a pass even when nothing
changes, so a stuck loop stops the heartbeat.

When the operator stops, every check it pings goes down one grace period
later, and each sends its own alert. A red heartbeat check tells the reader
that those alerts share one cause. Point the heartbeat at a project on a
different Healthchecks instance from the one the operator watches, so that
it alerts when the cluster itself is down.
