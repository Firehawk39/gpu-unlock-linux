# Architecture and boot-order considerations

This document describes the host-side Linux integration reported for this repository. It is not an installer specification and does not prove every distribution follows the same boot path. See the [host compatibility record](compatibility.md) for the exact recorded machine and evidence levels, and the [reproduction guide](reproducing.md) for a documentation-led workflow on another host.

## Components

1. **gpu-unlock kernel module** — built from the upstream project for the target kernel.
2. **NVIDIA kernel modules** — loaded by the host NVIDIA driver stack.
3. **Module-load configuration** — requests module loading and declares a modprobe soft dependency.
4. **Local firmware assets** — generated from pinned NVIDIA inputs by the upstream firmware extraction process.
5. **GPU power-limit service** — runs a UUID-based script at boot and orders Docker after the script completes.

## Reported configuration

The reported host used:

- <code>/etc/modules-load.d/gpu_unlock.conf</code> containing <code>gpu_unlock</code>
- <code>/etc/modprobe.d/gpu_unlock.conf</code> containing:

~~~text
options gpu_unlock targets=all
softdep nvidia pre: gpu_unlock
~~~

The first file asks systemd's module-loading service to load the module. The second passes the module parameter and asks modprobe to load <code>gpu_unlock</code> before <code>nvidia</code> when that load path honors soft dependencies.

## Separate GPU power-limit and Docker sequence

The host also runs `nvidia-power-limits.service` before Docker. A Docker service drop-in named `nvidia-power-interlock.conf` uses `Requires=nvidia-power-limits.service` and `After=nvidia-power-limits.service`. The script applies 305 W to the RTX 3080 Ti and 125 W to the RTX 3060 by GPU UUID. See [GPU power limits and Docker interlock](power-limits.md).

This Docker dependency is independent of the `gpu_unlock`/NVIDIA module-loading relationship described below. It does not establish kernel-module ordering. Also, the script as documented does not yet fail closed on every `nvidia-smi` error, so a successful unit result alone does not prove both limits were applied.

## Critical boot-order caveat

A modprobe soft dependency is a request to modprobe. It is not a universal kernel-level ordering guarantee.

- If NVIDIA modules are included in and loaded from the initramfs, host-side <code>/etc/modprobe.d</code> configuration may be applied too late.
- If another service or script inserts modules directly rather than using modprobe, soft-dependency handling may be bypassed.
- A file in <code>/etc/modules-load.d</code> does not by itself prove that the module loaded before NVIDIA.
- Seeing <code>gpu_unlock</code> in <code>lsmod</code> after boot does not prove that it ran before NVIDIA bound the GPUs.

A host should not be described as boot-order validated until its actual boot path and full logs demonstrate the required sequence.

## Firmware family selection

The two reported cards are GA102 and GA106 devices. The reviewed upstream <code>recipes.c</code> revision maps both to GA10x. Its family descriptor selects the GA102 SEC2 Booter and GA10x GSP image, with the GA102 boot image and descriptor. See [firmware handling](../firmware/README.md) and the upstream [family table](https://github.com/Zagitta/gpu-unlock/blob/7eb51bccae0a0b7e599e084d971170e9a1e82d0c/kernel/gpu_unlock/recipes.c).

Pin the upstream commit before treating a <code>main</code>-branch mapping as a stable deployment specification.

## Local build and evidence requirements

Build the upstream module using instructions for the exact revision. The root Makefile's default target is not a substitute for the documented package/DKMS workflow.

For each tested host, record:

- <code>uname -r</code>
- Kernel headers/build-tree version
- Compiler version
- Upstream source commit
- Build/install method and complete output
- <code>modinfo gpu_unlock</code> output
- <code>lsmod</code> and relevant NVIDIA module state
- Full <code>dmesg</code> output from boot
- Evidence showing whether NVIDIA modules came from initramfs or the root filesystem

Do not commit compiled <code>.ko</code> files.

## Failure and recovery

A failed module insertion does not prove the device was untouched or that retrying is safe. Initialization may change device state or execute firmware.

1. Stop repeated load/unload attempts.
2. Capture kernel logs and module state.
3. Use a recovery procedure tested on the target host.
4. Reboot only when the recovery path is understood.

No automated installer or rollback script is currently supplied by this repository.
