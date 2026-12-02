# NVIDIA AI Factory & Dynatrace

NVIDIA's [Enterprise AI Factory](https://www.nvidia.com/en-us/solutions/ai-factories/validated-design/) design integrates GPU infrastructure, Kubernetes orchestration, and inference serving (NIM, vLLM) into a single stack for enterprises running AI at scale. Per NVIDIA's own [AI Factory design guide](https://docs.nvidia.com/ai-enterprise/planning-resource/ai-factory-white-paper/latest/ecosystem-architecture.html), observability is what makes long-running agentic and LLM workloads understandable — traces for workflow, logs for model/user activity, and metrics for outcomes — across every layer from GPU hardware up to the AI application itself.

Dynatrace is an NVIDIA-validated observability partner for the [NVIDIA AI Enterprise](https://www.nvidia.com/en-us/data-center/products/ai-enterprise/) stack. The guides below show how to set up observability for individual NVIDIA products in that stack.

![Dynatrace observability across the NVIDIA AI Factory stack](images/DT_AI_Factory.png)

## Guides by NVIDIA product

> **Note**
> These guides are not officially supported by Dynatrace, but the integrations themselves are.

> [Dynatrace Hub](https://www.dynatrace.com/hub) and [docs.dynatrace.com](https://docs.dynatrace.com) are the authoritative sources. If they conflict with this repo, they win. Guides here are not officially supported by Dynatrace.

### Infrastructure

| Product | What you can observe | Telemetry | Guide |
|---|---|---|---|
| DCGM Exporter | GPU utilization, memory, temperature, power, XID errors | Metrics | [dcgm/](dcgm/) |
| DOCA / Argus | Network and DPU health |  | Planned |

### Models and inference

| Product | What you can observe | Telemetry | Guide |
|---|---|---|---|
| NIM | Request latency, throughput, tokens per model endpoint | Metrics | [nim/](nim/) |

### Agents

| Product | What you can observe | Telemetry | Guide |
|---|---|---|---|
| NeMo Relay | Agent observability, middleware, governance |  | Planned |
| NeMo Helix | Unified CLI: evaluation, optimization, hardening |  | Planned |
| NeMo Fabric | Interface to run agent harnesses and custom agents |  | Planned |
