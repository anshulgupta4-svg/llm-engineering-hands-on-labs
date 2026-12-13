# LLM Engineering — Hands-on Labs

## Objective

Develop practical, end-to-end expertise in LLM inference,
serving, orchestration, performance optimization,
fine-tuning, and deployment through reproducible
hands-on experiments.

## Phase 1 — LLM Inference

### 1A — Basic Inference

**Status: Completed**

- PyTorch and Hugging Face Transformers
- Qwen model deployment
- Model weights and tokenization
- Prefill and decode
- Detokenization
- Basic latency and throughput measurements

### 1B — Inference Serving

**Status: In Progress**

#### 1B.1 — Offline Inference with vLLM

**Status: Completed**

- Install and configure vLLM
- Verify CUDA and GPU availability
- Deploy Qwen 2.5 1.5B on NVIDIA Tesla T4
- Configure sampling parameters
- Perform inference using llm.generate()
- Perform chat inference using llm.chat()
- Understand chat templates and response objects

Successfully performed offline inference through
vLLM's Python interface without an HTTP API server.

#### 1B.2 — Online Inference and API Serving

**Status: In Progress**

- Deploy Qwen as an OpenAI-compatible API server
- Understand HTTP API endpoints
- Send inference requests using Python and curl
- Serve multiple concurrent users
- Deploy and test Llama using vLLM
- Test remote API access using cloud infrastructure

Transition from direct Python inference to an
API-based serving architecture that enables
multiple users and applications to access a
shared model.

#### 1B.3 — KV Cache and PagedAttention

**Status: Pending**

- Understand KV cache allocation
- Understand PagedAttention
- Analyze GPU memory utilization
- Understand prefix caching
- Explore memory management during inference

#### 1B.4 — Continuous Batching

**Status: Completed**

- Understand static vs. continuous batching
- Submit multiple inference requests
- Understand request scheduling
- Observe concurrent request processing
- Using threadpool executer command for concurrent user and for loop for loop for sequential 

### 1C — Inference Orchestration

**Status: On Hold**

- Kubernetes
- KServe
- Envoy
- llm-d
- Routing, scheduling, and load balancing
- Distributed inference serving

## Phase 2 — Performance Benchmarking and Optimization

- Time to First Token (TTFT)
- Inter-Token Latency (ITL)
- End-to-end latency
- Throughput and concurrency
- GPU memory and utilization
- KV cache and batching performance
- Prefill/decode disaggregation
- Cost per million tokens
- Hugging Face vs. vLLM performance comparison

## Phase 3 — Model Fine-Tuning

- Dataset preparation
- Supervised Fine-Tuning (SFT)
- Parameter-Efficient Fine-Tuning (PEFT)
- LoRA and QLoRA
- Training loss and checkpoints
- Adapter weights and model merging

## Phase 4 — Model Deployment and Evaluation

- Deploy fine-tuned models using vLLM
- Evaluate accuracy and response quality
- Compare original and fine-tuned models
- Measure latency, throughput, and GPU memory
- Analyze performance and cost trade-offs

## Progress Tracker

| Phase | Module | Status |
|---|---|---|
| 1A | Basic inference | Completed |
| 1B | Inference serving | In Progress |
| 1B.1 | Offline inference with vLLM | Completed |
| 1B.2 | Online inference and API serving | In Progress |
| 1B.3 | KV cache and PagedAttention | Pending |
| 1B.4 | Continuous batching | Pending |
| 1C | Inference orchestration | On Hold |
| 2 | Benchmarking and optimization | Pending |
| 3 | Model fine-tuning | Pending |
| 4 | Deployment and evaluation | Pending |

## Technical Skills

Python, PyTorch, Linux, Git, Hugging Face, vLLM,
Docker, Kubernetes, API integration, debugging,
and automated testing.

## Lab Deliverables

Each lab will include:

- Source code and Jupyter notebooks
- Architecture and technical explanations
- Reproducible execution steps
- Validated experimental results
- Troubleshooting and lessons learned

## License

MIT License
