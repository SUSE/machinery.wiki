
Machinery gets lots of new features that might be interesting for users.
As these features could not be stable enough for every day use, we have added an experimental feature option in the Machinery configuration file.
We also list current experimental features available for Machinery on this wiki page to give an overview.

## Enabling experimental features

In order to enable experimental features run the `machinery config` command:

```
machinery config experimental_features on
```

To see if you have enabled any experimental features, run:

```
machinery config experimental_features
```

To turn off any experimental features, run:

```
machinery config experimental_features off
```

## Current Experimental Features

* Global `--exclude` option
	#### DESCRIPTION

    This option filters the given path when using the `inspect` or `show` commands.

	####USAGE

	*	Using filters in their generic form is possible with the global 

			--exclude=FILTER_DEFINITION 

		option which is available in all commands.

	* 	Multiple filters can be read from a file by using an @-prefixed file name as argument: 

			--exclude=@FILENAME.

	* 	When applying the filters you can decide whether to use black and white listening.

		Blacklist:
		Excludes the given path or directory
		
			$ machinery --exclude=FILTER_DEFINITION COMMAND HOSTNAME

		Whitelist:
		Excludes everything but the given path or directory	

			$ machinery --exclude=/unmanaged_files/files/name!=/var/cache/ inspect myhost

	* Each filter has to begin with a scope followed by an argument.<!-- toms: Scope? Where, what definition? -->
      The filter argument can be compared with the term given behind the equals sign. Available scopes and
      arguments can be seen on [System Description Format](https://github.com/SUSE/machinery/wiki/System-Description-Format).
		
		For more information about filtering visit:	[Filtering System Descriptions](https://github.com/SUSE/machinery/blob/master/docs/Filtering-Design.md)
	
	#### EXAMPLES

	* Excludes `/var/cache` from unmanaged files on inspection of host **myhost**:

	        $ machinery --exclude=/unmanaged_files/files/name=/var/cache/ inspect myhost

	* Show all enabled services in description **myhost**:
	
			  $ machinery --exclude='/services/services/state!=enabled' show myhost

	* Excludes filters, which are line separated in given **myfile.txt** file:

			  $ machinery --exclude=@/tux/home/myfile.txt inspect myhost

* `--html` option for the `compare` command

	#### DESCRIPTION
	   The `--html` option passed to `machinery compare` shows the comparison of two system descriptions in the web browser.

	#### EXAMPLE

	* Compares **myhost** and **yourhost** and opens a comparison in HTML format in your web browser:

			$ machinery compare --html myhost yourhost
* `containerize -c | --container-dir` command


#### DESCRIPTION

Detects workloads from a system description and creates a recommendation for corresponding container setup

#### ARGUMENTS

* **NAME** (required):
Name of the system description.

#### OPTIONS
* `-c CONTAINER-DIR`, `--container-dir=CONTAINER-DIR` (required):
Write the docker application related files to a subdirectory at the specified directory.

#### EXAMPLES
* Detects workloads from system description **myhost** and writes it to the **/tmp** directory:
```
$ machinery containerize myhost --container-dir /tmp
```
 