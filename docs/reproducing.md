# Reproducing a gpu-unlock deployment

This guide turns the observations in this repository into a repeatable **documentation-led workflow** for another Linux/NVIDIA user. It is not an installer, does not execute commands on the reader's machine, and does not promise that every NVIDIA GPU is supported.

The actual kernel module, package build, firmware extraction and boot integration are maintained by the upstream [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock) project. Use its instructions as the installation authority. This repository records how to inspect, document and verify a deployment without confusing one machine's result with universal compatibility.

## 1. Establish whether the GPU is in scope

The upstream project currently documents these broad families:

| GPU generation | Upstream status | Interpretation |
|---|---|---|
| GeForce RTX 30 / Ampere | Stable | Listed as supported upstream; still verify the exact PCI device ID |
| GeForce RTX 40 / Ada | Experimental | Do not treat as production-proven |
| GeForce RTX 20 / Turing | Experimental | Do not treat as production-proven |
| GeForce RTX 50 / Blackwell | Not supported | Do not attempt this procedure |

This is an upstream support summary, not a compatibility guarantee from this repository. The exact PCI device IDs and per-device recipes are defined in upstream `kernel/gpu_unlock/recipes.c`. Check the file at the exact source revision you intend to build. A GPU family name alone is not sufficient: laptop power management, board variants and device IDs can matter.

**My recorded machine:** RTX 3080 Ti 12 GB (GA102, `10de:2208`) plus RTX 3060 12 GB (GA106, `10de:2504`). This is one dual-GPU host report, not proof that all Ampere cards or all two-GPU combinations behave identically.

## 2. Capture a baseline before changing anything

Run these read-only commands and save their output with your deployment notes:

```sh
date -Is
cat /etc/os-release
uname -a
uname -r
cat /proc/cmdline
nvidia-smi
nvidia-smi -q
lspci -nnk -d 10de:
lsmod | grep -E '^(nvidia|gpu_unlock)'
modinfo nvidia 2>/dev/null | head -n 20
mokutil --sb-state 2>&1 || true
```

Record the kernel headers/build tree and compiler separately:

```sh
test -e /lib/modules/$(uname -r)/build && readlink -f /lib/modules/$(uname -r)/build
cc --version | head -n 1
```

If a command is unavailable, record that rather than silently omitting the field. Do not publish serial numbers, hostnames, public IP addresses, usernames, or other identifying information in a public report.

## 3. Pin and inspect upstream source

Do not build from an unpinned moving branch when trying to make a result reproducible.

```sh
git clone https://github.com/Zagitta/gpu-unlock.git
cd gpu-unlock
git checkout <reviewed-commit>
git rev-parse HEAD
git status --short
```

Replace `<reviewed-commit>` with the exact upstream commit you have reviewed. Record the resulting full commit hash in your report. The commit pinned in [firmware/README.md](../firmware/README.md) is the revision used for that document's firmware-family references; it is not evidence that the same revision was installed on my host.

Before building, inspect the upstream README, Makefile, supported device IDs, firmware notes and packaging/boot files at that commit. Confirm that the instructions and device recipe still match your hardware. If the source has changed since the revision documented here, update your report rather than silently substituting the new version.

## 4. Follow the upstream build and installation procedure

The upstream README currently documents native package installation through:

```sh
make install
```

It also documents explicit distribution targets:

```sh
make install-arch
make install-deb
make install-rpm
```

These are **upstream commands**, not scripts supplied by this repository. They install build dependencies, build packages, and install system components; they are not read-only. Read the current upstream instructions and package definitions before running them, confirm that your distribution is supported, and make sure you have a working recovery path and backups.

Do not copy the host-specific `softdep nvidia pre: gpu_unlock` example from this repository as a universal installation recipe. The documented upstream package workflow integrates with the initramfs generator and is designed to load the module before NVIDIA binds the device. Boot integration differs by initramfs implementation and configuration. Follow the upstream instructions for your actual initramfs generator and inspect the generated image.

## 5. Opt in through the kernel command line

The upstream documentation describes enabling the module with:

