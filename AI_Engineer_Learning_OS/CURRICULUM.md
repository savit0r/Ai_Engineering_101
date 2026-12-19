 12-week AI Engineer roadmap
 LLM inference, model serving & evaluation
 90 days • 5–6 hours daily • 6 days per week • 360–432 hours

 30% theory / 70% practical. Make AI models run faster, cheaper, reliably and measurably better.
 Outcome: three deployable projects, measurable benchmarks and open-source contributions.

 Month 1 — Understand and implement LLM inference
 - [ ] Week 1 — Python and PyTorch

 - [ ] Week 2 — Neural networks and tokenization

 - [ ] Week 3 — Transformer architecture

 - [ ] Week 4 — Implement an inference engine

 Project: MiniServe — LLM inference engine

 Month 2 — Production inference engineering
 - [ ] Week 5 — GPU architecture and profiling

 - [ ] Week 6 — Quantization and optimization

 - [ ] Week 7 — Batching and memory management

 - [ ] Week 8 — Production model serving

 Project: InferBench — inference benchmarking platform

 Month 3 — Evaluation engineering
 - [ ] Week 9 — Evaluation fundamentals

 - [ ] Week 10 — LLM-as-a-judge and custom evaluations

 - [ ] Week 11 — Evaluation infrastructure

 - [ ] Week 12 — Production integration

 Project: EvalGate — continuous LLM evaluation platform

 Rule: no week counts as completed unless you have working code, tests and measurable results to
 show for it.




AI ENGINEERING / 90-DAY ROADMAP                                                                    1

---
 MONTH 1 / WEEK 1


 Python and PyTorch
 01 / Theory
 - [ ] Python generators, iterators and decorators

 - [ ] Type hints and dataclasses

 - [ ] Async/await and concurrency

 - [ ] NumPy broadcasting and vectorization

 - [ ] PyTorch tensors, shapes and dtypes

 - [ ] Matrix multiplication

 - [ ] CPU vs GPU vs MPS devices

 - [ ] Autograd and inference mode

 02 / Practical
 - [ ] Implement matrix multiplication using Python, NumPy and PyTorch

 - [ ] Benchmark vectorized vs non-vectorized operations

 - [ ] Implement softmax and cross-entropy from scratch

 - [ ] Compare CPU and available accelerator execution

 - [ ] Write unit tests using pytest

 Deliverable
 - [ ] 01-tensor-playground: implementations, tests and benchmark results.

 Resources — clickable links
 PyTorch tutorials

 NumPy fundamentals




AI ENGINEERING / 90-DAY ROADMAP                                          2

---
 MONTH 1 / WEEK 2


 Neural networks and tokenization
 01 / Theory
 - [ ] Linear layers and embeddings

 - [ ] Activation functions: ReLU, GELU, SiLU

 - [ ] Softmax and cross-entropy

 - [ ] Forward pass and backpropagation

 - [ ] Tokenization: BPE and SentencePiece

 - [ ] Vocabulary and special tokens

 - [ ] Logits and probability distributions

 02 / Practical
 - [ ] Implement a small neural network using PyTorch

 - [ ] Implement a basic BPE tokenizer from scratch

 - [ ] Train a character-level language model

 - [ ] Load a pretrained tokenizer using Hugging Face

 - [ ] Inspect token IDs, embeddings, logits and predicted probabilities

 Deliverable
 - [ ] A working small language model capable of generating text.

 Resources — clickable links
 Karpathy: Neural Networks Zero to Hero

 Hugging Face LLM course




AI ENGINEERING / 90-DAY ROADMAP                                        3

---
 MONTH 1 / WEEK 3


 Transformer architecture
 01 / Theory
 - [ ] Scaled dot-product attention

 - [ ] Causal attention masking

 - [ ] Multi-head attention

 - [ ] Multi-query and grouped-query attention

 - [ ] RoPE positional embeddings

 - [ ] LayerNorm and RMSNorm

 - [ ] Transformer decoder architecture

 02 / Practical
 - [ ] Implement scaled dot-product attention

 - [ ] Implement causal masking and multi-head attention

 - [ ] Build a small decoder-only transformer

 - [ ] Train it on a small text dataset

 - [ ] Read and trace the forward pass of a Hugging Face Llama-style model

 Deliverable
 - [ ] A GPT-style transformer implemented from scratch in PyTorch.

 Resources — clickable links
 Attention Is All You Need

 nanoGPT

 Architecture: input text → token IDs + embeddings → RMSNorm → causal self-attention →
 feed-forward network → final normalization + LM head → logits → sampling → next token. Decoder
 blocks repeat; residual connections omitted in this simplified view.




