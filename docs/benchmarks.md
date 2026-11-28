# Before-and-after benchmarks

This page collects measured results from the upstream `Zagitta/gpu-unlock` compatibility reports that are relevant to the two cards in my machine: the **RTX 3080 Ti (GA102)** and **RTX 3060 12 GB (GA106)**. These are third-party reference measurements, not results from my own Ryzen 5 5600X dual-GPU host.

I am keeping the distinction explicit. A successful unlock log proves that the module changed the GPU's state; it does not, by itself, prove a particular application will become faster. The size of the gain depends on the math path, power limit, memory/PCIe bottlenecks, and the application.

## Quick read

- Dense FP16/BF16/TF32 GEMM with FP32 accumulation is where the strongest uplift appears. The reports below show roughly **+76% to +99%** on the two relevant GPU families.
- FP16 with FP16 accumulation and INT8 controls remain essentially unchanged. That is consistent with the unlock targeting the reduced-rate tensor path rather than raising every kind of GPU compute.
- Diffusion workloads using FP16/BF16 show meaningful but smaller gains, around **+32% to +44%** in the cited RTX 3060 report.
- Quantized GGUF inference is a different story. On a dual-RTX-3060 system, llama.cpp prefill moved only about **0.4% to 3.4%**, while token generation was effectively unchanged.
- These figures are not a prediction for my exact system. The upstream reports use different drivers, CUDA/PyTorch versions, power limits, and test procedures.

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
| FP16 input, FP32 accumulation | 26.26 / 27.53 TFLOPS | 48.09 / 49.03 TFLOPS | +75% to +87% |
| BF16 input, FP32 accumulation | 26.34 / 27.51 TFLOPS | 49.07 / 50.24 TFLOPS | +78% to +91% |
| TF32 input | 13.19 / 13.71 TFLOPS | 23.96 / 24.72 TFLOPS | +75% to +87% |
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

## Dual-GPU reference — two RTX 3060 cards

**Source:** [Upstream compatibility report #202](https://github.com/Zagitta/gpu-unlock/issues/202)

This is not my exact GPU pairing, but it is a useful multi-GPU reference: one GA104 RTX 3060 and one GA106 RTX 3060 LHR, both 12 GB, in a Debian 13 inference server. The author manually unloaded the NVIDIA driver and loaded the unlock module at runtime; this is **not the same boot-time installation path** documented in this repository.

The host used Debian 13, kernel 6.12.111, NVIDIA driver 595.71.05, CUDA 12.6, and a 170 W power limit on each card.

### Dense GEMM, both GPUs

| Input type | GA104 locked → unlocked | GA106 locked → unlocked |
|---|---:|---:|
| FP16 input, FP32 accumulation | 28.17 → 50.18 TFLOPS | 27.08 → 48.28 TFLOPS |
| BF16 input, FP32 accumulation | 28.17 → 52.08 TFLOPS | 27.40 → 52.09 TFLOPS |
| TF32 | 14.11 → 26.18 TFLOPS | 13.72 → 26.18 TFLOPS |
| FP16 input, FP16 accumulation (control) | 46.76 → 46.86 TFLOPS | 46.86 → 46.86 TFLOPS |
| INT8 (control) | 99.30 → 99.23 TOPS | 96.85 → 95.46 TOPS |

The report used cuBLAS `cublasGemmEx`, CUDA 12.6, an 8192³ dense GEMM, median of five runs of 20 GEMMs, at 170 W. Both GPUs showed a large uplift on FP16/BF16/TF32 with FP32 accumulation while the FP16-accumulation and INT8 controls remained flat.

### Quantized LLM inference on the same dual-GPU host

The end-to-end result was much smaller than the GEMM result:

| Model / placement | Test | Before | After | Change |
|---|---|---:|---:|---:|
| Gemma 4 E4B, GPU0 | llama.cpp pp512 | 3,080.61 tok/s | 3,157.76 tok/s | +2.5% |
| Gemma 4 E4B, GPU0 | llama.cpp pp4096 | 2,987.38 tok/s | 3,087.78 tok/s | +3.4% |
| Gemma 4 E4B, GPU0 | llama.cpp tg128 | 71.93 tok/s | 72.07 tok/s | ~0% |
| Gemma 4 E4B, GPU1 | llama.cpp pp512 | 2,897.72 tok/s | 2,936.19 tok/s | +1.3% |
| Gemma 4 E4B, GPU1 | llama.cpp pp4096 | 2,813.28 tok/s | 2,889.12 tok/s | +2.7% |
| Gemma 4 E4B, GPU1 | llama.cpp tg128 | 71.01 tok/s | 70.95 tok/s | ~0% |
| Qwen3.8 27B, both GPUs | pp4096 | 949.13 tok/s | 961.64 tok/s | +1.3% |
| Qwen3.8 27B, both GPUs | tg128 | 21.66 tok/s | 21.71 tok/s | ~0% |

The report's interpretation is that quantized GGUF inference mostly uses paths that are not accelerated by this change, and token generation is often memory-bandwidth-bound. This is directly relevant when evaluating Ollama or llama.cpp: do not expect a near-2× increase in generated tokens per second simply because dense GEMM throughput nearly doubled.

## What these results do—and do not—establish

1. **The strongest effect is precision-specific.** The repeatable pattern across the cited reports is a large uplift for FP16/BF16/TF32 input with FP32 accumulation, with FP16-accumulation and INT8 controls staying flat.
2. **Dense GEMM is not the same as application performance.** GEMM can improve by roughly 75–99%, while quantized LLM prefill may improve only 1–4% and token generation may not move at all.
3. **Power limits matter.** The RTX 3060 report hit its 170 W limit after unlocking. The RTX 3080 Ti report deliberately held a 320 W limit constant. A higher issue rate does not guarantee a proportional application speedup.
4. **The reports are not perfectly comparable.** They use different drivers, CUDA/PyTorch versions, clocks, kernels, sampling procedures, and unlock paths. Treat each before/after pair as evidence for that one machine, not as a cross-card leaderboard.
5. **These do not validate my exact host's performance.** My host uses a Ryzen 5 5600X, RTX 3080 Ti + RTX 3060, Debian 13 kernel 6.12.113, and NVIDIA driver 550.163.01. The reports above use newer driver/kernel stacks, and the dual-GPU report uses two RTX 3060 cards with a runtime unlock. I have not published a controlled benchmark run on my own host.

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

For the dual-GPU host, benchmark the 3080 Ti and 3060 individually first. Then test simultaneous load and multi-GPU model placement. This separates the per-card tensor-rate effect from PCIe, CPU, memory, and inter-GPU scheduling bottlenecks.

Until those runs are captured, the upstream results above are the benchmark evidence; they should not be described as measurements from this machine.
