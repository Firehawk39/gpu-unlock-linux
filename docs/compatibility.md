# Compatibility record

This file records one reported host configuration; it is not a general hardware-support matrix. For other NVIDIA users, start with the [reproduction guide](reproducing.md) and verify exact PCI IDs against the upstream source revision you intend to build. The upstream module's supported devices and requirements are defined by its own source and documentation.

## Upstream device-family scope (not independently validated here)

The upstream README describes RTX 30 / Ampere as stable, RTX 40 / Ada and RTX 20 / Turing as experimental, and RTX 50 / Blackwell as unsupported. These are upstream status labels, not test results from this repository. Exact PCI device IDs and per-device recipes must be checked in the pinned upstream source. Laptop power management and board-specific behaviour may introduce additional constraints.

## Host configuration recorded in this repository

| Component | Recorded value |
|---|---|
| CPU | AMD Ryzen 5 5600X |
| Motherboard | ASRock X570 Taichi Razer Edition |
| Memory | 64 GB DDR4 |
| GPU 1 | NVIDIA RTX 3080 Ti 12 GB, GA102, PCI ID 10de:2208 |
| GPU 2 | NVIDIA RTX 3060 12 GB, GA106, PCI ID 10de:2504 |
| PCIe links | PCIe 4.0 x8 per GPU |
| Distribution | Debian 13 |
| Kernel | 6.12.113+deb13-amd64 |
| NVIDIA host driver | 550.163.01 |
| CUDA reported by driver | 12.4 |
| Firmware input reported | NVIDIA 610.43.03 |
| RTX 3080 Ti power limit | 305 W, applied by boot script |
| RTX 3060 power limit | 125 W, applied by boot script |
| Docker startup | Ordered after `nvidia-power-limits.service` via a Docker drop-in |

## Evidence level

| Claim | Evidence available here | Status |
|---|---|---|
| Both GPUs were detected by NVIDIA's driver | Owner-recorded nvidia-smi output | Reported on this host |
| gpu_unlock emitted unlock messages for both PCI devices | Captured kernel log excerpt in the README | Reported on this host |
| Selector values changed on both GPUs | Before/after values recorded in the README | Reported on this host |
| Unlock module always loads before NVIDIA on every boot path | Complete initramfs and boot-order trace is not included | Not established |
| Installer and rollback work across distributions | No installer or rollback implementation is included | Not supported |
| Published benchmark gains reproduce on this host | No controlled local benchmark bundle is included | Not established |

## Scope

Do not infer support for other GPUs, kernels, distributions, driver branches, firmware versions, Secure Boot configurations, or initramfs layouts from this single host record.

Before adding another configuration, capture its exact PCI IDs, kernel, driver, firmware provenance, upstream source revision, build logs, boot logs and recovery procedure. Keep third-party benchmark reports separate from measurements taken on this machine.

See the [reproduction guide](reproducing.md), [GPU power-limit and Docker interlock notes](power-limits.md), [architecture and boot-order notes](architecture.md), [firmware handling](../firmware/README.md), and [benchmark methodology](benchmarks.md).