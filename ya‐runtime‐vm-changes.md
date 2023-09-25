# Changes in ya-runtime-vm necessary for GPU use case

- Sandboxing within the VM: https://github.com/golemfactory/ya-runtime-vm/pull/176
- Update qemu to recent version (8.1.0?), and update its cmdline (some currently used options were deprecated)
- Support multiple `--pci-device` options
- ~(to be confirmed) Add second `-initrd` option with `modules.cpio.gz` if exists~
- (to be confirmed) Load `/nvidia.ko` when relevant