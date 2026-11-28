# gpu-unlock on UmbrelOS
## GRUB-less / initramfs-independent integration notes

A Linux integration guide for [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock), documenting a reported working configuration on a dual-GPU **UmbrelOS** server.

The goal of this deployment was to run the upstream GPU unlock sequence at boot without manually editing GRUB configuration or rebuilding the initramfs, while retaining the host's NVIDIA 550.163.01 driver configuration.

> **Status: experimental and hardware-specific.** The configuration and logs below are reported from one machine. They do not establish general compatibility with all UmbrelOS releases, kernels, NVIDIA drivers, motherboards, or GPUs. This repository is an independent integration/documentation project, not an official upstream fork or endorsement.

> **Firmware and binary policy:** Proprietary NVIDIA firmware files and compiled `.ko` modules are intentionally not included. Build the module locally against the target kernel and obtain any required firmware independently from a legitimate source. Do not commit firmware blobs, NVIDIA driver packages, or prebuilt kernel modules.

## Why this integration exists

The upstream `gpu-unlock` project targets NVIDIA GPU initialization and Tensor Core speed-selector configuration. Its conventional setup may involve arranging for the module and its firmware to be available early in boot.

On the author's UmbrelOS host, the desired approach was to avoid manual GRUB or initramfs modification on a headless system using an A/B-style OS update model. The reported host used the stock NVIDIA 550.163.01 driver with GSP disabled through:

```text
/etc/modprobe.d/nvidia-disable-gsp.conf
options nvidia NVreg_EnableGpuFirmware=0
```

The workaround described here uses standard host-side module configuration files instead.

## How the reported workaround is configured

Two files are used:

**1. `/etc/modules-load.d/gpu_unlock.conf`**

Requests that systemd load the module during boot:

```text
gpu_unlock
```

**2. `/etc/modprobe.d/gpu_unlock.conf`**

Passes the module parameter and declares a modprobe soft dependency:

```text
options gpu_unlock targets=all
softdep nvidia pre: gpu_unlock
```

The intended effect of the soft dependency is to request `gpu_unlock` before `nvidia` when the NVIDIA module is loaded through a modprobe path that honors this configuration.

**Important boot-order qualification:** `softdep` is a modprobe dependency hint, not an unconditional kernel-level guarantee that the module will run immediately before every NVIDIA device bind. It may not govern a load path that bypasses modprobe, and host-side configuration may be too late if NVIDIA modules are loaded from an initramfs. The successful log excerpt below demonstrates unlock activity on the reported machine; it does not, by itself, prove every detail of the boot loader path. Verify the actual sequence on the target system before relying on it.

See [architecture and boot-order notes](docs/architecture.md).

## Why the unlock firmware version differs from the host driver

The author's reported setup used firmware extracted from NVIDIA version `610.43.03` for the unlock module while leaving the host NVIDIA driver at `550.163.01`.

These versions are described as serving separate roles: the unlock module's early initialization path uses its staged firmware, while the regular host NVIDIA driver subsequently manages the GPUs. The host driver was configured with `NVreg_EnableGpuFirmware=0`.

This distinction should not be interpreted as a general compatibility guarantee. Confirm the exact firmware files, their intended role, and version requirements against the upstream source revision used for the build. The repository does not distribute those files. See [firmware handling](firmware/README.md).

## Reported test hardware and software

| Component | Reported configuration |
|---|---|
| OS and kernel | UmbrelOS, Debian 13 base; `6.12.113+deb13-amd64` |
| NVIDIA host driver | `550.163.01` |
| CUDA reported by host driver | `12.4` |
| NVIDIA GSP | Disabled using `NVreg_EnableGpuFirmware=0` |
| GPU 0 | GeForce RTX 3080 Ti, 12 GB, GA102, PCI `0000:08:00.0`, device ID `0x2208` |
| GPU 1 | GeForce RTX 3060, 12 GB, GA106, PCI `0000:09:00.0`, device ID `0x2504` |
| CPU | AMD Ryzen 5 5600X |
| Motherboard | ASRock X570 Taichi Razer Edition |
| Memory | 64 GB DDR4 |

This is a single-machine test record, not a compatibility matrix.

## Installation

### Prerequisites

- Root or `sudo` SSH access.
- Build tools such as `make` and `gcc`.
- Kernel headers/build tree matching the active kernel at `/lib/modules/$(uname -r)/build`.
- The upstream `gpu-unlock` source, checked out at a known commit.
- Required firmware obtained and extracted independently, with its provenance and integrity verified.
- A recovery path that does not depend on the GPUs being available.

Do not proceed if the kernel build tree does not match `uname -r`.

### 1. Build and install the module

Run the upstream module build from its source directory, following the instructions for the exact revision you checked out:

```bash
make clean
make

sudo install -d /lib/modules/$(uname -r)/extra
sudo install -m 0644 gpu_unlock.ko /lib/modules/$(uname -r)/extra/gpu_unlock.ko
sudo depmod -a
```

If the upstream revision uses different build instructions or output paths, follow those instructions rather than assuming these commands apply unchanged.

### 2. Stage firmware locally

The reported setup used a dedicated directory so the files did not need to be placed in the normal NVIDIA firmware directory:

```bash
sudo install -d /usr/lib/firmware/gpu-unlock/610.43.03
sudo install -m 0644 /path/to/extracted-610.43.03/*.bin \
  /usr/lib/firmware/gpu-unlock/610.43.03/
```

