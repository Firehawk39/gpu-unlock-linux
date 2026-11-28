<div align="center">
  <img src="assets/firehawk39-gpu-lab.svg" alt="Firehawk39 gpu-unlock-linux — dual-GPU Linux lab" width="100%">
  <p><strong>My notes from getting <a href="https://github.com/Zagitta/gpu-unlock">gpu-unlock</a> working in a dual-NVIDIA Linux setup.</strong></p>
  <p>
    <a href="https://github.com/Firehawk39">Firehawk39</a> ·
    <a href="docs/architecture.md">Boot &amp; module notes</a> ·
    <a href="docs/benchmarks.md">Before/after benchmarks</a> ·
    <a href="firmware/README.md">Firmware mapping</a>
  </p>
</div>

---

## Why I made this

I wanted to experiment with [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock) on my own Linux machine without changing the installed NVIDIA host driver. The interesting part was getting the module into the boot process on a machine with **two different NVIDIA GPUs**.

This repository is where I'm documenting what I tried, what the machine reported back, and the details that someone else would need to reproduce the setup. It is an integration write-up around the upstream project—not a separate implementation of the unlock module.

> **Current state:** I have a working result recorded for my RTX 3080 Ti + RTX 3060 setup. The exact boot ordering still needs to be demonstrated from complete boot logs, and I have not yet turned the process into a tested installer.

## The machine

| Part | My setup |
|---|---|
| CPU | AMD Ryzen 5 5600X |
| Motherboard | ASRock X570 Taichi Razer Edition |
| RAM | 64 GB DDR4 |
| GPU 1 | NVIDIA RTX 3080 Ti · 12 GB · GA102 |
| GPU 2 | NVIDIA RTX 3060 · 12 GB · GA106 |
| PCIe link | PCIe 4.0 x8 per GPU (both cards) |
| Kernel | `6.12.113+deb13-amd64` |
| NVIDIA host driver | `550.163.01` |
| CUDA reported by driver | `12.4` |

Both cards are GA10x devices. The PCI addresses observed on this machine were `0000:08:00.0` (3080 Ti, `0x2208`) and `0000:09:00.0` (3060, `0x2504`).

## What I changed

The host-side configuration I used was small.

**`/etc/modules-load.d/gpu_unlock.conf`**

```text
gpu_unlock
```

**`/etc/modprobe.d/gpu_unlock.conf`**

```text
options gpu_unlock targets=all
softdep nvidia pre: gpu_unlock
```

I also had NVIDIA GSP disabled on the host:

```text
options nvidia NVreg_EnableGpuFirmware=0
```

The intention was to request the unlock module during boot and have modprobe load it before NVIDIA when the NVIDIA module is loaded through a path that honours soft dependencies.

**Important detail:** `softdep` is a modprobe hint, not a kernel-level ordering guarantee. It can be bypassed by direct module insertion, and a host-side config may be too late if NVIDIA is loaded from the initramfs. The logs I captured show the unlock activity; they do not, by themselves, prove every step of the boot ordering. I've documented that distinction in [the architecture notes](docs/architecture.md).

## What I saw

These are the register values recorded on my two cards:

| GPU | Before | After |
|---|---|---|
| RTX 3080 Ti | `ss0=0x13564126 ss1=0x7` | `ss0=0x88888888 ss1=0x8` |
| RTX 3060 | `ss0=0x10440021 ss1=0x4` | `ss0=0x88888888 ss1=0x8` |

The relevant kernel log lines:

<details>
<summary>Show my captured gpu_unlock log</summary>

```text
[   12.468376] pci 0000:09:00.0: gpu_unlock: stage=host ss0=0x88888888 ss1=0x8 plm_feat=0xffffffff plm_wpr_cfg=0xfffff0ff
[   12.470647] pci 0000:08:00.0: gpu_unlock: stage=host ss0=0x88888888 ss1=0x8 plm_feat=0xffffffff plm_wpr_cfg=0xfffff0ff
[   12.860003] pci 0000:09:00.0: gpu_unlock: stage=handoff ret=0 state=4 retained=0 pages=0/20606 cleanup=0
[   12.860009] pci 0000:09:00.0: gpu_unlock: unlocked
[   12.969930] pci 0000:08:00.0: gpu_unlock: stage=handoff ret=0 state=4 retained=0 pages=0/20606 cleanup=0
[   12.969936] pci 0000:08:00.0: gpu_unlock: unlocked
```

</details>

After boot, `nvidia-smi` reported both cards under host driver `550.163.01`, with 24 GiB total VRAM. Idle temperatures were around 31°C and 36°C at the time I checked.

These are observations from my machine, not independently reproduced results or a promise that the same configuration will work on another host.

## Firmware: the version split

