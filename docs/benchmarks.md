# Before-and-after benchmarks

This page collects measured results from the upstream `Zagitta/gpu-unlock` compatibility reports that are relevant to the two cards in my machine: the **RTX 3080 Ti (GA102)** and **RTX 3060 12 GB (GA106)**. These are third-party reference measurements, not results from my own Ryzen 5 5600X dual-GPU host.

I am keeping the distinction explicit. A successful unlock log proves that the module changed the GPU's state; it does not, by itself, prove a particular application will become faster. The size of the gain depends on the math path, power limit, memory/PCIe bottlenecks, and the application.

## Quick read

- Dense FP16/BF16/TF32 GEMM with FP32 accumulation is where the strongest uplift appears. The reports below show roughly **+76% to +86%** on the two relevant GPU families.
- The FP16-accumulation control on the RTX 3080 Ti and FP32 control on the RTX 3060 remain essentially unchanged. That is consistent with the unlock targeting a specific reduced-rate tensor path rather than raising every kind of GPU compute.
- Diffusion workloads using FP16/BF16 show meaningful but smaller gains, around **+32% to +44%** in the cited RTX 3060 report.
- These figures are not a prediction for my exact system. The upstream reports use different drivers, CUDA/PyTorch versions, power limits, and test procedures.

## Workload-level speedups reported upstream

The upstream project also publishes typical speedup ranges for real AI workloads, beyond the individual GEMM and application measurements documented below. These are **upstream-reported reference ranges** drawn from user compatibility reports, not guarantees and not measurements from my dual-GPU host.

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

These workload-level ranges help explain where the unlocked tensor throughput can translate into application gains—and where it generally cannot. In particular, prompt processing and BF16 training can benefit from faster FP32-accumulation tensor paths, while quantized token generation is commonly constrained by memory bandwidth. INT8/FP8/INT4 paths and ordinary FP32 CUDA workloads are not expected to gain from this specific unlock.

The upstream README describes these as typical results across compatibility reports. They are not a single controlled benchmark suite: GPU model, power limit, software stack, model, precision, batch size, and measurement method vary between reports. Treat the ranges as an indication of workload sensitivity, not as a promised uplift for every supported GPU.

## RTX 3080 Ti 12 GB — GA102

