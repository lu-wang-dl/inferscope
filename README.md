# InferScope

> Profiling, benchmarking, and analyzing modern model inference & serving systems.

InferScope is an open-source framework for evaluating the performance of AI model inference workloads and serving infrastructure.

It provides tooling for:
- latency benchmarking
- throughput analysis
- GPU/CPU profiling
- request tracing
- batching analysis
- token-level performance inspection
- serving diagnostics
- bottleneck analysis

InferScope is designed for engineers working on:
- LLM serving
- high-performance inference
- distributed inference systems
- model optimization
- GPU infrastructure
- GenAI platform engineering

The project aims to make inference performance measurable, explainable, and reproducible.

---

# Features

## Benchmarking
- Request latency benchmarking
- TTFT (Time To First Token)
- TPOT (Time Per Output Token)
- Throughput measurement
- Concurrent load testing
- Batch-size scaling analysis
- Streaming vs non-streaming evaluation

## Profiling
- GPU utilization profiling
- CPU/memory profiling
- CUDA kernel timing
- KV cache analysis
- Scheduler behavior analysis
- Queueing and backpressure inspection

## Analysis
- Tail latency analysis (P95/P99)
- Bottleneck detection
- Token-level timeline analysis
- Comparative benchmarking
- Regression detection
- Performance report generation

## Integrations
Planned integrations include:
- vLLM
- TensorRT-LLM
- SGLang
- Hugging Face TGI
- Ollama
- Triton Inference Server
- OpenAI-compatible APIs

---

# Architecture

```text
InferScope
├── benchmarks/     # Benchmark runners and workloads
├── profilers/      # GPU/CPU/system profilers
├── analyzers/      # Performance analysis modules
├── telemetry/      # Metrics and tracing
├── adapters/       # Serving framework integrations
├── dashboards/     # Visualization and reporting
├── datasets/       # Benchmark datasets/prompts
└── reports/        # Generated benchmark reports
