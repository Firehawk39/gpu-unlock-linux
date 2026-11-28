<h1 align="center">gpu-unlock-linux</h1>

<div align="center">
  <img src="assets/firehawk39-gpu-lab.svg" alt="Firehawk39 gpu-unlock-linux — dual-GPU Linux lab" width="100%">
  <p><strong>My notes from getting <a href="https://github.com/Zagitta/gpu-unlock">gpu-unlock</a> working in a dual-NVIDIA Linux setup.</strong></p>
  <p>
    <a href="https://github.com/Firehawk39">Firehawk39</a> ·
    <a href="docs/architecture.md">Boot &amp; module notes</a> ·
    <a href="docs/compatibility.md">Compatibility record</a> ·
    <a href="docs/reproducing.md">Host setup &amp; rollback</a> ·
    <a href="docs/power-limits.md">GPU power-limit failsafe</a> ·
    <a href="docs/benchmarks.md">Detailed benchmark notes</a> ·
    <a href="firmware/README.md">Firmware mapping</a> ·
    <a href="CONTRIBUTING.md">Contributing</a> ·
    <a href="SECURITY.md">Security</a>
  </p>
</div>

---

## Why I made this

I wanted to experiment with [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock) on my own Linux machine without changing the installed NVIDIA host driver. The interesting part was getting the module into the boot process on a machine with **two different NVIDIA GPUs**.

This repository is where I'm documenting what I tried, what the machine reported back, and the details that someone else would need to reproduce the setup. It is an integration write-up around the upstream project—not a separate implementation of the unlock module.

## Why I power-limit both GPUs

I use fixed power limits as a **power-draw failsafe**, not as a way to make the GPUs slower for the sake of it. The goal is to keep the dual-GPU system inside a more controlled power and thermal envelope during long-running workloads.

| GPU | Configured limit | Why this limit is useful |
|---|---:|---|
| RTX 3080 Ti 12 GB | **305 W** | Reduces the card's maximum permitted board-power draw below its stock power target, while retaining most of its available performance headroom. |
| RTX 3060 12 GB | **125 W** | Places a tighter ceiling on the secondary GPU's power draw and heat output. |

The limits provide a few practical benefits:

- **Lower peak power draw:** each GPU has a defined upper power boundary instead of being allowed to boost toward its normal board-power limit.
- **Less heat to remove:** lower electrical power at the card generally means less heat released into the case, which helps when both GPUs are operating together.
- **More predictable combined load:** capping both cards makes total system power demand easier to plan around, particularly during sustained workloads.
- **A more controlled operating point:** the GPUs can still boost dynamically below their configured limits; the cap only becomes a constraint when a card would otherwise exceed it.

### Why this does not automatically reduce LLM performance

A power limit is a ceiling, not a fixed power setting. It does not force a GPU to consume 305 W or 125 W, and it does not disable CUDA cores, reduce VRAM capacity, or change memory-bus width or bandwidth.

A lot of LLM inference—especially token-by-token generation with quantized models—is often constrained more by moving model weights through VRAM than by peak tensor-compute throughput. If the workload is not pushing a GPU into its power limit, lowering the ceiling may have little or no measurable effect on generation speed. In that situation, the card can continue operating at the clocks and power level the workload actually needs.

There is an important distinction between inference stages:

- **Token generation / decode:** often memory-bandwidth-bound, so a moderate power cap may have little impact when the GPU is not power-constrained.
- **Prompt processing / prefill:** can be more compute-intensive. Large batches or long prompts may hit the power ceiling, in which case clock speeds and throughput can decrease.
- **Other compute-heavy workloads:** performance can drop if they would otherwise use more than the configured power budget.

So I do not claim that these limits have zero performance cost for every model or workload. They are a deliberate trade-off: control peak power and heat while retaining useful LLM performance. The actual impact depends on model, quantization, context length, batch size, inference engine, and how heavily each GPU is loaded. I have not published a controlled before/after LLM benchmark for these exact power limits.

