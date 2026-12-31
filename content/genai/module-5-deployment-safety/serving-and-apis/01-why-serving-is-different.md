---
title: "Why Serving Is Different from Training"
description: "Serving is where a model stops being an experiment and starts answering real requests. See how training and inference differ, why model APIs are not ordinary web APIs, and who pays when a prediction is wrong."
---

A customer taps a card at a shop. Before the payment is approved, a model scores the transaction for fraud. The answer must arrive in under about 100 milliseconds, every time, or the system falls back to a safe default.

That is serving. The model is no longer a notebook experiment. It is part of a payment path, and a person is waiting.

## The machine learning lifecycle is a loop

Serving sits between evaluation and monitoring, and monitoring feeds the next round of data.

```mermaid
flowchart LR
    D[Data<br/>collect and clean] --> T[Training<br/>fit the model offline]
    T --> E[Evaluation<br/>test on held-out data]
    E --> S[Serving<br/>answer real requests]
    S --> M[Monitoring<br/>watch it, collect feedback]
    M -->|drift, errors, complaints| D
```

What monitoring learns, such as data drift, errors, and complaints, becomes new data and triggers retraining. A model is never "done".

Most projects stall at serving, on infrastructure and sign-off, not on model accuracy. Serving is also the point where mistakes land on real people.

## Training and inference are different workloads

| | Training (building the model) | Inference (using the model) |
| --- | --- | --- |
| **Optimised for** | Throughput: process as much data as possible | Latency: answer each request within an agreed limit (SLA) |
| **Computation** | Forward and backward pass to update weights | Forward pass only; weights are fixed |
| **Traffic** | Scheduled jobs, predictable | Driven by users; spiky and unpredictable |
| **Duration** | Hours to days, then it stops | Milliseconds per call, but runs for years |
| **Who finds errors** | A data scientist, in a notebook | A customer, in our product |

The last row matters most. Once a model is serving, its mistakes reach customers before anyone on the team sees them.

## Why model APIs are not ordinary web APIs

A typical web API looks up a row in a database and returns it. Most of its time is spent waiting for the database, so it is **I/O bound**. Each request uses little memory, and we scale by adding cheap servers.

A model API is different:

- It must hold hundreds of megabytes to tens of gigabytes of model weights in memory.
- It runs heavy matrix maths on every request, so it is **CPU or GPU bound**.
- Each extra server is expensive, especially with GPUs.

Most serving code is Python, including FastAPI and PyTorch. Python's Global Interpreter Lock (GIL) lets only one thread run Python code at a time. Async helps a web API wait on many requests at once, but model maths needs several worker processes to use the machine fully.

:::key
Training optimises how much data we can process. Serving optimises how fast we answer each request, while holding the model in memory for years.
:::

## A modern serving stack has two layers

```mermaid
flowchart LR
    C[Clients<br/>apps, websites, services] --> I[Interface layer<br/>FastAPI + Pydantic]
    I -->|in process at first| M[Model in FastAPI process]
    I -->|later, for GPU batching<br/>or LLM serving over gRPC| E[Compute engine<br/>ONNX Runtime, Triton, vLLM]
```

The **interface layer** owns the contract. It checks inputs, authenticates callers, applies rate limits, logs decisions, and formats responses.

The **compute layer** runs the model. Start with the model loaded inside the FastAPI process. Move to a dedicated engine such as ONNX Runtime, Triton, or vLLM when you need GPU batching or LLM serving.

## Two running examples

We return to these two cases throughout the chapter.

| | Card fraud scoring | Nightly churn scoring |
| --- | --- | --- |
| **What happens** | A model scores a payment before approval | A model estimates churn risk for 20 million customers |
| **Who waits** | Someone is waiting, at the till | Nobody is waiting on any single prediction |
| **Time expectation** | Under about 100 ms, every time | Results ready the next morning |
| **Pattern** | Real-time inference | Batch inference |
| **On failure** | Must fall back to a safe default | Job can retry or resume unfinished chunks |

The same model could be technically accurate in both cases. The serving requirements are completely different.

## Who pays for a wrong prediction?

In fraud scoring, the decision threshold decides how the cost of errors is split.

| Error | What happens | Who pays the price |
| --- | --- | --- |
| **False positive** | A genuine payment is flagged and the card is declined | The customer. They are embarrassed at the till and may be stranded abroad. It falls hardest on people whose behaviour looks unusual to the model: travellers, new arrivals, and people with thin credit histories |
| **False negative** | A fraudulent payment is approved | Usually the issuing bank for in-store chip payments, or the merchant through a chargeback for online payments. The customer is protected only if they report the fraud promptly |

Different people pay for different errors. The threshold is not only a technical setting; it is a choice about who bears the cost.

:::note
Keep this in mind for the rest of the chapter. Every serving decision, including latency limits, fallback models, and batch reuse, has someone on the receiving end.
:::

## What goes wrong

- Treating serving as an afterthought once the model is accurate.
- Applying web API habits to compute-heavy model endpoints.
- Measuring only average latency while the slowest requests fail.
- Assuming a retrained model can silently change what the endpoint accepts.
- Treating the decision threshold as a purely technical choice.

## One-line summary

Training and serving are different workloads, and serving is where model behaviour becomes a real decision about a real person.

## Key terms

- **Inference** — Using a trained model to answer a request.
- **Latency** — The time taken to answer one request.
- **SLA (service level agreement)** — The agreed limit on response time and availability.
- **I/O bound** — Work dominated by waiting on databases, disks, or network calls.
- **Compute bound** — Work dominated by CPU or GPU calculation.
- **GIL (Global Interpreter Lock)** — A Python mechanism that lets only one thread execute Python code at a time.
- **Serving stack** — The interface layer and compute layer that deliver model predictions to callers.
