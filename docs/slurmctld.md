# Slurm Workload Manager - slurmctld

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

# slurmctld

Section: Slurm Daemon (8)  
Updated: Slurm Daemon  
[Index](#index)

## NAME

slurmctld - The central management daemon of Slurm.

## SYNOPSIS

**slurmctld** [*OPTIONS*...]

## DESCRIPTION

**slurmctld** is the central management daemon of Slurm. It monitors
all other Slurm daemons and resources, accepts work (jobs), and allocates
resources to those jobs. Given the critical functionality of **slurmctld**,
there may be a backup server to assume these functions in the event that
the primary server fails.

## OPTIONS

**-c**
:   Discard previous **slurmctld** state from its last checkpoint. All
    running and queued jobs will be killed and all node states reset, including
    the *State* and *Reason* fields of DOWN, DRAINED, and DRAINING nodes.
    The last job ID, reservation state, and association/QOS usage are
    unaffected by this option. Dynamically created nodes are not recreated, and
    reservations naming them lose those nodes and may be deleted.
    If the state is unreadable due to a version mismatch, **slurmctld** will
    still refuse to start unless **-i** is also given.

    **NOTE**: It is rare you would ever want to use this in production as all
    jobs will be killed.

    : **-D** : Run **slurmctld** in the foreground with logging copied to stderr. This limits the resilience of 'scontrol reconfigure' and should be avoided in production. : **-f <file>** : Read configuration from the specified file. See **NOTES** below. : **-h** : Help; print a brief summary of command options. : **-i** : Ignore errors found while reading in state files on startup. Warning: Use of this option will mean losing the data that wasn't recovered from the state files. : **-L <file>** : Write log messages to the specified file. : **-n <value>** : Set the daemon's nice value to the specified value, typically a negative number. : **-r** : Recover partial state from last checkpoint: jobs and node DOWN/DRAIN state and reason information state. No partition state is recovered. This is the default action. : **-R** : Recover full state from last checkpoint: jobs, node, partition state, and power save settings. Without this option, previously running jobs will be preserved along with node *State* of DOWN, DRAINED and DRAINING nodes and the associated *Reason* field for those nodes. No other node or partition state will be preserved. : **-s** : Change working directory of slurmctld to SlurmctldLogFile path if possible, or to Slurm's StateSaveLocation otherwise. If both of them fail it will fallback to /var/tmp. : **--systemd** : Use when starting the daemon with systemd. This will allow slurmctld to notify systemd of the new PID when using 'scontrol reconfigure'. **NOTE**: The User and Group options in the slurmctld's systemd unit file need to both specify the SlurmUser. : **-v** : Verbose operation. Multiple **v**'s can be specified, with each '**v**' beyond the first increasing verbosity, up to 6 times (i.e. -vvvvvv). : **-V** : Print version information and exit.

## ENVIRONMENT VARIABLES

The following environment variables can be used to override settings
compiled into slurmctld.

**ABORT\_ON\_FATAL**
:   When a fatal error is detected, use abort() instead of exit() to terminate the
    process. This allows backtraces to be captured without recompiling Slurm.

    : **SLURM\_CONF** : The location of the Slurm configuration file. This is overridden by explicitly naming a configuration file on the command line. : **SLURM\_DEBUG\_FLAGS** : Specify debug flags for the scheduler to use. See DebugFlags in the **[slurm.conf](slurm.conf.md)**(5) man page for a full list of flags. The environment variable takes precedence over the setting in the slurm.conf.

## HTTP server

By default, **slurmctld** accepts incoming HTTP/1.1 compliant requests
to any listening socket.
Various fields in **[slurm.conf](slurm.conf.md)**(5) affect this functionality:
**MetricsType** must be configured for any metrics endpoints to be valid,
**SlurmctldPort** controls the listening sockets,
**SlurmctldHttpAuthParameters** controls HTTP authentication support, and
**CommunicationParameters=disable\_http** disables this functionality.
Requests may be wrapped in TLS encryption regardless of the configured
**TLSType**.
Available endpoints are:

**GET /**
:   Get list of endpoints.

    : **GET /**<*data\_parser*>**/conf** : Get the **slurmctld** configuration, where *data\_parser* is a data\_parser plugin version, such as **v0.0.47**. Requires authentication, which is only possible when **SlurmctldHttpAuthParameters** is set. Returns HTTP 401 for a missing or invalid credential. : **GET /healthz** : Test if **slurmctld** loaded successfully. Returns HTTP 200 with a body of **HEALTHY** on success. Returns HTTP 500 with an empty body on failure. : **GET /livez** : Test if **slurmctld** loaded successfully. Returns HTTP 200 with a body of **LIVE** on success. Returns HTTP 500 with an empty body on failure. : **GET /readyz**[**?verbose**] : Test if **slurmctld** is ready to accept incoming RPCs. The optional **verbose** query parameter will result in a verbose output intended for development use. The verbose schema is subject to change at any time and is not documented. Returns HTTP 200 on success with a body of **READY**, or with the probe detail instead if **verbose** produced any. Returns HTTP 500 on failure, with the probe detail as the body if **verbose** produced any and an empty body otherwise. A verbose request requires authentication as root or **SlurmUser**, which is only possible when **SlurmctldHttpAuthParameters** is set. Returns HTTP 401 for a missing or invalid credential, and HTTP 403 for any other authenticated user. : **GET /metrics/jobs** : Get job metrics. : **GET /metrics/nodes** : Get node metrics. : **GET /metrics/partitions** : Get partition metrics. : **GET /metrics/scheduler** : Return scheduler metrics. : **GET /metrics/jobs-users-accts** : Return user and account job metrics.

Depending on **MetricsAuthUsers**, **MetricsParameters**, and
**PrivateData** in **[slurm.conf](slurm.conf.md)**(5), **GET /metrics\*** requests may
require authentication, which is only possible when
**SlurmctldHttpAuthParameters** is set.
Returns HTTP 401 for a missing or invalid credential, and HTTP 403 for an
authenticated user that is not allowed.

When multiple **SlurmctldHost** entries are configured, a daemon in standby
mode will answer **GET /metrics\*** with HTTP 303 "See Other" with the
**Location** header pointing to the same path and query on the first listed
controller. If no such address is available, the response will be HTTP 503
"Service Unavailable" instead of a redirect. See **SlurmctldHost** in
**[slurm.conf](slurm.conf.md)**(5).

## CORE FILE LOCATION

If slurmctld is started with the **-D** option then the core file will be
written to the current working directory.
Otherwise if **SlurmctldLogFile** is a fully qualified path name (starting
with a slash), the core file will be written to the same directory as the
log file, provided SlurmUser has write permission on the directory.
Otherwise the core file will be written to the **StateSaveLocation**,
or "/var/tmp/" as a last resort. If none of the above directories have
write permission for SlurmUser, no core file will be produced.

## SIGNALS

**SIGTERM SIGINT SIGQUIT**
:   **slurmctld** will shutdown cleanly, saving its current state to the state
    save directory.

    : **SIGABRT** : **slurmctld** will shutdown cleanly, saving its current state, and perform a core dump. : **SIGHUP** : Reloads the slurm configuration files, similar to 'scontrol reconfigure'. : **SIGTSTP** : Stop the process from a terminal. This also stops slurmscriptd. : **SIGUSR2** : Reread the log level from the configs, and then reopen the log file. This should be used when setting up **logrotate**(8). : **SIGPROF** : Logs connection manager state when debug level is at least info. : **SIGCHLD SIGUSR1 SIGXCPU SIGPIPE SIGALRM** : These signals are explicitly ignored.

## NOTES

It may be useful to experiment with different **slurmctld** specific
configuration parameters using a distinct configuration file
(e.g. timeouts). However, this special configuration file will not be
used by the **slurmd** daemon or the Slurm programs, unless you
specifically tell each of them to use it. If you desire changing
communication ports, the location of the temporary file system, or
other parameters used by other Slurm components, change the common
configuration file, **slurm.conf**.

## COPYING

Copyright (C) 2002-2007 The Regents of the University of California.
Copyright (C) 2008-2010 Lawrence Livermore National Security.
Copyright (C) 2010-2022 SchedMD LLC.
Produced at Lawrence Livermore National Laboratory (cf, DISCLAIMER).
CODE-OCEC-09-009. All rights reserved.

This file is part of Slurm, a resource management program.
For details, see <<https://slurm.schedmd.com/>>.

Slurm is free software; you can redistribute it and/or modify it under
the terms of the GNU General Public License as published by the Free
Software Foundation; either version 2 of the License, or (at your option)
any later version.

Slurm is distributed in the hope that it will be useful, but WITHOUT ANY
WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
FOR A PARTICULAR PURPOSE. See the GNU General Public License for more
details.

## SEE ALSO

**[slurm.conf](slurm.conf.md)**(5), **[slurmd](slurmd.md)**(8)

---



## Index

[NAME](#lbAB): [SYNOPSIS](#lbAC): [DESCRIPTION](#lbAD): [OPTIONS](#lbAE): [ENVIRONMENT VARIABLES](#lbAF): [HTTP server](#lbAG): [CORE FILE LOCATION](#lbAH): [SIGNALS](#lbAI): [NOTES](#lbAJ): [COPYING](#lbAK): [SEE ALSO](#lbAL)

---

This document was created by
*man2html* using the manual pages.  
Time: 21:01:10 GMT, December 15, 2026