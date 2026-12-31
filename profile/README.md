<h1 align="center">RightNow AI</h1>

<p align="center"><b>RightNow AI optimizes any AI model on any chip, down to the GPU kernel, measures it beside the stock engine, and you serve the kit on your own GPUs.</b></p>

<p align="center">
  <a href="https://www.rightnowai.co/docs/optimizations">Optimizations</a> &nbsp;|&nbsp;
  <a href="https://status.rightnowai.co">Status</a> &nbsp;|&nbsp;
  <a href="https://x.com/rightnow_co">X</a> &nbsp;|&nbsp;
  <a href="https://huggingface.co/RightNowAI">Hugging Face</a>
</p>

---

## Optimized, then yours to serve

Name any AI model and the chip you run. We optimize its kernels, and you serve the kit.

The work is kernel work: our engine generates kernels for your model on the chip you name, and builds the serving setup around them. It is never only a change of server settings.

Name the model and the chip, and start the run in the console. [The run itself works on your own GPUs](https://www.rightnowai.co/docs/optimizations/own-gpus), and the prompts, answers and files on your machine never leave it.

Each run measures the stock engine beside ours on the same GPU and the same load. We never promise a number before it. A change that would alter your model's outputs is never made without your yes.

You see the run's price before you pay. The run includes its kit when it confirms a gain that passes the output checks. There is no second payment.

The kit: the kernels and the serving setup for your model, to download and run on your own GPUs. No licence check and no usage meter on your machines.

You keep all rights in your models, weights, data and traffic traces. RightNow uses them only for your runs, trains no model on them, and deletes them within 30 days after the run (90 from backups).

Read the [Optimizations guide](https://www.rightnowai.co/docs/optimizations).

## Guides

- [Model optimization services for LLMs, compared](https://www.rightnowai.co/blog/model-optimization-services-compared)
- [AI inference optimization companies: who does what](https://www.rightnowai.co/blog/ai-inference-optimization-companies)
- [Baseten, Fireworks and Together AI alternatives on your own GPUs](https://www.rightnowai.co/blog/inference-provider-alternatives-own-gpus)
- [Companies that help enterprises own their AI model](https://www.rightnowai.co/blog/companies-that-help-you-own-your-ai-model)
- [Speed up vLLM for your model](https://www.rightnowai.co/blog/speed-up-vllm-for-your-model)
- [LLM inference optimization: from settings to GPU kernels](https://www.rightnowai.co/blog/llm-inference-optimization)
- [LLM inference optimization tools compared, layer by layer](https://www.rightnowai.co/blog/llm-inference-optimization-tools-compared)
- [GPU profiling tools compared: where a model wastes time](https://www.rightnowai.co/blog/gpu-profiling-tools-compared)
- [Match an inference provider's speed on your own GPUs](https://www.rightnowai.co/blog/match-inference-provider-speed-on-your-gpus)
- [vLLM, SGLang or TensorRT-LLM for a model you serve](https://www.rightnowai.co/blog/vllm-vs-sglang-vs-tensorrt-llm)
- [Alternatives to TensorRT-LLM on your own GPUs](https://www.rightnowai.co/blog/tensorrt-llm-alternatives-own-gpus)
- [Self-hosted LLM setups compared: one GPU to a cluster](https://www.rightnowai.co/blog/self-hosted-llm-setups-compared)
- [Private AI platforms for your own servers, compared](https://www.rightnowai.co/blog/private-ai-platforms-on-your-own-servers)
- [When your model vendor raises prices or retires the model](https://www.rightnowai.co/blog/when-your-model-vendor-changes-the-terms)
- [Optimize a model on your own GPUs](https://www.rightnowai.co/docs/optimizations/own-gpus)
- [Make a local LLM run faster on your GPU](https://www.rightnowai.co/blog/make-a-local-llm-run-faster)
- [Run a local coding model that keeps up with your agent](https://www.rightnowai.co/blog/local-coding-model-for-a-coding-agent)

## The RightNow CLI

macOS and Linux:

```sh
curl -fsSL https://www.rightnowai.co/cli/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://www.rightnowai.co/cli/install.ps1 | iex
```

The kit steps run on Linux.

## Open-source kernel projects

Kernel work we publish in the open.

| Project | What it does |
|---|---|
| [AutoKernel](https://github.com/RightNow-AI/autokernel) | Autonomous GPU kernel optimization: give it any PyTorch model and it searches for faster kernels on its own. |
| [AutoMegaKernel](https://github.com/RightNow-AI/AutoMegaKernel) | Compiles a model into one provably correct, self-retargeting megakernel. |
| [qwen3.5-triton](https://github.com/RightNow-AI/qwen3.5-triton) | Pure Triton kernels for Qwen3.5-27B inference. |
| [local-kimi](https://github.com/RightNow-AI/local-kimi) | A serving engine for Kimi-Linear-48B with fused decode kernels. |
| [bonsai-turbo](https://github.com/RightNow-AI/bonsai-turbo) | A single-launch decode engine for ternary and 1-bit models. |
| [StreamIndex](https://github.com/RightNow-AI/StreamIndex) | Memory-bounded compressed sparse attention via streaming top-k. |
| [TIDE](https://github.com/RightNow-AI/TIDE) | Per-token early exit for LLM inference: skip the layers a token does not need. |

## Research

8 papers on arXiv, among them:

- [AutoKernel: Autonomous GPU Kernel Optimization via Iterative Agent-Driven Search](https://arxiv.org/abs/2603.21331)
- [AutoMegaKernel: A Statically-Checked Agent Harness for Self-Retargeting Megakernel Synthesis](https://arxiv.org/abs/2606.09682)
- [TIDE: Token-Informed Depth Execution for Per-Token Early Exit in LLM Inference](https://arxiv.org/abs/2603.21365)
- [StreamIndex: Memory-Bounded Compressed Sparse Attention via Streaming Top-k](https://arxiv.org/abs/2605.02568)

## Also from the lab

- [OpenFang](https://github.com/RightNow-AI/openfang): an open-source agent operating system.
- [picolm](https://github.com/RightNow-AI/picolm): run a 1-billion-parameter LLM on a small board with 256 MB of RAM.
- [RightNow GPU Database](https://github.com/RightNow-AI/RightNow-GPU-Database): specifications of 2,824 GPUs.

---

<p align="center">RightNow AI is a YC-backed GPU research lab.</p>
