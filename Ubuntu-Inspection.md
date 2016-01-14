## Specialties of Ubuntu inspection

### Config / Changed Managed file inspectors

* Many packages do not provide checksums for every file - check `/var/lib/dpkg/info/<packagename>.md5sums`
* Dpkg is not able to determine if a file size, owner or permission have changed

**Thus machinery is only able to see content changes of files were the maintainer did provide a checksum.**