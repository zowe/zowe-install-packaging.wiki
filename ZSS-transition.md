## 0.9 release
### Packaging
ZLUX.pax is included with the build.  
### Installation
ZLUX.pax is expanded in the script
$INSTALL_DIR/scripts/zlux-install-script.sh to create the files in the $RUNTIME_DIR
```
/zlux-app-server
  /bin
    /zssServer
     zssServer.sh
```
The zssServer APF auth bit is set using checkAttr in the script zowe-runtime-authorize.sh
### Starting
Question ?  How does zssServer get started in 0.9
At runtime the script
/scripts
  /internal
    /run-zowe.sh
starts the script
/zlux-app-server
  /bin
    /nodeServer.sh
### Runtime
The zlux node server talks to the zssServer through an http port

## 1.0 release
### Packaging
Same as 0.9 where ZLUX.pax contains the zlux-app-server directory tree
### Installation
Same as 0.9 where ZLUX.pax is expanded
This talks cross memory to a named load module that ZISSRV01
### Starting
