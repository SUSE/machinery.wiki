This page describes our expectations, conventions, and agreements about documentation.

## User documentation

For now our primary user documentation is the [`machinery` man page](https://github.com/SUSE/machinery/tree/master/machinery/man). This is where all information required or helpful when using the tool is collected. Our target audience are system administrators of the data center.

In addition to the man page there is command line help accessible by `machinery help`. This is the minimal usage information. It should be short and useful for somebody who already knows the concepts and has read the man page. It's mostly a reference.

We might want to add additional documents describing specific work flows or more high-level descriptions in the future.

Our development work flow includes writing documentation for all user-visible parts of the tool. So the man page always should be up to date. Having documentation done is part of our [[Definition of Done]].

We also maintain a [NEWS file](https://github.com/SUSE/machinery/blob/master/machinery/NEWS) describing all changes relevant to users of the tool. It serves as a change log.

## Developer documentation

We currently don't have any specific developer information targeted at third party developers.

The best reference for developers is the [source code](https://github.com/SUSE/machinery). When we will provide APIs meant to be used by third party developers we will add appropriate documentation.