AI ENGINEERING / 90-DAY ROADMAP                                                                   4

---
 MONTH 1 / WEEK 4


 Implement an inference engine
 01 / Theory
 - [ ] Prefill and decode phases

 - [ ] Autoregressive generation

 - [ ] Greedy decoding

 - [ ] Temperature, top-k and top-p sampling

 - [ ] KV caching

 - [ ] Context length and memory consumption

 - [ ] Streaming token generation

 02 / Practical
 - [ ] Implement an autoregressive generation loop

 - [ ] Implement greedy, temperature, top-k and top-p sampling

 - [ ] Implement KV caching in your transformer

 - [ ] Compare cached vs uncached inference

 - [ ] Load pretrained weights for one supported small model

 - [ ] Expose inference through FastAPI with streaming responses

 Deliverable
 - [ ] MiniServe deployed; see project specification.




AI ENGINEERING / 90-DAY ROADMAP                                5

---
 MiniServe
 Project 1 / Required features
 - [ ] Custom transformer forward pass

 - [ ] Pretrained model weight loading

 - [ ] KV caching and configurable sampling

 - [ ] Streaming REST API

 - [ ] Latency and token throughput benchmarks

 - [ ] Docker image, tests and documentation

 Architecture
 Client / REST API → tokenizer → transformer engine → KV cache + sampling engine → streaming
 response

 Stack
 Python, PyTorch, FastAPI, Hugging Face, Docker, pytest

 Completion criteria
 Someone can clone your repository, start the server, send a prompt and receive streamed output
 from a real model. Benchmarks demonstrate the effect of KV caching.




AI ENGINEERING / 90-DAY ROADMAP                                                                   6

---
 MONTH 2 / WEEK 5


 GPU architecture and profiling
 01 / Theory
 - [ ] GPU architecture fundamentals

 - [ ] Compute-bound vs memory-bound operations

 - [ ] Memory bandwidth and arithmetic intensity

 - [ ] FP32, FP16 and BF16

 - [ ] CUDA execution fundamentals

 - [ ] PyTorch profiler

 - [ ] Latency and throughput measurement

 02 / Practical
 - [ ] Run inference on a rented or available NVIDIA GPU

 - [ ] Profile transformer execution using PyTorch Profiler

 - [ ] Compare FP32, FP16 and BF16 where supported

 - [ ] Measure GPU memory utilization

 - [ ] Identify the most expensive operations

 - [ ] Implement one simple Triton GPU kernel, such as vector addition or softmax

 Deliverable
 - [ ] GPU profiling report with measured bottlenecks.

 Resources — clickable links
 CUDA programming guide

 Triton tutorials




AI ENGINEERING / 90-DAY ROADMAP                                                 7

---
 MONTH 2 / WEEK 6


 Quantization and optimization
 01 / Theory
 - [ ] INT8 and INT4 quantization

 - [ ] Weight-only vs activation quantization

 - [ ] GPTQ, AWQ and GGUF concepts

 - [ ] Quantization error

 - [ ] FlashAttention concepts

 - [ ] Model memory estimation

 02 / Practical
 - [ ] Implement basic symmetric INT8 quantization and dequantization

 - [ ] Run a model using FP16 and supported INT8/INT4 formats

 - [ ] Run a GGUF model using llama.cpp

 - [ ] Compare memory usage, latency and output quality

 - [ ] Compare standard attention with an optimized attention implementation

 Deliverable
 - [ ] Reproducible quantization benchmark.

 Resources — clickable links
 llama.cpp

 FlashAttention paper

 Weight memory = parameters × bits / 8. For 7B: FP32 28 GB; FP16 14 GB; INT8 7 GB; INT4 3.5 GB.
 Actual requirements include KV cache, activations, metadata and runtime overhead.




