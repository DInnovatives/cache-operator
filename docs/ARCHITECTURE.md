# Architecture

valkey-vm-operator runs Valkey on plain cloud VMs in your own account, with AWS EC2 first. It
creates groups of Valkey machines, keeps them healthy, fails over when a primary dies, replaces
machines that break and resizes groups by swapping machines, without Kubernetes.

Valkey here may be a cache or the main copy of your data. The rules below assume the data
matters: they would rather stop writes than promote a machine that is missing some.

This document explains how the parts fit together and what happens during a failover, a repair,
a resize and a retire.

## The big picture

An installation lives in one cloud account and one region, and manages any number of groups. A
group runs in one of two modes:

- **standalone**: one primary and its replicas, with cluster mode off;
- **cluster**: any number of shards, each with one primary and its replicas.

In short:

1. The **controller** holds the record of what should exist, launches machines and replaces
   the ones that break.
2. Every **data machine** runs Valkey and a **helper** next to it. The helper owns everything
   on its machine: the DNS name, the Valkey config, and the rules that keep a stale replica
   from being promoted.
3. Three **witnesses**, one per availability zone, decide every failover that Valkey can't
   decide by itself.
4. Apps talk to Valkey directly. valkey-vm-operator is never in the data path.

Only Valkey 9.x is supported (for now).

## Components

| Component | Runs on | What it does |
|---|---|---|
| Controller | 2 copies; on AWS, ECS Fargate | Stateless. Keeps its records in the store, launches and retires machines, repairs groups. |
| Data machine | One VM per node; on AWS, one EC2 instance | Runs Valkey. Launched with a direct call to the cloud's launch API, never by an Auto Scaling group or its equivalent. |
| Helper | Every data machine | Creates the machine's DNS record, writes the Valkey config, starts and stops Valkey, runs the safety rules and carries out failovers the witnesses grant. |
| Witness | Three small VMs, one per zone | Runs Valkey Sentinel and a witness helper. Votes on failovers, 2 of 3. |
| `valkey-vm` | Your laptop or CI | Applies group specs, shows status, and runs the manual recovery commands. |

### Controller

The controller is the only thing that launches or terminates machines. Each pass over a group:

1. Reads the group's spec and its records.
2. Lists the group's machines by tag and compares them with the records.
3. Launches the machines the spec asks for and that don't exist yet, through a launch lock so
   that two controller copies never launch the same slot twice. In cluster mode it spreads the
   primaries across the three zones.
4. Starts a repair for a machine that has been unreachable for longer than the repair window.
5. Moves retiring machines through two-key retire, and terminates them once both keys match.

Two copies run at the same time, and a lease in the store decides which one acts. The controller
never touches Valkey's data and never takes part in a failover.

Groups are not launched by an Auto Scaling group because a Valkey machine isn't throwaway. It
holds data and owns part of the keyspace. A replacement comes back empty with a new address and
has to copy the data before it can be trusted, and an Auto Scaling group would happily scale in
a data machine.

### Helper

The helper is a small Go program on every data machine. It takes no remote commands. It only
reads the task rows for its own machine, and it acts on what it sees locally and from the
witnesses. On every pass it:

