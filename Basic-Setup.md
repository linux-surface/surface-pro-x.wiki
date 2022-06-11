## Installation

Basic installation to a USB drive should work with any recent kernel by booting it in ACPI mode, you, however, will need to specify `efi=novamap` on the kernel command line.

Installation to the NVME drive requires reverting commit [`8fd4391ee717`](https://github.com/linux-surface/kernel/commit/8fd4391ee717569d60fa283da778f7497630c9b7) ("arm64: PCI: Exclude ACPI "consumer" resources from host bridge windows") to enable NVME support in ACPI mode.
If you plan on installing to the NVME, you will therefore either need a patched installation kernel or use a bootstrap process by installing to a USB first and then moving the installation to the NVME.

Note that booting in ACPI mode only provides basic support.
This essentially means: Basic framebuffer, USB, and, if patched NVME only. Neither WiFi, the internal keyboard, touch, nor GPU acceleration will work.
This will not change for the foreseeable future as focus is on enabling support via device trees (DT).


## Kernel Command Line Parameters

The following kernel command line parameters must be set:
- `efi=novamap` to prevent lockups during early boot (for both ACPI and DT boot)
- `clk_ignore_unused` to prevent disabling of unused clocks during early boot, causing lock-ups (for DT only)


## Initram

Including extra modules in the initramfs may be required when you want to boot form USB.

### USB Support

For USB support (if not built into the kernel):
- `phy-qcom-qmp`
- `phy-qcom-snps-femto-v2`
- `dwc3-qcom`

For storage (if not included automatically):
- `uas`
- `usb_storage`
