# Reproduction and installation overview

This repository is a **documentation project**, not an installer or a packaged implementation of `gpu-unlock`. The purpose of this guide is to show another NVIDIA Linux user what information to check, where the installation process comes from, and what evidence makes a result reproducible.

The kernel module, supported-device list, firmware workflow, build system and installation procedure belong to the upstream [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock) project. Always treat the instructions at the exact upstream revision you choose as the installation authority.

## 1. Check the target system

Before changing the host, record:

- NVIDIA GPU model and exact PCI device ID for each card
- Linux distribution and release, kernel version and kernel headers
- NVIDIA driver and CUDA versions
- Secure Boot state, bootloader and initramfs implementation
- Current NVIDIA driver health and GPU visibility

A quick baseline can be collected with:

~~~sh
cat /etc/os-release
uname -r
nvidia-smi
lspci -nnk -d 10de:
mokutil --sb-state
~~~

Commands may differ by distribution. Save the full output and note any unavailable command. Check the exact PCI IDs against the upstream device recipes; a GPU generation or family name alone is not a compatibility guarantee.

## 2. Pin and review upstream

Use a specific upstream Git commit rather than relying on a moving branch. Review its README, supported-device recipes, Makefile, firmware instructions and boot integration. Record the full commit hash, build requirements and any experimental or unsupported status.

Upstream project: [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock).

## 3. Build and install

Follow the build and installation instructions provided by the pinned upstream revision and confirm that your distribution and boot environment are covered.

At a high level, the process involves:

1. Preparing the matching kernel build environment.
2. Obtaining and validating the firmware required for the target GPU family, following NVIDIA's licensing terms.
3. Building and installing the upstream module/package.
4. Integrating the module and firmware with the system's initramfs.
5. Enabling the module using the boot configuration documented upstream.

The exact commands and configuration are revision- and distribution-dependent. This repository does not provide a universal install script, firmware downloader, or automated rollback utility. Do not copy the host-specific module options in the README as a universal recipe.

See [firmware mapping and provenance](../firmware/README.md) and [boot-order architecture notes](architecture.md).

## 4. Verify and keep a recovery path

After reboot, verify that the intended kernel parameters are active, the module is present in the initramfs and loaded, the kernel log shows the expected activity for the correct PCI devices, and NVIDIA detects the GPUs without initialization or firmware errors.

Useful checks include:

~~~sh
cat /proc/cmdline
lsmod | grep -E 'gpu_unlock|nvidia'
nvidia-smi
journalctl -k -b --no-pager | grep -iE 'gpu_unlock|nvidia|firmware'
~~~

Filtered log output is only a starting point; retain the complete boot log when investigating module ordering. A loaded module or a successful `nvidia-smi` result alone does not prove that the unlock ran at the required point in the boot sequence.

Before installation, read the upstream removal/recovery instructions, back up any files you change, and make sure you can reach your distribution's recovery environment. This repository does not claim to provide a tested rollback procedure.

## 5. Make the result reproducible

For each tested host, record:

- GPU models, PCI IDs and PCI addresses
- Distribution, kernel, headers, driver and Secure Boot state
- Upstream commit and build result
- Firmware version, provenance, filenames and checksums (not the firmware files)
- Bootloader/initramfs details and relevant configuration
- Boot logs, module activity and NVIDIA detection output
- Any errors, recovery steps and benchmark methodology

Distinguish clearly between upstream documentation, a successful build, an owner-reported boot, and an independently reproduced result. Do not generalize from one machine.

## What this repository demonstrates

The documented host is a Debian 13 system with an RTX 3080 Ti 12 GB (GA102, `10de:2208`) and an RTX 3060 12 GB (GA106, `10de:2504`), both operating over PCIe 4.0 x8. Its configuration and observations are recorded in the [compatibility record](compatibility.md).

That is one documented dual-GPU setup—not a universal compatibility claim. The goal here is to make the integration understandable and technically reviewable, so another user or reviewer can see what was done and what would need to be checked on a different machine.
