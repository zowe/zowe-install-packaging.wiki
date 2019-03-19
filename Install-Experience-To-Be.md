Install Experience To Be:

# 1. Hills

- [Upgrade](#Upgrade)

As a system programmer I can update Zowe to the next release without losing configuration data or user preferences.
Configuration data includes ports, key and trust store data, dependency locations (z/OSMF, Java, node).
User preferences include MVD pinned items, app preferences, …
After the upgrade I do not have to redefine the configuration data.
As a site if I have extended Zowe with additional non-base desktop apps, southbound servers, these are preserved during the upgraded and not lost 

- [Install](#Install)

As a system programmer I can install Zowe using a recognized z/OS installer
SMP/E allow binaries to be laid out but does not perform configuration.
FMID allows an SMP/E installed package to be a shared component so subsequent SMP/E installs can detect and use, install if not present, and check levels.
SMP/E allows rollback of installs and install history auditing
Can SMP/E be used by companies other than IBM or does it require IBM infrastructure ?
SH: Do we need to consider the new z/OS install process as an alternative to SMP/e?

- [Configure](#Configure)

As a system programmer or developer I can configure variable configuration data in my Zowe instance in a single place (for example ports, locations of dependencies, keystores).  This could be a PARMLIB, and when a Zowe instance is started these values are injected into the environment.  There should be no need to edit configuration data deep in files themselves, allowing a fully automated and paramaterized bring up of a Zowe instance.

- [Start](#Start)

As a developer or application tester from a single Zowe install I can start independent isolated Zowe runtimes without having to create separate Zowe installs.  This allows testing of a private dev/shared dev/staging environment for a developer of an extension MVD app or southbound API server.
Some config data would be shared (key and trust store, dependency locations).  
Some config data would be isolated (ports)
Each independent instance can define extension apps (API southbound servers, MVD apps).

- [Base Support](#Base Support)

- [Extend](#Extend)

As an ISV or distributor of an extension of Zowe's capabilities, I would like to be able to extend an already installed Zowe on a USS file system without requiring any changes to the base Zowe runtime of configuration.  This will allow upgrade of the base without my configuration extensions being lost.

- [Commercial Support](#Commercial Support)

As a commercial vendor 

- [Lifecycle](#Lifecycle)

As a system programmer bringing up a Zowe instance, I can throttle which services are run.  Base ZWESVR will bring up the core services of API Mediation Layer and Virtual Desktop servers, however other services and applications can be configured to be not started, and can be started and stopped and lifecycled independently of the core.  Likewise core application services such as the API mediation layer or the desktop can be lifecycled without requiring the overriding started task to be stopped and restarted.

- [User IDs](#User IDs)

As an end user of Zowe I can see permission errors when the user ID running/installing Zowe doesn't have correct permissions to the SAF groups required by Zowe.
As a security administration I can choose a default user id and group for the ZOWE started tasks and configuring read/write access to the Zowe USS folders.  I can also override these to be user and admin groups of my choice based on my company's security guidelines.

-----

D) As a system programmer I can keep a production of Zowe alive and install a staging version for testing of the next version(s) of Zowe

Research:  One server with multiple services in Eureaka.   Micro service works where each API comes from its own server.  How do we do this with one app server that has multiple apps in it ?
	
As a system programmer I can bring up a Zowe kernel and independently stop and start and upgrade individual micro services.
	Zowe kernel includes the API mediation layer and MVD

As a system programmer installing Zowe the first time I lay it down I will generate the certificate and import z/OSMF into the trust store, and I will not be required to do this on subsequent installs or upgrades.
	The keystore, truststore, .cer files are part of the configuration data.


E) As someone wanting to service Zowe I can collect consolidated log files

User ID hill.

Sysplex aware hill. 

HA.   

Address space hill.  Reduce / optimize the number of address spaces and allow independent cycling / migrating
