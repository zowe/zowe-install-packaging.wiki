## 0.9 release
### Packaging
```
/zlux-app-server
  /bin
    /zssServer
     zssServer.sh
```
At install time the zssServer APF auth bit is set using checkAttr in the script zowe-runtime-authorize.sh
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

## 1.0 release


