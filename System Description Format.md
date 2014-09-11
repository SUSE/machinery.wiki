This is the documentation of the format Machinery uses to store system
description.

## Structure

Machinery stores each system description in a directory which has the name of
the description. In this directory the actual content of the description is
stored. The description consists of a JSON file named `manifest.json` which
contains all the primary data and meta data for the description. Each scope has
its own section there. Some scopes have additional data stored as files in a
subdirectory of the main system description directory. These subdirecories are
named as the scopes.

By default all system descriptions are stored in the directory `~/.machinery`,
where also the Machinery log file is written.

## Manifest

The primary data and meta data of the description is stored in a `manifest.json`
file. It has an own section for each scope, and an additional section with meta
data.

A simplified example of the manifest can look like this:

```json
{
  "os": {
    "name": "openSUSE 13.1 (Bottle)",
    "version": "13.1 (Bottle)",
    "architecture": "x86_64"
  },
  "packages": [
    {
      "name": "aaa_base",
      "version": "13.1"
    },
    {
      "name": "zypper",
      "version": "1.9.16"
    }
  ],
  "config_files": [
    {
      "name": "/etc/ntp.conf",
      "package_name": "ntp",
      "package_version": "4.2.6p5",
      "status": "changed",
      "changes": [
        "md5"
      ],
      "user": "root",
      "group": "ntp",
      "mode": "640"
    }
  ],
  "meta": {
    "format_version": 1,
    "os": {
      "modified": "2014-08-22T14:34:59Z",
      "hostname": "host.example.org"
    },
    "packages": {
      "modified": "2014-08-22T14:34:59Z",
      "hostname": "host.example.org"
    }
  }
}
```

## Scopes

The file scopes have a sub directory in the system description directory, which
contains the files, which are referenced from the manifest. The structure of
the files directory depends on the specific scope.

The name of the sub directory corresponds to the scope name. Scope names which
consist of multiple words, use underscores to separate the words in the manifest
as well as in the sub directory name.

For example the configuration files of the `config-files` scope are stored in
the directory `config_files`. The config file from the example above is stored
at `~/.machinery/mini/config_files/etc/ntp.conf`.

### global schema
### config files
### changed-managed-files
### unmanaged-files
### os
### users
### groups
### repositories
### packages
### patterns
### services

## Versioning

The system description is versioned by the `format_version` attribute in the
`meta` section in the manifest.

The format version is incremented when the format is changed in a way that older
versions of Machinery can not read the new version of the format anymore.

Older versions of the format will transparently be upgraded and read by newer
version of Machinery.
