<p align="right">
  <a href="./README.md">English</a> · <strong>简体中文</strong>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="王袁烁 — 大模型训练、大模型推理、GPU 算子开发与 Agent 系统" src="./assets/hero-light.svg" width="100%" />
</picture>

<br />

专注于 **大模型训练、大模型推理、GPU 算子开发与 Agent 系统**，涵盖分布式训练（FSDP / MoE / EP）、推理服务与低精度压缩、CUDA / CuTe / Triton 高性能算子以及工程化 Agent 运行时。

[Email](mailto:yuanshuowang37@gmail.com) · [64-GPU 分布式训练交互图谱](https://chosen-david.github.io/LLM_train_notes/interactive/torchtitan-64gpu.html) · [技术博客（CSDN）](https://blog.csdn.net/qq_71640350)<!-- · [Google Scholar](https://scholar.google.com/citations?user=YOUR_SCHOLAR_ID) -->

---

### 精选论文

- **`ICCAD 2026`** **CuNeS: Accelerating Dynamic Neuron-Sparse LLM Inference with Hybrid GPU Cores**  
  Zihan Wang, **Yuanshuo Wang**, Shangzhi Shen, Cheng Tang, Jiajun Ji, Lei Gong, Teng Wang, Wenqi Lou, Chao Wang, Xuehai Zhou  
  *IEEE/ACM International Conference on Computer-Aided Design (ICCAD), 2026*

- **`arXiv 2026`** **Near–Far Attention: Region-Aware Sparse Retrieval for Long-Context LLM Decoding**  
  **Yuanshuo Wang**, Jianchao Tan, Lei Gong, Teng Wang, Wenqi Lou, Xuehai Zhou  
  *arXiv preprint arXiv:2611.30554, 2026* · [[arXiv]](https://arxiv.org/abs/2611.30554)

---

### 精选开源项目

#### 大模型分布式训练与推理

| 项目 | 技术栈 | 核心工程亮点 |
| :--- | :--- | :--- |
| [**`LLM_train_notes`**](https://github.com/Chosen-David/LLM_train_notes)<br />[在线站点 ↗](https://chosen-david.github.io/LLM_train_notes/) | `TorchTitan` `FSDP` `EP` | [64-GPU 前向／反向交互式通信图谱](https://chosen-david.github.io/LLM_train_notes/interactive/torchtitan-64gpu.html)（14 张定制 SVG 拓扑图），以及基于 TorchTitan（`631d544b`）源码的 **FSDP**、**专家并行（EP）** 与 **LAER-MoE** 动态专家布局深度技术专论。 |
| [**`LLM-Inference-Notes`**](https://github.com/Chosen-David/LLM-Inference-Notes) | `PyTorch` | `torch.compile`、**PyTorch Dispatcher** 调度机制与 `vmap` 源码级执行路径剖析。 |

#### GPU 算子与底层算子库

| 项目 | 技术栈 | 核心工程亮点 |
| :--- | :--- | :--- |
| [**`CUDA-Triton-Learn`**](https://github.com/Chosen-David/CUDA-Triton-Learn) | `CUDA` `CuTe` `Triton` | 44+ 份 GPU 算子与基准测试源码：基于 K-split 多阶段流水线的持久化 **GEMV**（含 SMEM 向量缓存与 **Cost Model 自动搜索器**，对标 `FastGEMV` / `cuda_hgemv`）、**FlashAttention**（CUDA/MMA、CuTe、Triton）、**Block-Sparse Attention**、**PagedAttention**、FlashInfer 风格 LSE **MergedAttention**、**Grouped GEMM**、WMMA HGEMM 与 **`LLM.int8()`**。 |
| [**`infiniTensor`**](https://github.com/Chosen-David/infiniTensor)<br />[**`operators`**](https://github.com/Chosen-David/operators) | `C++` `ONNX` | 跨硬件 C++ 张量算子实现（`ReduceMax` / `ReduceMean` / `ReduceMin`、`Gather`、`Unary`/`Clip`、`Where`），打通 C++ 计算图 IR、InfiniOp 算子后端、FFI、Python/ONNX 前端及单元测试全链路。 |

#### Agentic 系统与工程运行时

| 项目 | 技术栈 | 核心工程亮点 |
| :--- | :--- | :--- |
| [**`agent`**](https://github.com/Chosen-David/agent) | `Python` `SQLite` | 面向 Claude Code 与 Codex 的模块化 Agent 工作流与本地运行时：内置 16 个角色 Skill 与 2 个可安装插件包，涵盖 SQLite FTS5 知识索引与依赖闭包、项目记忆账本、事务化 Mailbox 交接、有界上下文压缩及 253 套单元测试。 |

---

### 开源社区贡献

- [**`Infrasys-AI/AIInfra`**](https://github.com/Infrasys-AI/AIInfra) *（14 个已合入 PR）* — 贡献可复现实验 Notebook 与系统架构长文：[低精度推理实验](https://github.com/Infrasys-AI/AIInfra/blob/main/05Infer/06CompDistill/Code01Precision.ipynb)、[FastVLM 量化对比实验](https://github.com/Infrasys-AI/AIInfra/blob/main/05Infer/06CompDistill/Code02Quant.ipynb)、[知识蒸馏实验](https://github.com/Infrasys-AI/AIInfra/blob/main/05Infer/06CompDistill/Code03Distiallation.ipynb)，以及 `LLM.int8()` 源码剖析、PagedAttention 与 Prefill–Decode 分离解析。
- [**`NVIDIA/Megatron-LM`**](https://github.com/NVIDIA/Megatron-LM/pulls?q=is%3Apr+author%3AChosen-David+is%3Aopen) *（上游 PR — 16 个 Open，其中 3 个已进入 Ready for Review）* — 聚焦分布式训练与 MoE 核心修复：嵌套 FSDP 单元分组与 largest-first 缓冲区碎片打包（[`#10480`](https://github.com/NVIDIA/Megatron-LM/pull/10480)）、MoE Upcycling 中 GLU 切分与 Squared-ReGLU 缩放修复（[`#10684`](https://github.com/NVIDIA/Megatron-LM/pull/10684)，`+450/-20`）、Hash MoE 路由 Quantile Balancing 缓冲区清理（[`#10481`](https://github.com/NVIDIA/Megatron-LM/pull/10481)，`+302/-4`）、分片 SGD 优化器检查点动量恢复（[`#11043`](https://github.com/NVIDIA/Megatron-LM/pull/11043)）及 Packed THD 混合解码器掩码透传（[`#10818`](https://github.com/NVIDIA/Megatron-LM/pull/10818)）。
- [**`sgl-project/sglang`**](https://github.com/sgl-project/sglang/pulls?q=is%3Apr+author%3AChosen-David+is%3Aopen) *（上游 PR — 6 个 Open 评审中）* — 覆盖推理服务运行时修复：多模态共享内存（`SHM`）在延迟 pre-flush 请求下的竞态覆盖修复（[`#62218`](https://github.com/sgl-project/sglang/pull/62218)）、Tool-Call 本地 Schema 引用类型保留（[`#61444`](https://github.com/sgl-project/sglang/pull/61444)）、OpenAI 流式分块 WebM/MP4 音频解码（[`#61895`](https://github.com/sgl-project/sglang/pull/61895)）及 Function-Call 解析器边界处理（[`#62957`](https://github.com/sgl-project/sglang/pull/62957)）。
- [**`InfiniTensor/InfiniTensor`**](https://github.com/InfiniTensor/InfiniTensor/pull/293) *（Open PR `#293`，`26 files`，`+937 LOC`）* — 全链路接入 `Gather`、`Reduce`、`Unary`/`Clip`、`Where` 算子（覆盖 C++ 计算图 IR、InfiniOp 内核绑定、FFI、ONNX 前端与单元测试）。

---

### 核心研究与工程栈

- **大模型训练（LLM Training）** — PyTorch、FSDP、专家并行（MoE / EP）、TorchTitan、Megatron-LM、NCCL 集合通信
- **大模型推理（LLM Inference）** — SGLang、vLLM、`llama.cpp`、PagedAttention、Prefill–Decode 分离、`torch.compile`、低精度量化与知识蒸馏
- **GPU 算子与算子库（GPU Kernels & Operators）** — CUDA C++、CUTLASS / CuTe、Triton、WMMA Tensor Cores、InfiniTensor / InfiniOp、Modern C++、Nsight Systems 性能剖析
- **Agent 系统与工程运行时（Agentic Systems & Harness）** — 模块化 Agent 运行时、多角色 Skill 编排、SQLite FTS5 知识索引、项目记忆账本、有界上下文压缩与独立验收门禁

---

### 技术专栏

长期更新源码级深度技术笔记：[vLLM 源码解析](https://blog.csdn.net/qq_71640350/category_12985745.html) · [llama.cpp 与 PowerInfer](https://blog.csdn.net/qq_71640350/category_13034956.html) · [大模型量化专题](https://blog.csdn.net/qq_71640350/category_13043802.html) · [CUDA 与 Triton 算子实现](https://blog.csdn.net/qq_71640350/category_12936188.html) · [论文源码精读](https://blog.csdn.net/qq_71640350/category_12993065.html)
