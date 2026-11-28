# gpu-unlock-linux

Linux integration notes and compatibility research for [gpu-unlock](https://github.com/Zagitta/gpu-unlock).

This repository documents an experimental Linux deployment path, with an initial focus on an UmbrelOS host. It is intended to make the boot integration, prerequisites, firmware handling, validation, and recovery steps understandable and auditable.

> **Status: experimental / hardware-specific.** The configuration described here has been reported working on one UmbrelOS system. It is not yet a generally validated Linux installer or a guarantee of compatibility with other kernels, distributions, NVIDIA drivers, or GPU combinations.

## What this repository is

- Linux-side integration and boot-order documentation.
- Notes on building the kernel module locally for the running kernel.
- Firmware staging guidance that does not redistribute NVIDIA firmware.
- Preflight, validation, troubleshooting, and rollback documentation as they are developed.

This repository does **not** currently provide a universal installer, prebuilt kernel module, or firmware bundle.

## Reported test environment

The initial deployment was reported on the following system:

| Component | Reported configuration |
|---|---|
| OS | UmbrelOS (Debian 13 base) |
| Kernel | `6.12.113+deb13-amd64` |
| NVIDIA host driver | `550.163.01` |
| NVIDIA GSP | Disabled |
| GPUs | GeForce RTX 3080 Ti + GeForce RTX 3060 |
| CPU | AMD Ryzen 5 5600X |
| Motherboard | ASRock X570 Taichi Razer |
| Memory | 64 GB |

These are a record of one reported setup, not a supported-hardware list. Exact GPU PCI IDs, firmware provenance, build commands, boot logs, and repeatability evidence still need to be captured before broader compatibility claims are made.

## High-level integration approach

The reported setup uses host-side module configuration rather than rebuilding the initramfs:

- `/etc/modules-load.d/gpu_unlock.conf` requests loading `gpu_unlock`.
- `/etc/modprobe.d/gpu_unlock.conf` declares a soft dependency so that `gpu_unlock` is requested before `nvidia` when NVIDIA is loaded through a modprobe path that honors the configuration.
- `gpu_unlock.ko` is built locally against the target kernel.
- Firmware is staged locally from a legitimate, user-obtained source; it is not committed here.

**Important:** these files alone do not prove boot ordering. If NVIDIA modules are loaded from an initramfs, directly by another service, or through a path that bypasses modprobe dependency handling, the soft dependency may not take effect. Confirm the actual load sequence on the target host using boot logs and module state before relying on this setup.

See [the architecture notes](docs/architecture.md).

## Firmware and licensing

This repository does not redistribute NVIDIA firmware, driver files, compiled kernel modules, or other proprietary binaries. See [firmware handling](firmware/README.md).

Do not assume that the license of the upstream kernel-module source grants permission to redistribute firmware or NVIDIA driver components. Review the exact upstream revision and its license notices before copying or modifying source files. No project-wide license is declared in this initial documentation commit; licensing will be added only after source provenance and redistribution rights are reviewed.

## Safety notes

This project interacts with GPU driver initialization and kernel modules. Incorrect module ordering, firmware, or kernel compatibility can cause driver initialization failures, device resets, hangs, or loss of GPU availability.

- Do not run an installer from an unreviewed source as root.
- Keep a working recovery path and retain a copy of the original configuration.
- Do not overwrite existing NVIDIA or modprobe configuration blindly.
- Do not assume that a failed module load always leaves the GPU in a clean, recoverable state.
- Do not reboot remotely until you have confirmed a way to recover if GPU or host startup fails.

## Current limitations

- Only one reported UmbrelOS hardware/software combination is documented so far.
- No automated installer or uninstaller is provided.
- No automated boot-order test is provided.
- No benchmark methodology or independently reproducible performance results are published.
- No firmware or prebuilt `.ko` files are included.
- Generic Debian, Ubuntu, and other Linux distributions are not yet validated.

## Planned documentation

- [Architecture and boot-order considerations](docs/architecture.md)
- [Firmware handling](firmware/README.md)

Contributions that include exact kernel/driver versions, GPU PCI IDs, build logs, boot logs, and a clear rollback procedure are especially useful.

## Upstream

This project documents Linux integration around [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock). It is not presented as an official upstream project or endorsed by the upstream maintainers.
