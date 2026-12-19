---
title: "Blog 1 - PyTorch to ONNX on Lambda"
date: 2026-12-08
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

## From 113.5 to 31.6 seconds for one satellite scene

> **Trần Quang Toản** · [Original AWS Study Group post](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2375215703243388/)

![Blog 1 ONNX Lambda Architecture](/images/3-BlogsPosted/blog1_onnx_lambda_architecture.png)

---

### 1. Why Raw PyTorch Struggles on AWS Lambda

Our Lambda worker initially took almost two minutes to process the 24 MiB EMSR214 scene, even with the models loaded. Deploying U-Net and UPerNet ResNet50 on Lambda raised three issues.
1. **Package Footprint:** `PyTorch` + GIS binaries (`rasterio`/GDAL) + two model checkpoints shatter Lambda ZIP's **250 MB** limit and bloat Docker images past 4–5 GB.
2. **Memory and initialization.** We configured the worker with 3,008 MB. Loading both models at import time can raise peak memory usage and delay initialization.
3. **Idle costs.** Images arrive in batches, so we chose to run inference on demand and avoid paying for an always-on GPU instance.

---

### 2. End-to-End Architecture Walkthrough (Steps 1 → 7)

1. **`(1) export_onnx.py + docker push`:** From the local developer workstation, convert PyTorch (`.pth`) checkpoints into two standalone ONNX models, build a PyTorch-free `Python 3.12 AL2023` container image, and push to **Amazon ECR**.
2. **`(2) Pull Container Image`:** **AWS Lambda Container (`wildfire-inference-worker`, `3,008 MB`, `300s` timeout)** pulls the compact **`583 MiB`** image from Amazon ECR.
3. **`(3) S3 Event`:** Uploading a new 12-band Sentinel-2 GeoTIFF into **Amazon S3** fires an S3 Event Notification to **Amazon SQS**.
4. **SQS and Lambda.** Lambda polls the queue one message per batch. We set `MaximumConcurrency=2` on this mapping. The worker needs to handle repeat deliveries.
5. **Image processing.** The worker downloads the GeoTIFF to `/tmp`. In `all` mode it runs Baseline V3, U-Net and UPerNet in sequence and writes the images and JSON report to S3.
6. **`(6) Save Burned Area`:** Persists burned hectares, burn clusters, and job status to **Amazon DynamoDB (`WildfireJobs`)**.
7. **`(7) Metrics & RAM Logs`:** Publishes custom metrics (`InferenceLatencyMs`, `BurnedAreaHectares`) and execution telemetry to **Amazon CloudWatch**.

---

### 3. Four Core Engineering Optimizations on `3,008 MB` Lambda CPU

#### (a) Single-File PyTorch-Free ONNX Exports
* Exported `U-Net` (`118.41 MiB`) and `UPerNet` (`142.35 MiB`) into standalone `.onnx` artifacts, removing `torch` completely from the worker's `requirements.txt`.
* With identical tiling on EMSR239, each ONNX model produced the same mask as its PyTorch counterpart, pixel for pixel.

#### (b) Python 3.12 AL2023 Base Image & Native Shared Libraries
* Upgraded from `python:3.11` (AL2 `glibc 2.26`, which breaks NumPy 2.x wheels) to `public.ecr.aws/lambda/python:3.12` (AL2023 `glibc 2.34`) with `--only-binary=:all:`.
* Explicitly installed `libgomp` (OpenMP) and **`expat`** (`libexpat.so.1`, required by `rasterio`/GDAL on minimal AL2023) plus a build-time import assertion inside `Dockerfile`.

#### (c) Lazy Session Loading & Disabling CPU Memory Arena
* Disabled ONNX Runtime's CPU memory arena (`opts.enable_cpu_mem_arena = False`), tuned `ORT_INTRA_THREADS = 2` with `INFERENCE_BATCH_SIZE = 4`, and deferred session creation inside `handler()`:

```python
opts = ort.SessionOptions()
opts.graph_optimization_level = ort.GraphOptimizationLevel.ORT_ENABLE_ALL
opts.enable_cpu_mem_arena = False
opts.intra_op_num_threads = 2
```

* Cold-start INIT dropped to **`1.77 seconds`**, and peak memory stayed safely within **`1,495 – 1,676 MB / 3,008 MB`**.

#### (d) Border-Aligned Smart Sliding Windows (`SLIDING_STRIDE=240` + `ORT_ENABLE_ALL`)
* `_smart_grid_starts` uses a 240-pixel stride and aligns the final tile with each image edge. The number of 256 × 256 tiles per model fell from 81 to 25 for EMSR214 and from 25 to 9 for EMSR239.
* A local U-Net comparison of the two tiling methods gave **99.49%** mean mask IoU across these two scenes. This measures agreement between the masks. Model accuracy requires a comparison with ground truth.

---

### 4. Live Measured Benchmarks on AWS Lambda (`3,008 MB`, `ap-southeast-1`)

| Sentinel-2 L2A Scene | Before (`stride=128`) | After (`stride=240`) | Speedup | Peak Lambda RAM | U-Net Segmentation Output |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `EMSR239_AOI01_01` (`7.2 MB`, `656×647`) | `56.1s` (Cold) / `35.0s` (Warm) | **`11.9s` / `11.3s`** | **3.11× – 4.70×** | `1,495 MB` / `3,008 MB` | `1,187.90 ha` (SNS alert dispatched) |
| `EMSR214_AOI06_04` (`24.08 MiB`, `1184×1137`) | `113.5s` | **`31.6s`** | **3.59×** | `1,627 MB` / `3,008 MB` | `7.34 ha` (UPerNet `0.00 ha` — no false alarm) |
| Large Custom Scene (`58.4 MB`, `1527×1127`) | `138.7s` | **`44.6s`** | **3.11×** | `1,676 MB` / `3,008 MB` | `13,642.37 ha` (`+0.04%` delta vs. `stride=128`) |

### 5. When to Use vs. When Not to Use This Pattern
* Lambda fits intermittent workloads when users can wait tens of seconds. On EMSR214, the worker measured 31.61 seconds and Lambda reported a `Duration` of 32.39 seconds. For cost estimates, check `Billed Duration`, configured memory and the other services involved.
* **Not Ideal:** Continuous ultra-low-latency (`< 50–100 ms`) real-time streams or GPU-mandatory giant LLMs — use **Amazon SageMaker Real-Time Endpoints** or GPU-backed **ECS/EKS** instead.

### References

[Lambda container images](https://docs.aws.amazon.com/lambda/latest/dg/python-image.html) · [Lambda with SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) · [Lambda logs](https://docs.aws.amazon.com/lambda/latest/dg/python-logging.html) · [ONNX Runtime](https://onnxruntime.ai/docs/api/python/api_summary.html)