The boot-time script reapplies the limits by GPU UUID, so the correct cap follows each card even if GPU enumeration order changes. The implementation and verification command are documented in [the power-limit notes](docs/power-limits.md).

---

## Reproducing this on another NVIDIA system

The host configuration below is only one data point. I have added a [documentation-first reproduction guide](docs/reproducing.md) showing the short host-side configuration I used and the corresponding manual rollback. The upstream project remains responsible for building and installing the module; these notes are not a universal installer.

## The machine

| Part | My setup |
|---|---|
| CPU | AMD Ryzen 5 5600X |
| Motherboard | ASRock X570 Taichi Razer Edition |
| RAM | 64 GB DDR4 |
| GPU 1 | NVIDIA RTX 3080 Ti · 12 GB · GA102 · **custom liquid-cooled** |
| GPU 2 | NVIDIA RTX 3060 · 12 GB · GA106 |
| PCIe link | PCIe 4.0 x8 per GPU (both cards) |
| Kernel | `6.12.113+deb13-amd64` |
| NVIDIA host driver | `550.163.01` |
| CUDA reported by driver | `12.4` |

Both cards are GA10x devices. The PCI addresses observed on this machine were `0000:08:00.0` (3080 Ti, `0x2208`) and `0000:09:00.0` (3060, `0x2504`).

## What I changed

The host-side configuration I used was small. A separate [boot-time power-limit script](docs/power-limits.md) reapplies a 305 W cap to the RTX 3080 Ti and a 125 W cap to the RTX 3060 as a power-draw failsafe.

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

The intention was to request the unlock module during boot and have modprobe load it before NVIDIA when the NVIDIA module is loaded through a path that honours soft dependencies. The power-limit service is independent of the NVIDIA module-loading relationship.

**Important detail:** `softdep` is a modprobe hint, not a kernel-level ordering guarantee. It can be bypassed by direct module insertion, and a host-side config may be too late if NVIDIA is loaded from the initramfs. The upstream README explicitly avoids `softdep nvidia pre:` because kmod honours only the first `softdep nvidia` rule it reads, which can conflict with rules supplied by other packages. The rule shown here is part of my recorded host configuration, not the upstream project's recommended boot integration. For a new deployment, follow the upstream initramfs-based instructions and check the actual boot path. The logs I captured show the unlock activity; they do not, by themselves, prove every step of the boot ordering. I've documented that distinction in [the architecture notes](docs/architecture.md).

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

One detail worth calling out: I used firmware extracted from NVIDIA **610.43.03**, while the installed host driver was **550.163.01**. The upstream Makefile at the reviewed revision pins the firmware input to 610.43.03 and stages generated files under:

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

