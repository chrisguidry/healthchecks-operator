# healthchecks-operator design

healthchecks-operator creates checks on a
[Healthchecks](https://healthchecks.io/) instance from
[Kubernetes](https://kubernetes.io/) resources, and it sends the pings
for most of those checks itself. Healthchecks is the hosted service at
healthchecks.io, and the same server is
[open source](https://github.com/healthchecks/healthchecks) for anyone
to run.

## Why

Healthchecks alerts when a check stops getting pings. Without this
operator, each monitored thing in a cluster needs three parts:

- something that creates the check and writes its ping URL where a
  workload can read it;
- a workload that probes the thing and pings that URL;
- a schedule in Healthchecks that someone keeps in step with the
  workload's schedule by hand.

With the operator, each monitored thing is one resource next to the
workload it watches. The operator creates the check, runs the probe, and
sends the ping. Only a workload that pings Healthchecks itself reads a
ping URL. It reads the URL from a `ConfigMap` that the operator writes,
or from the `Check`'s `status.pingURL`.

## Principles

- **The check's identity is its slug.** Every reconcile creates or
  updates the check by slug. A lost status, a reinstall, or a cluster
  rebuilt from git finds the same check and does not make a second one.
- **State lives in the resources' status and in Healthchecks.** A
  restarted operator and a new leader start the same way. The one
  exception is the wait after a hold, which a restart starts again.
- **The schedule comes from the thing being watched.** The operator
  derives a check's period from the probe or from the `CronJob`, so the
  two cannot disagree. Only a check whose workload pings it states a
  schedule, because the operator does not see that workload.
- **A person reads one reason in both places.** A failed probe's reason
  is the ping's body in Healthchecks and the message of the resource's
  condition in Kubernetes. A probe reports every target and every
  expectation that failed, so the reason shows whether one path fails
  or every path fails.
- **Grace decides when a person hears about a failure.** The operator
  records a failure that the next probe recovers from, and Healthchecks
  does not notify.
- **The project is the unit of connection.** Every Healthchecks API key
  belongs to one project, so the operator connects to projects, not to
  accounts.
- **Holds fail open.** A hold that cannot read its object, or that has
  matched for longer than its limit, pauses nothing.
- **A steady operator is quiet.** With nothing changing, it only probes
  and pings. It makes no writes to the API server and no calls to the
  Healthchecks management API.
- **Integrations belong to Healthchecks.** The operator names
  integrations and never creates them, because the Healthchecks API has
  no way to.

## Architecture

**The resources.** A `ClusterProject` connects to one Healthchecks
project with that project's API key. It is cluster-scoped, so a check
in any namespace can use it. Because a `ClusterProject` has no
namespace, the operator reads every API key from the operator's own
namespace. A `Check` is one check in that project and the probe that
feeds it. It lives in the namespace of the workload it watches.

**The control loop** reads every resource from in-memory copies that
watches on the API server keep current. It reconciles each check with
Healthchecks and writes status. It asks the API server directly only for
what a decision needs fresh, such as an API key.

**The probes** each return a pass or a failure with a reason, and never
call Healthchecks. The control loop decides which endpoint each result
pings. So a new kind of probe adds only a probe and its field on the
check resource.

**The Healthchecks client** creates, updates, pauses, and deletes checks
through the management API, and sends pings. It is a separate package,
with a fake Healthchecks server beside it for tests.

**Holds** watch one object that a `ClusterProject` names, and pause the
project's checks while a condition on that object matches. Planned
work, such as a rollout that reboots each node, can then fail checks
without notifying anyone.

**The heartbeat** pings a check of the operator's own while the control
loop runs. When the operator stops, the heartbeat check goes down with
every check the operator pings. The heartbeat tells a person that
those alerts share one cause.

**Leader election.** Two replicas run on different nodes. One of them
leads and does all the work. A new leader starts the way a restarted
operator does.
