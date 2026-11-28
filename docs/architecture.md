# Architecture and boot-order considerations

This document describes the host-side Linux integration reported for this repository. It is not an installer specification and does not prove every distribution follows the same boot path. See the [host compatibility record](compatibility.md) for the exact recorded machine and evidence levels, and the [reproduction guide](reproducing.md) for a documentation-led workflow on another host.

## Components

1. **gpu-unlock kernel module** — built from the upstream project for the target kernel.
2. **NVIDIA kernel modules** — loaded by the host NVIDIA driver stack.
3. **Module-load configuration** — requests module loading and declares a modprobe soft dependency.
4. **Local firmware assets** — generated from pinned NVIDIA inputs by the upstream firmware extraction process.
5. **GPU power-limit service** — runs a UUID-based script at boot to reapply per-card power caps as a power-draw failsafe.

## Reported configuration

The reported host used:

- <code>/etc/modules-load.d/gpu_unlock.conf</code> containing <code>gpu_unlock</code>
- <code>/etc/modprobe.d/gpu_unlock.conf</code> containing:

~~~text
options gpu_unlock targets=all
softdep nvidia pre: gpu_unlock
~~~

The first file asks systemd's module-loading service to load the module. The second passes the module parameter and asks modprobe to load <code>gpu_unlock</code> before <code>nvidia</code> when that load path honors soft dependencies.

**Upstream compatibility warning:** the current upstream README explicitly avoids a <code>softdep nvidia pre:</code> rule. Its documentation notes that kmod honours only the first <code>softdep nvidia</code> line it reads, so this setting can conflict with rules installed by other packages. The rule above records what I used on this host; it should not be treated as the upstream-recommended installation method. For a new deployment, follow the upstream initramfs integration instructions and validate the actual boot path.

## GPU power-limit failsafe

The host also runs `nvidia-power-limits.service` at boot. It invokes a UUID-based script that enables persistence mode and applies 305 W to the RTX 3080 Ti and 125 W to the RTX 3060. These limits act as a power-draw failsafe and are independent of the `gpu_unlock`/NVIDIA module-loading relationship. See [GPU power limits](power-limits.md).

The script does not currently verify every operation or confirm the final limits, so the values should be checked with `nvidia-smi --query-gpu=name,power.limit --format=csv` after boot.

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
