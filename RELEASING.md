## Release Artifacts and Build Recipes
- primary release artifacts
  - aosp image zip file
    - build recipe document in umbrella repo, including aosp manifest.xml
  - cvd host package, which depends on
    - android cuttlefish
    - crosvm
    - u-boot
- secondary release artifacts
  - published container images in ghcr:, URL documented in umbrella repo
- companion components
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

## build/test/release/tag order
1. k3 host kernel
1. u-boot
1. crosvm, hosted on crosvm repo with tag/release
1. cf deb, hosted on cf repo with tag/release
1. cvd host package, hosted on cf repo with tag/release
1. aosp image zip - tag/release addon repo, host the zip file
1. test/tag cf host container
1. publish container images
1. document, tag umbrella repo

Note almost all components have single download stream consumer - it is OK to re-release the same version if a minor bug found in the big release cycle.
