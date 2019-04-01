# Packaging of Zowe on z/OS

## Current z/OS packaging

Main Zowe PAX file for z/OS is a regular PAX archive that is unpacked to a "build" directory 
(for example `/u/users/plape03/zowe/builds/1.0.1`).

This PAX file is exploded to:

```
├── files
│   ├── ZLUX.pax
│   ├── api-mediation-package-0.8.4.pax
│   ├── assets
│   │   └── api-catalog.png
│   ├── data-sets-api-server-0.1.1-boot.jar
│   ├── explorer-jes-0.0.15.pax
│   ├── explorer-mvs-0.0.10.pax
│   ├── explorer-uss-0.0.9.pax
│   ├── jobs-api-server-0.1.1-boot.jar
│   ├── scripts
│   │   ├── data-sets-api-server-start.sh
│   │   └── jobs-api-server-start.sh
│   ├── templates
│   │   └── ZOWESVR.jcl
│   └── zss.pax
├── install
│   ├── zowe-check-prereqs.sh
│   ├── zowe-install-apf-server.sh
│   ├── zowe-install-apf-server.yaml
│   ├── zowe-install.sh
│   └── zowe-install.yaml
├── licenses
│   └── zowe_licenses_full.zip
├── manifest.json
└── scripts
    ├── ocopyshr.clist
    ├── ocopyshr.sh
    ├── opercmd
    ├── run-zowe.sh
    ├── zlux-install-script.sh
    ├── zowe-api-mediation-configure.sh
    ├── zowe-api-mediation-install.sh
    ├── zowe-config-stc.sh
    ├── zowe-copy-proc.sh
    ├── zowe-explorer-api-configure.sh
    ├── zowe-explorer-api-install.sh
    ├── zowe-explorer-ui-configure.sh
    ├── zowe-explorer-ui-install.sh
    ├── zowe-init.sh
    ├── zowe-install-existing-plugin.sh
    ├── zowe-install-iframe-plugin.sh
    ├── zowe-parse-yaml.sh
    ├── zowe-prepare-runtime.sh
    ├── zowe-runtime-authorize.sh
    ├── zowe-start.sh
    ├── zowe-stop.sh
    ├── zowe-verify.sh
    ├── zowe-zlux-configure-certificates.sh
    ├── zowe-zlux-configure-ports.sh
    └── zss
        ├── ocopyshr.rexx
        ├── zowe-xmem-apf.sh
        ├── zowe-xmem-check-access.sh
        ├── zowe-xmem-check-if-pdse.sh
        ├── zowe-xmem-check-if-sms.sh
        ├── zowe-xmem-check-profile.sh
        ├── zowe-xmem-check-stc-profile.sh
        ├── zowe-xmem-check-user.sh
        ├── zowe-xmem-dataset-exists.sh
        ├── zowe-xmem-define-stc-profile.sh
        ├── zowe-xmem-define-stc-user.sh
        ├── zowe-xmem-define-xmem-profile.sh
        ├── zowe-xmem-deploy-loadmodule.sh
        ├── zowe-xmem-deploy-parmlib.sh
        ├── zowe-xmem-deploy-proclib.sh
        ├── zowe-xmem-parse-yaml.sh
        ├── zowe-xmem-permit.sh
        └── zowe-xmem-ppt.sh
```        

The `install/zowe-install.sh` script executes scripts in the `scripts` directory. These scripts:
- Unpack or copy files in the `files` directory to the Zowe instance root directory
- Read values of some configuration parameters from `install/zowe-install.yaml` or the users profile `~/.zowe_profile`
- Detect values of some configuration parameters
- Modify files in the Zowe instance directory
- Copy a member to PROCLIB

How a file gets to the Zowe PAX file for z/OS?

1. The file is stored in GitHub of a Zowe project (for example https://github.com/zowe/api-layer/blob/master/scripts/apiml_cm.sh) or is used by the build process of a Zowe project and ends up in an artifact (for example: `gateway-service/build/libs/gateway-service.jar`)
2. The project has its own process how the artifacts for Zowe are prepared (for example https://github.com/zowe/api-layer/blob/master/zowe-install/build.gradle)
3. Artifacts for Zowe are published to Zowe Artifactory (https://gizaartifactory.jfrog.io/gizaartifactory/libs-release-local/com/ca/mfaas/sdk/mfaas-zowe-install/)
4. The zowe-install-packaging pipeline that can run only of Zowe Jenkins (https://github.com/zowe/zowe-install-packaging/blob/master/Jenkinsfile) gets the artifacts using specification at https://github.com/zowe/zowe-install-packaging/blob/master/artifactory-download-spec.json.template to download all the necessary artifacts
5. These artifacts together with other files are added to the Zowe PAX file for z/OS.

One possible approach to SMP/E installation is to take the files that are installed by Zowe installation and package them as SMP/E elements (e.g. PAX file for each directory that then explored by `pax` during SMP/E APPLY phase).
 
## Proposal

- Each component of Zowe is packaged using an existing package manager (for example Yarn - https://yarnpkg.com/ or npm - https://www.npmjs.com/package/npm) that can run on z/OS and on other platforms (it limits us to Java or Node.js, possibly Bash)
- The Zowe on z/OS is a set of Zowe packages and their dependencies
- The installation (laying the files down a file system) is done by the "package manager" which checks dependencies and installs packages from a repository of the packages (npmjs.com, Zowe Artifactory, a directory on zFS from SMP/E installation)
- Any installation can be updated by new package(s) that can come from any source
- Zowe packages that do not require z/OS can be running on any platform that has the Java and Node.js prereqs (for example Windows, macOS, Linux, Docker)
- The SMP/E packaging packages the Zowe packages (archives) as SMP/E elements together with an "installation wrapper" that installs the packages using the package manager
- The configuration scripts are another package that can be updated
