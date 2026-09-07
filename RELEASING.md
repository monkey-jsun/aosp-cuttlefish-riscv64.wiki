## Release Artifacts
- primary artifacts:
  - aosp image zip file
  - cvd host package, which depends on
    - android cuttlefish
    - crosvm
    - u-boot
- loosely coupled companion components:
  - cuttlefish host container
  - k3 host kernel
## General
- adopt major.minior.revision format (post v1.2)

## release control
- standard branch+tag control
  - have cf-k3-vX.Y branch, forked from respective main dev branch
  - have cf-k3-vX.Y.Z tag for each release
  - release artifact should carry cf-k3-vX.Y.Z version tag
  - applicable to k3 host kernel, android cuttlefish, crosvm, u-boot
- reference tag only
  - applicable to cuttlefish host container, umbrella repo (this one) and addon app repo
  - tag cf-k3-vX.Y.Z for version tested & released
- **backward referencing is allowed**
  - to reduce churn, it is OK to use an earlier versions of components in current version.
    - e.g., it is ok to use host kernel v1.0 in Umbrella v1.2 release
    - e.g., it is ok to cf deb v1.2.1 to build cvd host v1.3 
