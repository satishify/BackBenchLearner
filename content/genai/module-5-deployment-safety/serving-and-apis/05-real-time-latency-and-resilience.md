---
title: "Real-Time Inference: Latency, Memory, and Fallbacks"
description: "A call is blocked until the model answers. Learn where a 100 ms budget goes, why tail latency matters, how memory and batching shape serving, and when a dedicated engine is needed."
---

Real-time inference means a person or system is blocked until the model answers. The fraud check at the till is the clean example. But many systems are real-time only by habit.

## Is someone actually waiting?

| Genuinely real-time | Often real-time only by habit |
| --- | --- |
| **Fraud at the till:** payment cannot complete without a score | **Product recommendations:** can usually be computed overnight and looked up |
| **Search ranking:** the results page waits for the order | **Lead scoring:** sales teams read scores once a day |
| **Chat assistants:** the user is watching the screen | **Lifetime value:** changes slowly; weekly is enough |

Ask of every model: is someone actually waiting for this answer, or did it become real-time because building an API was the default?

:::key
Most predictions do not need to be real-time. If nobody is blocked, a batch job or precomputed lookup is usually cheaper and simpler.
:::

## Where a 100 ms budget goes

The model is rarely the biggest cost. Illustrative numbers for a fraud score:

| Step | Time |
| --- | --- |
| Network, gateway, and TLS | ~5 ms |
| Input validation (Pydantic) | ~2 ms |
| Feature lookup (for example Redis) | ~15 ms |
| Preprocessing the inputs | ~20 ms |
| Model forward pass | ~12 ms |
| Build and return the response | ~5 ms |
| **Headroom for slow requests** | **~41 ms** |

Fetching and preparing the inputs often cost more than running the model. Optimise those first.

The headroom is deliberate. A budget that sums exactly to 100 ms has no room for a slow lookup or a garbage collection pause.

## Design for tail latency

The average hides what the slowest users experience.

| Measure | What it means |
| --- | --- |
| **P50** | Median: half of requests are faster |
| **P95** | 95% of requests are faster |
| **P99** | 99% of requests are faster; the slowest 1% is the tail that causes timeouts and angry users |

Tails add up. If one page calls 10 services and each is slow 1% of the time, about 1 page load in 10 hits at least one slow call:

```text
1 - 0.99^10 ≈ 10%
```

Set latency targets, timeouts, and fallbacks for P99, not for the average. That is why the latency budget keeps headroom.

## Memory is the limit; precision is the lever

Memory for model weights is:

```text
memory = number of parameters × bytes per parameter
```

For a 7-billion-parameter model:

| Precision | Bytes per parameter | Memory | Note |
| --- | --- | --- | --- |
| **FP32** | 4 | 28 GB | Full precision |
| **FP16** | 2 | 14 GB | Fits on one 16 GB GPU |
| **INT8** | 1 | 7 GB | A quarter of the original |

**Quantisation** stores weights at lower precision. It saves memory and speeds up inference, but it can change predictions slightly. Re-run the evaluation, including per-group results, after quantising.

Weights are not everything. Large language models also need memory for the conversation so far, the **KV cache**, which grows with context length and batch size.

## Dynamic micro-batching

A GPU processes many inputs almost as fast as one. Waiting a few milliseconds to group requests multiplies throughput.

```mermaid
flowchart LR
    R1[Request A] --> Q[Queue<br/>up to 16 requests<br/>or 5 ms wait]
    R2[Request B] --> Q
    R3[Request C] --> Q
    R4[Request D] --> Q
    Q --> F[One forward pass<br/>for the whole batch]
    F --> O1[Result A]
    F --> O2[Result B]
    F --> O3[Result C]
    F --> O4[Result D]
```

Each caller gets its own result. The trade-off is that each request may wait up to 5 ms longer. The two knobs are the maximum batch size and the maximum wait.