One detail worth calling out: I used firmware extracted from NVIDIA **610.43.03**, while the installed host driver was **550.163.01**. The upstream Makefile currently pins the firmware input to 610.43.03 and stages generated files under:

```text
/usr/lib/firmware/gpu-unlock/610.43.03/
```

For the GA10x family, the upstream source selects these four assets:

```text
booter_load_ga102.bin
gsp_ga10x.bin
gsp_boot_ga102.bin
gsp_boot_desc_ga102.bin
```

The upstream Makefile's 16-file list covers several GPU families; it does not mean both of my cards use every file. I checked the family mapping against the upstream source, but deployments should pin the exact upstream commit rather than assume the moving `main` branch will always match.

- [Upstream Makefile](https://github.com/Zagitta/gpu-unlock/blob/main/Makefile)
- [Upstream firmware documentation](https://github.com/Zagitta/gpu-unlock/blob/main/firmware/README.md)
- [My firmware notes](firmware/README.md)

No NVIDIA firmware blobs, driver packages, or compiled kernel modules are stored in this repository. Firmware and driver redistribution have separate licensing terms.

## Performance: what the benchmarks actually show

The strongest gains reported upstream are in dense FP16/BF16/TF32 matrix multiplication with FP32 accumulation—not in every AI workload.

| Reference GPU | Workload | Before | After | Reported change |
|---|---|---:|---:|---:|
| RTX 3080 Ti 12 GB (GA102) | FP16 GEMM, FP32 accumulation | 76.14 TFLOPS | 135.31 TFLOPS | +78% |
| RTX 3080 Ti 12 GB (GA102) | BF16 GEMM, FP32 accumulation | 76.53 TFLOPS | 134.83 TFLOPS | +76% |
| RTX 3080 Ti 12 GB (GA102) | TF32 GEMM | 38.94 TFLOPS | 71.13 TFLOPS | +83% |
| RTX 3060 12 GB (GA106) | FP16 GEMM, FP32 accumulation | 26.26–27.53 TFLOPS | 48.09–49.03 TFLOPS | +75–87% |
| RTX 3060 12 GB (GA106) | BF16 GEMM, FP32 accumulation | 26.34–27.51 TFLOPS | 49.07–50.24 TFLOPS | +78–91% |

Those are third-party upstream compatibility reports, not measurements from my own machine: [RTX 3080 Ti report #170](https://github.com/Zagitta/gpu-unlock/issues/170) and [RTX 3060 report #234](https://github.com/Zagitta/gpu-unlock/issues/234).

The application-level picture is more nuanced. The RTX 3060 report measured **32% faster SD 1.5** and **44% faster SDXL** generation, but only **15%** on an INT8 image workflow. A separate dual-RTX-3060 report saw just **about 1–3% more llama.cpp prompt-processing throughput** and effectively no token-generation gain. That report is especially useful context for quantized GGUF workloads: [dual-GPU report #202](https://github.com/Zagitta/gpu-unlock/issues/202).

The reason for the gap is that the unlock changes a specific tensor-compute path. It does not double memory bandwidth, PCIe throughput, or every precision mode. Dense GEMM can therefore approach a 2× gain while end-to-end inference remains limited by memory traffic, PCIe transfers, quantized kernels, or CPU-side work.

I have not published a controlled before/after benchmark from my own RTX 3080 Ti + RTX 3060 host. The earlier 25–55% figure I mentioned came from informal runs without enough preserved test details to defend it as a measured result. I have left it out rather than present it as verified data.

**Full benchmark methodology, environment details, control tests, and interpretation:** [docs/benchmarks.md](docs/benchmarks.md).

## Can you install it from this repository?

Not yet—and I don't want to pretend otherwise.

This repository currently documents my host configuration and observations. It does not ship an installer or a tested rollback script. For the module build, firmware extraction, supported-device details, and the current installation procedure, follow the [upstream gpu-unlock project](https://github.com/Zagitta/gpu-unlock).

Before trying to reproduce my setup, check the GPU support in the exact upstream revision, build for your running kernel, verify the firmware files and their provenance, back up existing module configuration, and make sure you have a recovery route if the machine fails to boot.

## A note on scope and credit

The kernel module and its firmware workflow come from [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock). This repository is my independent set of Linux integration notes and test observations; it is not an official upstream fork or an endorsement by the upstream maintainers.

The upstream source identifies GPL-2.0-only licensing. I have not declared a project-wide license here because the source, documentation, and NVIDIA firmware have different licensing considerations. Check the relevant upstream notices before redistributing anything.

---

<div align="center">
  <sub>Built, tested, and documented by <a href="https://github.com/Firehawk39">Firehawk39</a> · Personal Linux / GPU lab notes</sub>
</div>
