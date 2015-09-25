## Installation on openSUSE

The quickest way to install Machinery on openSUSE is the one-click installer:

* [Install on openSUSE 13.1](http://software.opensuse.org/ymp/systemsmanagement:machinery/openSUSE_13.1/machinery.ymp?base=openSUSE%3A13.1query=machinery)
* [Install on openSUSE 13.2](http://software.opensuse.org/ymp/systemsmanagement:machinery/openSUSE_13.2/machinery.ymp?base=openSUSE%3A13.2query=machinery)
* [Install on openSUSE Tumbleweed](http://software.opensuse.org/ymp/systemsmanagement:machinery/openSUSE_Tumbleweed/machinery.ymp?base=openSUSE%3ATumbleweed&query=machinery)


Alternatively you can install Machinery using zypper:

* openSUSE 13.1:
  ```
  # zypper ar http://download.opensuse.org/repositories/systemsmanagement:/machinery/openSUSE_13.1/ machinery
  # zypper ref
  # zypper in machinery
  ```

* openSUSE 13.2:
  ```
  # zypper ar http://download.opensuse.org/repositories/systemsmanagement:/machinery/openSUSE_13.2/ machinery
  # zypper ref
  # zypper in machinery
  ```

* openSUSE Tumbleweed:
  ```
  # zypper ar http://download.opensuse.org/repositories/systemsmanagement:/machinery/openSUSE_Tumbleweed/ machinery
  # zypper ref
  # zypper in machinery
  ```



## Installation on SUSE Linux Enterprise Server 12

Machinery is part of the module `Advanced System Management` in SLES. Install it as follows:

1. Start the SUSE Customer Center module:
   ```
# yast2 scc
   ```

2. Click `Select Extensions`.

3. Select `Advanced Systems Management Module 12`.

4. Proceed with `Next` and accept the package selections.

5. Review the summary and close the installation report with `Finish`.

5. Run as root:
   ```
# zypper in machinery
   ```