```text
gpu_unlock.targets=all
```

Append the parameter using the bootloader procedure appropriate to your distribution, preserving all existing kernel parameters. The upstream README currently documents GRUB, Fedora/RHEL `grubby`, systemd-boot and UKI cases. Follow the instructions at the exact upstream revision you selected, then rebuild the relevant boot configuration or image as instructed.

Do not assume that editing `/etc/default/grub` is sufficient on systems using UKIs, systemd-boot, custom presets, or a different initramfs configuration.

## 6. Verify the result after reboot

After reboot, collect:

```sh
cat /proc/cmdline
uname -r
nvidia-smi
lsmod | grep -E '^(gpu_unlock|nvidia)'
modinfo gpu_unlock
sudo journalctl -k -b --no-pager | grep -iE 'gpu_unlock|nvidia|firmware'
```

Also inspect the complete boot log, not only filtered lines. Confirm that:

1. The intended kernel command-line parameter is present.
2. The module exists and is built for the running kernel.
3. The initramfs actually contains the module and required firmware.
4. The unlock messages refer to the expected PCI addresses.
5. NVIDIA subsequently detects and operates the intended GPUs.
6. No firmware, signature, module-version, or initialization errors are present.

A loaded module in `lsmod` after boot does not prove it ran before NVIDIA. A log line showing an unlock does not, by itself, prove every part of the initramfs ordering. Record the actual boot path and relevant timestamps before describing ordering as verified.

## 7. Record a deployment report

Copy [the compatibility record](compatibility.md) and add one row per host. At minimum, include:

- Distribution and release, kernel, headers and compiler.
- GPU model, architecture, PCI device ID and PCI address for every card.
- NVIDIA driver version and Secure Boot state.
- Initramfs generator and bootloader.
- Exact upstream Git commit and local repository cleanliness.
- Firmware input version, provenance, generated filenames and SHA-256 checksums.
- Build commands, package versions and complete build output.
- Kernel command line and initramfs inspection evidence.
- Full boot log and module-load ordering evidence.
- NVIDIA detection output and any failures.
- Recovery steps actually tested on that machine.

Keep logs sanitized. Never commit NVIDIA firmware, driver archives, compiled modules, private keys, or machine-specific secrets.

## 8. Separate the evidence levels

Use these labels consistently in issues, tables and documentation:

| Label | Minimum evidence |
|---|---|
| **Documented** | Procedure or claim has a cited upstream source; not tested by this repository |
| **Build-tested** | Exact commit builds against the recorded kernel/toolchain; no hardware success implied |
| **Host-reported** | Owner provides configuration and relevant logs from a physical machine |
| **Boot-verified** | Initramfs contents and actual boot sequence demonstrate the required pre-NVIDIA execution |
| **Workload-tested** | Before/after measurements include commands, workload settings, warm-up and repeated samples |
| **Independently reproduced** | A separate person reproduces the result on a separately documented host |

Do not promote a result to a stronger evidence level without the corresponding artifacts.

## Scope and limitations

This guide is intentionally documentation-first. It does not provide an automated detector, universal installer, firmware downloader, benchmark runner or rollback script. It cannot establish compatibility for a reader's hardware remotely.

The upstream project is the source of truth for current supported devices and installation mechanics. This repository adds a structured way to capture and compare real deployments. For problems with the module itself, consult upstream; for corrections to these records, see [CONTRIBUTING.md](../CONTRIBUTING.md).

## Upstream references

- [Upstream README and installation instructions](https://github.com/Zagitta/gpu-unlock)
- [Upstream Makefile and package targets](https://github.com/Zagitta/gpu-unlock/blob/7eb51bccae0a0b7e599e084d971170e9a1e82d0c/Makefile)
- [Upstream GPU-family recipes](https://github.com/Zagitta/gpu-unlock/blob/7eb51bccae0a0b7e599e084d971170e9a1e82d0c/kernel/gpu_unlock/recipes.c)
- [Firmware mapping notes](../firmware/README.md)
- [Architecture and boot-order notes](architecture.md)
