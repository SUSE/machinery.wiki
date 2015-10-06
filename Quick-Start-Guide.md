This quick start guide shows the first steps how to [use Machinery](#first-usage) to new users.

If you haven't installed Machinery yet, please follow the instructions of the [[Installation Guide|Installation]].

Machinery is based on the idea of an universal system description. It describes the configuration and content of a system. Machinery can create such a system description by inspecting a running system. For an inspection Machinery retrieves information about a machine via SSH and stores it as a system description.

In the following commands `$MYHOST` is the hostname or IP address of the Linux host you want to inspect. The host has to be reachable via SSH.

If you don't have a separate host you want to inspect, specify `127.0.0.1` in order to inspect your local machine.

Run the following commands as normal user as Machinery doesn't require root privileges on your machine.

1. **Generate and copy your SSH key to the host (if you haven't done this yet)**
   ```
$ ssh-keygen
$ ssh-copy-id root@$MYHOST
   ```

2. **Run an inspection of that host**
   ```
$ machinery inspect $MYHOST
   ```
   ![machinery-inspect.png](https://raw.githubusercontent.com/SUSE/alfred/master/quickstart/images/machinery-inspect.png?token=AH5zm6ViWquH-0E1YAWxIoSz1YETAuoKks5WHRKnwA%3D%3D)

3. **Review the results of the inspection**
   ```
$ machinery show $MYHOST
   ```
   ![machinery-show.png](https://raw.githubusercontent.com/SUSE/alfred/master/quickstart/images/machinery-show.png?token=AH5zm9nq-nnnRQiEHn6pYF_UgdDAESpSks5WHRLSwA%3D%3D)

4. **Review the results of the inspection in your web browser**
   ```
$ machinery show $MYHOST --html
   ```
   ![machinery-list.png](https://raw.githubusercontent.com/SUSE/alfred/master/quickstart/images/machinery-show-html.png?token=AH5zmwux-HSVyxaxhqJF0MzdNHj76cRRks5WHRLtwA%3D%3D)


5. **Work with system descriptons**
  * **List all system descriptions**
    ```
$ machinery list
    ```
    ![machinery-list.png](https://raw.githubusercontent.com/SUSE/alfred/master/quickstart/images/machinery-list.png?token=AH5zm_R-gmENpTl6qkLlbx_XIJtBLmUWks5WHRL8wA%3D%3D)

  * **Copy a system description**
    ```
$ machinery copy DESCRIPTION NEW_DESCRIPTION_NAME
    ```

  * **Delete a system description**
    ```
$ machinery remove DESCRIPTION
    ```

6. **Learn more about the usage of Machinery**

   Machinery offers help and documentation on the command line:

    * **Get a list of all available commands**
   
      ```
$ machinery help
      ```

    * **Get help for a specific command**
  
      ```
$ machinery COMMAND --help
      ```
    
  Machinery also guides you through a typlical workflow by showing hints. After many commands Machinery prints a hint on which command you probably want to run next.

  There is [user documentation](http://machinery-project.org/manual.html) which describes the Machinery's commands in detail.
   
   
   