```python
async def worker(queue, model, max_batch=16, max_wait=0.005):
    while True:
        batch = [await queue.get()]
        deadline = time.monotonic() + max_wait
        while len(batch) < max_batch and (left := deadline - time.monotonic()) > 0:
            try:
                batch.append(await asyncio.wait_for(queue.get(), left))
            except asyncio.TimeoutError:
                break
        xs, futures = zip(*batch)
        ys = await run_in_threadpool(model.predict, list(xs))
        for fut, y in zip(futures, ys):
            fut.set_result(y)
```

Each request handler puts its input and an empty future on the queue, then waits for the future to be filled. We rarely write this ourselves: Triton and vLLM have production-grade versions built in.

## Streaming generative output

Streaming makes a slow model feel fast. Time to first token is what users notice. With streaming, they start reading after a fraction of a second while the rest is generated.

In FastAPI, this is done with `StreamingResponse` and server-sent events (SSE).

:::warn
With streaming, we cannot review the whole answer before the user sees it. Safety filters must work as text arrives, not only after generation finishes.
:::

## When FastAPI alone is not enough

| When you need | Reach for | What it gives you |
| --- | --- | --- |
| Faster scoring on CPU or GPU | **ONNX Runtime** | An optimised, framework-neutral model format with fused layers and quantised kernels |
| Many models sharing GPUs, with batching | **NVIDIA Triton** | Built-in dynamic batching, several models per GPU, model ensembles |
| Large language models at scale | **vLLM** | Efficient memory management for long conversations (PagedAttention) and high throughput |

The usual pattern keeps FastAPI in front. It owns the contract, validation, auth, and logging. The engine sits behind it, called over gRPC. Safeguards do not depend on the engine.

## Cold starts

A new copy of the service is useless until its model weights are loaded. When traffic spikes, the autoscaler starts new replicas. Each must start its container, download gigabytes of weights, and initialise the GPU. That can take tens of seconds to minutes, often longer than the spike.

Three fixes:

- **Warm minimum:** always keep some replicas running.
- **Bake weights into the image:** no download at startup.
- **Readiness probe:** no traffic reaches a replica until its model is loaded.

"Scale to zero when idle" suits batch workers well, but is risky for latency-critical endpoints like fraud scoring.

## Resilience: plan the failure chain

```mermaid
flowchart LR
    R[Request] --> M[Main deep model<br/>deadline 60 ms]
    M -->|answers in time| O[Return score]
    M -->|deadline passes or circuit open| F[Fallback small fast model]
    F -->|answers| O
    F -->|fails| D[Default rule<br/>for example: send to review]
    D --> O
```

- **Timeout:** stop waiting after a fixed time, so one slow call cannot hold up the payment.
- **Fallback model:** a smaller, faster model kept in memory.
- **Default rule:** a fixed policy when everything is failing, such as "send to review".
- **Circuit breaker:** after many failures in a row, stop calling the main model for a while and go straight to the fallback.

The next question belongs to Responsible AI: who evaluated and approved the fallback model that only runs under load?

## What goes wrong

- Building a real-time API when a nightly batch would do.
- Optimising the model while feature lookup and preprocessing consume the budget.
- Setting timeouts and capacity for average latency instead of P99.
- Quantising a model without re-running evaluation or fairness checks.
- Letting every request queue indefinitely instead of bounding batch wait and deadline.
- Scaling latency-critical services to zero and expecting instant cold starts.

## One-line summary

Real-time serving is a latency budget with tail headroom, memory discipline, careful batching, and a failure chain that is planned before launch.

## Key terms

- **Time to first token (TTFT)** — Time until the first piece of a streamed answer reaches the user.
- **Tail latency** — The slow end of the latency distribution, commonly measured at P95 and P99.
- **Quantisation** — Storing model weights at lower precision to reduce memory and speed up inference.
- **KV cache** — Stored attention values for tokens already processed, growing with context and batch size.
- **Dynamic micro-batching** — Grouping a few live requests into one model call within a short wait limit.
- **Server-sent events (SSE)** — A streaming format for sending text events from server to client.
- **Cold start** — The delay while a new replica starts and loads its model.
- **Circuit breaker** — A failure guard that stops calling a failing dependency for a while.
