# Install Problems / Issues
This wiki is to capture the problems we find from Zowe users who are unable to successfully install and successfully start the Zowe server started task.  Anyone who encounters a problem with a Zowe environment should check whether it is something that's already known and if not add to the wiki.  This is to help us build more automated scripts into Zowe to troubleshoot as well as update the documentation.
## Problem Determination script
Zowe is being extended to include problem determination scripts.  
### Pre install (before creating a Zowe runtime)
/install/zowe-pre-install.sh can be run before an install zowe-pre-install.sh to report whether the environment has enough pre-reqs, space, ... for Zowe to be successful. 
### Verify Zowe runtime
/scripts/zowe-verify.sh can be run from inside a Zowe runtime and will report on the health of that instance, whether it's not started and can be started successfully, whether it's healthy and all of the endpoints are available, and well as the in-between states.
https://github.com/zowe/zowe-install-packaging/issues/118

## Pre-req problems


## Runtime problems

LOCAL_HOST not mapped causing the explorer-server to be unable to locate z/OSMF.
APF Authorized and Program bits not set successfully on the explorer-server/wlp/usr/Atlas/
Unable to allocate the ports
