# Slurm Workload Manager - Prolog and Epilog Guide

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

# Prolog and Epilog Guide

Slurm supports a multitude of prolog and epilog programs.
Note that for security reasons, these programs do not have a search path set.
Either specify fully qualified path names in the program or set the
PATH
environment variable.
The first table below identifies what prologs and epilogs are available for job
allocations, when and where they run.

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **Parameter** | **Location** | **Invoked by** | **User** | **When executed** |
| Prolog (from slurm.conf) | Compute node | slurmd daemon | SlurmdUser (normally user root) | First job or job step initiation on that node (by default); PrologFlags=Alloc will force the script to be executed at job allocation |
| PrologSlurmctld (from slurm.conf) | Head node (where slurmctld daemon runs) | slurmctld daemon | SlurmctldUser | At job allocation |
| Epilog (from slurm.conf) | Compute node | slurmd daemon | SlurmdUser (normally user root) | At job termination |
| EpilogSlurmctld (from slurm.conf) | Head node (where slurmctld daemon runs) | slurmctld daemon | SlurmctldUser | At job termination |

  

This second table below identifies what prologs and epilogs are available for job
step allocations, when and where they run.

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **Parameter** | **Location** | **Invoked by** | **User** | **When executed** |
| SrunProlog (from slurm.conf) or srun --prolog | srun invocation node | srun command | User invoking srun command | Prior to launching job step |
| TaskProlog (from slurm.conf) | Compute node | slurmstepd daemon | User invoking srun command | Prior to launching job step |
| srun --task-prolog | Compute node | slurmstepd daemon | User invoking srun command | Prior to launching job step |
| TaskEpilog (from slurm.conf) | Compute node | slurmstepd daemon | User invoking srun command | Completion job step |
| srun --task-epilog | Compute node | slurmstepd daemon | User invoking srun command | Completion job step |
| SrunEpilog (from slurm.conf) or srun --epilog | srun invocation node | srun command | User invoking srun command | Completion job step |

By default the Prolog script is only run on any individual
node when it first sees a job step from a new allocation; it does not
run the Prolog immediately when an allocation is granted. If no job steps
from an allocation are run on a node, it will never run the Prolog for that
allocation. This Prolog behavior can be changed by the
PrologFlags parameter. The Epilog, on the other hand, always
runs on every node of an allocation when the allocation is released.

If multiple prolog and/or epilog scripts are specified,
(e.g. "/etc/slurm/prolog.d/\*") they will run in reverse alphabetical order
(z-a -> Z-A -> 9-0).

Prolog and Epilog scripts should be designed to be as short as possible
and should not call Slurm commands (e.g. squeue, scontrol, sacctmgr, etc).
Long running scripts can cause scheduling problems when jobs take a long time
to start or finish. Slurm commands in these scripts can potentially lead to
performance issues and should not be used.

The task prolog is executed with the same environment as the user tasks to
be initiated. The standard output of that program is read and processed as
follows:  
export name=value
sets an environment variable for the user task  
unset name
clears an environment variable from the user task  
print ...
writes to the task's standard output.

A TaskProlog script can just be a bash script. Here is a very basic example:

```
#!/bin/bash

# The TaskProlog script can be used for any preliminary work needed
# before running a job step, and it can also be used to modify the
# user's environment. There are two main mechanisms for that, which
# rely on printing commands to stdout:

# Make a variable available for the user
echo "export VARIABLE_1=HelloWorld"

# Unset variables for the user
echo "unset MANPATH"

# We can also print messages if needed
echo "print This message has been printed with TaskProlog"
```

The above functionality is limited to the task prolog script.

## Failure Handling

If the Epilog fails (returns a non-zero exit code), this will result in the
node being set to a DRAIN state.
If the EpilogSlurmctld fails (returns a non-zero exit code), this will only
be logged.
If the Prolog fails (returns a non-zero exit code), this will result in the
node being set to a DRAIN state and the job requeued. The job will be placed
in a held state unless nohold\_on\_prolog\_fail is configured in
SchedulerParameters.
If the PrologSlurmctld fails (returns a non-zero exit code), this will cause
the job to be requeued. Only batch jobs can be requeued. Interactive jobs
(salloc and srun) will be cancelled if the PrologSlurmctld fails.

