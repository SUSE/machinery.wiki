# Experimental Machinery Features

As Machinery gets a lot new features that might not yet be stable enough for every day use but might already be very interesting to users, we added an Experimental Feature switch to the machinery configuration in order to enable such features. We also list current experimental features available for machinery on this wiki page to give an overview.

## Enabling experimental features

In order to use experimental features you have to edit the machinery configuration and turn them on. To do so you need to run

```
machinery config experimental_features on
```

Once done the experimental features listed below will be available to you. To see if you have experimental features on or off, just run

```
machinery config experimental_features
```

and to turn them off again run

```
machinery config experimental_features off
```

## Current experimental features

* Global `--exclude` option
	#### DESCRIPTION

    The global `--exclude` is able to filter the given path when using `inspect` or `show` command. It's possible to use black and white listening. 

	####USAGE

	*	Using filters in their generic form is possible with the global 

			--exclude=filter_definition 

		option which is available in all commands.

	* 	Multiple filters can be read from a file by using a @-prefixed file name as argument: 

			--exclude=@FILENAME.

	* 	When applying the filters you can decide whether to use white- or black- listening.

		Blacklist: 
		excludes the given path / directory
		
			$ machinery --exclude=filter_definition COMMAND HOSTNAME

		Whitelist
		excludes everything but the given path / directory	

			$ machinery --exclude=/unmanaged_files/files/name!=/var/cache/ inspect myhost

	* Each filter has to begin with a scope and needs to include an argument which can be compared with the term given behind the equals sign. Available scopes and arguments can be seen on [System Description Format  wiki page.](https://github.com/SUSE/machinery/wiki/System-Description-Format)
		
		For more information about visit: 	[Filter specification](https://github.com/SUSE/machinery/blob/master/docs/Filtering-Design.md)
	
	#### EXAMPLES

	*		Excludes /var/cache from unmanaged files on inspection of host **myhost**:

	        $ machinery --exclude=/unmanaged_files/files/name=/var/cache/ inspect myhost

	* Show all enabled services in description **myhost**:
	
			  $ machinery --exclude='/services/services/state!=enabled' show myhost

	* Excludes filters, which are line separated in given **myfile.txt** file:

			  $ machinery --exclude=@/tux/home/myfile.txt inspect myhost

* `--html` option for the `compare` command

	#### DESCRIPTION
	   The `--html` option passed to `machinery compare` shows the comparison of two system descriptions in the  web browser.

	#### EXAMPLE

	* Compares **myhost** and **yourhost** and opens a comparison in HTML format in your web browser:

			$ machinery compare --html myhost yourhost