AI ENGINEERING / 90-DAY ROADMAP                                                                   8

---
 MONTH 2 / WEEK 7


 Batching and memory management
 01 / Theory
 - [ ] Static and dynamic batching

 - [ ] Continuous batching

 - [ ] PagedAttention

 - [ ] KV cache memory allocation

 - [ ] Request scheduling

 - [ ] Concurrency and backpressure

 - [ ] Prefix caching

 02 / Practical
 - [ ] Implement a simple static batching scheduler

 - [ ] Build a continuous batching simulator

 - [ ] Simulate block-based KV cache allocation

 - [ ] Compare request waiting time and throughput

 - [ ] Run vLLM with concurrent requests

 - [ ] Read the scheduler and KV cache manager source code

 Deliverable
 - [ ] Request scheduling simulator with benchmark results.

 Resources — clickable links
 PagedAttention paper

 vLLM source code

 Static batching waits for a batch to finish; continuous batching admits new requests as completed
 requests leave, improving utilization under suitable workloads.




AI ENGINEERING / 90-DAY ROADMAP                                                                      9

---
 MONTH 2 / WEEK 8


 Production model serving
 01 / Theory
 - [ ] vLLM architecture

 - [ ] SGLang architecture

 - [ ] OpenAI-compatible APIs

 - [ ] SSE streaming

 - [ ] Request queues and timeouts

 - [ ] Health checks and observability

 - [ ] Docker and GPU deployment

 02 / Practical
 - [ ] Deploy a small model using vLLM

 - [ ] Deploy the same model using Hugging Face Transformers as a baseline

 - [ ] Build an asynchronous load generator

 - [ ] Test concurrency levels of 1, 4, 8, 16 and 32

 - [ ] Export inference metrics using Prometheus

 - [ ] Build a Grafana dashboard

 - [ ] Document performance under different workloads

 Deliverable
 - [ ] InferBench deployed; see project specification.

 Resources — clickable links
 vLLM documentation

 SGLang




AI ENGINEERING / 90-DAY ROADMAP                                          10

---
 InferBench
 Project 2 / Required features
 - [ ] Multiple inference backend adapters

 - [ ] Configurable prompt and output lengths

 - [ ] Concurrent request load testing

 - [ ] GPU memory monitoring

 - [ ] JSON/CSV benchmark exports

 - [ ] Performance dashboards

 - [ ] Reproducible benchmark configurations

 Architecture
 Benchmark CLI / API → async load generator → Transformers / vLLM / llama.cpp → metrics collector
 → Grafana / reports

 Stack
 vLLM, llama.cpp, Python, asyncio, httpx, Prometheus, Grafana, Docker

 Completion criteria
 Given two inference configurations, produce a reproducible comparison showing which performs
 better for a particular workload and why.

 Metrics to measure
 TTFT: time to first token; TPOT: time per output token after the first; ITL: inter-token latency;
 throughput: generated tokens per second; P50/P95/P99: latency distribution; GPU utilization:
 accelerator activity; peak VRAM: maximum GPU memory; goodput: requests within service targets;
 cost per 1M tokens: inference economics.




AI ENGINEERING / 90-DAY ROADMAP                                                                  11

---
 MONTH 3 / WEEK 9


 Evaluation fundamentals
 01 / Theory
 - [ ] Intrinsic vs extrinsic evaluation

 - [ ] Perplexity

 - [ ] Exact match and F1 score

 - [ ] Pass@k

 - [ ] Accuracy and task-specific metrics

 - [ ] Dataset contamination

 - [ ] Reproducible evaluation

 02 / Practical
 - [ ] Implement exact match, F1 and perplexity

 - [ ] Implement pass@k estimation for coding tasks

 - [ ] Run evaluations using lm-evaluation-harness

 - [ ] Evaluate two small models on identical tasks

 - [ ] Study GSM8K, MMLU and HumanEval dataset formats

 - [ ] Analyze failed examples rather than just aggregate scores

 Deliverable
 - [ ] Reproducible model evaluation report.

 Resources — clickable links
 LM Evaluation Harness

 Hugging Face Evaluate




