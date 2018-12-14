Capture the problems/feedback/issues with the Zowe install experience

# 1. Big animal items

- [Upgrade](#upgrade)
- [Logging](#logging)
- [Docs](#docs)

## Upgrade 
**As is**: How to upgrade a Zowe runtime.  The installer currently overwrites all files so any preferences will be lost.  

## Logging
**As is**: Currently logs are disparate.  
**Ideas**: Look at consolidating logs.

## Docs 
**As is**: Doc is incomplete. 
> User research comment: “Better/Complete installation and Configuration documentation is the best thing that can be done to help folks get up and running so they can see the benefits of Zowe."

**Ideas**: 
* Observe real user install process to identify gaps: What's missing, what needs more clarification
* Reorganize the whole user guide, especially the installation and configuration section and solicit user feedback.
* More troubleshooting information
***
**As is**: Pre-reqs are hard to install. Users follow the doc but was stuck at Node. Some steps for installing Node are not necessary for installing Zowe.
We currently point users to Node.js doc for how to install Node and tell users in our doc that some steps are not needed. This is not ideal user experience. When users perform the installation, they likely will forget what's needed VS what's not.

**Ideas**: 
* For Node install, similar to what we're doing for z/OSMF Lite, document the high level procedures required for Zowe in Zowe doc. 
* For system requirements or prerequsiste configuration, we need a more clear list or better organization of information. A consolidated checklist for example. 

# 2. Backlog

[98] (https://github.com/zowe)Don't run the .profile file to determine the environment variables.  This can launch into bash.  
[127] (https://github.com/zowe/zowe-install-packaging/issues/127) allow tls option to be set for the TN-3270 app from a .yaml setting.  
[144] (https://github.com/zowe/zowe-install-packaging/issues/144) Replace host name from everywhere the installer injects it and use IP address as host name isn't always resolved  
[172] (https://github.com/zowe/zowe-install-packaging/issues/172) zowe-prereq-verify.sh to work with Top secret and ACF2  
