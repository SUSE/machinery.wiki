# Experimental Machinery Features

As Machinery gets a lot new features that might not yet be stable enough for every day use but might already be very interesting to users, we added an Experimental Feature switch to the machinery configuration in order to enable such features. We also list current experimental features available for machinery on this wiki page to give an overview.

## Enabling experimental features

In order to use experimental features you have to edit the machinery configuration and turn them on. To do so you need to edit the config file located at

```
~/.machinery/machinery.config
```

and add the line

```
experimental_features: true
```

to it. Once done the experimental features listed below will be available to you.

## Current experimental features

* Global `--exclude` option

    The global `--exclude` option allows for specifying filters according to [Filter specification](https://github.com/SUSE/machinery/blob/master/docs/Filtering-Design.md). Currently the `inspect` and `show` commands adhere to those filters.