AI ENGINEERING / 90-DAY ROADMAP                                12

---
 MONTH 3 / WEEK 10


 LLM-as-a-judge and custom evaluations
 01 / Theory
 - [ ] LLM-as-a-judge

 - [ ] Pairwise vs pointwise evaluation

 - [ ] Rubric-based scoring

 - [ ] Position and verbosity bias

 - [ ] Human evaluation and agreement

 - [ ] Structured output validation

 - [ ] Hallucination and groundedness

 02 / Practical
 - [ ] Build a custom evaluation dataset of at least 100 examples

 - [ ] Implement deterministic rule-based evaluators

 - [ ] Implement rubric-based LLM judges

 - [ ] Implement pairwise response comparisons

 - [ ] Test judges for position and verbosity bias

 - [ ] Manually label a subset and measure judge agreement

 - [ ] Generate structured evaluation results using Pydantic

 Deliverable
 - [ ] Custom evaluation framework with documented judge reliability.

 Resources — clickable links
 LLM-as-a-Judge paper

 Inspect AI




AI ENGINEERING / 90-DAY ROADMAP                                     13

---
 MONTH 3 / WEEK 11


 Evaluation infrastructure
 01 / Theory
 - [ ] Evaluation dataset versioning

 - [ ] Experiment tracking

 - [ ] Regression testing

 - [ ] Statistical significance and bootstrap intervals

 - [ ] Quality-cost-latency trade-offs

 - [ ] CI/CD evaluation gates

 02 / Practical
 - [ ] Create a versioned evaluation dataset format

 - [ ] Build an asynchronous evaluation runner

 - [ ] Implement retries, caching and concurrency limits

 - [ ] Store evaluation runs and individual results in PostgreSQL

 - [ ] Compare model and prompt versions

 - [ ] Calculate confidence intervals

 - [ ] Create GitHub Actions workflows that fail when evaluation scores regress beyond a defined
 threshold

 Deliverable
 - [ ] Automated evaluation pipeline integrated with CI/CD.




AI ENGINEERING / 90-DAY ROADMAP                                                                14

---
 MONTH 3 / WEEK 12


 Production integration
 01 / Theory
 - [ ] Production monitoring

 - [ ] Model and prompt versioning

 - [ ] Quality drift

 - [ ] Canary evaluation

 - [ ] Failure analysis

 - [ ] Inference and evaluation system integration

 02 / Practical
 - [ ] Integrate InferBench with your evaluation framework

 - [ ] Evaluate multiple model and quantization configurations

 - [ ] Build a model comparison dashboard

 - [ ] Implement quality, latency and cost thresholds

 - [ ] Add evaluation regression alerts

 - [ ] Deploy the complete application

 - [ ] Publish an engineering report explaining architecture, trade-offs, limitations and measured
 results

 Deliverable
 - [ ] EvalGate deployed; see project specification.




AI ENGINEERING / 90-DAY ROADMAP                                                                  15

---
 EvalGate
 Project 3 / Required features
 - [ ] Versioned datasets and evaluation runs

 - [ ] Multiple model provider support

 - [ ] Deterministic and LLM-based evaluators

 - [ ] Quality, cost and latency comparison

 - [ ] Evaluation regression detection

 - [ ] CI/CD release gates

 - [ ] Detailed failure analysis

 - [ ] Dashboard and API

 Architecture
 Model / prompt version + evaluation dataset → async evaluation runner → rule-based metrics +
 LLM judge → quality and inference metrics → regression gate → pass: release / fail: block release

 Stack
 Python, FastAPI, Pydantic, PostgreSQL, Streamlit, pytest, GitHub Actions, Docker

 Completion criteria
 A developer can automatically decide whether a new model or prompt configuration satisfies
 predefined production requirements.

 Illustrative dashboard (not measured results)
 Accuracy 87%; P95 TTFT 320 ms; cost per 1M tokens $0.18. Model A FP16: 87%; INT8: 85%; INT4:
 79%; Model B FP16: 91%. Example quality threshold: 85%.




