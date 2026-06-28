## v1.0 - DONE
- AOSP boots up, connection via WebRTC streaming and adb
- re-producible, source-controlled

## v1.1 
- catch up with upstreams and re-spin the build
- start upstreaming (esp cf) after rebase

## v1.2
- browser, apps work
- publish docker images
  
## v2.0
- integrate binary translators

## Unplanned yet
- crosvm: add --aia-mode flag and test emul mode
- riscv64 cvd-host package: package latest qemu so that --accel kvm works on k3.
  - this will allow u-boot to ship bootloader.qemu that allows riscv64 host to run qemu for guests
 
