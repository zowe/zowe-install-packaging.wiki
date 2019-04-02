# Proposal - Separate runtime and instance data 

Hills:
- [Upgrade](Install-Experience-To-Be#Upgrade)
- [Extend](Install-Experience-To-Be#Extend)

Note:
- This is inspired by Brightside Enterprise API ML installation - https://docs.google.com/document/d/1WrzRCRot1BgFI-WrGz41lOpa1Zk5LAcfKWEx36TY04c/edit?usp=sharing

Goals:
- Separate read-only artifacts ("runtime") and instance data (configuration files + user data)
- Reorganize it and unify some conventions

Structure: 
*   **/usr/lpp/zowe/runtime/v1** _(read-only zFS filesystem created as a result of SMP/E installation or new zowe-extract.sh script before we will have SMP/E installation, each directory can be a different FMID or we can how one for Zowe core?)_
    *   **api-mediation**
        *   api-catalog (? - Zowe Desktop app)
        *   apiml-auth (? - zLUX authentication plugin)
        *   scripts
            *   apiml-cm.sh (? - move to install)
        *   templates
            *   api-mediation-start-gateway.sh
            *   ...
        *   jars
            *   *.jar
    *   **core-services**	
        *   jes-explorer
        *   ...
    *   **install**
        *   zowe-configure.sh - "Zowe configuration script" that creates a new instance of Zowe from this deployed runtime
        *   **templates**
            *   zowe-start.sh
            *   ...
        *   **internal**
            *   api-mediation-configure.sh
            *   explorers-configure.sh
            *   zlux-configure.sh
    *   **zlux**
        *   **zlux-app-server**
            *   bin
            *   doc
            *   lib
            *   node_modules
            *   
        *   **zlux-server-framework**
        *   ...
    *   **apps** - place where other apps can add (mount) their runtimes
        *   **_vendor-appid_**
    *   manifest.json - metadata about the installed version

*   **/usr/lpp/zowe/instance/test** _(instance directory - per instance - with configuration and user data, this is new zFS file system)_
    *   **runtime** (symlink to the runtime directory: /usr/lpp/zowe/runtime/v1)
    *   **api-mediation**
        *   **keystore** (it can be overridden by _config/zowe.json_ to enable shared keystore)
        *   **api-defs** (Zowe core API services)
        *   **scripts**
            *   api-mediation-start-gateway.sh
            *   ...
    *   **jcls** - ?
    *   **scripts**
        *   **internal**
            *   ...
        *   zowe-start.sh
        *   zowe-stop.sh
        *   zowe-certificate-management.sh (a smart version that is connected to the current instance keystore)
    *   **config** - configuration parameter shared by Zowe instance
        *   zowe.json
            *   appPath - list of directories where apps can be installed to
            *   keystorePath - directory with Zowe keystore (or keyring name in future)
            *   in the future, all the configurable parameters for Zowe kernel and core can be there
    *   **apps** - a place where other apps can place their configuration when they are added/installed to the Zowe instance (multiple directories can be added to "APP_PATH" list in _config/zowe.json_)
        *   **api-defs** - static definitions
            *   vendor-appid.yml
            *   ...
        *   **plugins**
            *   vendor-appid.json
            *   ...
        *   **config** - configuration of the apps?
        *   **data** - a place where apps can mount their zFS filesystems for large data
    *   **zlux**
        *   **server-config**
            *   zluxserver.json
            *   zlux.keystore.*
            *   ...
        *   **plugins** - Zowe kernel and core plugins
            *   org.zowe.api.catalog.json
            *   ...
        *   **plugin-storage**
            *   org.zowe.zlux.ng2desktop
            *   ...
            *   all apps that are used in this instance ?	


