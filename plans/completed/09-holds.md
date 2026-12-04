# 09, Holds

Built on 2026-10-19. Pausing a held check again after a failed pause was
built on 2026-10-19, resuming a held probe check with a probe from after
the hold on 2026-10-20, and waiting for a probe to pass before a hold
resumes its check as down, and leaving a person's `manual_resume` alone,
on 2026-11-02. Recorded on 2026-12-04 from `plans/00-design.md`, where it
described the system as built. The test results were not recorded.

## Holds

A `ClusterProject` can name a `hold`: an object, a condition in its
`status.conditions`, and a `maxDuration`. While the condition matches, the
operator pauses the project's checks. The use is planned work that fails
every check for a while, such as a rollout that reboots each node.

- The hold names the object by `apiVersion`, `resource`, `namespace`, and
  `name`. The resource is the plural an RBAC rule uses, so the operator needs
  no discovery request, and the installer writes the same word in the RBAC
  rule that grants the read.
- The operator watches the one object each hold names, selected by
  `metadata.name` in the object's namespace, so RBAC may grant it by
  `resourceNames`. The watch's first list runs in the watch's own
  goroutine with the watch's backoff, so a target the operator cannot list
  never holds up a pass. Until that list lands, the `Holding` condition
  stays as it was, so a restart during a rollout neither releases the hold
  nor starts its `maxDuration` again, and a restart writes no status and
  posts no Event for a hold that did not stand; the `maxDuration` still
  ends a hold whose object is never read. A hold with no condition yet,
  or one that says `TargetUnreadable`, says `TargetUnreadable`, with the
  list's error once there is one.
- A hold fails open. An object the operator cannot read or cannot find, a
  condition that does not match, and a hold past its `maxDuration` all pause
  nothing. After `maxDuration`, the `Holding` condition says `Expired` until
  the condition stops matching, so one long match holds once.
- `manual_resume` is a person's setting outside a hold: "Ignore the ping,
  stay in the paused state" in a check's filtering rules. The upsert omits
  it, which leaves it alone, for every check a hold has not paused, so a
  check a person paused with it set stays paused through every probe.
- At the start of a hold, the pass's upsert, or the same request again when
  the pass sent none, gives the check's status. The operator pauses each
  check that is not `down` or `paused`, with an upsert that sends
  `manual_resume: true` before the pause, so no ping between the two
  resumes it. A down check has notified already, and a person
  paused the other. `status.heldSince` on the `Check` records the pause,
  so an operator that restarts during a hold resumes only the checks it
  paused. It is set with `manual_resume`, before the pause, because only a
  check with `heldSince` gets `manual_resume: false` at the end; a check
  with `heldSince` whose pause did not land is paused again.
- With `manual_resume` set, a paused check records each ping as `ign` and
  keeps its status, a failure included. The probes go on, and their pings
  change nothing in Healthchecks.
- At the end, the upsert sends `manual_resume: false` to each check the
  hold paused, which is Healthchecks' default, and then one ping
  resumes each paused check. A timed probe runs at once, and the first
  success from a run that started after the hold resumes the check. A run
  that started inside the hold reports nothing. A failure after the hold
  goes to `/log`, which leaves the check paused, because the workloads a
  rollout restarted may still be starting when its condition stops
  matching. Once the check's interval plus its grace have passed since the
  hold ended, a failure goes to `/fail` and resumes the check as down, the
  time the check would have had with no hold. The wait is held in memory,
  so an operator that restarts during it starts it again. A cronJob
  check's ping is a failure, with the `Passing` condition's message as its
  body, when the latest run failed, and a success otherwise. A ping check's ping is a
  success. The operator does not call the resume endpoint, which
  makes the check `new`. A new check does not go down until a ping arrives,
  so a workload that stopped during the hold would never alert.
- A change from `paused` to `up` notifies no one, and a change to `down`
  notifies. A pause notifies no one.

## Sources

- Healthchecks pause, resume, and pings, `hc/api/views.py` (`pause`,
  `resume`, and the `manual_resume` field of `Spec`) and `hc/api/models.py`
  (`Check.ping`, `Check.get_status`, and `Flip.select_channels`) on `master`
  at `de5a633`, read 2026-10-19: a paused check with `manual_resume` records
  each ping as `ign`, the resume endpoint sets the status to `new` and clears
  `last_ping`, and no flip from `new` or `paused` to `up` notifies.
