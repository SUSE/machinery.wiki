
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

* Global `--exclude` option see [here](https://github.com/SUSE/machinery/wiki/Global-%60exclude%60-option)
* `--html` option for `compare` command see [here](https://github.com/SUSE/machinery/wiki/%60html%60-Option-for-the-%60compare%60-Command)
* `containerize -o | --output-dir` command see [here](https://github.com/SUSE/machinery/wiki/%60containerize--o-%7C---output-dir%60-Command) 