**Source:** [Upstream compatibility report #170](https://github.com/Zagitta/gpu-unlock/issues/170)

The report is for a stock ASUS ROG Strix RTX 3080 Ti 12 GB (PCI ID `10de:2208`). It was tested alongside an RTX 5060 Ti, but only the 3080 Ti was targeted. Both cards were headless compute devices.

| Test environment | Reported configuration |
|---|---|
| OS | Ubuntu 26.04.1 LTS |
| Kernel | 7.0.0-38-generic |
| NVIDIA driver | 595.91.07, open kernel modules |
| CUDA | CUDA 13 |
| GPU power limit | 320 W, held constant before and after |
| GPU clock | Approximately 1900–1950 MHz in both states |
| GEMM | cuBLAS `cublasGemmEx`, `CUBLAS_GEMM_DEFAULT`, 8192³ dense matrix multiply, FP32 accumulation |
| Sampling | 5 warm-up calls; median of 5 runs × 20 GEMMs |

### Dense GEMM

| Input type | Locked | Unlocked | Reported gain |
|---|---:|---:|---:|
| FP16 input, FP32 accumulation | 76.14 TFLOPS | 135.31 TFLOPS | **+78%** |
| BF16 input, FP32 accumulation | 76.53 TFLOPS | 134.83 TFLOPS | **+76%** |
| TF32 input | 38.94 TFLOPS | 71.13 TFLOPS | **+83%** |
| FP16 input, FP16 accumulation (control) | 137.75 TFLOPS | 138.64 TFLOPS | +0.6% |

The control is important: the already-full-rate FP16-accumulation path barely moved, while FP16/BF16/TF32 with FP32 accumulation improved substantially. The same 320 W power limit and similar SM clocks were used in both states, reducing the likelihood that the result is simply a clock or power-limit change.

### LLM prefill

The same report tested Strata with Qwen3.8 Flash Next IQ3_S, streaming experts from system RAM and using an automatic prefill chunk of 3584 tokens.

| Prompt length | Locked | Unlocked | Reported gain |
|---|---:|---:|---:|
| 7k tokens | 1,309 tok/s | 1,340 tok/s | +2.4% |
| 32k tokens | 1,355 tok/s | 1,396 tok/s | +3.0% |
| 128k tokens | 1,314 tok/s | 1,365 tok/s | +3.9% |

The report attributes the modest application-level uplift to a PCIe bottleneck: the GPU was receiving about 23.2 GB/s over PCIe 4.0 x16 during the prompt. This is a useful reminder that doubling a compute instruction rate does not double an end-to-end workload when another subsystem is limiting it.

## RTX 3060 12 GB — GA106

**Source:** [Upstream compatibility report #234](https://github.com/Zagitta/gpu-unlock/issues/234)

This report covers a stock Gigabyte RTX 3060 Gaming OC 12 GB LHR (PCI ID `10de:2504`), the same GA106 device ID family as the RTX 3060 in my host.

| Test environment | Reported configuration |
|---|---|
| OS | Ubuntu 26.04.1 LTS |
| Kernel | 7.0.0-38-generic |
| NVIDIA driver | 595.99.02, open kernel modules |
| PyTorch / CUDA | PyTorch 2.13.0 + CUDA 13.0 |
| GPU power limit | 170 W, stock |
| GEMM | 8192³ dense matrix multiply, FP32 accumulation; reduced-precision reduction disabled |
| Sampling | 20 iterations per sample; median of 5 samples; two locked and two unlocked boots |

### Dense GEMM

| Input type | Locked run 1 / 2 | Unlocked run 1 / 2 | Reported gain |
|---|---:|---:|---:|
| FP16 input, FP32 accumulation | 26.26 / 27.53 TFLOPS | 48.09 / 49.03 TFLOPS | **+78% to +83%** |
| BF16 input, FP32 accumulation | 26.34 / 27.51 TFLOPS | 49.07 / 50.24 TFLOPS | **+83% to +86%** |
| TF32 input | 13.19 / 13.71 TFLOPS | 23.96 / 24.72 TFLOPS | **+80% to +82%** |
| FP32 control | 9.71 / 9.71 TFLOPS | 9.52 TFLOPS | Essentially unchanged |

The unlocked card reached its 170 W power limit during FP16/BF16 tests. Its SM clock was approximately 1750–1810 MHz unlocked versus approximately 1965 MHz locked. The author notes that the per-clock rate roughly doubles, but the stock power ceiling limits the absolute throughput gain.

### ComfyUI image generation

The same report measured complete prompt execution with models already loaded, using fixed seeds and the median of three runs.

| Workflow | Locked | Unlocked | Reported gain |
|---|---:|---:|---:|
| SD 1.5 FP16, 512×512, batch 4, 25 steps, Euler | 10.21 s | 7.72 s | **+32%** |
| SDXL FP16, 1024×1024, 25 steps, DPM++ 2M | 17.62 s | 12.21 s | **+44%** |
| Z-Image Turbo INT8, 1024×1024, 8 steps | 10.36 s | 8.99 s | +15% |

The report says all 18 output images generated with matching seeds were bit-identical before and after. The INT8 workflow gained less than the FP16 workflows, which is consistent with the unlock not accelerating every precision path equally.

## What these results do—and do not—establish

1. **The strongest effect is precision-specific.** The repeatable pattern across the cited reports is a large uplift for FP16/BF16/TF32 input with FP32 accumulation, with FP16-accumulation and FP32 controls staying flat.
2. **Dense GEMM is not the same as application performance.** GEMM improved by 76–86% in the listed tests, while the RTX 3080 Ti LLM-prefill test improved by only 2.4–3.9%.
3. **Power limits matter.** The RTX 3060 report hit its 170 W limit after unlocking. The RTX 3080 Ti report deliberately held a 320 W limit constant. A higher issue rate does not guarantee a proportional application speedup.
4. **The reports are not perfectly comparable.** They use different drivers, CUDA/PyTorch versions, clocks, kernels, sampling procedures, and unlock paths. Treat each before/after pair as evidence for that one machine, not as a cross-card leaderboard.
5. **These do not validate my exact host's performance.** My host uses a Ryzen 5 5600X, RTX 3080 Ti + RTX 3060, Debian 13 kernel 6.12.113, and NVIDIA driver 550.163.01. The reports above use newer driver/kernel stacks than my host. I have not published a controlled benchmark run on my own host.

I previously mentioned an informal 25–55% improvement from local workloads. I do not have the raw commands, model settings, timings, and repeated samples needed to defend that as a measured result, so I am not presenting it as a benchmark here.

## Reproducing a meaningful benchmark on my host

A useful local comparison should keep the software stack and GPU operating conditions fixed and change only whether the target GPU is unlocked.

For each GPU separately, I would record:

- Exact PCI BDF, VBIOS, GPU model, driver version, CUDA runtime, kernel, and upstream `gpu-unlock` commit.
- Power limit, temperature, SM clock, memory clock, and utilization during each run.
- Locked and unlocked boot logs, including the final selector values.
- A dense GEMM test for FP16/BF16/TF32 with FP32 accumulation, plus controls for FP16 accumulation and INT8.
- At least five independent samples after warm-up, with medians and spread reported.
- Application tests that match actual use: PyTorch BF16/FP16 inference or fine-tuning, diffusion generation, and llama.cpp/Ollama prompt processing and token generation measured separately.
- Same model files, quantization, prompt/context, batch, seeds, attention backend, and GPU placement in both states.

On my RTX 3080 Ti + RTX 3060 host, benchmark each card individually first. Then test simultaneous load and multi-GPU model placement. This separates the per-card tensor-rate effect from PCIe, CPU, memory, and inter-GPU scheduling bottlenecks.

Until those runs are captured, the upstream results above are the benchmark evidence; they should not be described as measurements from this machine.
