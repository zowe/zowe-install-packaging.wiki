This documentation only covers differences comparing to normal Zowe installation and configuration. Check https://docs.zowe.org/stable/user-guide/install-zos.html before continue.

## Download test Zowe build

Download the most recent build from [PR-2049](https://zowe.jfrog.io/ui/repos/tree/General/libs-snapshot-local%2Forg%2Fzowe%2F1.21.0-PR-2049) and install as usual.

**Expected result:** install the build and start Zowe as usual, the Zowe instance should pass all [sanity test](https://github.com/zowe/zowe-install-packaging/tree/users/jack/yaml-config/tests/sanity).

## Prepare zowe.yaml file

Run `${INSTANCE_DIR}/bin/utils/convert-to-zowe-yaml.sh` to convert your `instance.env` to matching YAML configuration. The `zowe.yaml` will be placed into your instance directory. Now you can remove your `instance.env` and restart Zowe.

**Expected result:** Zowe should start without any issues.

## Customize component-level certificates

When you customize `zowe-setup-certificates.env` before running `zowe-setup-certificates.sh`, you may already notice new variables `COMPONENT_LEVEL_CERTIFICATES`, `EXTERNAL_COMPONENT_CERTIFICATES` and `EXTERNAL_COMPONENT_CERTIFICATE_ALIASES`. Read the instruction, uncomment and modify value of `COMPONENT_LEVEL_CERTIFICATES`.

To successfully run `zowe-setup-certificates.sh` on Sysplex, the script may not be able to find your z/OSMF configuration, or fall back to wrong value. To proper define where is z/OSMF, define `ZOWE_ZOSMF_HOST` and `ZOWE_ZOSMF_PORT environment variables. `ZOWE_ZOSMF_HOST` should be the domain name of your Dynamic VIP Address (DVIPA). In our case, it's `zhaplex.svl.ibm.com`. For example.

```
export ZOWE_ZOSMF_HOST=zhaplex.svl.ibm.com
export ZOWE_ZOSMF_PORT=443
```

Now you can run `zowe-setup-certificates.sh` again.

**Expected result #1,** you should see these extra files in `<keystore>/localhost/`:

```
localhost.keystore.app-server.cer
localhost.keystore.app-server.cer-ebcdic
localhost.keystore.app-server.csr
localhost.keystore.app-server.key
localhost.keystore.app-server_signed.cer
localhost.keystore.gateway.cer
localhost.keystore.gateway.cer-ebcdic
localhost.keystore.gateway.csr
localhost.keystore.gateway.key
localhost.keystore.gateway_signed.cer
localhost.keystore.zss.cer
localhost.keystore.zss.cer-ebcdic
localhost.keystore.zss.csr
localhost.keystore.zss.key
localhost.keystore.zss_signed.cer
```

These are the PEM format certificates.

**Expected result #2,** run below command to list content of the keystore:

```
$ keytool -v -list -storepass password -storetype PKCS12 -keystore localhost.keystore.p12
```

You should see certificates generated for each components with proper alias name like this:

```
Alias name: gateway
Creation date: Apr 7, 2021
Entry type: keyEntry
Certificate chain length: 2
Certificate[1]:
Owner: CN=Zowe Service - gateway, OU=API Mediation Layer, O=Zowe Sample, L=Prague, ST=Prague, C=CZ
```

**Expected result #3,** check `<keystore>/zowe-certificates.env`, it should show instructions like this:

```shell
# To configure certificate for gateway, you can add these entries to "components.gateway" of your YAML configuration:
# certificate:
#   keystore:
#     alias: gateway
#   pem:
#     key: /global/zowe/keystore121/localhost/localhost.keystore.gateway.key
#     certificate: /global/zowe/keystore121/localhost/localhost.keystore.gateway.cer-ebcdic
# To configure certificate for app-server, you can add these entries to "components.app-server" of your YAML configuration:
# certificate:
#   keystore:
#     alias: app-server
#   pem:
#     key: /global/zowe/keystore121/localhost/localhost.keystore.app-server.key
#     certificate: /global/zowe/keystore121/localhost/localhost.keystore.app-server.cer-ebcdic
# To configure certificate for zss, you can add these entries to "components.zss" of your YAML configuration:
# certificate:
#   keystore:
#     alias: zss
#   pem:
#     key: /global/zowe/keystore121/localhost/localhost.keystore.zss.key
#     certificate: /global/zowe/keystore121/localhost/localhost.keystore.zss.cer-ebcdic
```

The component level `certificate` instruction will overwrite part of the values defined in `zowe.internalCertificate`.

## Configure Zowe instance

You can run `zowe-configure-instance.sh` as usual to create Zowe instance directory. For example, `zowe-configure-instance.sh -c /global/zowe/instance121`.

**Expected result,** you will see these extra information introducing YAML configuration.

```
As technical preview, Zowe now provides a new way to customize your instance with a YAML file.
You can convert your instance.env file by running this script:
  <instance-dir>/bin/utils/convert-to-zowe-yaml.sh > <instance-dir>/zowe.yaml
The zowe.yaml will take effect once you delete or rename your <instance-dir>/instance.env file.
This YAML configuration format is mandatory to deploy Zowe in a Parallel Sysplex environment.
```

Now you can delete your `<instance-dir>/instance.env` and start Zowe.

**Expected result,** Zowe should start as normal without issues.

## Configure launcher `ZWESLSTC`

During installation, you may notice lines like this showing on the output:

```
launcher/install.sh ZWESLSTC copied to <dataset-prefix>.SZWESAMP
launcher/install.sh ZWELNCH program copied to <dataset-prefix>.SZWEAUTH
```

Follow these steps to enable launcher.

### Copy ZWESLSTC to proclib

You can find `ZWESLSTC` in `<dataset-prefix>.SZWESAMP`. Copy over to your proclib and make sure these values are correct:

1. STEPLIB DSNAME should point to your `<dataset-prefix>.SZWEAUTH`. For example, `//STEPLIB  DD   DSNAME=IBMUSER.ZWE121.SZWEAUTH,DISP=SHR`.
2. `INSTANCE_DIR=#instance_dir` should point to your instance directory. For example, `INSTANCE_DIR=/global/zowe/instance121`.

You can also use utility script to copy proclib:

```
cd <runtime>/scripts/utils
./zowe-copy-to-JES.sh -s <dataset-prefix>.SZWESAMP -i ZWESLSTC -r USER.PROCLIB -o ZWESLSTC -f /global/zowe/logs/launcher-stc.log
```

### Define started task

Run below command to to customize runtime user for `ZWESLSTC` and refresh `STARTED` profile.

```
RDEFINE STARTED ZWESLSTC.* STDATA(USER(ZWESVUSR) GROUP(ZWEADMIN) TRUSTED(NO)) DATA('ZOWE LAUNCHER')
SETROPTS RACLIST(STARTED) REFRESH
```

### Start Zowe with ZWESLSTC

Run this command to start Zowe: `/S ZWESLSTC`