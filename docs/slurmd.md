# Slurm Workload Manager - slurmd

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

# slurmd

Section: Slurm Daemon (8)  
Updated: Slurm Daemon  
[Index](#index)

## NAME

slurmd - The compute node daemon for Slurm.

## SYNOPSIS

**slurmd** [*OPTIONS*...]

## DESCRIPTION

**slurmd** is the compute node daemon of Slurm. It monitors all tasks
running on the compute node , accepts work (tasks), launches tasks, and kills
running tasks upon request.

## OPTIONS

**--authinfo**
:   Used with configless to set an alternate AuthInfo parameter to be used to
    establish communication with slurmctld before the configuration file has been
    retrieved. (E.g., to specify an alternate MUNGE socket location.)

    : **-b** : Report node rebooted when daemon restarted. Used for testing purposes. : **-c** : Discard the saved **slurmd** state and kill all jobs and job steps running on this node. Restarting **slurmd** without **-c** is normally sufficient after an abnormal termination; independent **[slurmstepd](slurmstepd.md)**(8) processes handle the execution of job steps and are picked up again on restart. Use **-c** when the jobs on this node should actually be killed. : **-C** : Print the actual hardware configuration (not the configuration from the slurm.conf file) and exit. The format of output is the same as used in **slurm.conf** to describe a node's configuration plus its uptime. You may use **--parameters** to specify options such as 'l3cache\_as\_socket' which may alter the reported node topology. : **--ca-cert-file <file>** : Absolute path to CA certificate used for fetching configuration when running configless in a TLS enabled cluster. : **--conf <node parameters>** : Used in conjunction with the **-Z** option. Used to override or define additional parameters of a dynamic node using the same syntax and parameters used to define nodes in the slurm.conf. Specifying any of **CPUs**, **Boards**, **SocketsPerBoard**, **CoresPerSocket** or **ThreadsPerCore** will override the defaults defined by the **-C** option. **NodeName** is not supported; use **-N** instead. **Port** sets the port the slurmd listens on. It defaults to **SlurmdPort**. If the slurmd creates the node when it registers, slurmctld uses this **Port** to reach it; a node created with **scontrol create** keeps the **Port** given there (**SlurmdPort** if none), so the two must match. This can also be used to specify a cloud node's topology, in which case the **-Z** flag should not be used (e.g., --conf="topology=topo-switch:s1"). **HRES** may be given to add the dynamic node to hierarchical resource layers (e.g., --conf 'HRES=[{"hres\_name":"power","layer\_name":"rack2"}]'); see the **NodeName** **HRES** parameter in **[slurm.conf](slurm.conf.md)**(5). For example if *slurmd -C* reports ``` NodeName=node1 CPUs=16 Boards=1 SocketsPerBoard=1 CoresPerSocket=8 ThreadsPerCore=2 RealMemory=31848 ``` the following --conf specifications will generate the corresponding node definitions: ``` --conf "Gres=gpu:2" NodeName=node1 CPUs=16 Boards=1 SocketsPerBoard=1 CoresPerSocket=8 ThreadsPerCore=2 RealMemory=31848 Gres=gpu:2 ``` ``` --conf "RealMemory=30000" NodeName=node1 CPUs=16 Boards=1 SocketsPerBoard=1 CoresPerSocket=8 ThreadsPerCore=2 RealMemory=30000 ``` ``` --conf "CPUs=16" NodeName=node1 CPUs=16 RealMemory=331848 ``` ``` --conf "CPUs=16 RealMemory=30000 Gres=gpu:2" NodeName=node1 CPUs=16 RealMemory=30000 Gres=gpu:2" ``` GPU detection occurs automatically when: : • **--conf** does not specify any GPU GRES: : • **gres.conf** does not contain any explicit GPU GRES records for the node: : • **gres.conf** does not contain **AutoDetect=off** If **AutoDetect** in **gres.conf** specifies a particular detection mechanism (e.g., **NVML**, **NVIDIA**, **RSMI**, **AMD**, **oneAPI**, **NRT**), it will use that mechanism to try to detect a GPU. If no **AutoDetect** is specified, the slurmd defaults to the **full** GPU detection method. The following shows GPU autodetection behavior for a node with 2 local A100 GPUs: no --conf, no AutoDetect in gres.conf: ``` NodeName=node1 CPUs=16 Boards=1 SocketsPerBoard=1 CoresPerSocket=8 ThreadsPerCore=2 RealMemory=31848 Gres=gpu:a100:2 ``` --conf "Gres=tmpfs:1000", no AutoDetect in gres.conf: ``` NodeName=node1 CPUs=16 Boards=1 SocketsPerBoard=1 CoresPerSocket=8 ThreadsPerCore=2 RealMemory=31848 Gres=tmpfs:1000,gpu:a100:2 ``` --conf "Gres=tmpfs:1000", AutoDetect=nvml in gres.conf: ``` NodeName=node1 CPUs=16 Boards=1 SocketsPerBoard=1 CoresPerSocket=8 ThreadsPerCore=2 RealMemory=31848 Gres=tmpfs:1000,gpu:a100:2 ``` --conf "Gres=tmpfs:1000", AutoDetect=off in gres.conf: ``` NodeName=node1 CPUs=16 Boards=1 SocketsPerBoard=1 CoresPerSocket=8 ThreadsPerCore=2 RealMemory=31848 Gres=tmpfs:1000 ``` : **--conf-server <host|ip address>[:<port>]** : Comma-separated list of controllers, the first being the primary slurmctld. A port can (optionally) be specified for each controller. These hosts are where the slurmd will fetch the configuration from when running in "configless" mode. **NOTE**: If specifying an IPv6 address, wrap the <ip address> in [] to distinguish the address from the port. This is required even if no port is specified. : **-d <file>** : Specify the fully qualified pathname to the **slurmstepd** program to be used for shepherding user job steps. This can be useful for testing purposes. : **-D** : Run **slurmd** in the foreground with logging copied to stderr. : **--extra <arbitrary string>** : Set "extra" data on node startup. If this is a json string and **SchedulerParameters=extra\_constraints** is set in slurm.conf, then jobs may use the --extra option to filter based on this "extra" data. It is applied only when **slurmd** starts and the node has not registered with **slurmctld** before or has booted since it last responded, not when only **slurmd** is restarted, so a value set with **[scontrol](scontrol.md)**(1) is kept until the node boots again with **slurmd** started with **--extra**. : **-f <file>** : Read configuration from the specified file. See **NOTES** below. : **-F[feature]** : Start this node as a Dynamic Future node. It will try to match a node definition with a state of **FUTURE**, optionally using the specified feature to match the node definition. : **-G** : Print Generic RESource (GRES) configuration (based upon slurm.conf GRES merged with gres.conf contents for this node) and exit. : **-h** : Help; print a brief summary of command options. : **--instance-id <cloud instance id>** : Set cloud instance ID on node startup. : **--instance-type <cloud instance type>** : Set cloud instance type on node startup. : **-L <file>** : Write log messages to the specified file. : **-M** : Lock slurmd pages into system memory using mlockall (2) to disable paging of the slurmd process. This may help in cases where nodes are marked DOWN during periods of heavy swap activity. If the mlockall (2) system call is not available, an error will be printed to the log and slurmd will continue as normal. It is suggested to set **LaunchParameters=slurmstepd\_memlock** in **[slurm.conf](slurm.conf.md)**(5) when setting **-M**. : **-n <value>** : Set the daemon's nice value to the specified value, typically a negative number. Also note the **PropagatePrioProcess** configuration parameter. : **-N <nodename>** : Run the daemon with the given nodename. With **-Z**, this sets the name of the dynamic node (the default is the hostname). Otherwise, it is used to emulate a larger system with more than one slurmd daemon per node, which requires that Slurm be built using the --enable-multiple-slurmd configure option. : **--parameters <slurmd parameters>** : Allows for temporary node-specific changes to SlurmdParameters. Can be used alongside **-C** to specify options such as 'l3cache\_as\_socket' which may alter the reported node topology. These parameters are appended to any node-specific Parameters defined in slurm.conf. : **-s** : Change working directory of slurmd to SlurmdLogFile path if possible, or to SlurmdSpoolDir otherwise. If both of them fail it will fallback to /var/tmp. : **--systemd** : Use when starting the daemon with systemd. This will allow slurmd to notify systemd of the new PID when using 'scontrol reconfigure'. : **-v** : Verbose operation. Multiple -v's increase verbosity. : **-V**, **--version** : Print version information and exit. : **-Z** : Start this node as a Dynamic Normal node. If no **--conf** is specified, then the slurmd will register with the same hardware configuration (except GRES) as defined by the **-C** option. A finite **SuspendTime** in **--conf** is accepted even when automatic power save is not configured. In that case, **slurmctld** logs a warning, and the value has no effect until power save is configured in *slurm.conf* and **slurmctld** is reconfigured or restarted.

## ENVIRONMENT VARIABLES

The following environment variables can be used to override settings
compiled into slurmd.

**ABORT\_ON\_FATAL**
:   When a fatal error is detected, use abort() instead of exit() to terminate the
    process. This allows backtraces to be captured without recompiling Slurm.

    : **SLURM\_CONF** : The location of the Slurm configuration file. This is overridden by explicitly naming a configuration file on the command line. : **SLURM\_DEBUG\_FLAGS** : Specify debug flags for slurmd to use. See DebugFlags in the **[slurm.conf](slurm.conf.md)**(5) man page for a full list of flags. The environment variable takes precedence over the setting in the slurm.conf.

## HTTP server

By default, **slurmd** accepts incoming HTTP/1.1 compliant requests
to any listening socket.
Various fields in **[slurm.conf](slurm.conf.md)**(5) affect this functionality:
**SlurmdPort** controls the listening sockets,
**SlurmdHttpAuthParameters** controls HTTP authentication support, and
**CommunicationParameters=disable\_http** disables this functionality.
Requests may be wrapped in TLS encryption regardless of the configured
**TLSType**.
Available endpoints are:

**GET /**
:   Get list of endpoints.

    : **GET /healthz** : Test if **slurmd** loaded successfully. Returns HTTP 200 with a body of **HEALTHY** on success. Returns HTTP 500 with an empty body on failure. : **GET /livez** : Test if **slurmd** loaded successfully. Returns HTTP 200 with a body of **LIVE** on success. Returns HTTP 500 with an empty body on failure. : **GET /readyz**[**?verbose**] : Test if **slurmd** is ready to accept incoming RPCs. The optional **verbose** query parameter will result in a verbose output intended for development use. The verbose schema is subject to change at any time and is not documented. Returns HTTP 200 on success with a body of **READY**, or with the probe detail instead if **verbose** produced any. Returns HTTP 500 on failure, with the probe detail as the body if **verbose** produced any and an empty body otherwise. A verbose request requires authentication as root or **SlurmUser**, which is only possible when **SlurmdHttpAuthParameters** is set. Returns HTTP 401 for a missing or invalid credential, and HTTP 403 for any other authenticated user.

## SIGNALS

**SIGTERM SIGINT SIGQUIT**
:   **slurmd** will shutdown cleanly.

    : **SIGHUP** : Reloads the slurm configuration files, similar to 'scontrol reconfigure'. : **SIGUSR2** : Reread the log level from the configs, and then reopen the log file. This should be used when setting up **logrotate**(8). : **SIGPIPE** : This signal is explicitly ignored.

## CORE FILE LOCATION

If slurmd is started with the **-D** option then the core file will be
written to the current working directory.
Otherwise if **SlurmdLogFile** is a fully qualified path name
(starting with a slash), the core file will be written to the same
directory as the log file. Otherwise the core file will be written to
the **SlurmdSpoolDir** directory, or "/var/tmp/" as a last resort. If
none of the above directories can be written, no core file will be
produced.

## NOTES

It may be useful to experiment with different **slurmd** specific
configuration parameters using a distinct configuration file
(e.g. timeouts). However, this special configuration file will not be
used by the **slurmctld** daemon or the Slurm programs, unless you
specifically tell each of them to use it. If you desire changing
communication ports, the location of the temporary file system, or
other parameters used by other Slurm components, change the common
configuration file, **slurm.conf**.

If you are using configless mode with a login node that runs a lot of client
commands, you may consider running **slurmd** on that machine so it can
manage a cached version of the configuration files. Otherwise, each client
command will use the DNS record to contact the controller and get the
configuration information, which could place additional load on the controller.

## COPYING

Copyright (C) 2002-2007 The Regents of the University of California.
Copyright (C) 2008-2010 Lawrence Livermore National Security.
Copyright (C) 2010-2022 SchedMD LLC.
Produced at Lawrence Livermore National Laboratory (cf, DISCLAIMER).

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

## FILES

/etc/slurm.conf

## SEE ALSO

**[slurm.conf](slurm.conf.md)**(5), **[slurmctld](slurmctld.md)**(8)

---



## Index

[NAME](#lbAB): [SYNOPSIS](#lbAC): [DESCRIPTION](#lbAD): [OPTIONS](#lbAE): [ENVIRONMENT VARIABLES](#lbAF): [HTTP server](#lbAG): [SIGNALS](#lbAH): [CORE FILE LOCATION](#lbAI): [NOTES](#lbAJ): [COPYING](#lbAK): [FILES](#lbAL): [SEE ALSO](#lbAM)

---

This document was created by
*man2html* using the manual pages.  
Time: 21:01:10 GMT, December 15, 2026