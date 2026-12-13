Develop practical, end-to-end experience in LLM inference, serving, performance optimization, fine-tuning, training, and deployment across different accelerator platforms.

## Learning Roadmap

| Phase | Hands-on Exercise | Concepts to Learn | Environment | Status |
|---|---|---|---|---|
| 1 - Basic Inference | Deploy Qwen using PyTorch and Hugging Face | Tokenization, model weights, prefill, decode, detokenization | Colab | Completed |
| 2 - Offline Inference | Deploy Qwen using vLLM Python APIs | Sampling, `generate()`, `chat()`, chat templates | Colab | Completed |
| 3 - Online Inference | Deploy Qwen using vLLM API server and send inference requests using OpenAI SDK | HTTP endpoints, OpenAI SDK, client-server architecture | Colab | Completed |
| 4 - KV Cache and Prefix Caching | Send shared-prefix requests and measure cache reuse | KV cache, prefix caching, cache hit rate | Colab | Completed |
| 4 - PagedAttention | Analyze KV cache memory allocation and efficiency | Block allocation, memory fragmentation, GPU memory management | Colab | On Hold |
| 5 - Continuous Batching | Compare 20 sequential requests using a `for` loop with the same 20 requests sent concurrently using `ThreadPoolExecutor` | Client-side concurrency, vLLM request scheduling, continuous batching | Colab | **Completed** |
| 6 - Performance Benchmarking | Deploy Qwen on RunPod, provide secure remote API access to friends, collect real-user traffic and run controlled synthetic benchmarks | Remote API access, authentication, TTFT, ITL, throughput, goodput, GPU utilization, cost per million tokens | RunPod | Pending |
| 7 - Inference Optimization | Apply and benchmark optimization techniques | Quantization, speculative decoding, parallelism, prefill/decode disaggregation | Rented GPUs | Pending |
| 8 - Inference Orchestration | Deploy workloads using Kubernetes, KServe, Envoy and llm-d | Routing, scheduling, load balancing, distributed serving | Kubernetes | On Hold |
| 9 - Model Fine-Tuning | Fine-tune a pretrained model using a custom dataset | SFT, PEFT, LoRA, QLoRA, adapter weights, model merging | Colab / RunPod | Pending |
| 10 - Model Training | Train a small model using PyTorch | Forward pass, backpropagation, gradients, loss, optimizers, checkpoints | Colab / RunPod | Pending |
| 11 - Deployment and Evaluation | Deploy and compare original and fine-tuned models | Accuracy, latency, throughput, memory, cost | RunPod | Pending |

**Phase 5 result.** All 20 requests finished in **31.11 seconds** sequentially and **1.36 seconds** concurrently, a **22.9× speedup** in total completion time for this run. `ThreadPoolExecutor` sent overlapping requests, and vLLM’s scheduler handled continuous batching on the server.

## Lab Deliverables

- Independent Jupyter notebook for each phase
- Environment setup instructions
- Reproducible hands-on experiments
- Experimental results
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
