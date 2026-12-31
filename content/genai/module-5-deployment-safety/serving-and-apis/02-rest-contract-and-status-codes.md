---
title: "The REST Contract Outlives the Model"
description: "Design the endpoint the payment system calls: a stateless, versioned REST contract, useful status codes, and a request schema that decides what the model knows about a person."
---

Every time a card is tapped, the payment system sends the transaction to an API endpoint and waits for an answer. The endpoint is the contract between the model and everything that depends on it.

Models are retrained every few weeks. The endpoint may live for years.

## The endpoint

```text
POST /v1/models/fraud/predictions
```

Three properties matter:

| Property | What it means here |
| --- | --- |
| **Resource-oriented** | The URL says what we want: fraud predictions. `POST` says to create a new prediction for this transaction |
| **Stateless** | Each request carries everything needed. No session is kept on the server, so any copy of the service can answer any request |
| **Versioned** | `v1` means this format will not change. Retrain the model freely. If the format must change, release a `v2` |

The contract is not the model. Callers code against the URL, request fields, status codes, and response fields. The model behind it can change while the contract stays stable.

## Status codes tell the client what to do next

A status code is an instruction to the caller's retry logic.

| Code | What it means for an ML endpoint | What the client should do |
| --- | --- | --- |
| **200 OK** | The prediction is in the response body | Use the prediction |
| **202 Accepted** | A batch job was queued; the body holds its job ID and status URL | Check the status URL later or wait for a webhook |
| **422** | Input failed validation: missing field, wrong type, out of range | Fix the request. Retrying the same input will fail again |
| **429** | The client sent too many requests and hit its rate limit | Wait, then retry with back-off |
| **503** | The model is still loading, or overloaded and protecting itself | Retry later, or use a fallback answer |

Choosing the wrong code causes real incidents. Returning 500 for a validation error makes the client retry a request that can never succeed. Returning 200 with an error message inside the body hides failure.

:::tip
Ask one question for every failure mode: if the caller sees this status, do we want it to retry, fix the request, or stop? Pick the code that produces that behaviour.
:::

## Why FastAPI

FastAPI fits ML serving for three reasons:

- **Async server (ASGI):** one process can keep thousands of connections open while it waits on databases or other services, instead of one request per worker.
- **Pydantic validation:** requests and responses are typed Python classes. FastAPI rejects bad input with a clear 422 before the model code runs.
- **OpenAPI docs:** interactive documentation at `/docs` is generated from the code, and other teams can generate client libraries from it.

Keep speed in perspective. Parsing and validation take a few milliseconds. In an ML service, the model and its feature lookups take most of the time. The framework is rarely the bottleneck.

## The contract in code

```python
from typing import Literal
from pydantic import BaseModel, Field

class Transaction(BaseModel):
    amount: float = Field(gt=0, le=100_000)
    merchant_category: str
    device_id: str = Field(min_length=10)

class FraudScore(BaseModel):
    score: float
    model_version: str
    decision: Literal["approve", "review", "decline"]

@app.post("/v1/fraud/predictions", response_model=FraudScore)
def predict(tx: Transaction):
    ...
```

The request model enforces rules before the model sees anything:

- An amount of zero or above 100,000 is rejected.
- A `device_id` shorter than 10 characters is rejected.
- Bad input returns 422, not a model error.

The response model is also a promise:

- Every prediction states the `model_version` that produced it.
- The decision can only be `approve`, `review`, or `decline`.

`review` is a deliberate third option. It is an escape hatch to a human when the model is unsure or the system fails.

:::note
The request schema decides what the model knows about a person. That makes the schema a Responsible AI decision, not only an engineering detail. We return to it in the next lesson.
:::

## When the schema must change

Suppose a retrained fraud model needs a new input field, and the mobile app does not send it yet. There are three options.

| Option | What happens | Verdict |
| --- | --- | --- |
| Make the field required in v1 | Old app versions start receiving 422 errors | No. Old app versions stay installed for months, and you break payments for those customers |
| Keep v1 and fill a default when missing | Old apps keep working | Risky. The default silently changes predictions for exactly those users: an accuracy and fairness problem nobody sees |
| Add a v2 endpoint with the new field | v1 keeps running with the old model until a stated deprecation date | Yes. Clients migrate on a known schedule |

A default that looks harmless in code can change who gets declined. That is why schema changes need an explicit version and a deprecation plan, not a quiet fallback value.

## A contract review checklist

Before sharing an endpoint with another team:

1. Is every request field needed, and does each have a stated purpose?
2. Does the response include the model version, the decision, and reason codes?
3. Does every failure return the right status code and a structured error body?
4. Is the endpoint versioned, with a rule for when a new version is required?
5. Can a new required field be added without breaking existing clients?

## What goes wrong

- Using one generic 500 for validation errors, overload, and model failures.
- Putting the model name in the URL while leaving the request schema unversioned.
- Silently defaulting a new field and changing predictions for one group of users.
- Returning a bare score with no model version or reason.
- Pretending the contract can change freely because "it is only internal".

## One-line summary

Design the request and response carefully, version them, and treat the contract as a promise that outlives any single model.

## Key terms

- **REST contract** — The agreed URL, request fields, response fields, and status codes between a service and its callers.
- **Stateless** — A service keeps no per-caller session between requests.
- **ASGI** — The asynchronous server interface used by FastAPI.
- **Pydantic** — Python library FastAPI uses to validate request and response schemas.
- **OpenAPI** — A machine-readable description of the API, generated by FastAPI and shown at `/docs`.
- **422** — Validation error: the request is well-formed HTTP but the input is invalid.
- **Reason code** — A short machine-readable label explaining why a decision was made.
- **Deprecation date** — The announced date when an old API version stops being supported.
