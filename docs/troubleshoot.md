# Slurm Workload Manager - Slurm Troubleshooting Guide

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

# Slurm Troubleshooting Guide

This guide is meant as a tool to help system administrators
or operators troubleshoot Slurm failures and restore services.
The [Frequently Asked Questions](faq.md) document
may also prove useful.

## Contents

* [Useful Tools for Troubleshooting](#useful_tools)
* [Common Issues and Errors](#common_issues)

## Useful Tools for Troubleshooting

* [Commands for Troubleshooting](#commands)
* [Log Files and Debug Levels](#logs)
* [Core Dumps](#core_dump)
* [Backtraces](#backtrace)

### Commands for Troubleshooting

The following commands may be useful for various troubleshooting tasks:

* `sdiag` ([man page](sdiag.md)) - particularly for
  performance and scheduling issues
* `scontrol ping` and `sacctmgr ping` - particularly for
  connectivity and networking issues
* `scontrol show config` and `sacctmgr show config` -
  particularly if a configuration change is not behaving as expected;
  note that these commands generate a lot of output, so it may be useful
  to filter it through `grep`
* `scontrol show job [JOB_ID]` - particularly for issues related to
  some job(s) that are pending, running, or recently completed;
  `JOB_ID` is optional and if omitted, all jobs known to the
  controller will be shown
* `sprio` ([man page](sprio.md)) - particularly for
  issues related to job priority with the
  [multifactor plugin](priority_multifactor.md)

### Log Files and Debug Levels

Each core Slurm daemon will log messages to a log file and/or to **syslog**.
Look for log entries using the `journalctl` command or at the
following file locations:

|  |  |  |
| --- | --- | --- |
| **slurmctld** | **slurmd** | **slurmdbd** |
| [SlurmctldLogFile](slurm.conf.md#OPT_SlurmctldLogFile) | [SlurmdLogFile](slurm.conf.md#OPT_SlurmdLogFile) | [LogFile](slurmdbd.conf.md#OPT_LogFile) (in **slurmdbd.conf**) |
| `/var/log/syslog` | | |
| `/var/log/messages` | | |

  

Each daemon can log at different verbosity levels. A higher level is
recommended when actively troubleshooting an error or unexpected behavior.
Optional debug flags can be enabled to further increase logging from specific
subsystems. However, additional logging can cause log files to grow rapidly.
Sites should ensure that suitable
[log rotation](slurm.conf.md#SECTION_LOGGING) is configured,
especially if running at higher debug levels long-term.

The following procedure can be used to temporarily increase logging of the
**slurmctld** process without modifying the configuration file. This same
procedure can also be used for **slurmd** on specific compute nodes by adding
`nodes=<NODES>` to the `scontrol setdebug` and
`scontrol setdebugflags` commands:

1. Set new debug level, e.g., **debug2**
     
   `scontrol setdebug debug2`
2. Set new debug flags if desired, e.g., **Backfill,SelectType**
     
   `scontrol setdebugflags +Backfill,SelectType`
     
   **NOTE**: Most debug flags will only generate additional messages when
   the corresponding debug level is **verbose** or higher
3. Perform any actions that need investigation, or wait for the corresponding
   daemon to perform such actions, e.g., backfill scheduler attempt
4. Decrease the debug level back to its previous level using any of the
   following methods:
   * Reconfigure Slurm:
       
     `scontrol reconfigure`
   * Restart **slurmctld**:
       
     `systemctl restart slurmctld`
   * Manually set the new debug level and unset debug flags:
       
     `scontrol setdebug info`
       
     `scontrol setdebugflags -Backfill,SelectType`
5. Analyze the resulting log entries

It is also possible to temporarily increase logging for any of the core Slurm
daemons by modifying the corresponding configuration file:

1. Modify the corresponding field(s) in the corresponding configuration file(s),
   depending on the daemon(s) needing further logging:
   * For **slurmctld**:
     [SlurmctldDebug](slurm.conf.md#OPT_SlurmctldDebug) and
     [DebugFlags](slurm.conf.md#OPT_DebugFlags) in
     **slurm.conf**
   * For **slurmd**:
     [SlurmdDebug](slurm.conf.md#OPT_SlurmdDebug) and
     [DebugFlags](slurm.conf.md#OPT_DebugFlags) in
     **slurm.conf**
   * For **slurmdbd**:
     [DebugLevel](slurmdbd.conf.md#OPT_DebugLevel) and
     [DebugFlags](slurmdbd.conf.md#OPT_DebugFlags) in
     **slurmdbd.conf**
2. Reconfigure or restart the corresponding daemon(s):
   * For **slurmctld** and **slurmd**:
       
     `scontrol reconfigure`
   * For **slurmdbd**:
       
     `sacctmgr reconfigure`
3. Perform any actions that need investigation, or wait for the corresponding
   daemon to perform such actions, e.g., backfill scheduler attempt
4. Repeat steps 1 and 2, but restoring the fields to their previous values

**NOTE**: Job step-specific details are logged by **slurmstepd**, which
follows the same fields as **slurmd** but does not update on a reconfigure.
Changes to those fields will be picked up by steps that start after **slurmd**
receives the change, but not by steps that are already running.

When a specific command is not behaving as expected, it may be useful to
increase the verbosity of that specific command using the `-v` /
`--verbose` flag. That flag is available on most Slurm commands and
will increase logging to the terminal. For example, for issues with a job
submission, try:

```
sbatch -vvv ...
```

For daemons, this flag can also be combined with the `-D` flag to
run the daemon in the foreground, particularly if the daemon fails to start up.
Note that this should usually be done as **root** or the configured
[SlurmUser](slurm.conf.md#OPT_SlurmUser), depending on the daemon:

```
slurmctld -Dvvv
```

### Core Dumps

If a Slurm daemon crashes, the kernel will attempt to create a core dump
which can be used to analyze the circumstances that led to the crash.

**NOTE**: Core files must be analyzed by the same binary that was used
when they were generated. Compile time differences make it almost impossible
for SchedMD to use a core file from a different system. The core file will allow
you to generate a backtrace, as described in the following section, which can
then be sent for analysis when submitting a support request.

#### Dump Location

The location of core files for **slurmctld** and **slurmd** will be one
of the following locations depending on the circumstances and configuration.
Note that for **slurmctld** dumps, the **SlurmUser** must have write
permissions to the directory. If it cannot write to any of these locations,
no core file will be produced.

|  |  |
| --- | --- |
| **slurmctld** | **slurmd** |
| Current working directory, if run in foreground (`-D` flag) | |
| Same directory as **SlurmctldLogFile**, if absolute path | Same directory as **SlurmdLogFile**, if absolute path |
| **StateSaveLocation** | **SlurmdSpoolDir** |
| `/var/tmp` | |

  

The location of core files for **slurmstepd** will depend upon when the
failure occurs.

* If privileged, same location as for **slurmd** core files
* If unprivileged, job's working directory

In some operating systems it may be captured by a system daemon and placed
in the configured dump location, for example:

* **RHEL**: `/var/spool/abrt`
* **Ubuntu**: `/var/lib/apport`

#### System Configuration

Some systems may have security policies that prevent core files from being
generated because **slurmstepd** uses the `setuid()` (set user ID)
function to escalate privileges. To allow the generation in such systems you
usually must enable the **suid\_dumpable** kernel parameter (refer to the
kernel documentation for further details):

```
echo "2" > /proc/sys/fs/suid_dumpable
### OR
sysctl fs.suid_dumpable=2
```

If you wish it to be set permanently, edit `sysctl.conf`:

```
fs.suid_dumpable = 2
```

This mode also requires setting the core pattern to an absolute path:

```
sysctl kernel.core_pattern=/tmp/core.%e.%p
```

We recommend reading your distribution's documentation about the
configuration of these parameters.

It is also usually needed to configure the system core limits, since it can
be set to 0.

```
$ grep core /etc/security/limits.conf
#        - core - limits the core file size (KB)
*               hard    core            unlimited
*               soft    core            unlimited
```

In some systems it is not enough to set a hard limit, you must set also a
soft limit.

Also, for generating the limits in userspace, the
[PropagateResourceLimits=CORE](slurm.conf.md#OPT_PropagateResourceLimits)
parameter in **slurm.conf** could be needed.

Be also sure to give **SlurmUser** the appropriate permissions to write in
the core location directories.

**NOTE**: On a diskless node depending on the **core\_pattern** or if
`/var/spool/abrt` is pointing to an in-memory filespace like
**tmpfs**, if the job caused an OOM, then the generation of the core may fill
up your machine's memory and hang it. It is encouraged then to make core dumps
go to a persistent storage. Be careful of multiple nodes writing a core dump to
a shared filesystem since it may significantly impact it.

#### Other Exceptions

* On CentOS 6, also set **ProcessUnpackaged = yes** in the file
  `/etc/abrt/abrt-action-save-package-data.conf`
* On RHEL6, also set **DAEMON\_COREFILE\_LIMIT=unlimited** in the file
  `rc.d/init.d/functions`
* On systems with SELinux or a similar security system enabled, ensure it is
  allowing core dumps:

  ```
  $ getsebool allow_daemons_dump_core
  ```
* **coredumpctl** can also give valuable information:

  ```
  $ coredumpctl info
  ```

### Backtraces

If you have a crash that generates a core file, you will want to get a
backtrace of that crash to send to SchedMD for evaluation. In order to generate
a backtrace you must use **gdb**, specify the path to the Slurm binary that
generated the crash, and specify the path to the core file. Below is an example
of how to get a backtrace of a core file generated by **slurmctld**:

```
gdb -ex 't a a bt full' -batch /path/to/slurmctld <core_file>
```

You can also use **gdb** to generate a backtrace without a core file.
This can be useful if you are experiencing a crash on startup and are not
getting a core file for some reason. You would want to start the binary
from inside of **gdb**, wait for it to crash, and generate the backtrace.
Below is an example, using **slurmctld** as the example binary:

```
(gdb) file /path/to/slurmctld
(gdb) set print pretty
(gdb) r -D
(gdb) t a a bt full
```

You may also need to get a backtrace of a running daemon if it is stuck
or hung. To do this you would point **gdb** at the running binary and
have it generate the backtrace. Below is an example, again using
**slurmctld** as the example:

```
gdb -ex 't a a bt' -batch -p $(pidof slurmctld)
```

## Common Issues and Errors

Tips for troubleshooting common issues are listed below:

* [Slurm is not responding](#resp)
* [Jobs are not getting scheduled](#sched)
* [Jobs and nodes are stuck in COMPLETING state](#completing)
* [Nodes are getting set to a DOWN state](#nodes)
* [Networking and configuration problems](#network)
* ["Cannot resolve X plugin operations" on
  daemon startup](#inc_plugin)
* ["Job credential replayed" in
  *SlurmdLogFile* or *srun* output](#credential_replayed)
* ["Unable to accept new connection: Too many open
  files"](#file_limit)
* ["Batch JobId=# missing from batch node <node>
  (not found BatchStartTime after startup)"](#batch_lost)
* [Multi-Instance GPU not working with Slurm and
  PMIx; GPUs are "In use by another client"](#opencl_pmix)
* [Slurmd crashes with Intel GPUs](#intel_gpu_crash)
* ["srun: error: Unable to accept connection:
  Resources temporarily unavailable"](#accept_again)
* ["Warning: Note very large processing time"
  in *SlurmctldLogFile*](#large_time)
* ["Duplicate entry" causes slurmdbd to
  fail](#mysql_duplicate)
* ["could not find plugin for
  application/json" (or application/yaml)](#json_serializer)

### Slurm is not responding

1. Execute `scontrol ping` to determine if the primary
   and backup controllers are responding.
   * If it responds for you, this could be a [networking
     or configuration problem](#network) specific to some user or node in the
     cluster.
   * If not responding, directly login to the machine and try again
     to rule out [network and configuration problems](#network).
2. If still not responding, check if there is an active **slurmctld**
   daemon by executing `ps -el | grep slurmctld`.
   * If **slurmctld** is not running, restart it (typically as user **root**
     using the command `systemctl restart slurmctld`). You should check
     the [log file](#logs) for an indication of why it failed.
   * If **slurmctld** is running but not responding (a very rare situation),
     then kill and restart it (typically as user **root** using the commands
     `systemctl stop slurmctld` and then `systemctl start slurmctld`).
3. If it hangs again, use the [instructions above](#logs) to
   increase the verbosity of debug messages and restart, or to run it in the
   foreground. Again check the log file for an indication of why it failed.

### Jobs are not getting scheduled

This is dependent upon the scheduler used by Slurm. Execute the command
`scontrol show config | grep SchedulerType` to determine this.

* If the scheduler type is **builtin**, then jobs will be executed
  in priority order within each partition. Even if resources are available to
  initiate a job immediately, it will be deferred until no higher priority job is
  pending.
* If the scheduler type is **backfill**, then jobs will generally
  be executed in priority order. However, lower priority jobs will be initiated
  earlier if doing so does not delay the expected execution time of a higher
  priority job. In order for backfill scheduling to be effective, user's jobs
  should specify reasonable and accurate time limits. Refer to the
  [backfill FAQ entry](faq.md#backfill) and
  [Scheduling Configuration Guide](sched_config.md)
  for more details.

For any scheduler, you can check priorities of jobs using the commands
`scontrol show job` and `sprio`. Pay particular attention
to the **LastSchedEval** and **Scheduler** fields for pending jobs. These
will help determine if a job may be getting skipped by the backfill scheduler,
perhaps due to limits imposed through some
[SchedulerParameters](slurm.conf.md#OPT_SchedulerParameters).

If a job is evaluated by a scheduler and left pending, it will have a
[job reason code](job_reason_codes.md) summarizing why the
scheduler did not start it. If the reason does not provide enough information,
it may be helpful to [increase logging](#logs) with
**DebugFlags=Backfill,SelectType** set.

### Jobs and nodes are stuck in COMPLETING state

This is typically due to non-killable processes associated with the job.
Slurm will continue to attempt terminating the processes with SIGKILL, but
some jobs may be stuck performing I/O and non-killable.
This is typically due to a file system problem and may be addressed in
a couple of ways.

1. Fix the file system and/or reboot the node. **-OR-**
2. Set the node to a DOWN state and then return it to service
   (`scontrol update NodeName=<node> State=down Reason=hung_proc`
   and `scontrol update NodeName=<node> State=resume`).
   This permits other jobs to use the node, but leaves the non-killable process in
   place. If the process should ever complete the I/O, the pending SIGKILL should
   terminate it immediately. **-OR-**
3. Use the
   [UnkillableStepProgram](slurm.conf.md#OPT_UnkillableStepProgram)
   and [UnkillableStepTimeout](slurm.conf.md#OPT_UnkillableStepTimeout)
   configuration parameters to automatically respond to processes which cannot be
   killed, such as by sending email or rebooting the node.

If it looks like the cause is not filesystem problems it may take some
debugging to find the cause. If you can reproduce the behavior you can
[increase the verbosity](#logs) on a node you can use to reproduce
the problem. The **slurmd** log file should then have more information to
help troubleshoot the issue.

Looking at the [slurmctld log](#logs) may also provide clues. If
nodes stop responding, you may want to look into why since they may prevent job
cleanup and cause jobs to remain in a COMPLETING state. When looking for
connectivity problems, the relevant log entries should look something like this:

```
error: Nodes node[00,03,25] not responding
Node node00 now responding
```

### Nodes are getting set to a DOWN state

1. Check the reason why the node is down using the command
   `scontrol show node <name>`.
   This will show the reason why the node was set down and the time when it
   happened. If there is insufficient disk space, memory space, etc. compared to
   the parameters specified in the **slurm.conf** file then either fix the node
   or change **slurm.conf**.
2. If the reason is "Not responding", then check communications between the
   control machine and the DOWN node using the command `ping <address>`
   being sure to specify the **NodeAddr** values configured in **slurm.conf**.
   If ping fails, then fix the network or addresses in **slurm.conf**.
3. Next, log in to a node that Slurm considers to be in a DOWN state and check
   if **slurmd** is running with the command `ps -el | grep slurmd`.
   * If **slurmd** is not running, restart it (typically as user **root** using
     the command `systemctl restart slurmd`). You should check the
     [slurmd log](#logs) for an indication of why it failed. You can get
     the status of the running daemon by executing the command
     `scontrol show slurmd` on the node of interest. Check the value of
     "Last slurmctld msg time" to determine if **slurmctld** is able to
     communicate with **slurmd**.
   * If **slurmd** is running but not responding (a very rare situation),
     then kill and restart it (typically as user **root** using the commands
     `systemctl stop slurmd` and then `systemctl start slurmd`).
4. If still not responding, try again to rule out
   [network and configuration problems](#network).
5. If still not responding, use the [instructions above](#logs) to
   increase the verbosity of debug messages, or to run it in the foreground (as
   **root**). Again check the log file for an indication of why it failed.

### Networking and configuration problems

1. Check the **slurmctld** and/or **slurmd** [log files](#logs)
   for an indication of why it is failing.
2. Check for consistent **slurm.conf** and credential files on
   the node(s) experiencing problems.
3. If this is a user-specific problem, check that the user is configured on the
   controller(s) as well as the compute nodes. The user does not need to be able to
   login, but their user ID must exist.
4. Check that compatible versions of Slurm exist on all of the nodes (execute
   `sinfo -V` or `rpm -qa | grep slurm`). Compare the
   versions present in your environment with the
   [Compatibility Window](upgrades.md#compatibility_window).

### "Cannot resolve X plugin operations" on daemon startup

This means that symbols expected in the plugin were not found by the daemon.
This typically happens when the plugin was built or installed improperly or the
configuration file is telling the plugin to use an old plugin (perhaps from the
previous version of Slurm). Restart the daemon in verbose mode for more
information (e.g., `slurmctld -Dvvvvv`).

### "Job credential replayed" in *SlurmdLogFile* or *srun* output

This error is indicative of the **slurmd** daemon not being able to
respond to job initiation requests from the **srun** command in a timely
manner (a few seconds). This causes **srun** to resend the job initiation
request. When the **slurmd** daemon finally starts to respond, it processes
both requests. The second request is rejected and the event is logged with the
"**credential replayed**" error. If you check the [log files](#logs),
you should see signs of the **slurmd** daemon's non-responsiveness. A variety
of factors can be responsible for this problem, including:

* Diskless nodes encountering network problems
* Very slow Network Information Service (NIS)
* The [Prolog](prolog_epilog.md) script taking a long time to run

It may be necessary to configure
[MessageTimeout](slurm.conf.md#OPT_MessageTimeout) in
**slurm.conf** to a value higher than the default 10 seconds.

### "Unable to accept new connection: Too many open files"

The **srun** command automatically increases its open file limit to
the hard limit in order to process all of the standard input and output
connections to the launched tasks. It is recommended that you set the
open file hard limit to 8192 across the cluster.

### "Batch JobId=# missing from batch node <node> (not found BatchStartTime after startup)"

A shell is launched on node zero of a job's allocation to execute
the submitted program. The **slurmd** daemon executing on each compute
node will periodically report to **slurmctld** what programs it
is executing. If a batch program is expected to be running on some
node (i.e., node zero of the job's allocation) and is not found, the
message above will be logged and the job canceled. This typically is
associated with exhausting memory on the node or some other critical
failure that cannot be recovered from.

### Multi-Instance GPU not working with Slurm and PMIx; GPUs are "In use by another client"

PMIx uses the **hwloc API** for different purposes, including OS device
features like querying sysfs folders (such as `/sys/class/net` and
`/sys/class/infiniband`) to get the names of Infiniband HCAs. With
the above mentioned features, hwloc defaults to querying the OpenCL devices,
which creates handles on `/dev/nvidia*` files. These handles are kept
by slurmstepd and will result in the following error inside a job:

```
$ nvidia-smi mig --id 1 --create-gpu-instance FOO,FOO --default-compute-instance
Unable to create a GPU instance on GPU 1 using profile FOO: In use by another client
```

In order to use Multi-Instance GPUs with Slurm and PMIx you can instruct
hwloc to not query OpenCL devices by setting the
`HWLOC_COMPONENTS=-opencl` environment variable for **slurmd**,
i.e., setting this variable in a systemd override file for **slurmd**.

### Slurmd crashes with Intel GPUs

Starting in Slurm 24.05, **slurmd** crashes have been observed when
certain Intel GPU drivers try to load. Specifically, the
`intel-level-zero-gpu` package has been observed to cause this crash,
while the `libze-intel-gpu1` package works properly.
(The exact package names can vary depending on the Linux distribution used.)
If **slurmd** crashes on a node with Intel GPUs, switch to a different driver
package, restart the node, then try again.

### "srun: error: Unable to accept connection: Resources temporarily unavailable"

This has been reported on some larger clusters running SUSE Linux when
a user's resource limits are reached. You may need to increase limits
for locked memory and stack size to resolve this problem.

### "Warning: Note very large processing time" in *SlurmctldLogFile*

This error is indicative of some operation taking an unexpectedly
long time to complete, over one second to be specific.
[Increasing the verbosity](#logs) of **slurmctld** should identify
which operation(s) are experiencing long delays. These long delays are often
from file system access (writing state information or getting user information).
Another possibility is that the node on which **slurmctld** executes has
exhausted memory and is paging. Try running the program `top` to
check for this possibility.

### "Duplicate entry" causes slurmdbd to fail

This problem has been rarely observed with MySQL, but not MariaDB.
The root cause of the failure seems to be reaching the upper limit on the auto
increment field. Upgrading to MariaDB is recommended.
If that is not possible then: backup the database, remove the duplicate
record(s), and restart **slurmdbd** as shown below.

```
$ slurmdbd -Dvv
...
slurmdbd: debug:  Table "cray_job_table" has changed.  Updating...
slurmdbd: error: mysql_query failed: 1062 Duplicate entry '2711-1478734628' for key 'id_job'
...

$ mysqldump --single-transaction -u<user> -p<pass> slurm_acct_db >/tmp/slurm_db_backup.sql

$ mysql
mysql> use slurm_acct_db;
mysql> delete from cray_job_table where id_job='2711-1478734628';
mysql> quit;
Bye
```

If necessary, you can edit the database dump and recreate the database as
shown below.

```
$ mysql
mysql> drop database slurm_acct_db;
mysql> create database slurm_acct_db;
mysql> quit;
Bye

$ mysql -u<user> -p<pass> </tmp/slurm_db_backup.sql
```

### "could not find plugin for application/json" (or application/yaml)

Several parts of Slurm use the centralized serializer plugins to produce or
parse JSON and YAML. A serializer plugin for a format is only required when a
function that needs that format is executed. If no loaded plugin provides it,
the function fails with an error such as:

```
slurmctld: fatal: serializer_required: could not find plugin for application/json
```

The list of places that use the serializer plugins grows with each release, so
it is not documented here. Use the error above to find the missing format.

For **application/json**, the `serializer/xjson` plugin is always
built and needs no external library. Make sure that at least one of the
`serializer/xjson` or `serializer/json` plugins is
installed. To use the `serializer/json` plugin, Slurm must be
configured, compiled, and installed with the JSON-C library. Configure can be
made to explicitly request it:

```
./configure --with-json=PATH $@
```

If [SerializerPlugins](slurm.conf.md#OPT_SerializerPlugins) is set,
it must include **xjson** or **json**.

For **application/yaml**, Slurm must be configured, compiled, and
installed with libyaml. Configure can be made to explicitly request it:

```
./configure --with-yaml=PATH $@
```

If [SerializerPlugins](slurm.conf.md#OPT_SerializerPlugins) is set,
it must include **yaml**.

Most distributions include packages to make installation relatively easy.
Please make sure to install the 'dev' or 'devel' packages along with the
library packages. We also provide explicit instructions on how to install
[JSON-C](related_software.md#json) and
[libyaml](related_software.md#yaml) from source.