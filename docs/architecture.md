# Architecture and boot-order considerations

This document records the integration model used in the initial UmbrelOS deployment. It is descriptive, not an installer guide. Validate every step against the exact target kernel, NVIDIA driver, and boot process.

## Components

1. **gpu-unlock kernel module** — built locally for the target kernel.
2. **NVIDIA kernel modules** — loaded by the host's NVIDIA driver stack.
3. **Module-load configuration** — requests module loading and declares a modprobe soft dependency.
4. **Local firmware staging** — provides the firmware expected by the module/driver combination without placing proprietary files in this repository.

## Reported configuration files

The initial host configuration uses:

- `/etc/modules-load.d/gpu_unlock.conf`
- `/etc/modprobe.d/gpu_unlock.conf`

The reported intent is for the first file to request `gpu_unlock` during system module loading and for the second to declare:

```text
softdep nvidia pre: gpu_unlock
```

The exact contents and permissions used on the working host should be captured and reviewed before turning this description into a copy-paste deployment procedure.

## Critical boot-order caveat

A modprobe soft dependency is a request to modprobe. It is not a universal kernel-level guarantee that one module will precede another in every loading path.

In particular:

- If NVIDIA modules are included in and loaded from the initramfs, host-side `/etc/modprobe.d` configuration may be applied too late.
- If another service or script inserts modules directly rather than using modprobe, modprobe soft-dependency handling may be bypassed.
- The existence of a file in `/etc/modules-load.d` does not by itself prove that the module loaded before NVIDIA.
- A module can appear in `lsmod` after boot even if the required ordering was not respected.

Before considering a host validated, capture evidence from the actual boot showing the load order, module state, and relevant driver messages. Record whether the NVIDIA modules were loaded from initramfs or from the host root filesystem.

## Local build requirement

Build the module against the headers/build tree matching the kernel that will load it. A module built for a different kernel release or configuration may fail to load or may behave incorrectly.

At minimum, record:

- `uname -r`
- Installed kernel headers/build-tree package and version
- Compiler version
- Upstream gpu-unlock source revision/commit
- Build command and complete build output
- `modinfo gpu_unlock.ko` output
- `dmesg` output from a controlled load attempt

Do not commit compiled `.ko` files. They are kernel- and build-specific artifacts.

## Firmware handling

Firmware must be obtained and staged locally from a source the operator is entitled to use. This repository intentionally contains no firmware payloads. See [firmware/README.md](../firmware/README.md).

Record the firmware version, source URL or package provenance, file names, and checksums in local deployment notes. Do not publish proprietary firmware blobs or driver packages.

## Failure and recovery

A failed module insertion does not necessarily mean that the device is untouched or that retrying is safe. Driver initialization can involve device state changes and firmware execution. Treat a failed initialization as a recovery event:

1. Stop repeated load/unload attempts.
2. Capture kernel logs and module state.
3. Follow a tested rollback or host recovery procedure.
4. Reboot only when the recovery path is understood.

A future release should include a tested rollback procedure before offering automated installation.
