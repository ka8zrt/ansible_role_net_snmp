net_snmp
=========

This role installs a NetSNMP daemon package and configures it for use in
monitoring the target system.

Requirements
------------

None

Role Variables
--------------

The variables for this role are divided into two groups, those dealing with the
installation, and those dealing with the configuration. They are:

### Variables controlling installation

The following variables are only used for installing the software and activating
the `snmpd` daemon. They are as follows:

```yaml
    snmp_skip_install: []
```

A list of hosts to be skipped over when installing Net-SNMP.

```yaml
    snmp_pkgs: net-snmp
```

The name of the Net-SNMP package, and any other packages which need to be
installed, but which will not automatically be installed by the package
manager.

```yaml
    snmpd_service: snmpd
```

The name of the service for the `snmpd` daemon.

### Variables for configuring NetSNMP itself.

The following variables are those understood by this role in the template which
is used for producing the `snmpd.conf` file. The variable names are those of the
directive in the configuration file, with a prefix of `snmp_`. The descriptions
have been taken directly from the sample `snmpd.conf` file provided with the
NetSNMP package
.
```yaml
    snmp_syslocation: ""
```

syslocation: The [typically physical] location of the system.
   Note that setting this value here means that when trying to
   perform an snmp SET operation to the sysLocation.0 variable will make
   the agent return the "notWritable" error code.  IE, including
   this token in the snmpd.conf file will disable write access to
   the variable.
   arguments:  location_string

```yaml
    snmp_syscontact: ""
```

syscontact: The contact information for the administrator
   Note that setting this value here means that when trying to
   perform an snmp SET operation to the sysContact.0 variable will make
   the agent return the "notWritable" error code.  IE, including
   this token in the snmpd.conf file will disable write access to
   the variable.
   arguments:  contact_string

```yaml
    snmp_sysservices: -1
```

sysservices: The proper value for the sysServices object.
   arguments:  sysservices_number

```yaml
    snmp_rouser: []
```

rouser: a SNMPv3 read-only user
   arguments:  user [noauth|auth|priv] [restriction_oid]

```yaml
    snmp_rwuser: []
```

rwuser: a SNMPv3 read-write user
   arguments:  user [noauth|auth|priv] [restriction_oid]

```yaml
    snmp_rocommunity: []
```

rocommunity: a SNMPv1/SNMPv2c read-only access community name
   arguments:  community [default|hostname|network/bits] [oid]

```yaml
    snmp_rwcommunity: []
```

rwcommunity: a SNMPv1/SNMPv2c read-write access community name
   arguments:  community [default|hostname|network/bits] [oid]

```yaml
    snmp_authtrapenable: 1
```

authtrapenable: Should we send traps when authentication failures occur
   arguments: 1 | 2   (1 = yes, 2 = no)

```yaml
    snmp_trapcommunity: ""
```

trapcommunity: Default trap sink community to use
   arguments: community-string

```yaml
    snmp_trapsinks: []
```

trapsink: A SNMPv1 trap receiver
   arguments: host [community] [portnum]

```yaml
    snmp_trap2sinks: []
```

trap2sink: A SNMPv2c trap receiver
   arguments: host [community] [portnum]

```yaml
    snmp_informsinks: []
```

informsink: A SNMPv2c inform (acknowledged trap) receiver
   arguments: host [community] [portnum]

```yaml
    snmp_procs: []
```

proc: Check for processes that should be running.
     proc NAME [MAX=0] [MIN=0]

     NAME:  the name of the process to check for.  It must match
            exactly (ie, http will not find httpd processes).
     MAX:   the maximum number allowed to be running.  Defaults to 0.
     MIN:   the minimum number to be running.  Defaults to 0.

   The results are reported in the prTable section of the UCD-SNMP-MIB tree
   Special Case:  When the min and max numbers are both 0, it assumes
   you want a max of infinity and a min of 1.

```yaml
    snmp_disks: []
```

disk: Check for disk space usage of a partition.
   The agent can check the amount of available disk space, and make
   sure it is above a set limit.

    disk PATH [MIN=100000]

    PATH:  mount path to the disk in question.
    MIN:   Disks with space below this value will have the Mib's errorFlag set.
           Can be a raw integer value (units of kB) or a percentage followed by the %
           symbol.  Default value = 100000.

   The results are reported in the dskTable section of the UCD-SNMP-MIB tree

```yaml
    snmp_includeAllDisks: false
```

A boolean to indicate whether or not all disks should be included in the SNMP
data.

```yaml
    snmp_loads: []
```

load: Check for unreasonable load average values.
   Watch the load average levels on the machine.

    load [1MAX=12.0] [5MAX=12.0] [15MAX=12.0]

    1MAX:   If the 1 minute load average is above this limit at query
            time, the errorFlag will be set.
    5MAX:   Similar, but for 5 min average.
    15MAX:  Similar, but for 15 min average.

   The results are reported in the laTable section of the UCD-SNMP-MIB tree

```yaml
    snmp_files: []
```

file: Check on the size of a file.
   Display a files size statistics.
   If it grows to be too large, report an error about it.

    file /path/to/file [maxsize_in_kilobytes]

      if maxsize is not specified, assume only size reporting is needed.

   The results are reported in the fileTable section of the UCD-SNMP-MIB tree

Dependencies
------------

A list of other roles hosted on Galaxy should go here, plus any details in regards to parameters that may need to be set for other roles, or variables that are used from other roles.

Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: servers
      roles:
         - { role: cinnion.net_snmp, x: 42 }

License
-------

BSD-3-Clause

Author Information
------------------

This role was created 2026 July 27 by [Douglas Wade Needham](https://www.ka8zrt.com).
