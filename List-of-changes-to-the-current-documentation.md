Some chapters/parts of Zowe documentation probably require changes to include Zowe high availability. This page includes only a list of changes. Once we decide on 

**Chapter 1**: Getting Started
- Zowe overview:
  - Component Overview
    - Add Zowe Launcher as a component (https://github.com/zowe/launcher)

2- Component Overview ... API Mediation Layer ... API Mediation Layer architecture
   (Q) Will APIML architecture be different in HA/Sysplex from the single image? 

3- Component Overview ... API Mediation Layer ... Key features
   We have already High-Availability as a key feature:
   "High-Availability: API Mediation Layer is designed with high-availability of services and scalability in mind."
   (Q) Do we need to add Caching Service as a key feature for HA or rephrase the current High-Availability feature?

4- Component Overview ... API Mediation Layer ... Components
   (A) Caching Service

Chapter 1: Getting Started --- Zowe architecture:
           (A) Zowe architecture when using high availability

Chapter 1: Getting Started --- Zowe CLI quick start:
           Using profiles --- Creating a zosmf profile
           (A) If z/OSMF is configured for HA in Sysplex, the CLI zosmf-profile should be created with DVIPA address/hostname.
           https://github.com/zowe/zowe-install-packaging/issues/1475