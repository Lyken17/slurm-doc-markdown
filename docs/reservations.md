# Slurm Workload Manager - Advanced Resource Reservation Guide

# [Slurm Workload Manager](/)

## Navigation

[Slurm Workload Manager](/)

Version 26.11

* About

  + [Overview](overview.md)
  + [Release Notes](release_notes.md)
* Using

  + [Documentation](documentation.md)
  + [FAQ](faq.md)
  + [Publications](publications.md)
* Installing

  + [Download](https://www.schedmd.com/download-slurm/)
  + [Related Software](related_software.md)
  + [Installation Guide](quickstart_admin.md)
* Getting Help

  + [Mailing Lists](mail.md)
  + [Support and Training](https://www.schedmd.com/slurm-support/our-services/)
  + [Troubleshooting](troubleshoot.md)

# Advanced Resource Reservation Guide

Slurm has the ability to reserve resources for jobs
being executed by select users, QOS levels, partitions, and/or accounts.

## Contents

* [Overview](#overview)
* [Access to Reserved Resources](#resource_access)
* [Reservation Management](#management)
  + [Reservation Creation](#creation)
  + [Reservation Use](#use)
  + [Reservation Modification](#modification)
  + [Reservation Deletion](#deletion)
* [Reservation Access Control](#access_control)
* [Special Reservation Flags](#special_types)
  + [OVERLAP](#overlap)
  + [MAINT](#maint)
  + [Recurring](#recurring)
  + [TIME\_FLOAT](#time_float)
  + [ANY\_NODES / LICENSE\_ONLY](#any_nodes)
  + [REPLACE](#replace)
  + [FLEX](#flex)
  + [MAGNETIC](#magnetic)
  + [PURGE\_COMP](#purge)
* [Reservation Accounting](#account)
* [Prolog and Epilog](#pro_epi)
* [Limitations](#limitations)

## Overview

An advanced resource reservation identifies the resources in that reservation,
a time period during which the reservation is in place, and access controls
identifying the jobs that can access the reserved resources. The resources which
can be reserved include nodes, cores, GRES, licenses, and burst buffers.
A reservation that contains nodes, cores, or GRES is associated with one
partition, and cannot span resources over multiple partitions. The only
exception is when the reservation is created on specific nodes.

Reservations can be created, updated, or deleted using the **scontrol**
command. By default, these operations are only available to
[privileged users](scontrol.md#SECTION_AUTHORIZATION). (See the
[scontrol man page](scontrol.md#SECTION_RESERVATIONS---SPECIFICATIONS-FOR-CREATE-AND-UPDATE-COMMANDS) for a full list of fields relating to reservations.)
The **scontrol** and **sview** commands can be used to view reservations.
Additionally, root and the configured **SlurmUser** have access to all
reservations, even if they would normally not have access.
Other privileged users can modify reservations to give themselves access.

## Access to Reserved Resources

Creating a reservation prevents any jobs from using the reserved resources
unless they run within the reservation (see [Reservation Use](#use)
and [Access Control](#access_control) sections). Jobs inside the
reservation will be able to use any of the reservation's reserved resources plus
licenses and burst buffers that are not in any reservation.
(If the [FLEX](#flex) flag is set, they may also use unreserved
resources of all other types.) This special handling eliminates the need to
explicitly put licenses or burst buffers into every reservation created.
Note that if multiple reservations exist in the system, then jobs inside one
reservation will be outside all other reservations.

|  |  |  |
| --- | --- | --- |
|  | **Nodes, node-specific resources** | **Licenses, burst buffers** |
| Jobs inside reservation | only reserved resources | reserved + unreserved resources |
| Jobs outside reservation | no reserved resources | no reserved resources |

## Reservation Management

### Reservation Creation

A simple example of reservation creation could be reserving two nodes for a
specific user. This could be given with a count of nodes to reserve, or by a
list of specific nodes to reserve:

```
# Create a two node reservation for user alan
$ scontrol create reservation \
   StartTime=now Duration=60 \
   User=alan NodeCnt=2
Reservation created: alan_1

# Create a two node reservation for user brenda on two specific nodes
$ scontrol create reservation \
   StartTime=now Duration=60 \
   User=brenda Nodes=n8,n9
Reservation created: brenda_2
```

Note that the message confirming that the reservation is created includes
the name used for the reservation. A name may be provided in the
**ReservationName** field, otherwise a unique name will be created
automatically based on the provided parameters and a numeric suffix.

Specific nodes to be associated with the reservation are identified
immediately after creation of the reservation. This permits users to stage files
to the nodes in preparation for use during the reservation. The reservation
creation request can also identify the partition from which to select the nodes
or certain features that every selected node must have.

On a smaller system, one might want to reserve cores or GRES (not available
with the **select/linear** plugin). This reserves only part of the involved
nodes, allowing those nodes' unreserved resources to be used by other jobs.
If GRES are specified, it will also reserve at least one core on each involved
node. Refer to the [TRES](scontrol.md#OPT_TRES) option
documentation for details on reserving GRES.

```
# Create a two core reservation for user alan
$ scontrol create reservationname=alan_2core \
   StartTime=now Duration=60 \
   User=alan NodeCnt=1 CoreCnt=2
Reservation created: alan_2core

# Create a reservation of one GPU on node tux8 for user alan
$ scontrol create reservationname=brenda_1gpu \
   StartTime=now Duration=60 \
   Nodes=tux8 TRES=gres/gpu=1 User=brenda
```

In addition to *allowing* access to specific entities, reservations
may also *deny* access using those same entity types (accounts, QOS levels,
partitions, and/or users). In the following example, a reservation is created
for account *foo*, but user *alan* is prevented from using the
reservation even when using the account *foo*.

```
$ scontrol create reservationname=foo_no_alan \
   starttime=noon duration=60 \
   account=foo user=-alan partition=pdebug nodecnt=10
Reservation created: foo_no_alan

$ scontrol show res
ReservationName=foo_no_alan StartTime=2026-09-12T12:00:00 EndTime=2026-09-12T13:00:00 Duration=01:00:00
   Nodes=n[1-10] NodeCnt=10 CoreCnt=120 Features=(null) PartitionName=pdebug Flags=
   TRES=cpu=240
   AllowedPartitions=(null) QOS=(null)
   Users=-alan Groups=(null) Accounts=foo Licenses=(null) State=INACTIVE BurstBuffer=(null)
   MaxStartDelay=(null)
```

When creating a reservation, you can request that Slurm include all the
nodes in a partition by specifying the **PartitionName** option.
If you only want a certain number of nodes or CPUs from that partition
you can combine **PartitionName** with the **CoreCnt**, **NodeCnt**,
**TRES**, or **TRESPerNode** options to specify how many of a resource
you want. In the following example, a reservation is created in the 'gpu'
partition that uses the **TRESPerNode** option to reserve 6 processors on
each of 4 nodes (24 processors in total).

```
$ scontrol create reservationname=partition_test \
   start=now duration=10 \
   user=user1 partition=gpu trespernode=cpu=6 nodecnt=4
Reservation created: partition_test

$ scontrol show res
ReservationName=partition_test StartTime=2026-09-11T13:20:00 EndTime=2026-09-11T13:30:00 Duration=00:10:00
   Nodes=g[1-4] NodeCnt=4 CoreCnt=24 Features=(null) PartitionName=gpu Flags=
     NodeName=g1 CoreIDs=0-5
     NodeName=g2 CoreIDs=0-5
     NodeName=g3 CoreIDs=0-5
     NodeName=g4 CoreIDs=0-5
   TRES=cpu=24
   AllowedPartitions=(null) QOS=(null)
   Users=user1 Groups=(null) Accounts=(null) Licenses=(null) State=ACTIVE BurstBuffer=(null)
   MaxStartDelay=(null)
```

### Reservation Use

When a reservation is created, Slurm responds with its name, whether
specified in the command or automatically generated by Slurm. In order to use
the reservation, the job submit request must explicitly specify that
reservation name (or the reservation must be [magnetic](#magnetic)).
The job must be contained completely within the named reservation; it cannot use
any resources outside of the reservation (except licenses and burst buffers).
The job will be canceled after the reservation reaches its EndTime, unless
the [FLEX](#flex) flag is set on the reservation or
[ResvOverRun](slurm.conf.md#OPT_ResvOverRun) is set in slurm.conf.

```
$ sbatch --reservation=foo_no_alan -N4 my.script
sbatch: Submitted batch job 65540
```

Note that use of a reservation does not alter a job's priority, but it
does give it preferential treatment outside of its priority.
Any job with a reservation is considered for scheduling to resources
before any other job in the same partition not associated with a reservation.

### Reservation Modification

Reservations can be modified by privileged users. For example, their duration
could be altered or the users granted access changed as shown below:

```
$ scontrol update ReservationName=partition_test \
   duration=150 users=admin
Reservation updated.

$ scontrol show ReservationName=partition_test
ReservationName=partition_test StartTime=2026-09-11T13:20:00 EndTime=2026-09-11T15:50:00 Duration=02:30:00
   Nodes=g[1-4] NodeCnt=4 CoreCnt=24 Features=(null) PartitionName=gpu Flags=
     NodeName=g1 CoreIDs=0-5
     NodeName=g2 CoreIDs=0-5
     NodeName=g3 CoreIDs=0-5
     NodeName=g4 CoreIDs=0-5
   TRES=cpu=24
   AllowedPartitions=(null) QOS=(null)
   Users=admin Groups=(null) Accounts=(null) Licenses=(null) State=ACTIVE BurstBuffer=(null)
   MaxStartDelay=(null)
```

### Reservation Deletion

Reservations are automatically purged after their end time.
They may also be manually deleted as shown below.
Note that a reservation cannot be deleted while there are
jobs running in it.

```
$ scontrol delete ReservationName=foo_no_alan
```

By default, only privileged users can delete reservations. This can be
expanded to include any user that is able to run in a reservation, using
either of the following options. Note that the **QOS** and
**AllowedPartitions** fields are not considered when determining who
may delete a reservation.

* Reservation-specific **USER\_DELETE** flag
* Global **SlurmctldParameters=user\_resv\_delete** option

**NOTE**: By default, when a reservation ends, any pending jobs requesting
the reservation will have their reservation request removed and will be put
into a held state. If the jobs are then released, they will run outside of the
reservation. Use the **NO\_HOLD\_JOBS\_AFTER\_END** reservation flag to let jobs
run outside of the reservation automatically after the reservation is gone.

## Reservation Access Control

When a new reservation is created, it must include at least one access
control field with valid entity name(s):

* **Accounts**
* **AllowedPartitions** (25.11+)
* **QOS** (25.11+)
* **Users** OR **Groups**

Note that **Users** and **Groups** are mutually exclusive; if one is
utilized, the other must be unset. An existing reservation cannot be modified
to change between these two fields in a single command. It is usually simplest
to create a new reservation if this is needed.

If multiple access control fields are specified, a job must be approved by
all of them to use the reservation. Most access control fields support
explicitly denying specific names from accessing the reservation. All access
control fields support adding or removing names from the list, though the exact
functionality varies. Refer to the relevant
[scontrol documentation](scontrol.md#SECTION_RESERVATIONS---SPECIFICATIONS-FOR-CREATE-AND-UPDATE-COMMANDS) for field-specific details.

Prior to version 25.05, if a reservation used user- or group-based access
controls and **slurmctld** ever failed to validate the user(s) or group(s),
it would delete the reservation. With the release of 25.05 this behavior was
changed to leave the reservation in place and wait for the users/groups to be
able to be validated again, making reservations resilient to temporary
validation outages.

## Special Reservation Flags

A partial list of some commonly used flags is provided in this section.
Refer to the [scontrol man page](scontrol.md#OPT_Flags) for an
exhaustive list of available flags.

### OVERLAP

By default, reservations must not overlap. They must either include different
nodes or operate at different times. If specific nodes are not provided when a
reservation is created, Slurm will automatically select nodes to avoid overlap
and ensure that the selected nodes are available when the reservation begins.
This behavior can be changed by adding the **OVERLAP** flag to a reservation.
This might be used to ensure availability of resources for a specific user
within a group having a reservation.

For example, if users *alan* and *brenda* have a 10 node
reservation for 60 minutes, we might want to reserve 4 of those nodes for
*brenda* during the first 30 minutes of the time period. In this case, the
creation of one overlapping reservation (for a total of two reservations) allows
for simpler setup and usage of these reservations. Without this flag, it would
be necessary to create three separate reservations, and the users would need to
select between two different reservation names during the final 30 minutes:

1. A six node reservation for both *alan* and *brenda* that lasts the
   full 60 minutes
2. A four node reservation for *brenda* for the first 30 minutes
3. A four node reservation for both *alan* and *brenda* that lasts
   for the final 30 minutes

If the **OVERLAP** flag is used when creating reservations, one could
create a reservation within a reservation within a third reservation. Note that
a reservation having the **OVERLAP** flag will not have resources removed
from it by a subsequent reservation also having the **OVERLAP** flag, so more
overlapping reservations will just allow the same resources to be accessed with
different reservation names.

### MAINT

For ease of system maintenance, you can create a reservation with the
**MAINT** flag that overlaps existing reservations. This is similar to the
**OVERLAP** flag but with the following distinctions:

* Reserved nodes will be shown in **maint** state
* Reserved nodes will not be available as replacements in other reservations
* Reserved nodes will only be available to jobs running in a maintenance
  reservation (not in a normal overlapping reservation)
* Cluster usage reports will show this time as **PlannedDown**

For example, users *alan* and *brenda* might have a reservation
for some nodes daily from noon until 1PM. If there is a maintenance reservation
for all nodes starting at 12:30PM, the only jobs they may start in their
reservation would have to be completed by 12:30PM, when the maintenance
reservation begins.

By default, only resources which are not expected to have a running job
at the reservation's start time can be reserved (the time limit of all running
jobs will have been reached). This can be impractical when reserving many nodes
for maintenance, so **IGNORE\_JOBS** is commonly used in this situation.
This requires the administrators to manually cancel or requeue the running jobs
as needed to perform system maintenance. After the reservation is created, only
jobs that can complete before the reservation's start time will be started.

```
$ scontrol create reservationname=maint_all \
   starttime=2026-09-16T16:00:00 duration=120 \
   user=root flags=maint,ignore_jobs nodes=ALL
Reservation created: maint_all

$ scontrol show reservation
ReservationName=maint_all StartTime=2026-09-16T16:00:00 EndTime=2026-09-16T18:00:00 Duration=02:00:00
   Nodes=g[1-5],n[1-20],vm1 NodeCnt=26 CoreCnt=282 Features=(null) PartitionName=(null)
   Flags=MAINT,IGNORE_JOBS,SPEC_NODES,ALL_NODES
   TRES=cpu=482
   AllowedPartitions=(null) QOS=(null)
   Users=root Groups=(null) Accounts=(null) Licenses=(null) State=INACTIVE BurstBuffer=(null)
   MaxStartDelay=(null)
```

This flag may also be useful for reserving one or more specific nodes to
troubleshoot issues. Note the infinite duration, which requires an administrator
to explicitly delete the reservation once maintenance is complete:

```
$ scontrol create reservationname=maint_specific \
   starttime=now duration=infinite \
   user=root flags=maint nodes=n10
Reservation created: maint_specific

$ scontrol show res
ReservationName=maint_specific StartTime=2026-09-11T13:36:53 EndTime=2027-09-11T13:36:53 Duration=365-00:00:00
   Nodes=n10 NodeCnt=1 CoreCnt=8 Features=(null) PartitionName=(null) Flags=MAINT,SPEC_NODES
   TRES=cpu=16
   AllowedPartitions=(null) QOS=(null)
   Users=root Groups=(null) Accounts=(null) Licenses=(null) State=ACTIVE BurstBuffer=(null)
   MaxStartDelay=(null)
```

### Recurring

Slurm allows a reservation to be repeated on one of several predefined
intervals. The reservation will have the same characteristics and will
automatically toggle between **active** and **inactive** (future) states.
This is achieved by setting one of the following flags when creating the
reservation: **HOURLY**, **DAILY**, **WEEKLY**, **WEEKDAY**, or
**WEEKEND**. The first three directly represent the repetition interval,
while the last two represent the type of day on which the reservation should
repeat.

A **WEEKDAY** reservation must start on a weekday, and a **WEEKEND**
reservation must start on a Saturday or a Sunday. The start day is determined
in the local time zone of the **slurmctld** host. This is checked when the
reservation is created and on any update that sets **StartTime** or
specifies a recurring flag, so adding **WEEKEND** to a reservation
that starts on a Tuesday is rejected unless the update also sets a
**StartTime** on a day that flag covers. Similarly, swapping between
**WEEKDAY** and **WEEKEND** also needs a new **StartTime** on a day the
incoming flag covers:

```
# 2026-08-29 was a Saturday; any future Saturday or Sunday works
$ scontrol update ReservationName=resv1 \
   Flags=-WEEKDAY,+WEEKEND StartTime=2026-08-29T09:00:00
```

An active reservation cannot have its **StartTime** changed, so a swap
between the **WEEKDAY** and **WEEKEND** flags cannot be made during an
occurrence of the recurring reservation. When the occurrence ends, the next
start and end times are determined, at which point a swap can be made.

**NOTE**: When a recurring reservation attempts to replace nodes, it
will consider future availability of the resources and will only reserve
resources that are in an overlapping reservation or unreserved at that time.

This example demonstrates the creation and viewing of a recurring reservation:

```
$ scontrol create reservationname=daily_ab \
   starttime=noon duration=60 \
   user=alan,brenda flags=daily nodecnt=10
Reservation created: daily_ab

$ scontrol show res
ReservationName=daily_ab StartTime=2026-09-12T12:00:00 EndTime=2026-09-12T13:00:00 Duration=01:00:00
   Nodes=n[1-10] NodeCnt=10 CoreCnt=120 Features=(null) PartitionName=active Flags=DAILY
   TRES=cpu=240
   AllowedPartitions=(null) QOS=(null)
   Users=alan,brenda Groups=(null) Accounts=(null) Licenses=(null) State=INACTIVE BurstBuffer=(null)
   MaxStartDelay=(null)
```

### TIME\_FLOAT

Slurm can be used to create a reservation with a start time that remains a
fixed amount of time in the future.
These reservations are not intended to run jobs, but to prevent long running
jobs from being initiated on specific nodes. Because jobs cannot start on
reserved resources if they would be running when the reservation begins, the
reservation's start time determines the maximum job run time on those nodes.
Unlike placing the node in a DRAINING state, which prevents **any** new jobs
from starting there, a floating reservation only prevents jobs exceeding some
specific time limit from being started.
Job submissions attempting to use a floating reservation will be rejected.

A floating reservation may be useful when maintenance is anticipated on some
nodes but the exact time is not known, for example, when waiting on replacement
parts. When ready to perform the maintenance, place the node in DRAINING
state or create a new maintenance reservation and delete the previously created
floating reservation. Once the reservation-imposed max run time is reached, no
jobs will remain on the node and it will be ready for maintenance without
any need to requeue or cancel jobs.

Create the reservation by using the **TIME\_FLOAT** flag and a
**StartTime** that is relative to the current time (use the keyword **now**).
The **Duration** should be larger than typical job run times and the
configured [backfill window](slurm.conf.md#OPT_bf_window).
Otherwise, the backfill scheduler may plan jobs on the reserved resources after
the reservation's currently expected end time, even though that end time will
keep moving later. This may block pending jobs from getting a realistic
start time on other nodes in the cluster. This does not apply if a specific
**EndTime** is given, since in that case only the start time will float
through time until the end time is reached. Then, once the current time reaches
the end time, the reservation will be purged.

In the example below, node *n8* is prevented from starting any jobs
exceeding a 60 minute time limit. The duration of this reservation is 7 days.

```
$ scontrol create reservation \
   starttime=now+60minutes duration=7-0 \
   user=admin flags=time_float nodes=n8
```

**NOTE**: When **TIME\_FLOAT** is set, the **StartTime** offset
represents the maximum run time for jobs on the reserved nodes. This means that
the normal DST-aware calculation used when the offset is in days or weeks can
lead to the limit being increased or decreased by 1 hour. You can avoid this by
using units of hours, minutes, or seconds in the offset.

### ANY\_NODES / LICENSE\_ONLY

By default, jobs using a reservation are limited to specific nodes associated
with the reservation. If a reservation includes the **ANY\_NODES** flag (or
its **LICENSE\_ONLY** alias), then the reservation will only restrict access
to specific licenses or burst buffers, and not restrict the usage of compute
nodes. If the reservation also has the [OVERLAP](#overlap) flag,
jobs will be allowed to use any non-license resources except for those in
[maintenance](#maint) reservations.

This type of reservation may be particularly useful if licenses are used to
represent some system resource, such as a global file system. In the example
below, we create a reservation for 1000 licenses with the name of *lustre*.
This may be useful for maintenance on that resource, especially when all such
licenses are reserved.

```
$ scontrol create reservationname=lustre_maint \
   starttime=2026-09-18T16:00:00 duration=120 \
   user=root flags=license_only licenses=lustre:1000
Reservation created: lustre_maint

$ scontrol show reservation
ReservationName=lustre_maint StartTime=2026-09-18T16:00:00 EndTime=2026-09-18T18:00:00 Duration=02:00:00
   Nodes=(null) NodeCnt=0 CoreCnt=0 Features=(null) PartitionName=(null) Flags=ANY_NODES
   TRES=(null)
   AllowedPartitions=(null) QOS=(null)
   Users=root Groups=(null) Accounts=(null) Licenses=lustre:1000 State=INACTIVE BurstBuffer=(null)
   MaxStartDelay=(null)
```

The following example reserves 100GB of burst buffer space
starting at noon today and with a duration of 60 minutes.
The reservation will be available only to users *alan* and *brenda*.

```
$ scontrol create reservationname=burst_buffer_ab \
   starttime=noon duration=60 \
   user=alan,brenda flags=any_nodes burstbuffer=100GB
Reservation created: burst_buffer_ab

$ scontrol show res
ReservationName=burst_buffer_ab StartTime=2026-09-12T12:00:00 EndTime=2026-09-12T13:00:00 Duration=01:00:00
   Nodes=(null) NodeCnt=0 CoreCnt=0 Features=(null) PartitionName=(null) Flags=ANY_NODES
   TRES=(null)
   AllowedPartitions=(null) QOS=(null)
   Users=alan,brenda Groups=(null) Accounts=(null) Licenses=(null) State=INACTIVE BurstBuffer=100GB
   MaxStartDelay=(null)
```

### REPLACE

By default, nodes in a reservation that are DOWN or DRAINED will be replaced,
but not nodes that are allocated to jobs. This behavior may be explicitly
requested with the **REPLACE\_DOWN** flag.

You may instruct Slurm to also replace nodes which are allocated to
jobs with new idle nodes. This is done using the **REPLACE** flag as shown in
the example below.
This maintains a constant pool of available resources within the reservation.
This option is not supported for reservations specifying cores which
span more than one node, rather than full nodes. For example, a 1 core
reservation on node *tux1* will be moved if *tux1* goes down, but a
reservation containing 2 cores on *tux1* and 3 cores on *tux2* will
not be moved if *tux1* goes down.

```
$ scontrol create reservationname=replace_example \
   starttime=now duration=60 \
   users=stephen flags=replace nodecnt=2
Reservation created: replace_example

$ scontrol show res
ReservationName=replace_example StartTime=2026-09-11T13:57:55 EndTime=2026-09-11T14:57:55 Duration=01:00:00
   Nodes=n[1-2] NodeCnt=2 CoreCnt=32 Features=(null) PartitionName=active Flags=REPLACE
   TRES=cpu=64
   AllowedPartitions=(null) QOS=(null)
   Users=stephen Groups=(null) Accounts=(null) Licenses=(null) State=ACTIVE BurstBuffer=(null)
   MaxStartDelay=(null)

$ sbatch -N1 --exclusive --reservation=replace_example --wrap="sleep 290"
Submitted batch job 7

$ scontrol show res
ReservationName=replace_example StartTime=2026-09-11T13:57:55 EndTime=2026-09-11T14:57:55 Duration=01:00:00
   Nodes=n[2-3] NodeCnt=2 CoreCnt=32 Features=(null) PartitionName=active Flags=REPLACE
   TRES=cpu=64
   AllowedPartitions=(null) QOS=(null)
   Users=stephen Groups=(null) Accounts=(null) Licenses=(null) State=ACTIVE BurstBuffer=(null)
   MaxStartDelay=(null)

$ sbatch -N1 --exclusive --reservation=replace_example --wrap="sleep 290"
Submitted batch job 8

$ scontrol show res
ReservationName=replace_example StartTime=2026-09-11T13:57:55 EndTime=2026-09-11T14:57:55 Duration=01:00:00
   Nodes=n[3-4] NodeCnt=2 CoreCnt=32 Features=(null) PartitionName=active Flags=REPLACE
   TRES=cpu=64
   AllowedPartitions=(null) QOS=(null)
   Users=stephen Groups=(null) Accounts=(null) Licenses=(null) State=ACTIVE BurstBuffer=(null)
   MaxStartDelay=(null)

$ squeue
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
                 8    active     wrap  stephen  R       0:09      1 n2
                 7    active     wrap  stephen  R       0:24      1 n1
```

### FLEX

By default, jobs that run in reservations must fit within the time and
size constraints of the reserved resources. With the **FLEX** flag, jobs
are able to start before the reservation begins or continue after it ends.
They are also able to use the reserved resources along with additional resources
if required and available (excluding resources held by other reservations that
overlap the job's run time).

The following example shows that the **FLEX** flag allows the job to run
before the reservation starts, after it ends, and on a node outside
of the reservation.

```
$ scontrol create reservationname=flex_example \
   starttime=now+10minutes duration=10 \
   users=stephen flags=flex nodes=n1
Reservation created: flex_example

$ sbatch -N 2 -t 30 --reservation=flex_example --wrap="sleep 290"
Submitted batch job 11

$ squeue
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
                11    active     wrap  stephen  R       0:01      2 n[1,6]
```

### MAGNETIC

The default behavior for reservations is that jobs must request a
reservation in order to run in it. The **MAGNETIC** flag allows you to
create a reservation that will allow jobs to run in it without requiring that
they specify the name of the reservation. The reservation will only "attract"
jobs that meet the access control requirements.

**NOTE**: Magnetic reservations cannot "attract" heterogeneous jobs -
heterogeneous jobs will only run in magnetic reservations if they explicitly
request the reservation.

The following example shows a reservation created on *n5*. The user
specified as being able to access the reservation then submits a job and
the job starts on the reserved node.

```
$ scontrol create reservationname=magnetic_example \
   starttime=now duration=10 \
   user=stephen flags=magnetic nodes=n5
Reservation created: magnetic_example

$ scontrol show res
ReservationName=magnetic_example StartTime=2026-09-11T14:12:55 EndTime=2026-09-11T14:22:55 Duration=00:10:00
   Nodes=n5 NodeCnt=1 CoreCnt=16 Features=(null) PartitionName=(null) Flags=SPEC_NODES,MAGNETIC
   TRES=cpu=32
   AllowedPartitions=(null) QOS=(null)
   Users=stephen Groups=(null) Accounts=(null) Licenses=(null) State=ACTIVE BurstBuffer=(null)
   MaxStartDelay=(null)

$ sbatch -N 1 -t 5 --wrap="sleep 290"
Submitted batch job 12

$ squeue
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
                12    active     wrap  stephen  R       0:02      1 n5
```

### PURGE\_COMP

A reservation may be automatically purged after the last associated job
completes. This is accomplished by using the **PURGE\_COMP** flag.
This flag accepts a timespec (default 5 minutes) indicating how long the
reservation may be idle before it is purged (see
[scontrol man page](scontrol.md#OPT_PURGE_COMP) for details).
Once the reservation has started, it must be populated within the allowed idle
time or it will be purged before any jobs have been run.

## Reservation Accounting

Jobs executed within a reservation are accounted for using the appropriate
user and account. If resources within a reservation are not used, those
resources will be accounted for as being used by all users or accounts
associated with the reservation on an equal basis. For example, if two users are
eligible to use a reservation and neither does, each user will be reported
to have used half of the reserved resources.

## Prolog and Epilog

Slurm supports both a reservation prolog and epilog.
They may be configured using the **ResvProlog** and **ResvEpilog**
configuration parameters in slurm.conf. These scripts can be used to cancel
jobs, modify partition configuration, etc.

## Limitations

When [gang scheduling](gang_scheduling.md) is enabled and a
reservation is set to start in the future, planning of jobs before that
reservation assumes the maximum allowed number of jobs sharing resources.
This will prevent the initiation of some jobs which would complete execution
before a reservation if fewer jobs attempt to share resources.