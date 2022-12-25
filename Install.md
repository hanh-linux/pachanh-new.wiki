# Install

```
Action
-i [--install     ]                       Install packages

Options: install only
-D [--nodeps      ]                       Disable dependencies check
-I [--instype     ] [packages/stage]      Modify install type
-T [--stageroot   ] <path>                Specify where to install stage tarball
```
## Installing packages
A binary package in Hanh Linux contains: 
- Compiled binaries, libraries, configuration files, document,...
- Package information
- Setup script

`pachanh` supports installing local binary packages, remote binary packages and building packages from source.

- To install local packages: 
```
hanh -i <binary tarballs>
```
- To install remote packages: 
```
hanh -i <package name>
```
- To skip dependencies check, add `-D` or `--nodeps` to above commands.

## Installing stage tarballs
A stage tarball in Hanh Linux is a tarball that contain a collection of binary packages that help the users to install the system faster. Hanh Linux stage tarballs are just not stage 3 tarballs, they can work further with a script to adjust the system to work properly (like how flashable zip files work in Android).

`pachanh` supports installing local and remote stage tarballs. 

- To install local stage tarballs: 
```
hanh --instype stage -i <stage tarballs>
```

- To install remote stage tarballs:
```
hanh --instype stage -i <stage tarball names>
```

Remote stage tarballs require your system has `stage` repository.