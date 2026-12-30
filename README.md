<p align="right">
  <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="Yuanshuo Wang — LLM Training, LLM Inference, GPU Kernels, and Agent Systems" src="./assets/hero-light.svg" width="100%" />
</picture>

<br />

I work on **LLM training & inference systems**, **GPU kernel development** (CUDA / CuTe / Triton), and **agentic systems**—spanning distributed parallelism (FSDP / MoE), low-precision serving, custom kernels, and production agent runtimes.

[Email](mailto:yuanshuowang37@gmail.com) · [Interactive 64-GPU Training Atlas](https://chosen-david.github.io/LLM_train_notes/interactive/torchtitan-64gpu.html) · [Technical Blog (CSDN)](https://blog.csdn.net/qq_71640350)<!-- · [Google Scholar](https://scholar.google.com/citations?user=YOUR_SCHOLAR_ID) -->

---

### Selected Publications

- **`ICCAD 2026`** **CuNeS: Accelerating Dynamic Neuron-Sparse LLM Inference with Hybrid GPU Cores**  
  Zihan Wang, **Yuanshuo Wang**, Shangzhi Shen, Cheng Tang, Jiajun Ji, Lei Gong, Teng Wang, Wenqi Lou, Chao Wang, Xuehai Zhou  
  *IEEE/ACM International Conference on Computer-Aided Design (ICCAD), 2026*

- **`arXiv 2026`** **Near–Far Attention: Region-Aware Sparse Retrieval for Long-Context LLM Decoding**  
  **Yuanshuo Wang**, Jianchao Tan, Lei Gong, Teng Wang, Wenqi Lou, Xuehai Zhou  
  *arXiv preprint arXiv:2611.30554, 2026* · [[arXiv]](https://arxiv.org/abs/2611.30554)

---

### Selected Projects

#### Distributed LLM Training & Inference

| Project | Stack | Technical Highlights |
| :--- | :--- | :--- |
| [**`LLM_train_notes`**](https://github.com/Chosen-David/LLM_train_notes)<br />[Live Site ↗](https://chosen-david.github.io/LLM_train_notes/) | `TorchTitan` `FSDP` `EP` | [Interactive 64-GPU Forward/Backward Atlas](https://chosen-david.github.io/LLM_train_notes/interactive/torchtitan-64gpu.html) (14 SVG topology diagrams) and source-level monograph on **FSDP**, **Expert Parallelism**, and **LAER-MoE** dynamic expert placement grounded in TorchTitan (`631d544b`). |
| [**`LLM-Inference-Notes`**](https://github.com/Chosen-David/LLM-Inference-Notes) | `PyTorch` | Source-level walkthroughs of `torch.compile`, the **PyTorch Dispatcher**, and `vmap` execution mechanics. |

#### GPU Kernels & Operators

| Project | Stack | Technical Highlights |
| :--- | :--- | :--- |
| [**`CUDA-Triton-Learn`**](https://github.com/Chosen-David/CUDA-Triton-Learn) | `CUDA` `CuTe` `Triton` | 44+ GPU kernel & benchmark implementations: K-split multi-stage persistent **GEMV** with shared-memory vector caching & cost-model config search (benchmarked vs. `FastGEMV` / `cuda_hgemv`), **FlashAttention** (CUDA/MMA, CuTe, Triton), **Block-Sparse Attention**, **PagedAttention**, FlashInfer-style LSE **MergedAttention**, **Grouped GEMM**, WMMA HGEMM, and **`LLM.int8()`**. |
| [**`infiniTensor`**](https://github.com/Chosen-David/infiniTensor)<br />[**`operators`**](https://github.com/Chosen-David/operators) | `C++` `ONNX` | Cross-platform C++ tensor operators (`ReduceMax` / `ReduceMean` / `ReduceMin`, `Gather`, `Unary`/`Clip`, `Where`) integrated end-to-end across C++ graph IR, InfiniOp kernels, FFI, Python/ONNX frontend, and C++ unit tests. |

#### Agentic Systems & Harness

| Project | Stack | Technical Highlights |
| :--- | :--- | :--- |
| [**`agent`**](https://github.com/Chosen-David/agent) | `Python` `SQLite` | Modular agent workflow & runtime harness for Claude Code and Codex: 16 role-scoped skills, 2 plugin packs, SQLite FTS5 knowledge store with dependency closure, project memory ledger, transactional handoff mailbox, bounded-context compaction, and 253 test suites. |

---

### Open-Source Contributions

- [**`Infrasys-AI/AIInfra`**](https://github.com/Infrasys-AI/AIInfra) *(14 merged PRs)* — Authored reproducible code labs and architecture notes on [Low-Precision Inference](https://github.com/Infrasys-AI/AIInfra/blob/main/05Infer/06CompDistill/Code01Precision.ipynb), [FastVLM Quantization](https://github.com/Infrasys-AI/AIInfra/blob/main/05Infer/06CompDistill/Code02Quant.ipynb), [Knowledge Distillation](https://github.com/Infrasys-AI/AIInfra/blob/main/05Infer/06CompDistill/Code03Distiallation.ipynb), `LLM.int8()` internals, PagedAttention, and Prefill–Decode disaggregation.
- [**`NVIDIA/Megatron-LM`**](https://github.com/NVIDIA/Megatron-LM/pulls?q=is%3Apr+author%3AChosen-David+is%3Aopen) *(authored upstream PRs — 16 open, 3 ready for review)* — Core distributed training and MoE fixes including nested FSDP unit grouping & largest-first buffer fragment packing ([`#10480`](https://github.com/NVIDIA/Megatron-LM/pull/10480)), MoE upcycling GLU splitting / Squared-ReGLU scaling ([`#10684`](https://github.com/NVIDIA/Megatron-LM/pull/10684), `+450/-20`), Hash MoE router quantile-balancing buffers ([`#10481`](https://github.com/NVIDIA/Megatron-LM/pull/10481), `+302/-4`), sharded SGD optimizer checkpoint restoration ([`#11043`](https://github.com/NVIDIA/Megatron-LM/pull/11043)), and packed THD hybrid decoder padding masks ([`#10818`](https://github.com/NVIDIA/Megatron-LM/pull/10818)).
- [**`sgl-project/sglang`**](https://github.com/sgl-project/sglang/pulls?q=is%3Apr+author%3AChosen-David+is%3Aopen) *(authored upstream PRs — 6 open under review)* — Serving runtime fixes spanning multimodal shared-memory (`SHM`) race prevention on late pre-flush requests ([`#62218`](https://github.com/sgl-project/sglang/pull/62218)), tool-call local schema reference typing ([`#61444`](https://github.com/sgl-project/sglang/pull/61444)), chunked WebM/MP4 audio transcription streaming ([`#61895`](https://github.com/sgl-project/sglang/pull/61895)), and function-call parser edge cases ([`#62957`](https://github.com/sgl-project/sglang/pull/62957)).
- [**`InfiniTensor/InfiniTensor`**](https://github.com/InfiniTensor/InfiniTensor/pull/293) *(open PR `#293`, `26 files`, `+937 LOC`)* — End-to-end operator integration (`Gather`, `Reduce`, `Unary`/`Clip`, `Where`) across C++ graph IR, InfiniOp kernel bindings, FFI, ONNX frontend, and unit tests.

---

### Core Focus

- **LLM Training** — PyTorch, FSDP, Expert Parallelism (MoE / EP), TorchTitan, Megatron-LM, NCCL collectives
- **LLM Inference** — SGLang, vLLM, `llama.cpp`, PagedAttention, Prefill–Decode disaggregation, `torch.compile`, low-precision quantization & distillation
- **GPU Kernels & Operators** — CUDA C++, CUTLASS / CuTe, Triton, WMMA Tensor Cores, InfiniTensor / InfiniOp, Modern C++, Nsight Systems profiling
- **Agentic Systems & Harness** — Modular agent runtimes, multi-role skill orchestration, SQLite FTS5 knowledge indexing, project memory ledgers, bounded-context compaction & verification gates

---

### Technical Writing

Long-form source code analyses on [vLLM](https://blog.csdn.net/qq_71640350/category_12985745.html), [llama.cpp & PowerInfer](https://blog.csdn.net/qq_71640350/category_13034956.html), [LLM Quantization](https://blog.csdn.net/qq_71640350/category_13043802.html), [CUDA & Triton Kernels](https://blog.csdn.net/qq_71640350/category_12936188.html), and [Research Paper Implementations](https://blog.csdn.net/qq_71640350/category_12993065.html).
