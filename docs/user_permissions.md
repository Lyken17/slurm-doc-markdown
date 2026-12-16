# Slurm Workload Manager - User Permissions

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

# User Permissions

Slurm supports several special user permissions as described below.

## Operator

These users can add, modify, and remove any database object
(user, account, etc), and add other operators.
On a SlurmDBD served cluster, these users can

* View information that is blocked to regular uses by a PrivateData flag
* Create/Alter/Delete Reservations

Set using an **AdminLevel** option in the user's database record.
For configuration information, see
[Accounting and Resource Limits](accounting.md).

## Admin

These users have the same level of privileges as an operator in the database.
They can also alter anything on a served slurmctld as if they were the SlurmUser
or root.

An **AdminLevel** option in the user's database record.
For configuration information, see
[Accounting and Resource Limits](accounting.md).

## Coordinator

A special privileged user, usually an account manager, that can add
users or sub-accounts to the account they are coordinator over.
This should be a trusted person since they can change limits on account and
user associations, as well as cancel, requeue or reassign accounts of jobs
inside their realm. A coordinator may not raise a limit above what the parent
account allows. Limits are checked as follows:

* A **Grp\*** limit, such as **GrpJobs** or **GrpTRES**, may not be
  raised above the most restrictive value set on any ancestor account. These
  limits are enforced at every level of the account tree.
* A **Max\*** limit, such as **MaxJobs** or **MaxTRES**, may not be
  raised above the value of its parent account.
  **Priority** is checked the same way, but a parent **Priority** of 0 does
  not bound a child's **Priority**.
* A **MinPrioThreshold** may not be lowered below the value of its parent
  account, since a higher threshold is more restrictive.
* A limit that is already above the parent's, for example one set by an
  administrator, may still be lowered.
* When a single update both moves an account (**Parent**=...) and sets
  limits, the new limits are checked against the new parent's limits or current
  limits if set, which ever is less restrictive. The move itself, and the limits
  the update does not set, are not checked.
* A **TresDecayHalfLife** may be lengthened but not shortened beyond its
  parent account limit.
  See [sacctmgr](sacctmgr.md#OPT_TresDecayHalfLife).

Set using a table in Slurm's database defining users and accounts for
which they can serve as coordinators.
For configuration information, see the
[sacctmgr](sacctmgr.md) man page.