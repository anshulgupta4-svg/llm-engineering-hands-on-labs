# LLM Inference, Optimization, Training and Deployment

## Objective

Develop practical, end-to-end experience in LLM inference, serving, performance optimization, fine-tuning, training, and deployment across different accelerator platforms.

## Learning Roadmap

| Phase | Hands-on Exercise | Concepts to Learn | Environment | Status |
|---|---|---|---|---|
| 1 - Basic Inference | Deploy Qwen using PyTorch and Hugging Face | Tokenization, model weights, prefill, decode, detokenization | Colab | Completed |
| 2 - Offline Inference | Deploy Qwen using vLLM Python APIs | Sampling, `generate()`, `chat()`, chat templates | Colab | Completed |
| 3 - Online Inference | Deploy Qwen using vLLM API server and send inference requests using OpenAI SDK | HTTP endpoints, OpenAI SDK, client-server architecture | Colab | Completed |
| 4 - KV Cache and Prefix Caching | Send shared-prefix requests and measure cache reuse | KV cache, prefix caching, cache hit rate | Colab | Completed |
| 4 - PagedAttention | Analyze KV cache memory allocation and efficiency | Block allocation, memory fragmentation, GPU memory management | Colab | On Hold |
| 5 - Continuous Batching | Compare 20 sequential requests with 20 concurrent requests using ThreadPoolExecutor | Client-side concurrency, vLLM request scheduling, continuous batching | Colab | Completed |
| 6A - Single-Request Performance Benchmarking | Benchmark a streamed inference request and monitor GPU utilization and memory usage | TTFT, TPOT, latency, throughput, SLO attainment, GPU utilization | Colab / NVIDIA T4 | Completed |
| 6B - Controlled Performance Benchmarking | Compare 20 sequential requests against 20 concurrent requests using identical model and generation settings | Per-user throughput, aggregate throughput, latency-throughput trade-off | Colab / NVIDIA T4 | Completed |
| 6C - Remote Deployment and Real-User Cost Analysis | Deploy vLLM on a GPU cloud, validate remote API access, collect real-user traffic, and estimate cost per million output tokens | Remote serving, API authentication, real-user workloads, capacity sizing, inference economics | Nebius / RunPod | On Hold |
| 7 - Inference Optimization | Apply and benchmark inference optimization techniques | Quantization, speculative decoding, parallelism, prefill/decode disaggregation | Colab / Rented GPUs | Next |
| 8 - Inference Orchestration | Deploy workloads using Kubernetes, KServe, Envoy and llm-d | Routing, scheduling, load balancing, distributed serving | Kubernetes | On Hold |
| 9 - Model Fine-Tuning | Fine-tune a pretrained model using a custom dataset | SFT, PEFT, LoRA, QLoRA, adapter weights, model merging | Colab / RunPod | Pending |
| 10 - Model Training | Train a small model using PyTorch | Forward pass, backpropagation, gradients, loss, optimizers, checkpoints | Colab / RunPod | Pending |
| 11 - Deployment and Evaluation | Deploy and compare original and fine-tuned models | Accuracy, latency, throughput, memory, cost | RunPod | Pending |

## Experimental Results

### Phase 5 - Continuous Batching

All 20 requests finished in 31.11 seconds sequentially and 1.36 seconds concurrently, demonstrating a 22.9x speedup in total completion time for this run.

ThreadPoolExecutor sent overlapping requests, and vLLM's scheduler handled continuous batching on the server.

### Phase 6A - Single-Request Performance Benchmarking

Implemented streaming-based inference benchmarking to measure:

- Time to First Token (TTFT)
- Time per Output Token (TPOT)
- End-to-end request latency
- Output token throughput
- GPU utilization
- GPU memory usage
- SLO attainment

Implemented continuous GPU monitoring using nvidia-smi and Python subprocess.

### Phase 6B - Sequential vs. Concurrent Performance Benchmarking

Model: Qwen2.5-1.5B-Instruct

Inference Engine: vLLM

| Performance Metric | Sequential | Concurrent |
|---|---:|---:|
| Concurrency | 1 | 20 |
| Total requests | 20 | 20 |
| Output tokens per request | 46 | 46 |
| Total output tokens | 920 | 920 |
| Total execution time | 20.744 s | 1.24 s |
| Average TTFT | ~52 ms | ~183 ms |
| Average request latency | ~1.00 s | ~1.18 s |
| Average TPOT | ~20.66 ms | ~21.75 ms |
| Average per-user throughput | ~46 tokens/s | ~39 tokens/s |
| Aggregate system throughput | 44.35 tokens/s | 741.94 tokens/s |

#### Key Findings

- Achieved approximately 16.7x higher aggregate system throughput.
- Reduced total execution time by approximately 94%.
- Individual request latency increased by approximately 18%.
- Per-user throughput decreased by approximately 15%.
- Both experiments generated an identical number of output tokens.

#### Conclusion

Concurrent inference with continuous batching significantly improves aggregate system throughput at the expense of individual request latency and per-user throughput.

This demonstrates the fundamental latency-throughput trade-off in LLM inference serving.

GPU utilization was measured in Phase 6A but was not separately recorded for both concurrency levels in Phase 6B. Further experiments with consistent cache conditions and repeated runs would help validate reproducibility.

## Lab Deliverables

- Independent Jupyter notebook for each phase
- Environment setup instructions
- Reproducible hands-on experiments
- Experimental results
- Performance benchmarking and analysis
- Architectural understanding
- Troubleshooting and lessons learned

## Hardware Platforms

- Google Colab
- NVIDIA GPUs
- Rented GPU infrastructure
- Multi-GPU environments
- AWS Trainium (future experiments)

## License

MIT License
