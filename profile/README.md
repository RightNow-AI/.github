<p align="center">
  <a href="https://www.rightnowai.co"><img src="https://www.rightnowai.co/blogs/banners/optimize-hugging-face-model-for-production.png" alt="RightNow AI: optimize any Hugging Face model for production" width="760"></a>
</p>

<h1 align="center">RightNow AI</h1>

<p align="center"><b>Bring any Hugging Face model. We tune it down to the GPU kernel and host it at full speed.</b></p>

<p align="center">
  <a href="https://www.rightnowai.co/dedicated">Dedicated</a> &nbsp;|&nbsp;
  <a href="https://www.rightnowai.co/research">Research</a> &nbsp;|&nbsp;
  <a href="https://www.rightnowai.co/docs">Docs</a> &nbsp;|&nbsp;
  <a href="https://x.com/rightnow_co">X</a> &nbsp;|&nbsp;
  <a href="https://huggingface.co/RightNowAI">Hugging Face</a>
</p>

---

## Own your AI instead of renting it

RightNow AI (YC F26) is a GPU research lab. We take a model you choose, open or internal, optimize it down to the GPU kernel for your workload, and host it on private infrastructure held for your company. Your intelligence, fully optimized, becomes your moat.

- **Tuned to the GPU kernel** for your target speed and the load it must hold. Tuning is included in the hourly price.
- **Private infrastructure**: replicas held for your workspace, under a model id of its own.
- **Zero data retention**: we do not store your prompts or outputs.
- **Proof before you pay**: a free quote, and a test run at your own load. A model that misses its target is not deployed.

If you run an open model in production, send us your heaviest workload. We will migrate it within a day and show you speed and cost side by side. **[Book your capacity now](https://www.rightnowai.co/dedicated#request)**

## Open-source kernel engines

The tuning in every deployment comes from kernel work we publish in the open.

| Project | What it does |
|---|---|
| [AutoKernel](https://github.com/RightNow-AI/autokernel) | Autonomous GPU kernel optimization: give it any PyTorch model and it searches for faster kernels on its own. |
| [AutoMegaKernel](https://github.com/RightNow-AI/AutoMegaKernel) | Compiles a model into one provably correct, self-retargeting megakernel. |
| [qwen3.5-triton](https://github.com/RightNow-AI/qwen3.5-triton) | Pure Triton kernels for Qwen3.5-27B inference. |
| [local-kimi](https://github.com/RightNow-AI/local-kimi) | A serving engine for Kimi-Linear-48B with fused decode kernels. |
| [bonsai-turbo](https://github.com/RightNow-AI/bonsai-turbo) | A single-launch decode engine for ternary and 1-bit models. |
| [StreamIndex](https://github.com/RightNow-AI/StreamIndex) | Memory-bounded compressed sparse attention via streaming top-k. |
| [TIDE](https://github.com/RightNow-AI/TIDE) | Per-token early exit for LLM inference: skip the layers a token does not need. |
| [autotree](https://github.com/RightNow-AI/autotree) | Tree execution for LLM inference: fork, merge and prune the KV cache per token. |

## Research

8 papers on arXiv, all on our [research page](https://www.rightnowai.co/research), among them:

- [AutoKernel: Autonomous GPU Kernel Optimization via Iterative Agent-Driven Search](https://arxiv.org/abs/2603.21331)
- [AutoMegaKernel: A Statically-Checked Agent Harness for Self-Retargeting Megakernel Synthesis](https://arxiv.org/abs/2606.09682)
- [TIDE: Token-Informed Depth Execution for Per-Token Early Exit in LLM Inference](https://arxiv.org/abs/2603.21365)
- [StreamIndex: Memory-Bounded Compressed Sparse Attention via Streaming Top-k](https://arxiv.org/abs/2605.02568)

RightNow AI is an NVIDIA Inception member, and our work on AI-generated CUDA kernels was endorsed by NVIDIA's Director of Accelerated Computing.

## Also from the lab

- [OpenFang](https://github.com/RightNow-AI/openfang): an open-source agent operating system.
- [picolm](https://github.com/RightNow-AI/picolm): run a 1-billion-parameter LLM on a 10-dollar board with 256 MB of RAM.
- [RightNow GPU Database](https://github.com/RightNow-AI/RightNow-GPU-Database): specifications of 2,824 GPUs.
- [awesome-dedicated-inference](https://github.com/RightNow-AI/awesome-dedicated-inference): who hosts a Hugging Face model on GPUs held for your company, compared.

## History

RightNow began as a code editor for CUDA development ([rightnow-cli](https://github.com/RightNow-AI/rightnow-cli) and [gpuci](https://github.com/RightNow-AI/gpuci) come from that time). The kernel expertise behind it now goes into optimizing and hosting models for companies.
