# Results

Results for **this setup**, not the MI250 in general:

- The module runs outside its server, in an unsupported single-module configuration.
- Package power is capped at 450 W.
- The graphics clock never goes above 1405 MHz on this module (cause unknown).
- Host links are held at PCIe Gen 3 for reliability, over MCIO cables and adapter cards.

Treat these as rough numbers from a limited setup. For rated figures (whole module, both dies), see
[AMD's MI250 page](https://www.amd.com/en/products/accelerators/instinct/mi200/mi250.html).

## Basic benchmarks

One die (GCD-R) unless noted, mean of three.

| Test | Tool | Result |
|---|---|---:|
| HBM bandwidth, Copy | BabelStream (HIP, FP64, 2²⁵ elements) | 1.35 TB/s |
| GEMM FP64 | rocblas-bench, M = N = K = 4000 | 24.5 TFLOP/s |
| GEMM FP16 in, FP32 out | rocblas-bench, M = N = K = 4000 | 116.9 TFLOP/s |
| LLM prompt processing, 8192 tokens (both dies) | llama-bench | 1804 tokens/s |
| LLM generation, 256 tokens (both dies) | llama-bench | 36.0 tokens/s |

LLM: Qwen3.8-Flash-Next (MoE), Unsloth UD-Q4_K_XL, 111 GB GGUF, MTP off, llama.cpp b11699 (`7182ef7`) with local patches and a tuned rocBLAS kernel selection.
