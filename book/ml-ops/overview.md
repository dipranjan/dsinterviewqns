---
description: "Master MLOps concepts for data science interviews: CI/CD for ML, model registries, drift monitoring, shadow deployments, and feature pipelines."
---

# Overview

<figure><img src="../.gitbook/assets/image (2).png" alt="Source"><figcaption><p>(<a href="https://neptune.ai/wp-content/uploads/2022/10/MLOps-tools-landscape-horizontal-upd.png">Source</a>)</p></figcaption></figure>

## Questions

<details>

<summary>[GOOGLE] Covariate Shift, Label Shift, and Concept Drift</summary>

Distinguish mathematically between **covariate shift**, **label shift**, and **concept drift** using $$P(X, Y)$$. How do you detect and mitigate each in production?

**Answer**

Given inputs $$X$$ and targets $$Y$$, the joint distribution factorizes as $$P(X, Y) = P(Y \mid X) P(X) = P(X \mid Y) P(Y)$$:

| Shift Type | What Changes | What Stays Fixed | Example | Detection & Mitigation |
| :--- | :--- | :--- | :--- | :--- |
| **Covariate Shift** | $$P(X)$$ changes | $$P(Y \mid X)$$ fixed | Expanding a loan model from young borrowers to older demographics | Monitor feature distributions via **PSI (Population Stability Index)**, **KS test**, or adversarial classifier (`train vs. prod`); retrain with **importance weighting** $$P_{\text{test}}(x)/P_{\text{train}}(x)$$ or collect target-domain data. |
| **Label Shift (Prior Shift)** | $$P(Y)$$ changes | $$P(X \mid Y)$$ fixed | Flu season spikes disease prevalence from 1% to 15% while symptom profiles stay unchanged | Monitor predicted positive rates & delayed ground truth; apply **prior probability adjustment** (Bayes' odds correction) or recalibrate outputs. |
| **Concept Drift** | $$P(Y \mid X)$$ changes | $$P(X)$$ may stay fixed | Inflation or fraudsters adapting tactics changes whether the *same* feature profile defaults/is fraudulent | Monitor **online business KPIs and delayed accuracy/calibration**; trigger **scheduled/drift-based retraining** with recency weighting (drop stale regimes). |

</details>

<details>

<summary>[UBER] Model Performs Great Offline on Test Set, Fails in Production</summary>

Your model achieved 0.94 AUC on the offline test set, yet performed poorly immediately after deployment. Walk through a structured debugging checklist to find the root cause.

**Answer**

Separate hypotheses into **data bugs**, **leakage/evaluation flaws**, and **environment/serving differences**:

1. **Training-Serving Skew (Top Culprit):**
   * Different feature transformation code in offline Python vs. online Java/Go (e.g., log base 10 vs. natural log, timezone conversion, `0` vs. `NaN` default handling, stale feature store joins).
   * *Check:* Log raw online input features + predictions in production and run the exact offline batch pipeline on those logged IDs to verify bit-for-bit prediction parity.
2. **Offline Data Leakage / Wrong Split:**
   * Temporal or group leakage (random split on time-series, future-populated database columns like `total_orders_ever` that were backfilled after the prediction timestamp).
3. **Non-Representative Offline Split vs. Live Traffic:**
   * Training data collected under an old sampling rule, bot-filtered offline set vs. unfiltered live traffic, or upstream schema/unit changes (`cents` vs. `dollars`).
4. **Feedback Loops & Latency Timeouts:**
   * Online feature timeouts silently falling back to defaults, or model actions altering user behavior (e.g., fraud rules blocking a whole segment).

</details>

<details>

<summary>[DATABRICKS] Training-Serving Skew and How a Feature Store Solves It</summary>

What is training-serving skew, how do point-in-time joins prevent future leakage in historical feature tables, and how does a Feature Store unify offline training and online inference?

**Answer**

**Training-Serving Skew** occurs when feature values fed to a model during production inference diverge from the definitions or distributions used during offline training—due to duplicated ETL logic, delayed aggregations, or missing-value mismatches.

**How a Feature Store (e.g., Feast, Tecton) Solves It:**

1. **Single Feature Definition:** Transformations (e.g., `user_tx_count_7d`) are defined once and materialized into both:
   * **Offline Store** (columnar Parquet/Iceberg/Snowflake) for high-throughput historical training backfills.
   * **Online Store** (low-latency Redis/DynamoDB key-value store) for `< 10 ms` real-time inference lookups.
2. **Point-in-Time (ASOF) Correct Joins:** When building training rows for past events at timestamp $$t_i$$, a naive `JOIN` grabs *today's* latest user features—leaking future behavior! A Feature Store executes a **point-in-time join** (`ASOF JOIN`), attaching only the most recent feature snapshot with `feature_timestamp <= label_timestamp`.

</details>

<details>

<summary>[NETFLIX] Safe Model Rollout: Shadow, Canary, A/B Test, and Bandits</summary>

Compare Shadow Deployment, Canary Releases, Online A/B Testing, and Multi-Armed Bandits for safely rolling out a new ML model to production.

**Answer**

1. **Shadow Deployment (Dark Launch):** Route copies of live production requests to the new model asynchronously, log its predictions and latency, **without** showing results to users. Zero user risk; validates throughput, P99 latency, crashes, and prediction distribution parity.
2. **Canary Release:** Shift a tiny slice of real traffic (e.g., 1% $$\to$$ 5% $$\to$$ 25%) to the new model with automated **rollback guardrails** on error rate, latency, and business sanity metrics before full rollout.
3. **Online A/B Testing:** Randomly split traffic (e.g., 50/50) between Control (existing model) and Treatment (new model) to measure **statistically powered causal lift** on true business KPIs (conversion, retention, revenue).
4. **Multi-Armed / Contextual Bandits:** Dynamically shift traffic toward better-performing model variants in real time (balancing explore/exploit) when **regret minimization** matters more than fixed-horizon hypothesis testing (e.g., homepage headlines or promo ranking).

</details>

<details>

<summary>[NVIDIA] Debugging Memory & Latency Bottlenecks When Serving Large ML Models</summary>

You need to serve a large deep learning / transformer model under strict latency (P99 < 80 ms) and GPU memory budgets. What techniques optimize serving throughput and memory?

**Answer**

1. **Model Compression:**
   * **Quantization:** Convert FP32/FP16 weights (and activations/KV cache) to **INT8** or **FP8** (Post-Training Quantization or Quantization-Aware Training), cutting memory footprint and memory-bandwidth latency by $$2\times\text{–}4\times$$.
   * **Knowledge Distillation & Pruning:** Distill a large teacher into a compact student model tailored for the latency SLA.
2. **Compiler & Kernel Optimization:**
   * Export to **ONNX Runtime / TensorRT / `torch.compile`** to fuse element-wise ops (Conv+BN+ReLU), eliminate Python overhead, and leverage FlashAttention kernels.
3. **Batching & Caching:**
   * **Dynamic / Continuous Batching:** Group incoming requests within a tiny wait window (e.g., 2–5 ms) so GPU Tensor Cores run parallel matmuls instead of batch-1 memory-bound ops.
   * **Result / Embedding Caching:** Cache frequent hot queries (Zipfian traffic) in Redis so common requests never even hit the GPU.

</details>
