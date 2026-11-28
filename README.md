<div align="center">

# gpu-unlock-linux

**A Linux integration study for NVIDIA GPU Tensor Core speed-selector unlocking.**

Documenting a reported dual-GPU setup using the upstream [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock) project.

[![Linux](https://img.shields.io/badge/platform-Linux-333?logo=linux&logoColor=white)](https://kernel.org/)
[![NVIDIA](https://img.shields.io/badge/GPU-NVIDIA-76B900?logo=nvidia&logoColor=white)](https://www.nvidia.com/)
[![Status](https://img.shields.io/badge/status-experimental-orange)](#scope-and-status)
[![Documentation](https://img.shields.io/badge/project-documentation-blue)](#)

</div>

---

> [!WARNING]
> **Experimental, hardware-specific documentation.** Results are author-reported from one machine, are not independently reproduced, and do not establish general compatibility. This repository does not provide a tested installer.

## Contents

- [Overview](#overview)
- [Scope and status](#scope-and-status)
- [How the reported setup is arranged](#how-the-reported-setup-is-arranged)
- [Reported test system](#reported-test-system)
- [Firmware requirements](#firmware-requirements)
- [Reported verification](#reported-verification)
- [Performance observations](#performance-observations)
- [Installation status](#installation-status)
- [Recovery and removal](#recovery-and-removal)
- [Limitations](#limitations)
- [Attribution and licensing](#attribution-and-licensing)

## Overview

This repository documents a host-side Linux integration experiment around [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock).

The reported configuration aimed to run the unlock module during boot without manually editing GRUB configuration or rebuilding the initramfs, while retaining the host NVIDIA driver version **550.163.01**.

This repository contains documentation, not a replacement implementation of the upstream kernel module. The upstream project remains the source of the module, firmware extraction process, supported-device table, and official installation guidance.

## Scope and status

| Item | State |
|---|---|
| Dual-GPU host configuration documented | Author-reported |
| Host-side module configuration documented | Yes |
| Kernel log and register observations recorded | Author-reported |
| Upstream firmware family mapping checked | GA10x mapping documented |
| Boot ordering independently proven | Not yet |
| Reproducible performance benchmark published | No |
| Automated installer and rollback tested | No |
| Additional distributions and kernels validated | No |

## How the reported setup is arranged

The reported host used two configuration files.

**1. <code>/etc/modules-load.d/gpu_unlock.conf</code>**

~~~text
gpu_unlock
~~~

This asks systemd's module-loading service to load the module during boot.

**2. <code>/etc/modprobe.d/gpu_unlock.conf</code>**

~~~text
options gpu_unlock targets=all
softdep nvidia pre: gpu_unlock
~~~

This passes the <code>targets=all</code> module option and asks modprobe to load <code>gpu_unlock</code> before <code>nvidia</code> when the NVIDIA module is loaded through a path that honors soft dependencies.

> [!IMPORTANT]
> <code>softdep</code> is a modprobe hint, not a kernel-level ordering guarantee. It may not control direct module insertion, and host-side configuration may be too late if NVIDIA modules are loaded from the initramfs. The reported post-boot logs show unlock activity, but do not prove the complete module-load sequence. See [architecture and boot-order notes](docs/architecture.md).

### Intended boot flow

~~~mermaid
flowchart TD
    A[Linux boot] --> B[systemd-modules-load reads modules-load.d]
    B --> C[Request gpu_unlock module]
    C --> D[modprobe supplies targets=all]
    D --> E[Unlock module initializes supported GPUs]
    E --> F[NVIDIA host driver initializes]
    F --> G[Verify with dmesg and nvidia-smi]
~~~

This is the intended host-side flow, not proof that every boot path follows it.

## Reported test system

| Component | Reported configuration |
|---|---|
| Kernel | <code>6.12.113+deb13-amd64</code> |
| NVIDIA host driver | <code>550.163.01</code> |
| CUDA reported by host driver | <code>12.4</code> |
| NVIDIA GSP | Disabled with <code>NVreg_EnableGpuFirmware=0</code> |
| GPU 0 | GeForce RTX 3080 Ti · 12 GB · GA102 · PCI <code>0000:08:00.0</code> · device ID <code>0x2208</code> |
| GPU 1 | GeForce RTX 3060 · 12 GB · GA106 · PCI <code>0000:09:00.0</code> · device ID <code>0x2504</code> |
| CPU | AMD Ryzen 5 5600X |
| Motherboard | ASRock X570 Taichi Razer Edition |
| Memory | 64 GB DDR4 |

The reported host NVIDIA GSP setting was:

~~~text
options nvidia NVreg_EnableGpuFirmware=0
~~~

This is one test host, not a compatibility matrix.

## Firmware requirements

The author reports staging firmware extracted from NVIDIA **610.43.03**, while the host NVIDIA driver remained at **550.163.01**. The upstream Makefile pins its firmware input version to 610.43.03 and stages generated assets under:

~~~text
/usr/lib/firmware/gpu-unlock/610.43.03/
~~~

Both reported GPUs map to the **GA10x** family in the upstream source:

| GPU | Architecture | Device ID | Upstream family |
|---|---|---|---|
| RTX 3080 Ti | GA102 | <code>0x2208</code> | GA10x |
| RTX 3060 | GA106 | <code>0x2504</code> | GA10x |

The four GA10x firmware assets listed by the upstream package are:

~~~text
booter_load_ga102.bin
gsp_ga10x.bin
gsp_boot_ga102.bin
gsp_boot_desc_ga102.bin
~~~

The upstream Makefile's 16-file inventory covers multiple GPU families; it does not mean every card consumes all 16 files. Confirm this mapping against the exact upstream commit used for deployment. See the upstream [Makefile](https://github.com/Zagitta/gpu-unlock/blob/main/Makefile), [firmware notes](https://github.com/Zagitta/gpu-unlock/blob/main/firmware/README.md), and this repository's [firmware handling notes](firmware/README.md).

> [!CAUTION]
> No NVIDIA firmware, driver package, or compiled kernel module is included here. Obtain inputs from a legitimate source, preserve their license notices, and verify provenance and checksums. Do not upload proprietary firmware or prebuilt <code>.ko</code> files.

The firmware version and host driver version serve different roles in the reported configuration. Their coexistence is not a general compatibility guarantee.

## Reported verification

The author reports checking the system after reboot with:

~~~bash
sudo dmesg | grep -i gpu_unlock
nvidia-smi
~~~

### Register transition reported by the author

| GPU | PCI address | Before | After |
|---|---|---|---|
| RTX 3080 Ti | <code>0000:08:00.0</code> | <code>ss0=0x13564126 ss1=0x7</code> | <code>ss0=0x88888888 ss1=0x8</code> |
| RTX 3060 | <code>0000:09:00.0</code> | <code>ss0=0x10440021 ss1=0x4</code> | <code>ss0=0x88888888 ss1=0x8</code> |

<details>
<summary>Expand reported dmesg output</summary>

~~~text
[   12.468376] pci 0000:09:00.0: gpu_unlock: stage=host ss0=0x88888888 ss1=0x8 plm_feat=0xffffffff plm_wpr_cfg=0xfffff0ff
[   12.470647] pci 0000:08:00.0: gpu_unlock: stage=host ss0=0x88888888 ss1=0x8 plm_feat=0xffffffff plm_wpr_cfg=0xfffff0ff
[   12.860003] pci 0000:09:00.0: gpu_unlock: stage=handoff ret=0 state=4 retained=0 pages=0/20606 cleanup=0
[   12.860009] pci 0000:09:00.0: gpu_unlock: unlocked
[   12.969930] pci 0000:08:00.0: gpu_unlock: stage=handoff ret=0 state=4 retained=0 pages=0/20606 cleanup=0
[   12.969936] pci 0000:08:00.0: gpu_unlock: unlocked
~~~

</details>

The author also reports that <code>nvidia-smi</code> showed both GPUs under host driver <code>550.163.01</code>, with 24 GiB combined VRAM and idle temperatures around 31°C and 36°C.

These are reported observations, not independently reproduced results. Full boot logs, module state, and the exact upstream source revision are still needed to establish boot ordering and reproducibility.

## Performance observations

The author reports better throughput in some compute-heavy workloads, including LLM prompt processing, diffusion, and LoRA/QLoRA training. No obvious improvement was observed in single-stream autoregressive token generation.

A previously observed **25–55% prompt-processing improvement** is anecdotal and workload-dependent. This repository does not contain a reproducible before/after benchmark. Do not treat that range as a general performance promise.

A useful benchmark report should include GPU assignment, model, quantization, context length, batch size, software versions, exact commands, warm-up procedure, and repeated measurements.

## Installation status

**There is no tested one-command installer in this repository.** The upstream project maintains its own build, firmware-generation, packaging, and initramfs integration workflow. Start with the upstream [installation instructions](https://github.com/Zagitta/gpu-unlock#how-to-install) and read its current documentation before changing a production host.

The host-side configuration described here is a record of one reported setup—not a validated replacement for upstream installation on arbitrary Linux systems. Do not assume that copying the two configuration files guarantees early execution.

Before attempting this configuration on another machine:

1. Confirm that the GPU device IDs and architecture are supported by the exact upstream revision.
2. Build against the active kernel and verify module metadata.
3. Verify firmware inputs, generated files, provenance, and checksums.
4. Back up existing module configuration.
5. Establish out-of-band recovery access before rebooting.
6. Capture the full boot log and prove module load order.

## Recovery and removal

Do not remove files blindly if they existed before this integration or have since been repurposed. Restore backups and confirm each path first.

For a host where these files were created solely for this experiment, the reported paths are:

~~~text
/etc/modprobe.d/gpu_unlock.conf
/etc/modules-load.d/gpu_unlock.conf
/lib/modules/<kernel-release>/extra/gpu_unlock.ko
/usr/lib/firmware/gpu-unlock/
~~~

A controlled rollback should remove only files installed for this integration, run <code>depmod -a</code>, and follow a recovery procedure tested on the target host. The author recommends a full cold power-off after removing the module as a precaution based on the reported setup; it is not a universal hardware guarantee.

## Limitations

- One reported dual-GPU system only.
- No independent reproduction of the reported boot sequence.
- No verified automated installer or backup-preserving rollback script.
- No reproducible benchmark dataset.
- No cross-distribution or cross-kernel validation.
- No guarantee that host-side <code>softdep</code> controls module order on every boot path.
- Firmware and binary redistribution rights are separate from the kernel module's source license.

## Attribution and licensing

- Original project: [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock).
- This repository is an independent Linux integration/documentation project. It is not an official upstream fork and is not endorsed by the upstream maintainers.
- The upstream Makefile and module source identify GPL-2.0-only licensing. Review the exact upstream revision and all notices before copying or redistributing source.
- NVIDIA firmware and driver components have separate licensing and provenance requirements.
- No project-wide license is declared for this documentation repository pending a complete licensing review.

---

<div align="center">

**Technical documentation for a reported configuration. Verify before deployment.**

</div>
