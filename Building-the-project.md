##Dependencies
Go dependencies should be automatically downloaded when you ```go get``` the project. If that does not happen for some reasons you can download them manually:
```
go get github.com/gorilla/websocket gopkg.in/mgo.v2
```

The slave subsystem will also require you to have the following system dependencies installed:
```
gcc (tested on 4.7 or higher)
btrfs-progs (tested on 4.0+)
libblkid-dev
```

##Building
The project uses the recommended default structure for the GOPATH directory and is "go gettable", however go get will print some warnings, even though it successfully downloads the sources. Building requires specifying which subsystem you want to build, i.e.  if you want to build the slave application:
```
cd slave && go build
```
Which will produce the slave executable. Please note that the slave subsystem is by design only supposed to work on Linux.