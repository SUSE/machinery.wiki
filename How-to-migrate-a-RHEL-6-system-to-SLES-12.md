Machinery can help you to do offline upgrades of systems from one operating system version to another. This is a sample walk through an update of a Red Hat Enterprise Linux 6 system to SUSE Linux Enterprise Server 12. As an example it uses a system, which is running a web server serving static pages.

Machinery is used to get an overview about the initial system and to validate the result of the migration. This way you can create an upgraded system without affecting the original system, so you can test that the result works and does what is expected before taking down the original system or doing changes to it, which are hard to revert in case of problems.

## Requirements

* RHEL6 system
* Separate machine, where the new system is set up and tested
* SLES 12 medium, e.g. a DVD
* Different system running Machinery
* Advanced administrator's knowledge

## Steps

The instructions will refer to the original system as `$host_rhel` and the migrated system as `$host_sles`. Replace them by the real names of the hosts you use.

### 1. Inspect RHEL6 system

Start with inspecting the original system to create a full description which contains all the information needed to create a report:

    $ machinery inspect --extract-files $host_rhel

### 2. Get an overview about the RHEL6 system

In this step you want to understand the system's configuration, this requires advanced administrator's knowledge. An html report by machinery makes this easier.

Show the report which describes the RHEL6 system:

    $ machinery show --html $host_rhel

You need to interpret the report and find the essential information, this requires advanced administrator's knowledge. Based on this page you can find out details about configuration, e.g. running services, on $host_rhel.

In this example the critical information is following:

* Unmanaged files: /var/www/html/*
* Sevices: httpd

These items need to migrated to the new SLES12 system.

### 3. Re-build same functionality on a SLES12 system

Using the insight we got from the report we will setup a SLES12 system which offers the same service and delivers the same web pages.

* Setup Standard SLES12 System

  See: https://www.suse.com/documentation/sles-12/pdfdoc/book_quickstarts/book_quickstarts.pdf 

* Install and Enable Web Server:

   `# zypper in httpd`

   `# systemctl start apache2.service`

   `# systemctl enable apache2.service`

* Copy the Static HTML Pages 
 
   The location of static html pages is on RHEL a different than on SLES.
   These files need to be copied from `/var/www/html` on RHEL to `/srv/www/htdocs` on SLES:

   `$ scp -r $host_rhel:/var/www/html/* $host_sles:/src/www/htdocs/`

### 4. Validate the result of the migration

To validate that the system was upgraded successfully we check that the original web pages are available on `$host_sles` by accessing the host with a web browser.