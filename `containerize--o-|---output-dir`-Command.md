#### DESCRIPTION

Detects workloads from a system description and creates a recommendation for corresponding container setup

#### ARGUMENTS

* **NAME** (required):

Name of the system description.

#### OPTIONS
* `-o OUTPUT-DIR`, `--output-dir=OUTPUT-DIR` (required):

Write the docker application related files to a subdirectory at the specified directory.

#### EXAMPLES
* Detects workloads from system description **myhost** and writes it to the **/tmp** directory:
```
$ machinery containerize myhost --output-dir /tmp
```
 