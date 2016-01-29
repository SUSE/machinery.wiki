### Inspect the container

```
machinery inspect-container --extract-files opensuse
```

### Export the inspected data as autoyast config

```
./bin/machinery export-autoyast --autoyast-dir /tmp/opensuse_container opensuse
```

### Get required commands and boot options from the README in the exported data

```
cd /tmp/opensuse_container/opensuse-autoyast
less README.md
```

E.g. 
command to serve autoyast file:
```
cd /tmp/opensuse_container/opensuse-autoyast; python -m SimpleHTTPServer
```

boot options to be provided to installation:
```
autoyast2=http://10.160.4.45:8000/autoinst.xml
```

### Start installation using virt-manager

- Serve the autoyast config using the command provided in the README.md
- Start virt-manager 
- Click on _File_->_New Virtual Machine_
- Choose installation media source, e.g. local install media 
- Click _Forward_
- Provide path/url to install media
- Expand _URL options_
- Enter Autoyast URL as provided in the README.md **without the** _autoyast2=_ **prefix**
- Click _Forward_
- Choose Ram and CPU count
- Click _Forward_
- Choose Virtual disk size
- Click _Forward_
- Enter a name for the VM
- Click _Finish_

The installation is now starting and runs automatically using the autoyast config