If a task epilog or srun epilog fails (returns a non-zero exit code) this
will only be logged.
If a task prolog fails (returns a non-zero exit code), the task will be
canceled.
If the srun prolog fails (returns a non-zero exit code), the step will be
canceled.

## Environment Variables

Unless otherwise specified, these environment variables are available
to all of the programs.

* **CUDA\_MPS\_ACTIVE\_THREAD\_PERCENTAGE**
  Specifies the percentage of a GPU that should be allocated to the job.
  The value is set only if the gres/mps plugin is configured and the job
  requests those resources.
  Available in Prolog and Epilog only.
* **CUDA\_VISIBLE\_DEVICES**
  Specifies the GPU devices for the job allocation.
  The value is set only if the gres/gpu or gres/mps plugin is configured and the
  job requests those resources.
  Note that the environment variable set for the job may differ from that set for
  the Prolog and Epilog if Slurm is configured to constrain the device files
  visible to a job using Linux cgroup.
  This is because the Prolog and Epilog programs run outside of any Linux
  cgroup while the job runs inside of the cgroup and may thus have a
  different set of visible devices.
  For example, if a job is allocated the device "/dev/nvidia1", then
  the Prolog and Epilog will have **CUDA\_VISIBLE\_DEVICES=1** set, while the
  job will have **CUDA\_VISIBLE\_DEVICES=0** set (i.e. the first GPU device
  visible to the job).
  **CUDA\_VISIBLE\_DEVICES** will be set unless otherwise excluded via the
  *Flags* or *AutoDetect* options in *gres.conf*. See also
  **SLURM\_JOB\_GPUS**. Available in Prolog and Epilog only.
* **GPU\_DEVICE\_ORDINAL**
  Specifies the GPU devices for the job allocation. The considerations for
  **CUDA\_VISIBLE\_DEVICES** also apply to **GPU\_DEVICE\_ORDINAL**.
* **ROCR\_VISIBLE\_DEVICES**
  Specifies the GPU devices for the job allocation. The considerations for
  **CUDA\_VISIBLE\_DEVICES** also apply to **ROCR\_VISIBLE\_DEVICES**.
* **SLURM\_ARRAY\_JOB\_ID**
  If this job is part of a job array, this will be set to the job ID.
  Otherwise it will not be set.
  To reference this specific task of a job array, combine
  **SLURM\_ARRAY\_JOB\_ID** with **SLURM\_ARRAY\_TASK\_ID** (e.g.
  `scontrol update ${SLURM_ARRAY_JOB_ID}_{$SLURM_ARRAY_TASK_ID} ...`);
  Available in PrologSlurmctld, SrunProlog, TaskProlog, EpilogSlurmctld,
  SrunEpilog and TaskEpilog.
* **SLURM\_ARRAY\_TASK\_COUNT**
  If this job is part of a job array, this will be set to the number of
  tasks in the array. Otherwise it will not be set.
  Available in PrologSlurmctld, SrunProlog, TaskProlog, EpilogSlurmctld,
  SrunEpilog and TaskEpilog.
* **SLURM\_ARRAY\_TASK\_ID**
  If this job is part of a job array, this will be set to the task ID.
  Otherwise it will not be set.
  To reference this specific task of a job array, combine
  **SLURM\_ARRAY\_JOB\_ID** with **SLURM\_ARRAY\_TASK\_ID** (e.g.
  `scontrol update ${SLURM_ARRAY_JOB_ID}_{$SLURM_ARRAY_TASK_ID} ...`);
  Available in PrologSlurmctld, SrunProlog, TaskProlog, EpilogSlurmctld,
  SrunEpilog and TaskEpilog.
