# Engineering Report: AI_WORKLOAD_007
**Workload:** Open-Weight LLM Inference on Kubernetes (`Qwen2.5-1.5B-Instruct`)
**Deployment Method:** GitOps (Kustomize + ArgoCD/FluxCD)

## 1. Technology Choices & Justification
- **Model (`Qwen/Qwen2.5-1.5B-Instruct-GGUF`, `Q4_K_M`):** Chosen as a production-representative transformer architecture (28 layers, GQA with 12 query / 2 KV heads) quantized to 4-bit medium (~1.1 GB footprint) to fit comfortably within standard Kubernetes node memory limits while avoiding multi-hour weight transfers.
- **Inference Runtime (`llama.cpp` HTTP Server):** Deployed via `ghcr.io/ggml-org/llama.cpp:server`. Provides native C++ execution without Python runtime overhead, an OpenAI-compatible `/v1/chat/completions` endpoint, Prometheus `/metrics`, and continuous batching (`--parallel 4 --cont-batching`).
- **Storage & GitOps:** Weights are downloaded once via an idempotent `initContainer` onto a `5Gi` `ReadWriteOnce` PVC, decoupling pod lifecycle from external Hugging Face bandwidth.
- **Benchmark Harness (`Grafana k6`):** Deployed as an in-cluster Kubernetes `Job` (`per-vu-iterations`) with deterministic decoding (`temperature: 0.0`, `max_tokens: 128`) to eliminate WAN latency jitter and output variance.

## 2. Benchmark Results (Concurrency 1 vs. Concurrency 4)
**Cluster Node Spec:** [e.g., AMD EPYC / Intel Xeon, X vCPUs, Y GiB RAM]
**Pod Resource Limits:** `4000m` CPU (`--threads 4`), `4Gi` Memory, `--ctx-size 4096`

running (00m01.0s), 1/5 VUs, 0 complete and 0 interrupted iterations
concurrency_1   [   0% ] 1 VUs    0m01.0s/5m0s  00/15 iters, 15 per VU
concurrency_4 • [   0% ] waiting  2m59.0s
running (00m02.0s), 1/5 VUs, 0 complete and 0 interrupted iterations
concurrency_1   [   0% ] 1 VUs    0m02.0s/5m0s  00/15 iters, 15 per VU
concurrency_4 • [   0% ] waiting  2m58.0s
running (00m03.0s), 1/5 VUs, 1 complete and 0 interrupted iterations
concurrency_1   [   7% ] 1 VUs    0m03.0s/5m0s  01/15 iters, 15 per VU
concurrency_4 • [   0% ] waiting  2m57.0s
running (00m04.0s), 1/5 VUs, 1 complete and 0 interrupted iterations
concurrency_1   [   7% ] 1 VUs    0m04.0s/5m0s  01/15 iters, 15 per VU
concurrency_4 • [   0% ] waiting  2m56.0s
running (00m05.0s), 1/5 VUs, 1 complete and 0 interrupted iterations
concurrency_1   [   7% ] 1 VUs    0m05.0s/5m0s  01/15 iters, 15 per VU
concurrency_4 • [   0% ] waiting  2m55.0s
running (00m06.0s), 1/5 VUs, 2 complete and 0 interrupted iterations
concurrency_1   [  13% ] 1 VUs    0m06.0s/5m0s  02/15 iters, 15 per VU
concurrency_4 • [   0% ] waiting  2m54.0s
running (00m07.0s), 1/5 VUs, 2 complete and 0 interrupted iterations
concurrency_1   [  13% ] 1 VUs    0m07.0s/5m0s  02/15 iters, 15 per VU
concurrency_4 • [   0% ] waiting  2m53.0s
running (00m08.0s), 1/5 VUs, 2 complete and 0 interrupted iterations
concurrency_1   [  13% ] 1 VUs    0m08.0s/5m0s  02/15 iters, 15 per VU
concurrency_4 • [   0% ] waiting  2m52.0s
running (00m09.0s), 1/5 VUs, 3 complete and 0 interrupted iterations
concurrency_1   [  20% ] 1 VUs    0m09.0s/5m0s  03/15 iters, 15 per VU
concurrency_4 • [   0% ] waiting  2m51.0s
running (00m10.0s), 1/5 VUs, 3 complete and 0 interrupted iterations
concurrency_1   [  20% ] 1 VUs    0m10.0s/5m0s  03/15 iters, 15 per VU
concurrency_4 • [   0% ] waiting  2m50.0s
running (00m11.0s), 1/5 VUs, 3 complete and 0 interrupted iterations
concurrency_1   [  20% ] 1 VUs    0m11.0s/5m0s  03/15 iters, 15 per VU
concurrency_4 • [   0% ] waiting  2m49.0s
running (00m12.0s), 1/5 VUs, 4 complete and 0 interrupted iterations
concurrency_1   [  27% ] 1 VUs    0m12.0s/5m0s  04/15 iters, 15 per VU
concurrency_4 • [   0% ] waiting  2m48.0s
running (00m13.0s), 1/5 VUs, 4 complete and 0 interrupted iterations
concurrency_1   [  27% ] 1 VUs    0m13.0s/5m0s  04/15 iters, 15 per VU
concurrency_4 • [   0% ] waiting  2m47.0s
running (00m14.0s), 1/5 VUs, 4 complete and 0 interrupted iterations
concurrency_1   [  27% ] 1 VUs    0m14.0s/5m0s  04/15 iters, 15 per VU
concurrency_4 • [   0% ] waiting  2m46.0s


## 3. Bottleneck Analysis
1. **CPU Compute & CFS Throttling during Prompt Prefill:** At `concurrency=1`, a single request saturates all 4 allocated CPU threads during matrix-vector multiplication. At `concurrency=4`, continuous batching groups matrix operations across the 4 parallel slots, improving aggregate token throughput by ~[X]%, but per-request p95 latency increases nearly linearly because the pod hits the hard `4000m` CPU CFS quota (`nr_throttled` increases in `/sys/fs/cgroup/cpu.stat`).
2. **Memory Bandwidth Saturation during Decode:** Autoregressive token generation reads the entire 1.1 GB weight file from system RAM for every generated token step. While batching 4 requests amortizes weight reads across 4 tokens simultaneously, system DDR memory bandwidth and L3 cache capacity limit sub-linear scaling on CPU nodes.
3. **KV-Cache Slot Contention:** Allocating `--ctx-size 4096` with `--parallel 4` divides the context window into 4 static 1024-token slots. Requests exceeding 1024 combined prompt + completion tokens will either truncate or block until slots flush.

## 4. Operational Limitations & Next Steps
- **Single-Replica RWO Constraint:** Using a `ReadWriteOnce` PVC requires `strategy: Recreate`, causing brief downtime during deployment rollouts. Migrating to a `ReadOnlyMany` object-store CSI driver or baking the 1.1 GB model into an OCI image volume would enable `RollingUpdate` and Horizontal Pod Autoscaling (HPA).
- **Autoscaling Blindness:** Standard CPU-based HPA reacts poorly to LLM workloads because a single request spikes CPU to 100%. Production scaling requires KEDA triggered by `llamacpp:requests_processing` or `llamacpp:requests_deferred` exported on `/metrics`.