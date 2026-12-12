# LLM Engineering — Hands-on Labs

## Objective

Develop practical, end-to-end expertise in LLM inference, serving, orchestration, performance optimization, fine-tuning, and deployment through reproducible hands-on experiments.

## Phase 1 — LLM Inference

### 1A — Basic Inference
- PyTorch and Hugging Face Transformers
- Qwen model deployment
- Model weights and tokenization
- Prefill and decode
- Detokenization
- Basic latency and throughput measurements

### 1B — Inference Serving
- vLLM
- Qwen and Llama models
- OpenAI-compatible API serving
- KV cache and PagedAttention
- Continuous batching

### 1C — Inference Orchestration
- Kubernetes
- KServe
- Envoy
- llm-d
- Routing, scheduling, and load balancing
- Distributed inference serving

## Phase 2 — Performance Benchmarking and Optimization

- Time to First Token (TTFT)
- Inter-Token Latency (ITL)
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
| 1C | Inference orchestration | On hold |
| 2 | Benchmarking and optimization | Pending |
| 3 | Model fine-tuning | Pending |
| 4 | Deployment and evaluation | Pending |

## Technical Skills

Python, PyTorch, Linux, Git, Hugging Face, vLLM, Docker, Kubernetes, API integration, debugging, and automated testing.

## Lab Deliverables

Each lab will include:
- Source code and Jupyter notebooks
- Architecture and technical explanations
- Reproducible execution steps
- Validated experimental results
- Troubleshooting and lessons learned

## License

MIT License