The author reports using 16 `.bin` files. Verify the exact required filenames and count against the upstream revision you are building; a count of 16 alone does not establish that the correct files are present.

```bash
find /usr/lib/firmware/gpu-unlock/610.43.03 -maxdepth 1 -type f -name '*.bin' -printf '%f\n' | sort
```

Do not download firmware from unverified mirrors or commit it to this repository.

### 3. Configure module loading

```bash
printf 'gpu_unlock\n' | sudo tee /etc/modules-load.d/gpu_unlock.conf

sudo tee /etc/modprobe.d/gpu_unlock.conf >/dev/null <<'EOF'
options gpu_unlock targets=all
softdep nvidia pre: gpu_unlock
EOF
```

Before rebooting, inspect the files and check for conflicting module configuration. These settings are the reported configuration, not a universal recipe for every Linux boot path.

### 4. Reboot only with a recovery path

A reboot is required for a cold-start test. On a remote/headless host, do not reboot until you have confirmed out-of-band or other recovery access and have backed up the original configuration.

## Verification reported by the author

After reboot, the author checked:

```bash
sudo dmesg | grep -i gpu_unlock
nvidia-smi
```

### Reported register transition

| GPU | PCI address | Reported stock values | Reported unlocked values | Reported result |
|---|---|---|---|---|
| RTX 3080 Ti | `0000:08:00.0` | `ss0=0x13564126 ss1=0x7` | `ss0=0x88888888 ss1=0x8` | `stage=flr`, `ret=0`, unlocked |
| RTX 3060 | `0000:09:00.0` | `ss0=0x10440021 ss1=0x4` | `ss0=0x88888888 ss1=0x8` | `stage=flr`, `ret=0`, unlocked |

### Reported kernel log excerpt

```text
[   12.468376] pci 0000:09:00.0: gpu_unlock: stage=host ss0=0x88888888 ss1=0x8 plm_feat=0xffffffff plm_wpr_cfg=0xfffff0ff
[   12.470647] pci 0000:08:00.0: gpu_unlock: stage=host ss0=0x88888888 ss1=0x8 plm_feat=0xffffffff plm_wpr_cfg=0xfffff0ff
[   12.860003] pci 0000:09:00.0: gpu_unlock: stage=handoff ret=0 state=4 retained=0 pages=0/20606 cleanup=0
[   12.860009] pci 0000:09:00.0: gpu_unlock: unlocked
[   12.969930] pci 0000:08:00.0: gpu_unlock: stage=handoff ret=0 state=4 retained=0 pages=0/20606 cleanup=0
[   12.969936] pci 0000:08:00.0: gpu_unlock: unlocked
```

The author reports that `nvidia-smi` subsequently showed both GPUs operating under host driver `550.163.01`, with 24 GiB combined VRAM and idle temperatures of approximately 31°C and 36°C.

These are author-supplied test observations. They are not independently reproduced or a substitute for collecting the full boot log, module state, and exact upstream commit.

## Performance observations

The author reports improvements in compute-bound workloads such as LLM prompt processing, diffusion, and LoRA/QLoRA training, with no obvious improvement in single-stream autoregressive token generation.

A previously observed 25–55% prompt-processing improvement is **anecdotal and workload-dependent**, not a benchmark guarantee. No reproducible benchmark dataset or methodology is currently included. Results can vary with model, quantization, context length, batch size, GPU split, software stack, and whether the workload is actually Tensor Core compute-bound.

If publishing benchmark claims, include before/after measurements, exact commands, model and quantization, context/batch settings, software versions, and repeated runs.

## Updates and rollback

### UmbrelOS updates

The author reports that OS/kernel updates can replace system-managed paths and require rebuilding/reinstalling the module and restoring local configuration. The exact persistence behavior may vary by UmbrelOS release and update mechanism. After every OS or kernel update, verify the active kernel, module file, firmware files, configuration, and boot logs rather than assuming they survived.

### Removing this integration

The following commands illustrate removal of the files created by this guide. **Do not run them blindly** if you had pre-existing files at these paths or have since modified them for another purpose. Restore any backups first.

```bash
sudo rm -f /etc/modprobe.d/gpu_unlock.conf
sudo rm -f /etc/modules-load.d/gpu_unlock.conf
sudo rm -f /lib/modules/$(uname -r)/extra/gpu_unlock.ko
sudo rm -rf /usr/lib/firmware/gpu-unlock
sudo depmod -a
```

Then perform a controlled shutdown. The author recommends a full cold power-off rather than relying on a warm reboot to reset GPU state. Treat this as a recovery precaution based on the reported setup, not a universal hardware guarantee.

## Licensing and attribution

- Original kernel module and research: [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock).
- This repository documents the author's UmbrelOS integration experience; it is not an official upstream fork or endorsed by the upstream maintainers.
- Review the exact upstream commit's license before copying or modifying source code. Firmware and NVIDIA driver components have separate licensing/provenance considerations.
- No project-wide license is declared for this documentation baseline pending a complete source and licensing review.

## Current project status

- [x] Record one reported UmbrelOS dual-GPU configuration.
- [x] Document the host-side module configuration and reported verification output.
- [ ] Independently verify upstream firmware requirements and exact file mapping.
- [ ] Capture full boot logs and prove module load ordering on the tested host.
- [ ] Add a tested, backup-preserving installer and rollback procedure.
- [ ] Add reproducible before/after benchmarks.
- [ ] Validate additional UmbrelOS releases and other Linux distributions.
