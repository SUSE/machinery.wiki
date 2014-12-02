Machinery can help you to do offline upgrades of systems from one operating system version to another. This is a sample walk through an update of a SUSE Linux Enterprise Server 11 Service Pack 3 system to SUSE Linux Enterprise Server 12. As an example it uses a system, which is running a web server serving static pages.

Machinery is used to clone the initial system and validate the result of the migration. This way you can create an upgraded system without affecting the original system, so you can test that the result works and does what is expected before taking down the original system or doing changes to it, which are hard to revert in case of problems.

## Requirements

* SLES 11 SP3 system
* Separate machine, where the new system is set up and tested
* SLES 12 medium, e.g. a DVD
* Different system running Machinery

## Steps

The instructions will refer to the original system as `$host_original` and the migrated system as `$host_migrated`. Replace them by the real names of the hosts you use.

### 1. Clone the original SLES 11 SP3 system

Start with inspecting the original system to create a full description which contains all the information needed to replicate the system as base for the migration:

    machinery inspect -x $host_original

Then create a new system on the target machine, which is supposed to run the migrated system. We will do this by exporting an AutoYaST profile from the description of our system to be migrated and use AutoYaST to get the new system installed. The first step is to clone the description, so we can use the original as a reference to validate the result later:

    machinery copy $host_original $host_target

To create the AutoYaST profile use:

    machinery export-autoyast $host_target --autoyast-dir=/tmp/my_migration/

This generated AutoYaST profile can be adapted to additional requirements (e.g. adding an additional hard disk, network card, or user). This is described in the [AutoYaST ducumentation](http://doc.opensuse.org/projects/autoyast/).

Then install the new system using the exported AutoYaST profile. There are different ways to install a new system via AutoYaST. They are described in the section about [Invoking the Auto-Installation Process](http://doc.opensuse.org/projects/autoyast/Invoking.html#invoking_autoinst) in the AutoYaST documentation or/and in the [parameter description of Linuxrc](https://en.opensuse.org/SDB:Linuxrc#AutoYaST_Profile_Handling).

Now you have a clone of the system you want to migrate.

### 2. Upgrade the SLES 11 SP3 system

Follow the steps to do an offline in-place upgrade of the new system:

* Boot from DVD (or other source) into the SLES 12 installer
* Select 'upgrade system'
* Follow the system upgrade dialogues

Now you have an upgraded system running SLES 12 on a new machine, which should have the same functionality as the original system.

### 3. Validate the result of the migration

To validate that the system was upgraded successfully we inspect the new system and compare it with the old system. Start with inspecting the new system:

    machinery inspect -x $host_target

This creates a new description, which can be used to compare it to the old one. Run the comparison and check the parts of the system which are most relevant to you to see the changes that were made to the system by the upgrade. Some examples:

#### Compare the os versions

    machinery compare --scope os $host_original $host_target

This will create the following output:

```
# Operating system

Only in '$host_original':
  Name: SUSE Linux Enterprise Server 11
  Version: 11 SP3
  Architecture: x86_64

Only in '$host_target':
  Name: SUSE Linux Enterprise Server 12
  Version: 12
  Architecture: x86_64
```

You can see that the version of the operating system was correctly upgraded.

#### Compare users and groups

    machinery compare --scope users,groups $host_original $host_target

This will create an output like this:

```
# Users

Only in '$host_target':
  * ftpsecure (Secure FTP User, uid: 493, gid: 65534, shell: /bin/false)
  * nscd (User for nscd, uid: 494, gid: 495, shell: /sbin/nologin)
  * openslp (openslp daemon, uid: 492, gid: 2, shell: /sbin/nologin)
  * polkitd (User for polkitd, uid: 499, gid: 498, shell: /sbin/nologin)
  * rpc (user for rpcbind, uid: 497, gid: 65534, shell: /sbin/nologin)
  * rtkit (RealtimeKit, uid: 498, gid: 497, shell: /bin/false)
  * scard (Smart Card Reader, uid: 495, gid: 496, shell: /usr/sbin/nologin)
  * statd (NFS statd daemon, uid: 496, gid: 65534, shell: /sbin/nologin)

# Groups

Only in '$host_original':
  * mail (gid: 12)
  * maildrop (gid: 59)

Only in '$host_target':
  * lock (gid: 54)
  * mail (gid: 12, users: postfix)
  * maildrop (gid: 59, users: postfix)
  * nscd (gid: 495)
  * polkitd (gid: 498)
  * rtkit (gid: 497)
  * scard (gid: 496)
  * systemd-journal (gid: 499)
```

You can see that there are some new users in SLES 12 and that all users of SLES 11 SP3 are still there. You can also see that there are some new groups and the `mail` and `maildop` groups now include the `postfix` user.

#### Compare the complete systems

    machinery compare --show-all $host_original $host_target

This will list all differences between the system. It creates a list, which for example contains all the packages with their new versions, changed configuration files and files not managed by RPM.

This gives you complete insight in what has changed by the migration and you can check that nothing unintentional happened.
