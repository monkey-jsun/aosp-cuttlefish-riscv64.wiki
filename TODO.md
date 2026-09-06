Overall roadmap for Cuttlefish-AOSP on k3

## v1.0 - DONE
- AOSP boots up, connection via WebRTC streaming and adb
- re-producible, source-controlled

## v1.1 
- catch up with upstreams and re-spin the build
- start upstreaming (esp cf) after rebase

## v1.2
- upgrade aosp to android17-release
  - later pivot to android17-qpr1-release once it is out as a small household cleanup item.
- browser + F-droid app store; apps work
- publish docker images

## v1.3
- enable GPU 
- enable hw encoder for webrtc streaming
 
## v2.0
- integrate binary translators

## Unplanned yet
- crosvm: add --aia-mode flag and test emul mode
- riscv64 cvd-host package: package latest qemu so that --accel kvm works on k3.
  - this will allow u-boot to ship bootloader.qemu that allows riscv64 host to run qemu for guests
- try "gfxstream_guest_angle → PVR via the open stack: mainline drm/imagination (powervr.ko) + Mesa pvr Vulkan" 