1. Makes sure the machine's DNS record exists (create only, at first start).
2. Writes the Valkey config, with the fixed settings and the fence (see
   [Fencing and the write limit](#fencing-and-the-write-limit)).
3. On a primary, works out `min-replicas-to-write` and sets it.
4. On a replica, checks how long it has been since it last heard from its primary, and fences
   itself when that is too long.
5. On a cluster-mode replica that the witnesses have granted a takeover, runs
   `CLUSTER FAILOVER TAKEOVER`.
6. Picks up its task rows, such as "retire this machine" or "lift the fence".

Only the helper starts Valkey. After a reboot or a crash it keeps Valkey stopped until a primary
has been chosen without it, then lets the machine join as a fenced replica. An old primary that
comes back can never take writes behind everyone's back.

### Witnesses

Valkey has two ways to fail over, and neither covers every group:

- Outside cluster mode, a primary and its replicas never promote anyone by themselves. Valkey's
  answer is Sentinel.
- In cluster mode, the primaries vote among themselves. A shard's replica is promoted only when
  a majority of all slot-owning primaries agree. A cluster with one or two shards can't reach
  that majority once a primary dies, and neither can a bigger cluster that loses most of its
  primaries at once.

The witnesses fill both gaps with one mechanism: three voters, one per zone, that decide 2 of 3.
Data machines never vote, so a dead or cut-off data machine never decides its own failover, and
losing one zone still leaves two witnesses to agree.

Each witness runs:

- **Valkey Sentinel**, which watches and fails over standalone groups. Apps in standalone groups
  ask the witnesses for the current primary, as with any Sentinel setup.
- **A witness helper**, which handles cluster mode. Sentinel can't do this part, because
  `REPLICAOF` is refused in cluster mode. The witness helper watches each shard's primary and
  grants a takeover when the cluster can't vote for itself (see
  [Life of a failover](#life-of-a-failover)).

One set of witnesses serves every group in the installation.

## Code layout

The code has three layers. Each one may import only the layers below it.

| Layer | Holds | May import |
|---|---|---|
| `valkeyops/` | Valkey commands and reply parsing: replication state, Sentinel, cluster state, cluster join and remove, failover commands, atomic slot migration. | The Go standard library, valkey-go, logr, semver, x/sync. Nothing from any cloud, any store, Kubernetes or the rest of this project. |
| `core/` | Every decision in this document: witness grants, fences, the write limit, repair and retire, resize order, zone placement, the group spec and its checks. | The Go standard library. It reaches Valkey, the cloud and the store only through interfaces. |
| `adapters/` | One implementation per backend: `fake` and `docker` for tests, `ec2` as the first cloud, `dynamodb` as the first store. | Their SDKs and `core/`. |

`cmd/` builds the controller, the helper, the witness helper and `valkey-vm` from these.

A test runs `go list -deps` on `valkeyops/` and `core/` and fails on any import outside their
lists. This is what keeps the Valkey layer free of Kubernetes and of any cloud, so it can later
be offered to valkey-operator or valkey-io (see
[Relation to valkey-operator](#relation-to-valkey-operator)).

### The Valkey layer

`valkeyops` does what it's told and returns facts and errors. It never decides. "Which replica
has the highest offset" is a query in `valkeyops`. "Promote it" is a decision in `core`. Every
wait in it ends when the caller's context ends. It has no wrapper for a command that valkey-go
already sends in one line.

The main functions, by area:

- **Client:** `ClientOptions`, `NewPool`, `IsWrongPass`, `IsLoading`, `ServerVersion`.
- **Replication:** `ReplicationInfo`, `ReplicaReady`, `WaitForRole`.
- **Sentinel:** `SentinelMonitor`, `SentinelRemove`, `SentinelReset`, `SentinelPrimary`,
  `SentinelReplicas`.
- **Cluster state:** `GetClusterState` and its queries (`HasFailoverQuorum`,
  `IsNodeFailedByMajority`, `BestReplicaOf`, and others), `HighestOffsetReplica`.
- **Cluster changes:** `IsEmptyNode`, `MeetAndWait`, `SetConfigEpoch`, `AddSlotRanges`,
  `ReplicateAndWait`, `ForgetEverywhere`, `Failover` (graceful, force or takeover),
  `PlanRebalanceMove`, `PlanDrainMove`, `ReadyToMove`, `MigrateSlotsAtomic`, `SlotMigrationState`.

The Sentinel and replication functions come first, for standalone groups. The cluster functions
come with cluster mode. The pure parts are then copied from valkey-operator's `internal/valkey`,
with their licence headers and tests. The join and remove sequences are ported from
valkey-operator and from `valkey-cli.c`.

The tool does not run `valkey-cli --cluster` (see
[Relation to valkey-operator](#relation-to-valkey-operator)). A person may run
`valkey-cli --cluster fix` by hand, with the controller paused, as a last resort.

### Cloud adapter

The cloud adapter is a set of small interfaces. EC2 and its neighbours are the first
implementation. `fake` and `docker` implement them too, so the decisions run on a laptop with
no cloud.

| Interface | Functions | On AWS |
|---|---|---|
| Machines | `Launch(slot, spec)` (once per slot, through the launch lock), `List(group)` (each machine with its state and tags), `Tag(machine, key, value)`, `Terminate(machine)` (only a machine tagged `retired`) | EC2 |
| Names | `Create(name, address)` (create only), `Delete(name)`, `Resolves(name)` | Route 53 |
| Blobs | `PutOnce(key, data, checksum)`, `Get(key)` | S3 with the user's KMS key |
| Keys | `Sign(group, request)` | KMS |
| Identity | `EnsureGroupIdentity(group)` | IAM |
| Alerts | `Send(event)` | SNS, CloudWatch |

There is no "stop machine" call. The design never stops a data machine. It retires it, and a
machine that stops by itself is treated like one that died.

"Is it ready" is two questions. `List` says whether the VM is running. The helper says whether
Valkey on it has loaded and can be promoted. Only the second one counts for safety.

Some rules in this document are enforced by the cloud's permission system, not only by the code:
the controller can't lift a fence, and it can terminate only a `retired` machine. A cloud
adapter must give the same refusals. If it can't, that cloud isn't supported.

### Store adapter

The store holds the records, the task rows and the controller's lease.

| Functions | Meaning |
|---|---|
| `Get(key)` | One record and its version. |
| `Put(record, ifVersion)` | Write only if the version is still the one read. This is what makes two controller copies safe. |
| `List(prefix)` | All records of a group, or all task rows of one machine. |
| `AcquireLease(name, holder, ttl)`, `RenewLease(...)` | The controller's single-writer lease. |

DynamoDB is the first implementation. It needs no database server, it survives the loss of a
zone, and IAM can limit each helper to its own machine's task rows. A SQL store would fit the
same interface. Whether it comes first is open (see [Open questions](#open-questions)).

## Relation to valkey-operator

[valkey-operator](https://github.com/valkey-io/valkey-operator) runs Valkey on Kubernetes. This
project does the same job on VMs. The two differ in where the code runs and in who decides a
failover:

- **Same:** both send Valkey commands with valkey-go, use Valkey 9 atomic slot migration, and
  read the cluster as one scraped snapshot. The group spec mirrors `ValkeyCluster` for the fields
  that mean the same thing.
- **Different:** valkey-operator's controller decides a takeover itself when the cluster can't
  vote. Here three witnesses decide, 2 of 3, and the controller never takes part. So the decision
  code isn't shared.
- **Shared code:** only the Valkey layer. Today that means copying. valkey-operator's Valkey code
  is under `internal/`, which other Go modules can't import, and its replication and Sentinel
  code isn't merged yet. Once `valkeyops` has run in production, the plan is to ask
  valkey-operator whether one public package should serve both projects. The answer is open.

## Who writes what

Every piece of state has exactly one writer. This is what lets the controller be down, or
wrong, without breaking a running group.

| State | Written by | Notes |
|---|---|---|
| Group spec | `valkey-vm` | The desired state. |
| Records in the store | The controller, under its lease | What exists and what is retiring. |
| A machine's DNS record | That machine's helper creates it, the controller deletes it | Nobody ever changes a record to point somewhere else. |
| Valkey config file | The helper | Rewritten before every start. |
| `min-replicas-to-write` | The primary's helper | Worked out fresh on every pass, from its own lookups. |
| Fence | The helper, or a person through `valkey-vm group recover` | `replica-priority 0` in standalone mode, `cluster-replica-no-failover yes` in cluster mode. The controller's cloud role can't lift a fence. |
| Takeover grant | The witness helpers, 2 of 3 | One grant per shard and failover. Only the granted replica's helper runs `TAKEOVER`. |
| `retired` tag | The machine's helper | The controller terminates only tagged machines. |

## Naming

Each machine gets one DNS name when it's launched, and the name never moves to another machine.
In standalone mode the witnesses run with `resolve-hostnames yes` and `announce-hostnames yes`,
so every replica is known by its own name and an answer to "who is the primary" is a name, not an
address. In cluster mode each node announces its own name, and `MOVED` redirects carry it.

A name never moves because a moved name can get a stale machine promoted. If a slot's name moves
from an old replica to its replacement while the old replica is still connected to the
witnesses, the witnesses keep the old machine under that name. They only look a name up again
when its link drops. If the primary then dies, they promote the old machine, and every write
since it was cut off is gone. With one name per machine the witnesses see the replacement as a
new replica and can't mix the two up.

A new machine whose name doesn't resolve yet is **name waiting**. It copies data, but it stays
fenced and doesn't count toward the write limit. A repair isn't finished until the name
resolves.

Groups also get stable endpoint names, so an app can connect to one name:

| Endpoint | Points to |
|---|---|
| witness list | The three witnesses, which name the primary of a standalone group. |
| primary | The current primary of a standalone group. Only the new primary's helper moves it, and only when 2 of 3 witnesses name it. |
| reader | Every machine in the group, for reads. |
| discovery | The way into a cluster-mode group. |

## Fencing and the write limit

Valkey's own failover does most of the work. These rules close the gaps where it can promote a
replica that doesn't have the latest writes, or where an old primary can keep taking writes.

**Fixed settings.** These are the same for every group and are not spec fields:

| Where | Setting | Value |
|---|---|---|
| Witnesses | `down-after-milliseconds` | 5000 |
| Witnesses | `failover-timeout` | 20000 |
| Data machines | `min-replicas-to-write` | 1 (raised by the helper, see below) |
| Data machines | `min-replicas-max-lag` | 10 |

**Start fenced.** Every data machine starts fenced, so it can't be promoted: with
`replica-priority 0` in standalone mode, and `cluster-replica-no-failover yes` in cluster mode.
The helper writes the fence into the config before every start, because a failover may rewrite
the file. It lifts the fence only when the machine has finished loading and its own name resolves
to its own address. A fenced cluster replica still accepts `TAKEOVER`, so the helper also refuses
a takeover grant while its machine is fenced.

**Count only replicas that can be promoted.** Valkey counts every connected replica toward
`min-replicas-to-write`, including one that is still loading or fenced. The primary could then
keep acknowledging writes because of a replica that can never be promoted. So the primary's
helper sets `min-replicas-to-write` to the configured value plus the number of replicas that the
primary counts but that can't be promoted yet: not shown by 2 of 3 witnesses in standalone mode,
fenced in cluster mode. It goes back down when they can. A helper that can reach fewer than 2
witnesses keeps the number where it is.

**Fence on silence.** A replica that has heard nothing from its primary for 20 seconds fences
itself, so a replica that has been cut off for a while can't be promoted. In standalone mode
there is one exception: when the witnesses saw the primary answering at about the time the
replica last heard from it, the primary has just died, and the replica is as up to date as
anyone.

**After a failover.** In standalone mode, a name-waiting machine that is further ahead than the
new primary by more than the lag limit doesn't follow it. It stays apart for a person to look at,
so its extra writes aren't thrown away by a resync.

## Life of a failover

### Standalone

1. The primary dies.
2. After `down-after-milliseconds`, the witnesses mark it down and agree, 2 of 3.
3. They pick an unfenced replica that is shown and in step, and promote it.
4. Apps that ask the witnesses get the new primary's name and reconnect to it.
5. The new primary's helper sees its role change and works out `min-replicas-to-write` again.
6. The other replicas follow the new primary. The controller notices the dead machine on its
   next pass and starts a repair.

With a second machine in step, writes are back within 30 seconds when the first try succeeds. A
two-machine group has no second replica to fall back on. When its replica is gone, the primary
stops taking writes until a new replica is shown. That's the write limit doing its job.

### Cluster mode

1. A shard's primary dies.
2. If a majority of the slot-owning primaries can still be reached, Valkey's own vote promotes
   the best replica. The witnesses don't take part.
3. If that majority is gone, which always happens when a one- or two-shard cluster loses a
   primary, the replicas' helpers ask the witnesses for a takeover grant.
4. Each witness helper gives one grant per shard and failover, after it has seen the primary
   unreachable for longer than `cluster-node-timeout`. It grants the unfenced replica with the
   highest replication offset.
5. The replica whose helper holds 2 of 3 grants runs `CLUSTER FAILOVER TAKEOVER` and becomes the
   shard's primary. `TAKEOVER` skips Valkey's vote and takes a new config epoch, so the new
   primary wins once the old one comes back.
6. The rest of the cluster learns the change through gossip. Clients follow `MOVED` redirects to
   the new primary's name.

Two things stop an old primary that is still alive behind a network cut from taking writes for
long. A primary that can't reach a majority of the slot-owning primaries sets its cluster state
to `fail` and stops serving. A one-shard cluster has no other primary to lose touch with, so
there the write limit does the job: once the replicas follow the new primary, the old one has no
replica in step and stops taking writes after `min-replicas-max-lag`.

Because the controller spreads primaries across the three zones, losing one zone never takes a
majority of a cluster with three or more shards, and the witnesses stay out of the way.

## Life of a repair

1. The controller sees that a machine has been unreachable for longer than the repair window,
   from both the witnesses and the other machines' helpers.
2. It launches a replacement into the same slot. It doesn't wait for the old machine to be
   retired, and it doesn't assume the old machine is dead.
3. The replacement's helper creates its DNS record and starts Valkey fenced.
4. The replacement copies the data from the primary.
5. When the load has finished and its name resolves, the helper lifts the fence.
6. Once the replica can be promoted, the primary's helper counts it and lowers
   `min-replicas-to-write` again.
7. The old machine goes through two-key retire.

Repair is refused when it looks like the controller's view is wrong rather than the machines:

- many machines in one zone look dead at once (a person has to declare the zone lost);
- many groups look broken at once (repair stops and alerts);
- the controller has just started or been upgraded (it watches for one pass before acting);
- records are missing or older than the machines (the controller goes read-only).

Machines that the records don't know about are listed, never terminated.

## Life of a resize

A machine is never resized in place. A resize is a blue/green swap built from the steps above:

1. The spec changes the machine size.
2. The controller launches a replica of the new size for each old machine, as in a repair.
3. Each new replica copies the data, lifts its fence and is counted toward the write limit.
4. Each primary hands over to a new replica in a planned switch-over.
5. The old machines go through two-key retire, one at a time.

Open: who starts the planned switch-over in step 4. The controller never takes part in a
failover, so it is likely a task row for a helper, but this isn't designed yet. Also open: the
order and pacing across shards in cluster mode.

## Retiring a machine

A machine is terminated only when two independent parties agree:

1. The controller marks the machine as retiring in its records.
2. The machine's helper checks that Valkey on it is not a primary and that its replacement can be
   promoted. It then stops Valkey and sets the `retired` tag.
3. The controller terminates the machine only if its record and the tag match. The cloud's
   permission policy only allows terminating a machine with the `retired` tag.
4. The controller deletes the machine's DNS record. For a standalone group, each witness's helper
   then resets its own Sentinel, one at a time, to forget the old machine. For a cluster-mode
   group, the nodes are told to `CLUSTER FORGET` it.

A bug or a stale view in the controller alone can't take down a primary.

## Recovering by hand

Some combinations of failures end with writes stopped and nobody promoted, for example when the
primary dies together with the only replica that was in step. The other choice would be to promote
a machine that may be missing writes, and only a person can decide whether losing those writes is
better than staying down.

`valkey-vm group recover --dry-run` prints each machine's role, replication offset and fence,
whether it can be promoted, and which machine has the most data. Without `--dry-run`, it writes a
task row that lifts the fence on the one machine you name. The helpers raise alerts for a write
stop, a fence and a primary that no witness watches, and these alerts work while the controller
is down.

## Group spec

A group is one YAML file. Its shape mirrors valkey-operator's `ValkeyCluster`, so a config moves
between Kubernetes and VMs with little translation, but it has its own kind:

```yaml
apiVersion: valkey-vm-operator.example/v1alpha1   # group string: open, waits on the name
kind: Group
metadata:
  name: orders
spec:
  mode: cluster          # or standalone
  shards: 2              # always 1 in standalone mode
  replicasPerShard: 2
  version: "9.2.1"
  machine:
    instanceType: r7g.large   # cloud-specific
  writeLimit:
    minReplicas: 1
    maxLagSeconds: 10
  config:
    maxmemory-policy: noeviction
  backup:
    bucket: my-bucket
    restoreProof: weekly
```

`valkey-vm spec check` refuses settings that the helper owns, such as `replica-priority`,
`cluster-replica-no-failover` or `min-replicas-to-write` inside `config`, since one line there
could switch off a safety rule.
