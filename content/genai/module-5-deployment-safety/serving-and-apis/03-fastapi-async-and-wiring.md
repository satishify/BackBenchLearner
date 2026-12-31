---
title: "FastAPI in Practice: Async, Startup, and Wiring"
description: "Learn the async rule, load the model once at startup, add authentication and rate limits, and wire dependencies so tests and rollouts stay simple."
---

The endpoint now has a contract. The next problems are practical: how to avoid blocking the server, where to load the model, how to protect the endpoint, and how to keep the wiring testable.

## The async rule: waiting versus working

Think of a FastAPI server as one waiter serving many tables. What matters is whether the task is **waiting** or **working**.

```mermaid
flowchart TB
    A[Is the step waiting on something<br/>outside Python?] -->|Yes: database, API, cache| B[Use async def<br/>server serves other requests]
    A -->|No: model maths, CPU or GPU| C[Use plain def<br/>FastAPI uses a threadpool]
```

| Task | Example | How to write it | Why |
| --- | --- | --- | --- |
| **Waiting** | Fetching features from a database or another service | `async def` | While this request waits, the server serves others |
| **Working** | Running the model forward pass | Plain `def` or `run_in_threadpool` | FastAPI hands it to a helper thread so the event loop stays free |

The common mistake is running the model inside an `async def` function. The event loop stops answering everyone until the model finishes.

:::tip
If the function mostly says `await`, make it `async def`. If it burns CPU or GPU, keep it a plain `def` or hand it to a threadpool.
:::

## Load the model once at startup

Model loading takes seconds. That is far beyond a 100 ms budget, so never load a model per request.

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.model = load_model("fraud", version="1.4.0")
    yield
    app.state.model = None

app = FastAPI(lifespan=lifespan)
```

Three details matter:

- **Per request is too slow.** Loading a large model on every call breaks the latency budget.
- **At import time hides failures.** The lifespan hook makes loading explicit and testable.
- **Fix the version in one place.** `"1.4.0"` is loaded once and recorded on every prediction.

## A typical endpoint: wait, then compute

```python
from fastapi import Request
from fastapi.concurrency import run_in_threadpool

@app.post("/v1/fraud/predictions", response_model=FraudScore)
async def predict(tx: Transaction, request: Request):
    feats = await feature_store.get(tx.card_id)          # waiting
    x = build_vector(tx, feats)
    model = request.app.state.model
    score = await run_in_threadpool(model.predict, x)    # computing
    return to_response(score, model_version=model.version)
```

Step 1 awaits the feature store. While this request waits, the same server process can handle other requests.

Step 2 runs the model in a worker thread, so the event loop stays free. Under heavy CPU load, also run several worker processes.

## Three guards in front of the model

An endpoint that answers any caller is not ready for production. Three guards sit between the caller and the model.

| Guard | What it does | Why it matters |
| --- | --- | --- |
| **Errors** | Catches failures such as GPU out-of-memory and returns a structured error body with a 503 | Raw stack traces leak internals and confuse clients |
| **Authentication** | Requires an API key or OAuth2 token scoped to what the caller may do | We always know who asked for each prediction |
| **Rate limits** | Caps requests per client | Stops overload and slows attackers who send thousands of queries to copy the model or probe for inputs that slip past it |

Structured errors should say what happened and what the caller should do, without exposing file paths, credentials, or stack traces.

:::warn
Do not send a raw exception string to the caller. Log the details internally, return a safe structured error externally.
:::

## Dependency injection: sockets instead of wiring

The endpoint should ask for what it needs instead of building it.

```python
from fastapi import Depends, Header

def get_model():
    return app.state.model

def get_caller(api_key: str = Header()):
    return check_api_key(api_key)

@app.post("/v1/fraud/predictions")
def predict(tx: Transaction,
            model=Depends(get_model),
            caller=Depends(get_caller)):
    return model.predict(tx)
```

`Depends(get_model)` tells FastAPI: before running `predict`, call `get_model` and pass in the result. The same applies to checking the caller's API key.

Think of sockets. The endpoint has sockets labelled "model" and "caller"; what gets plugged in is decided elsewhere.

| Situation | What gets plugged in | Benefit |
| --- | --- | --- |
| **In tests** | A fake model that always returns 0.5 | Test endpoint logic in milliseconds, with no GPU and no real data |
| **In a rollout** | The new model for 5% of traffic | Callers see the same endpoint and response format |
| **Per caller** | Stricter key check and rate limit for external partners | Internal tools keep a simpler path |

Dependency injection keeps the endpoint unchanged while the model, caller checks, and rollout rules move around it.

## The request path end to end

```mermaid
flowchart LR
    C[Client] --> A[Authenticate caller]
    A --> R[Rate limit]
    R --> V[Validate with Pydantic]
    V --> F[Await feature store]
    F --> T[Run model in threadpool]
    T --> L[Log version, reason, latency]
    L --> O[Return typed response]
    A -->|bad key| E[401 or 403]
    R -->|too many| E2[429]
    V -->|invalid input| E3[422]
    T -->|model failure| E4[503 structured error]
```

## What goes wrong

- Running `model.predict` directly inside `async def` and blocking every other request.
- Loading the model on every request or at import time without a clear startup hook.
- Returning raw stack traces to callers.
- Letting any caller call the endpoint with no key, scope, or rate limit.
- Hard-coding the model inside the endpoint so tests need a GPU and rollouts need code changes.

## One-line summary

Make waiting functions async, run model work off the event loop, load the model once at startup, and put errors, authentication, rate limits, and dependencies between the caller and the model.

## Key terms

- **Event loop** — The async loop that runs one Python thread and juggles many waiting requests.
- **Threadpool** — A pool of worker threads FastAPI uses to run blocking functions without freezing the event loop.
- **`run_in_threadpool`** — FastAPI helper that runs a blocking function in the threadpool from an async endpoint.
- **Lifespan hook** — An async context manager that runs startup code before serving and shutdown code after.
- **Dependency injection** — Having FastAPI supply a function's dependencies instead of the function constructing them.
- **OAuth2** — A standard for issuing scoped access tokens.
- **Structured error** — A predictable error body with a code and message, safe to show to callers.
