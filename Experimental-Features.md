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

    The global `--exclude` option allows for specifying filters according to [Filter specification](https://github.com/SUSE/machinery/blob/master/docs/Filtering-Design.md). Currently the `inspect` and `show` commands adhere to those filters.

* HTML output for `compare` command

   The `--html` option passed to `machinery compare` shows the result of comparison of two system descriptions in the web browser.