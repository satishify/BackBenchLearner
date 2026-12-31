---
title: "Batch Inference: Jobs, Contracts, and Scale"
description: "Score millions of records on a schedule. Learn the asynchronous job contract, the economics of batch, how to split work across machines, and why feature stores matter."
---

Most predictions are read hours or days after they are made.

**Batch inference** scores many records at once, on a schedule (nightly, weekly) or as a queued job, and stores the results for later use. Nobody waits on any single prediction.

## What batch is good for

| Use case | Refreshed | Who reads it, and when |
| --- | --- | --- |
| **Lead scoring** | Nightly | Sales team, at the start of the working day |
| **Churn risk** | Nightly | Retention team, when planning the day's calls |
| **Email recommendations** | Weekly | Marketing system, when the newsletter is sent |
| **Customer lifetime value** | Monthly | Finance and planning, in monthly reviews |

Many models built as real-time APIs are in fact read by a dashboard or a nightly email. That is a batch workload wearing a real-time costume.

## The economics: always on versus run when needed

| Real-time | Batch |
| --- | --- |
| Servers must be sized for the busiest minute of the day and kept running around the clock | A job starts, runs every machine flat out, then shuts down |
| At night or between peaks, much of the paid capacity sits idle | Can use cheaper "spot" capacity the cloud provider may reclaim, because a delayed job is acceptable |

How big is the saving? It depends on the traffic pattern.

- **Large** when traffic is spiky or the same prediction is reused many times.
- **Small** when traffic is steady and servers are already busy.

:::note
Cost is not only compute. The engineering time to run and monitor each system counts too. A simple batch pipeline may use fewer machines and less attention.
:::

## The asynchronous job contract

Batch work does not fit a request that waits for a response. The API accepts the job and returns immediately.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant Q as Queue
    participant W as Workers
    participant S as Storage
    C->>A: POST /v1/batch-jobs
    A->>Q: enqueue job_id, input_uri, model_version
    A-->>C: 202 Accepted with job_id and status_url
    Q->>W: pick up job
    W->>S: score in chunks, write results
    C->>A: GET /v1/batch-jobs/{id}
    A-->>C: queued, running, completed, or failed
```

Four steps:

1. `POST /v1/batch-jobs`: the client submits the location of an input file and the model version to use.
2. `202 Accepted`: the API replies at once with a job ID and a URL where status can be checked.
3. Queue to workers: separate worker machines pick up the job, score it in chunks, and write results to storage.
4. `GET /v1/batch-jobs/{id}`: the client checks progress, or is notified by a webhook.

## The 202 pattern in code

```python
from uuid import uuid4

@app.post("/v1/batch-jobs", status_code=202)
def submit(job: BatchJob):
    job_id = str(uuid4())
    queue.enqueue("score_batch", job_id, job.input_uri, job.model_version)
    jobs.save(job_id, status="QUEUED")
    return {
        "job_id": job_id,
        "status_url": f"/v1/batch-jobs/{job_id}",
    }
```

Separate worker programs take jobs from the queue and score them. The API stays fast because it never scores anything itself.

Three details matter:

- **Do not use FastAPI `BackgroundTasks` for long jobs.** It runs the job inside the API process. If the API restarts, the job is lost. That is fine for a quick demo, not for a job that runs for hours.
- **Record `model_version`.** Each job records which model produced which output file, so results can be reproduced or recalled.
- **Return a status URL.** The client should not poll a generic endpoint or guess when the job is done.

## Scaling out: split, score in parallel, combine

Scoring 20 million customers overnight is too much for one machine.

```mermaid
flowchart LR
    I[Input: 20M customers] --> S[Split into<br/>400 blocks of 50,000]
    S --> W1[Worker 1<br/>load model once]
    S --> W2[Worker 2<br/>load model once]
    S --> W3[Worker 3<br/>load model once]
    W1 --> O[Combine into one output table]
    W2 --> O
    W3 --> O
```

1. **Split:** break the input into many smaller pieces, for example 400 blocks of 50,000 customers.
2. **Score in parallel:** many machines each load the model once and score their pieces at the same time.
3. **Combine:** write all results into one output table that downstream teams can read.

We do not build this by hand. Distributed processing frameworks handle splitting, sending pieces to machines, and restarting failed pieces.

## Distributed processing frameworks

| Framework | What it is | Teams choose it when |
| --- | --- | --- |
| **Ray** | A Python library that runs ordinary Python code across many machines, including GPUs | The work is model-heavy, such as scoring with a deep-learning model |
| **Spark** | A long-established engine for processing very large tables through SQL or Python (PySpark) | The data already lives in a data lake or warehouse |
| **Dask** | Parallel versions of the familiar pandas and NumPy libraries | The team already writes its data code in pandas |

All three follow the same pattern: split, score in parallel, combine.

## Jobs that survive failure

A 10-hour job will eventually fail at hour 9. Design it to resume.

| Practice | What it means |
| --- | --- |
| **Chunk** | Split the input into blocks, say 50,000 rows, and write each block's results as soon as it is done |
| **Checkpoint** | Record which blocks are finished. After a crash, skip them and continue from the next one |
| **Idempotent** | Running the same input with the same model version always produces the same output files, so reruns are safe |

**Orchestrators** such as Airflow, Prefect, or Dagster schedule these jobs, retry failed steps, respect dependencies between jobs, and alert when a deadline is missed.

## Same inputs everywhere: feature stores

A batch job is only useful if it computes inputs the same way as training and the live API.

A **feature store** computes each input once and serves it to both batch and real-time:

```mermaid
flowchart LR
    D[One definition<br/>e.g. spend in last 7 days] --> O[Offline store<br/>full history in Parquet]
    D --> N[Online store<br/>latest value in Redis]
    O --> T[Training and batch jobs]
    N --> L[Millisecond lookups in the live API]
```

Why it matters: training, the nightly job, and the live API all use the same inputs. If each computes them slightly differently, the model silently gets worse. That mismatch is **training-serving skew**.

Examples include Feast (open source), Hopsworks, and the managed feature stores offered by the major cloud providers.

## What goes wrong

- Building a real-time API for scores that nobody reads until morning.
- Running a long batch job inside the web API with `BackgroundTasks`.
- Losing job state on restart because chunks and checkpoints were never written.
- Recomputing features differently in training, batch, and live serving.
- Failing to record which model version produced an output file.

## One-line summary

Batch inference accepts a job, scores records in parallel chunks, stores versioned results, and relies on resumability and consistent features to stay correct at scale.

## Key terms

- **Batch inference** — Scoring many records together on a schedule or as a queued job.
- **202 Accepted** — HTTP status meaning the request was accepted for later processing.
- **Idempotent** — Repeating the same operation produces the same result without harm.
- **Checkpoint** — A record of completed work so a failed job can resume.
- **Orchestrator** — A system that schedules jobs, retries steps, and enforces dependencies.
- **Feature store** — A shared definition of features with offline and online stores.
- **Training-serving skew** — A mismatch between how features are computed in training and serving.
- **Spot capacity** — Cheaper cloud compute that may be reclaimed by the provider.
