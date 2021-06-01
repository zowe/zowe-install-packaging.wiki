Some chapters/parts of Zowe documentation probably require changes for Zowe high availability. This page includes only a list of changes. We will add the detailed information once we conclude with this list.

**Chapter 1**: Getting Started

- Zowe overview:
  - Component Overview
    ~~- Add _Zowe Launcher as a component for HA_ (https://github.com/zowe/launcher)~~

- Component Overview - API Mediation Layer
  - API Mediation Layer architecture
    ~~- (Q) Will APIML architecture be different in HA/Sysplex from the single image?~~

  - Key features
    - We have already High-Availability as a key feature High-Availability: `API Mediation Layer is designed with high-availability of services and scalability in mind.` ~~(Q) Do we need to add Caching Service as a key feature for HA or rephrase above High-Availability feature? **YES**~~
      - Caching Service: This feature is designed for Zowe components in a high availability configuration. It supports the High Availability of all components within Zowe, allowing components to be stateless by providing a mechanism to offload their state to a location accessible by all instances of the service, including those which just started.

  - Components
    ~~- Add _Caching Service as a APIML service/component for HA_ (https://github.com/zowe/api-layer/tree/master/caching-service)~~

- Zowe architecture:
  - Add _Zowe HA architecture when using Sysplex_

- Zowe CLI quick start - Using profiles 
  - Creating a zosmf profile
    ~~- If z/OSMF is configured for HA in Sysplex, the CLI zosmf-profile should be created with DVIPA address/hostname.~~        (https://github.com/zowe/zowe-install-packaging/issues/1475)

**Chapter 2** : User Guide 
  
- Planning and preparing the installation
  - Introduction
    - Planning z/OS installation
      ~~- _Zowe has two started tasks ..._ should be changed to four started tasks to include Zowe Launcher for HA.~~
      ~~- Add _ZWESLSTC as Zowe Launcher which provides an advanced launcher for Zowe components..._~~
      ~~- Add _ZWESASTC as Cross memory Auxiliary server_~~

  - Topology of the Zowe z/OS launch process
    - INSTANCE_DIR (Q) Do we need to mention YAML file for HA in INSTANCE_DIR?
      - instance.env
      - YAML file (zowe.yaml) , customize your instance with a YAML file

  - System requirements
  ~~- Add _Zowe HA requirements (host)_~~

- Installing Zowe z/OS components
  - z/OS Installation Roadmap
    - If you want to use Zowe for high availability, instead follow this related page: Zowe HA Installation Roadmap (Technical Preview)