AI ENGINEERING / 90-DAY ROADMAP                                                                      16

---
 Open-source contribution track
 Start reading code in Week 1. Primary repositories: vLLM and LM Evaluation Harness. Focus on two
 rather than superficially contributing to seven.

 Week 1: nanoGPT — transformer implementation

 Week 4: llama.cpp — inference and quantization

 Week 5: vLLM — inference, scheduling, serving

 Week 7: SGLang — inference runtime

 Week 9: LM Evaluation Harness — model evaluation

 Week 9: Inspect AI — evaluation infrastructure

 Week 10: OpenAI Evals — evaluation frameworks

 Contribution targets
 - [ ] Weeks 1–3: understand codebases, run tests, reproduce issues

 - [ ] Weeks 4–6: documentation fixes, tests, bug reproductions

 - [ ] Weeks 7–9: benchmark improvements, bug fixes

 - [ ] Weeks 10–12: meaningful implementation contributions

 Aim for 5–8 substantive PR submissions. Merges depend on maintainers and are not guaranteed.




AI ENGINEERING / 90-DAY ROADMAP                                                                 17

---
 Research papers
 - [ ] Week 3: Attention Is All You Need

 - [ ] Week 3: RoFormer — Rotary Position Embedding

 - [ ] Week 6: FlashAttention

 - [ ] Week 6: GPTQ

 - [ ] Week 6: AWQ

 - [ ] Week 7: PagedAttention

 - [ ] Week 7: Orca — Iteration-level scheduling

 - [ ] Week 8: SGLang

 - [ ] Week 9: Holistic Evaluation of Language Models

 - [ ] Week 10: Judging LLM-as-a-Judge

 For each paper: record the problem, proposed solution, mechanism, experimental results and
 limitations. Implement a simplified version wherever practical.

 Daily schedule — 6 hours
 - [ ] 1.5 hours: theory and research papers

 - [ ] 3 hours: implementation and project building

 - [ ] 1 hour: open-source code reading/contribution

 - [ ] 30 minutes: testing, documentation and job outreach

 Monday–Friday: learn and implement. Saturday: benchmark, test, refactor, document and publish
 weekly progress. Sunday: rest or finish incomplete deliverables; do not start new topics.




AI ENGINEERING / 90-DAY ROADMAP                                                                  18

---
 Scope and deployment
 What NOT to study during these 90 days
 - [ ] LangChain and agent frameworks

 - [ ] Generic chatbot projects

 - [ ] Advanced RAG architectures

 - [ ] Diffusion models and image generation

 - [ ] Reinforcement learning and RLHF implementation

 - [ ] Training large foundation models

 - [ ] Kubernetes and complex distributed infrastructure

 - [ ] Advanced CUDA kernel engineering

 - [ ] Every newly released AI framework

 - [ ] Frontend development beyond a minimal dashboard

 Hardware and deployment strategy
 Python and PyTorch: local Mac. Small transformer training: CPU or MPS if supported. Local
 quantized inference: llama.cpp or MLX on supported Macs. CUDA and Triton: Colab, Kaggle or
 rented NVIDIA GPU. vLLM performance testing: compatible cloud GPU. Evaluation backend: local
 machine or inexpensive CPU server. Dashboard: Streamlit. Reproducibility: Docker and GitHub
 Actions.

 Free GPU availability is not guaranteed. Limited paid GPU sessions may be needed in Month 2.
 Avoid requiring a permanently running GPU server.

 Expected outcome after 90 days
 - [ ] 3 deployable AI engineering projects

 - [ ] 5–8 target open-source PR submissions

 - [ ] 10 relevant research papers studied

 - [ ] 100+ custom evaluation examples

 - [ ] 12 weekly engineering reports

 - [ ] 2 primary open-source codebases

 Target roles: AI Engineer Intern, LLM Inference Engineer Intern, AI Infrastructure Intern, LLM
 Evaluation Engineer, ML Systems Intern and Junior Applied AI Engineer. This targets junior-level
 practical competence, not mastery or guaranteed employment.




AI ENGINEERING / 90-DAY ROADMAP                                                                     19

---

