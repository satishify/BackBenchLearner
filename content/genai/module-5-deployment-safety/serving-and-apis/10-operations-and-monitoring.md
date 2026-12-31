---
title: "Operating What You Serve: Monitoring and Scaling"
description: "Watch both service health and model behaviour, understand drift, label metrics by model version, load test before launch, and roll back on harmful behaviour."
---

A healthy service can still be making wrong predictions. Monitoring therefore has two jobs: check that the service is running and check that the model is still right.

## Two sets of signals

| Service signals: is it running? | Model signals: is it right? |
| --- | --- |
| **Latency:** P50, P95, and P99 response times | **Inputs:** are features shifting from training? |
| **Traffic:** requests per second | **Outputs:** is the decline rate changing? |
| **Errors:** bad input (4xx) versus server faults (5xx) | **Fallbacks:** how often does the backup model answer? |
| **Saturation:** how full are CPU, GPU memory, and queues? | **Outcomes:** accuracy, once true labels arrive |
| Usually pages the on-call engineer at once | Usually reviewed weekly, per customer group |

A service can hit 100% uptime while its decline rate quietly doubles. Both views are needed.

## Drift: the world changes after training

| Type | What changes | Example |
| --- | --- | --- |
| **Data drift** | The inputs change | Incomes rise with inflation, a new app version sends values in a different format, or a new customer segment arrives |
| **Concept drift** | The meaning changes | Fraudsters adopt new tactics, so the same-looking payment now signals something different. Inputs may look normal while accuracy falls |

The hard part is waiting for the truth. In fraud or credit, we may learn weeks later whether a prediction was right. Shifts in inputs and outputs are early warnings, not proof.

## Label every prediction with what produced it

Use metrics with useful labels from day one.

```python
from prometheus_client import Counter, Histogram

PREDICTIONS = Counter(
    "predictions_total",
    "Predictions served",
    ["model_version", "decision", "fallback"],
)
LATENCY = Histogram(
    "inference_seconds",
    "Model latency",
    ["model_version"],
)

with LATENCY.labels(MODEL_VERSION).time():
    score = model.predict(x)
PREDICTIONS.labels(MODEL_VERSION, decision, str(used_fallback)).inc()
```

Prometheus is a common metrics format that dashboards and alerts read.

Why the labels matter: the `fallback` label shows whether 2% of customers were scored by the backup model last Friday. The `model_version` label lets you compare the new model against the old one.

What not to label: **user IDs**. High-cardinality labels overload the metrics system and create a privacy risk.

## Scaling: find the breaking point before users do

| Practice | Why it matters for ML services |
| --- | --- |
| **Load test before launch** (for example Locust) | Simulate many users to find where GPU memory, threads, or queues run out, and how the service fails when they do |
| **Autoscale on queue time or GPU use** | CPU usage alone misses GPU-bound work and requests waiting in a queue |
| **Keep a warm minimum** | New copies need time to load weights, so some must always be running |
| **Scale to zero** (for example KEDA) | Saves money for batch workers and rarely used endpoints when there is no work |
| **Share GPUs** (MIG, time-slicing) | Lets several small models use one expensive GPU instead of one each |

## Rollback: service health and model behaviour

| Common today | Rare, and worth adding |
| --- | --- |
| Roll back on service health: if error rate or P99 latency crosses a threshold after a release, restore the previous model version automatically within minutes | Roll back on model behaviour: if the decline rate for one customer group jumps after a release, trigger the same rollback or at least page the model owner |

Make rollback fast. Keep the previous model artefact and container image ready, so restoring takes minutes, not a new deployment.

```mermaid
flowchart LR
    R[New model released] --> A{Error rate or P99<br/>crosses threshold?}
    A -->|yes| B[Automatic rollback]
    A -->|no| C{One group's decline rate<br/>jumps?}
    C -->|yes| D[Page owner or roll back]
    C -->|no| E[Continue monitoring]
```

## Rollback is not only for 500 errors

A model can serve requests perfectly while making worse decisions. If the only rollback trigger is an error rate, harmful behaviour can persist until someone notices complaints.

Include model behaviour in the release gate and in continuous monitoring.

## What goes wrong

- Watching only uptime and latency while accuracy or fairness degrades.
- Labelling metrics with user IDs or other high-cardinality values.
- Autoscaling on CPU when the bottleneck is GPU memory or queue wait.
- Never load testing, so the first real spike reveals the limit.
- Having a rollback procedure that has never been rehearsed or needs a full redeploy.

## One-line summary

Monitor service health and model behaviour together, label metrics by model version, test the breaking point, and be ready to roll back on harmful behaviour as well as errors.

## Key terms

- **Data drift** — The distribution of model inputs changes from training.
- **Concept drift** — The relationship between inputs and the outcome changes.
- **Saturation** — How close a resource such as CPU, GPU memory, or a queue is to its limit.
- **Prometheus** — A metrics system and client library used for counters, histograms, and alerts.
- **Load test** — Simulated traffic used to find capacity limits and failure behaviour.
- **Canary / rollback threshold** — A metric limit that triggers rollback after a release.
- **Warm minimum** — The minimum number of replicas kept running to avoid cold starts.
