Machinery can help you to do offline upgrades of systems from one operating system version to another. This is a sample walk through an update of a Red Hat Enterprise Linux 6 system to SUSE Linux Enterprise Server 12. As an example it uses a system, which is running a web server serving static pages.

Machinery is used to get an overview about the initial system and to validate the result of the migration. This way you can create an upgraded system without affecting the original system, so you can test that the result works and does what is expected before taking down the original system or doing changes to it, which are hard to revert in case of problems.

## Requirements

* RHEL6 system
* Separate machine, where the new system is set up and tested
* SLES 12 medium, e.g. a DVD
* Different system running Machinery

## Steps

The instructions will refer to the original system as `$host_rhel` and the migrated system as `$host_sles`. Replace them by the real names of the hosts you use.

### 1. Inspect RHEL6 system

Start with inspecting the original system to create a full description which contains all the information needed to create a report:

    machinery inspect --extract-files $host_rhel

### 2. Show the report 

Show the report which describes the services running on the RHEL6 system.

    machinery show --html $host_rhel

Based on this page you can find out details about configuration, e.g. running services, on $host_rhel.