* **SLURM\_ARRAY\_TASK\_MAX**
  If this job is part of a job array, this will be set to the maximum
  task ID.
  Otherwise it will not be set.
  Available in PrologSlurmctld, SrunProlog, TaskProlog, EpilogSlurmctld,
  SrunEpilog and TaskEpilog.
* **SLURM\_ARRAY\_TASK\_MIN**
  If this job is part of a job array, this will be set to the minimum
  task ID.
  Otherwise it will not be set.
  Available in PrologSlurmctld, SrunProlog, TaskProlog, EpilogSlurmctld,
  SrunEpilog and TaskEpilog.
* **SLURM\_ARRAY\_TASK\_STEP**
  If this job is part of a job array, this will be set to the step
  size of task IDs.
  Otherwise it will not be set.
  Available in PrologSlurmctld, SrunProlog, TaskProlog, EpilogSlurmctld,
  SrunEpilog and TaskEpilog.
* **SLURM\_CLUSTER\_NAME**
  Name of the cluster executing the job. Available in Prolog, PrologSlurmctld,
  Epilog and EpilogSlurmctld.
* **SLURM\_CONF**
  Location of the slurm.conf file. Available in Prolog, SrunProlog, TaskProlog,
  Epilog, SrunEpilog and TaskEpilog.
* **SLURM\_CPUS\_ON\_NODE**
  Count of processors available to the job on current node. Available in
  SrunProlog, TaskProlog, SrunEpilog and TaskEpilog.
* **SLURM\_DISTRIBUTION**
  Distribution type for the job. Available in SrunProlog, TaskProlog, SrunEpilog
  and TaskEpilog.
* **SLURM\_GPUS**
  Count of the GPUs available to the job. Available in SrunProlog, TaskProlog,
  SrunEpilog and TaskEpilog.
* **SLURM\_GTID**
  Global Task IDs running on this node. Zero origin and comma separated.
  Available in SrunProlog, TaskProlog, SrunEpilog and TaskEpilog.
* **SLURM\_JOB\_ACCOUNT**
  Account name used for the job.
* **SLURM\_JOB\_COMMENT**
  Comment added to the job.
  Available in Prolog, PrologSlurmctld, Epilog and EpilogSlurmctld.
* **SLURM\_JOB\_CONSTRAINTS**
  Features required to run the job.
  Available in Prolog, PrologSlurmctld, Epilog and EpilogSlurmctld.
* **SLURM\_JOB\_CPUS\_PER\_NODE**
  Count of processors available per node.
* **SLURM\_JOB\_DERIVED\_EC**
  The highest exit code of all of the job steps.
  Available in Epilog and EpilogSlurmctld, but not set in an Epilog run
  with **PrologFlags=RunInJob**.
* **SLURM\_JOB\_END\_TIME**
  The UNIX timestamp for a job's end time.
* **SLURM\_JOB\_EXIT\_CODE**
  The exit code of the job script (or salloc). The value is the status
  as returned by the `wait()` system call (See `wait(2)`).
  A job that Slurm itself failed normally reports `256`, the
  wait status for an exit status of 1; see **SLURM\_JOB\_RC** for the
  error code.
  Available in Epilog and EpilogSlurmctld, but not set in an Epilog run
  with **PrologFlags=RunInJob**.
* **SLURM\_JOB\_EXIT\_CODE2**
  The exit code of the job script (or salloc). The value has the format
  `<exit>:<sig>`. The first number is the exit code,
  typically as set by the `exit()` function.
  The second number is the signal that caused the process to
  terminate if it was terminated by a signal.
  A job that Slurm itself failed normally reports `1:0` here;
  see **SLURM\_JOB\_RC** for the error code.
  Available in Epilog and EpilogSlurmctld, but not set in an Epilog run
  with **PrologFlags=RunInJob**.
* **SLURM\_JOB\_EXTRA**
  Extra field added to the job.
  Available in Prolog, PrologSlurmctld, Epilog, EpilogSlurmctld, and
  ResumeProgram (via SLURM\_RESUME\_FILE).
* **SLURM\_JOB\_GID**
  Group ID of the job's owner.
