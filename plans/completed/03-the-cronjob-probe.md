# 03, The cronJob probe

Built on 2026-09-27. Keeping a `Check`'s place when its last reported Job
is deleted was built on 2026-09-29. Recorded on 2026-12-04 from
`plans/00-design.md`, where it described the system as built. The test
results were not recorded.

## cronJob

The operator reports each run of a CronJob in the `Check`'s namespace.

```yaml
cronJob:
  name: database-backup
```

- When a Job that the CronJob owns starts, the operator pings `/start`. When
  the Job gets the `Complete` condition, the operator pings success. When it
  gets the `Failed` condition, the operator pings `/fail`. The start ping
  lets Healthchecks record how long each run takes.
- The operator copies the CronJob's `schedule` and `timeZone` into the
  Healthchecks check's `schedule` and `tz`. A change to the CronJob changes
  the check on the next reconcile.
- The CronJob's pod template does not change. It needs no ping URL, no
  ConfigMap, and no `curl` container.
- The CronJob must keep at least one finished Job
  (`successfulJobsHistoryLimit` and `failedJobsHistoryLimit` of 1 or more),
  so the operator can find a run that finished while it was down. If either
  limit is 0, `Ready` is `False` and the message says why.
- The operator matches Jobs to the CronJob by owner reference.

## Restarts and missed runs

- For a `cronJob` check, the operator orders the CronJob's Jobs by
  creation time and then by name, and finds where `lastReportedJob` and
  `lastReportedJobCreated` fall in that order. It pings once for each
  finished Job after that place, in order. A backup that finished while
  the operator restarted still reports. The place stays the same after
  Kubernetes prunes `lastReportedJob` or a person deletes it, so a Job
  made before it is never reported a second time. A place that another
  CronJob owns does not count, and a Check that changes its CronJob
  reports only that CronJob's newest finished Job.

## Cron syntax

Healthchecks parses cron with [cronsim](https://github.com/cuu508/cronsim),
which accepts less than a CronJob does. cronsim rejects every `@` macro and
the `?` wildcard. Before it copies a CronJob's schedule, the operator
translates them:

| CronJob | Healthchecks |
| --- | --- |
| `@yearly`, `@annually` | `0 0 1 1 *` |
| `@monthly` | `0 0 1 * *` |
| `@weekly` | `0 0 * * 0` |
| `@daily`, `@midnight` | `0 0 * * *` |
| `@hourly` | `0 * * * *` |
| `?` in a day field | `*` |

If Healthchecks rejects a schedule after translation, `Ready` is `False`, and
the message is the text Healthchecks returned.

## Not in v1

- A probe kind that creates its own Job from a pod template.

## Sources

- cronsim, <https://github.com/cuu508/cronsim>, `main` on 2026-09-27, and
  the `check_schedule` validator in Healthchecks' `hc/api/views.py`: tested
  by hand, cronsim rejects `@daily`, `@hourly`, `@weekly`, `@monthly`,
  `@yearly`, `@annually`, `@midnight`, and `?`.