- [Upstream Makefile](https://github.com/Zagitta/gpu-unlock/blob/7eb51bccae0a0b7e599e084d971170e9a1e82d0c/Makefile)
- [Upstream firmware documentation](https://github.com/Zagitta/gpu-unlock/blob/7eb51bccae0a0b7e599e084d971170e9a1e82d0c/firmware/README.md)
- [My firmware notes](firmware/README.md)

No NVIDIA firmware blobs, driver packages, or compiled kernel modules are stored in this repository. Firmware and driver redistribution have separate licensing terms.

## Performance benchmarks

The figures below are **third-party upstream reference results**, not measurements from my own machine. The detailed test environments, methodology and source reports are in [the benchmark report](docs/benchmarks.md).

The biggest gains appear in dense tensor-core matrix multiplication using FP16, BF16, and TF32 inputs with FP32 accumulation.

| GPU | Workload | Before | After | Gain |
|---|---|---:|---:|---:|
| RTX 3080 Ti 12 GB (GA102) | FP16 GEMM, FP32 accumulation | 76.14 TFLOPS | 135.31 TFLOPS | **+78%** |
| RTX 3080 Ti 12 GB (GA102) | BF16 GEMM, FP32 accumulation | 76.53 TFLOPS | 134.83 TFLOPS | **+76%** |
| RTX 3080 Ti 12 GB (GA102) | TF32 GEMM | 38.94 TFLOPS | 71.13 TFLOPS | **+83%** |
| RTX 3060 12 GB (GA106) | FP16 GEMM, FP32 accumulation | 26.26–27.53 TFLOPS | 48.09–49.03 TFLOPS | **+78–83%** |
| RTX 3060 12 GB (GA106) | BF16 GEMM, FP32 accumulation | 26.34–27.51 TFLOPS | 49.07–50.24 TFLOPS | **+83–86%** |
| RTX 3060 12 GB (GA106) | TF32 GEMM | 13.19–13.71 TFLOPS | 23.96–24.72 TFLOPS | **+80–82%** |

### Real-world AI workload speedups

The upstream project also reports typical gains across common AI workloads. These figures provide context beyond the individual GPU benchmark runs below.

Source: [Zagitta/gpu-unlock — What you get](https://github.com/Zagitta/gpu-unlock#what-you-get)

| Workload | Typical reported speedup |
|---|---:|
| LLM prefill / prompt processing, FP16/BF16 or AWQ/GPTQ (vLLM, PyTorch, Transformers) | **+25–55%** |
| Time to first token | **25–30% lower** |
| LoRA and full fine-tuning in BF16 | **+25–50%** |
| Image generation, FP16/BF16 (SDXL, SD 1.5, Krea, DiT models in ComfyUI) | **+30–55%** |
| Video generation, BF16 compute (Wan 2.2) | **+15–20%** |
| FlashAttention / SDPA kernels | **+50–60%** |
| llama.cpp / Ollama with quantized GGUF | **0–15%, mostly at long context** |
| LLM decode / token generation (memory-bound) | **No change** |
| INT8, FP8 and INT4 models | **No change** |
| Gaming and FP32 CUDA | **No change** |

These are typical ranges reported across upstream compatibility reports, not results from my own machine or guarantees for every GPU and workload. Actual gains depend on GPU model, power limit, precision, model, batch size, software stack, and bottlenecks. The unlock primarily affects FP16/BF16/TF32 tensor operations with FP32 accumulation; memory-bound decode and precision paths outside that target may see little or no benefit.

### Application-level results

| GPU / workload | Before | After | Gain |
|---|---:|---:|---:|
| RTX 3080 Ti · LLM prefill, 7K prompt | 1,309 tok/s | 1,340 tok/s | **2.4% faster** |
| RTX 3080 Ti · LLM prefill, 32K prompt | 1,355 tok/s | 1,396 tok/s | **3.0% faster** |
| RTX 3080 Ti · LLM prefill, 128K prompt | 1,314 tok/s | 1,365 tok/s | **3.9% faster** |
| RTX 3060 · Stable Diffusion 1.5 | 10.21 s | 7.72 s | **32% faster** |
| RTX 3060 · Stable Diffusion XL | 17.62 s | 12.21 s | **44% faster** |
| RTX 3060 · Z-Image Turbo INT8 | 10.36 s | 8.99 s | **15% faster** |

The improvement is workload- and precision-dependent. Dense GEMM benefits substantially, while quantized LLM generation often remains limited by memory bandwidth and data movement. The unlock does not increase VRAM capacity or PCIe bandwidth, and it does not make every compute path faster.

## A note on scope and credit

The kernel module and its firmware workflow come from [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock). This repository is my independent set of Linux integration notes and test observations; it is not an official upstream fork or an endorsement by the upstream maintainers.

The root [LICENSE](LICENSE) applies to original documentation and artwork in this repository. It does not relicense upstream code, NVIDIA firmware, driver packages, or other third-party material. See [CONTRIBUTING.md](CONTRIBUTING.md) for evidence and submission standards.

---

<div align="center">
  <sub>Built, tested, and documented by <a href="https://github.com/Firehawk39">Firehawk39</a> · Personal Linux / GPU lab notes</sub>
</div>
