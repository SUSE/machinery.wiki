# Howto upgrade a SLE11 SP3 system to SLE12 with help of machinery

A sample walk through an update of a SLE11 SP3 system with apache serving some static page to a SLE12 system while retaining the webserver functionality.

**Requirements**:

* a SLE11 SP3 system running apache and serving at least one static page
* a SLE12 medium, e.g. a DVD
* a different system running machinery

**Steps**:

1. inspect the SLE11 SP3 system<br>
    ```./bin/machinery inspect -x $host -n $host_sles11sp3``` 


2. upgrade the sle11 sp3 system
    * boot from DVD (or other source) into the sle12 installer
    * select 'upgrade system'
    * follow the system upgrade dialogues

3. reinspect the now upgraded SLE12 system<br>
    ```./bin/machinery inspect -x $host -n $host_sles12```

4. compare the two data from both inspections to see the changes that were made to the system by the upgrade
    * compare all scopes
    ```./bin/machinery compare --show-all $host_sles11sp3 $host_sles12```
    * compare the os versions
    ```./bin/machinery compare --scope os $host_sles11sp3 $host_sles12```
    * compare users and groups
    ```./bin/machinery compare --scope users,groups $host_sles11sp3 $host_sles12```
    * compare changed managed files
    ```./bin/machinery compare --scope config-files $host_sles11sp3 $host_sles12```