* **SLURM\_JOB\_GPUS**
  The GPU IDs of GPUs in the job allocation (if any).
  Available in the Prolog, SrunProlog, TaskProlog, Epilog, SrunEpilog and
  TaskProlog.
* **SLURM\_JOB\_GROUP**
  Group name of the job's owner.
  Available in PrologSlurmctld and EpilogSlurmctld.
* **SLURM\_JOB\_ID**
  Job ID.
* **SLURM\_JOBID**
  Job ID.
* **SLURM\_JOB\_LAYOUT**
  Layout set with `--layout` or `scontrol update`, a
  comma-separated list of key=value pairs.
  If the job has no layout, it will not be set.
  The job's owner chooses this value, and Prolog, Epilog, PrologSlurmctld, and
  EpilogSlurmctld run as root or as SlurmUser, so check it before acting on it
  there, and quote it when it is used.
  Available in Prolog, PrologSlurmctld, TaskProlog, Epilog, EpilogSlurmctld,
  and TaskEpilog.
* **SLURM\_JOB\_LICENSES**
  Name and count of any license(s) requested.
* **SLURM\_JOB\_MEM\_ON\_NODE**
  Memory allocated to the job on the current node, in MiB.
  This is the effective allocation recorded by the select plugin, derived from
  the user's submission request (`--mem` or `--mem-per-*`)
  or the cluster's configuration (**DefMemPer\***). A per-CPU value is
  multiplied by the CPUs allocated on the node. If neither is present, the
  default of all available memory on the node will apply (with
  **select/cons\_tres**, the node's real memory minus **MemSpecLimit**).
  Set when memory is a consumable resource (see
  [SelectTypeParameters](slurm.conf.md#OPT_SelectTypeParameters))
  and when the per-node allocation can be determined.
  Otherwise it will not be set.
  Available in Prolog only.
* **SLURM\_JOB\_NAME**
  Name of the job.
  Available in PrologSlurmctld, SrunProlog, TaskProlog, EpilogSlurmctld,
  SrunEpilog and TaskEpilog.
* **SLURM\_JOB\_NODELIST**
  Nodes assigned to job. A Slurm hostlist expression.
  `scontrol show hostnames` can be used to convert this to a list of
  individual host names. In Prolog, PrologSlurmctld, Epilog and EpilogSlurmctld
  the order of this list is not guaranteed to match the
  **SLURM\_JOB\_NODELIST** seen inside the job. SrunProlog, SrunEpilog,
  TaskProlog and TaskEpilog always matches. The Prolog and Epilog also get the
  same value as **SLURM\_NODELIST**.
  Unless **PrologFlags=RunInJob** is set, when slurmctld terminates or
  aborts a job, the Epilog receives the job's full allocation at the time the
  request was sent. This includes a resent
  termination and the abort sent to the nodes a shrinking job gives up. For a
  node the job does not hold, such as a node reporting a job the controller
  has no record of, only that node's own name is listed.
* **SLURM\_JOB\_NUM\_NODES**
  Number of nodes assigned to a job.
* **SLURM\_JOB\_OVERSUBSCRIBE**
  Set to NO, YES, or OK (oversubscribe disposition for the job; see
  [squeue --format](squeue.md#OPT_%h) `%h`).
  Available in Prolog, PrologSlurmctld, Epilog and EpilogSlurmctld.
* **SLURM\_JOB\_EXCLUSIVE**
  Set to NO, NODE, USER, MCS, or TOPO (exclusive disposition for the job; see
  [squeue --Format Exclusive](squeue.md#OPT_Exclusive).
  Available in Prolog, PrologSlurmctld, Epilog and EpilogSlurmctld.
* **SLURM\_JOB\_PARTITION**
  Partition that job runs in.
* **SLURM\_JOB\_QOS**
  QOS assigned to job.
* **SLURM\_JOB\_RC**
  The job's Slurm return code, or 0 if no Slurm error code was recorded for
  the job. See the [job exit code](job_exit_code.md#rc)
  documentation for details.
  Available in Epilog and EpilogSlurmctld, but not set in an Epilog run
  with **PrologFlags=RunInJob**.
* **SLURM\_JOB\_RESERVATION**
  Reservation requested for the job.
* **SLURM\_JOB\_RESTART\_COUNT**
  Number of times the job has been restarted.
  Available in Prolog, PrologSlurmctld, Epilog and EpilogSlurmctld.
* **SLURM\_JOB\_SELINUX\_CONTEXT**
  Selinux context for the job in available.
  Available in Prolog, PrologSlurmctld, Epilog and EpilogSlurmctld.
* **SLURM\_JOB\_SLUID**
  SLUID for the current run of the job.
  Available in Prolog, PrologSlurmctld, Epilog and EpilogSlurmctld.
* **SLURM\_JOB\_START\_TIME**
  The UNIX timestamp of a job's start time.
* **SLURM\_JOB\_STDERR**
  Job's stderr path.
  Available in Prolog, PrologSlurmctld, Epilog and EpilogSlurmctld.
* **SLURM\_JOB\_STDIN**
  Job's stdin path.
  Available in Prolog, PrologSlurmctld, Epilog and EpilogSlurmctld.
* **SLURM\_JOB\_STDOUT**
  Job's stdout path.
  Available in Prolog, PrologSlurmctld, Epilog and EpilogSlurmctld.
* **SLURM\_JOB\_UID**
  User ID of the job's owner.
* **SLURM\_JOB\_USER**
  User name of the job's owner.
* **SLURM\_JOB\_WORK\_DIR**
  Job's working directory. Available in Prolog, PrologSlurmctld, Epilog,
  EpilogSlurmctld.
* **SLURM\_LOCAL\_GLOBALS\_FILE**
  Globals file used to set up the environment for the testsuite. Available
  in SrunProlog, TaskProlog, SrunEpilog and TaskEpilog.
* **SLURM\_LOCALID**
  Node local task ID for the process within a job. Available in SrunProlog,
  TaskProlog, SrunEpilog and TaskEpilog.
* **SLURM\_NNODES**
  Number of nodes assigned to a job. Available in SrunProlog, TaskProlog,
  SrunEpilog and TaskEpilog.
* **SLURM\_NODEID**
  ID of current node relative to other nodes in a multi-node job. Available in
  SrunProlog, TaskProlog, SrunEpilog and TaskEpilog.
* **SLURM\_NTASKS**
  Number of tasks requested by the job.
  Available in SrunProlog, TaskProlog, SrunEpilog and TaskEpilog.
* **SLURM\_PRIO\_PROCESS**
  Scheduling priority (nice value) at the time of submission. Available in
  SrunProlog, TaskProlog, SrunEpilog and TaskEpilog.
* **SLURM\_PROCID**
  The MPI rank (or relative process ID) of the current process. Available in
  SrunProlog, TaskProlog, SrunEpilog and TaskEpilog.
* **SLURM\_RESTART\_COUNT**
  Number of times the job has been restarted. Available in SrunProlog,
  TaskProlog, SrunEpilog and TaskEpilog.
* **SLURM\_RLIMIT\_AS**
  Resource limit on the job's address space. Available in SrunProlog,
  TaskProlog, SrunEpilog and TaskEpilog.
* **SLURM\_RLIMIT\_CORE**
  Resource limit on the size of a core file the job is able to produce.
  Available in SrunProlog, TaskProlog, SrunEpilog and TaskEpilog.
* **SLURM\_RLIMIT\_CPU**
  Resource limit on the amount of CPU time a job is able to use. Available
  in SrunProlog, TaskProlog, SrunEpilog and TaskEpilog.
* **SLURM\_RLIMIT\_DATA**
  Resource limit on the size of a job's data segment. Available in SrunProlog,
  TaskProlog, SrunEpilog and TaskEpilog.
* **SLURM\_RLIMIT\_FSIZE**
  Resource limit on the maximum size of files a job may create. Available in
  SrunProlog, TaskProlog, SrunEpilog and TaskEpilog.
* **SLURM\_RLIMIT\_MEMLOCK**
  Resource limit on the bytes of data that may be locked into RAM. Available
  in SrunProlog, TaskProlog, SrunEpilog and TaskEpilog.
* **SLURM\_RLIMIT\_NOFILE**
  Resource limit on the number of file descriptors that can be opened by the
  job. Available in SrunProlog, TaskProlog, SrunEpilog and TaskEpilog.
* **SLURM\_RLIMIT\_NPROC**
  Resource limit on the number of processes that can be opened by the calling
  process. Available in SrunProlog, TaskProlog, SrunEpilog and TaskEpilog.
* **SLURM\_RLIMIT\_RSS**
  Resource limit on the job's resident set size. Available in SrunProlog,
  TaskProlog, SrunEpilog and TaskEpilog.
* **SLURM\_RLIMIT\_STACK**
  Resource limit on the job's process stack. Available in SrunProlog,
  TaskProlog, SrunEpilog and TaskEpilog.
* **SLURM\_SCRIPT\_CONTEXT**
  Identifies which epilog or prolog program is currently running.
  The value is one of the following:
  + `prolog_slurmctld`
  + `epilog_slurmctld`
  + `prolog_slurmd`
  + `epilog_slurmd`
  + `prolog_task`
  + `epilog_task`
  + `prolog_srun`
  + `epilog_srun`
* **SLURM\_STEP\_ID**
  Step ID of the current job. Available in SrunProlog, TaskProlog, SrunEpilog
  and TaskEpilog.
* **SLURM\_STEPID**
  Step ID of the current job. Available in SrunProlog and SrunEpilog.
* **SLURM\_SUBMIT\_DIR**
  Directory from which the job was submitted or, if applicable, the directory
  specified by the `-D`/`--chdir` option. Available in
  SrunProlog, Taskprolog, SrunEpilog and TaskEpilog.
* **SLURM\_SUBMIT\_HOST**
  Host from which the job was submitted. Available in SrunProlog, TaskProlog,
  SrunEpilog and TaskEpilog.
* **SLURM\_TASK\_PID**
  Process ID of the process started for the task. Available in SrunProlog,
  TaskProlog, SrunEpilog and TaskEpilog.
* **SLURM\_TASKS\_PER\_NODE**
  Number of tasks per node. Available in SrunProlog, TaskProlog, SrunEpilog
  and TaskEpilog.
* **SLURM\_TOPOLOGY\_ADDR**
  Set to the node's address in the network topology: the names of the
  components that may be involved in the job's communications, such as network
  switches or a base block, ending with the node name and separated by periods.
  See the [Topology Guide](topology.md#env_vars) for the format used
  by each topology plugin. Available in SrunProlog, TaskProlog, SrunEpilog and
  TaskEpilog.
* **SLURM\_TOPOLOGY\_ADDR\_PATTERN**
  Set to the component types that correspond with the list of names from
  **SLURM\_TOPOLOGY\_ADDR**, such as switch, block, ring,
  torus or node, separated by periods. See the
  [Topology Guide](topology.md#env_vars) for the exact format.
  Available in SrunProlog, TaskProlog, SrunEpilog and TaskEpilog.
* **SLURM\_WCKEY**
  User name of the job's wckey (if any).
  Available in PrologSlurmctld and EpilogSlurmctld only.
* **SLURMD\_NODENAME**
  Name of the node running the task. In the case of a parallel job executing
  on multiple compute nodes, the various tasks will have this environment
  variable set to different values on each compute node. Available in Prolog,
  SrunProlog, TaskProlog, Epilog, SrunEpilog and TaskEpilog.

Plugin functions may also be useful to execute logic at various well-defined
points.

[SPANK](spank.md) is another mechanism that may be useful
to invoke logic in the user commands, slurmd daemon, and slurmstepd daemon.

---

Based upon work by Jason Sollom, Cray Inc. and used by permission.