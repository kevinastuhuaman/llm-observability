# Operating Observable LLM Systems

A public architecture case study for tracing model behavior, measuring coverage, and making observability failures visible without putting telemetry on the critical product path.

[Portfolio](https://portfolio.kevinastuhuaman.com) | [AI product stack](https://kevinastuhuaman.github.io/ai-product-builder-stack/) | [Evaluation control room](https://kevinastuhuaman.github.io/evals-control-room/)

Trackly uses self-hosted Langfuse for active LLM tracing, usage, and evaluation telemetry across model routes. This case study focuses on the operating contract rather than publishing traces, prompts, outputs, user identifiers, credentials, retention policy, or private topology.

## The product problem

An LLM request can return successfully while the product is still failing:

- The selected model or fallback route may differ from the intended policy.
- Latency and retry cost may accumulate across a multi-step workflow.
- A tool call can fail after a fluent response begins.
- A prompt, rubric, model, or preprocessing change can alter behavior without an application error.
- Telemetry delivery itself can fail, leaving an apparently healthy dashboard with incomplete evidence.

Observability therefore needs to answer both "what happened in this run?" and "how much of the system can we actually see?"

## Trace contract

| Level | Observable evidence |
| --- | --- |
| Product action | Feature, outcome, user-visible state, and consequential boundary |
| Trace | Stable run identifier, start and end state, route, status, and total duration |
| Step or span | Observable tool or system action, input/output references, status, and duration |
| Generation | Provider, model, token usage, estimated cost, latency, and response status |
| Version context | Prompt, rubric, model-route, feature, and code version identifiers |
| Evaluation link | Score or adjudication reference without rewriting the original trace |
| Delivery state | Accepted, retried, dropped, sampled, redacted, or unavailable telemetry |

Traces expose observable actions and decisions. They do not expose private chain-of-thought.

## Reference delivery flow

```text
Product request and feature context
        |
        v
Model route and observable spans
        |
        +---- user-facing result continues on the product path
        |
        +---- bounded telemetry event enters the delivery path
                    |
                    +---- accepted and linked to trace
                    +---- retryable delivery failure
                    +---- dropped, sampled, or redacted with a counter
```

## Non-blocking does not mean free

Moving telemetry off the synchronous response path can protect product latency. It does not create zero overhead or guaranteed delivery.

- Serialization, memory, network, queue, and retry costs still exist.
- Process exit or overload can drop unflushed events.
- Authentication failures can silently erase coverage if the adapter swallows them.
- An unavailable observability service must not make the product request fail, but the missing trace must still be counted somewhere durable.
- Fire-and-forget is acceptable only with an explicit loss budget and an independent delivery-health signal.

The product decision is a tradeoff between request latency, telemetry completeness, implementation complexity, and failure isolation.

## Coverage and health metrics

An observability system should measure itself.

| Question | Useful signal |
| --- | --- |
| Are expected runs visible? | Instrumented feature events compared with accepted traces |
| Are traces complete? | Missing terminal spans, orphan generations, and partial tool sequences |
| Is delivery healthy? | Accepted, retry, rejection, timeout, and drop counts |
| Can incidents be correlated? | Stable request, trace, session, route, and deployment references |
| Are costs attributable? | Usage and cost by feature, model route, and outcome |
| Is data safe? | Redaction, retention, access, sampling, and deletion-policy checks |
| Is the platform healthy? | Ingestion, storage, worker, database, and public health checks |

## Failure taxonomy

- **Instrumentation gap:** a product path never emits the expected event.
- **Delivery rejection:** authentication, schema, or payload policy prevents ingestion.
- **Partial trace:** some steps arrive while the terminal state or generation is missing.
- **Correlation break:** events exist but cannot be tied to the product request or deployment.
- **Sampling ambiguity:** missing data is indistinguishable from failure because sampling state was not recorded.
- **Sensitive-data leak:** prompts, outputs, tool arguments, or identifiers exceed the approved collection boundary.
- **Observability outage:** the tracing platform is unavailable while the product remains operational.

## Privacy and access boundary

- Collect the minimum fields required for product, reliability, evaluation, and cost decisions.
- Keep raw prompts, outputs, resumes, applicant data, and tool payloads out of public artifacts.
- Use stable references or redacted attributes when the full content is unnecessary.
- Make retention, access, export, and deletion behavior explicit for each data class.
- Separate observable execution traces from hidden reasoning.
- Treat dashboards as privileged operating surfaces, not public product pages.

## Infrastructure context

Trackly's primary application and database production path moved to Azure on June 30, 2026. The July 1 cutover audit documented self-hosted Langfuse on AWS Lightsail as an active mixed-cloud exception and decommission dependency. This dated statement is specific to the observability service; it does not imply that legacy AWS application or database infrastructure remains the production source of truth.

Self-hosting introduced real product and operating tradeoffs:

- Greater control over access, retention, and integration.
- Direct ownership of upgrades, storage, backups, networking, and availability.
- A separate failure domain that can preserve tracing when the primary application cloud changes.
- Additional mixed-cloud cost, security, and decommission complexity.

Using a raw HTTP adapter instead of an SDK reduced dependency coupling in the original implementation, but that is an implementation choice, not the architecture. Delivery behavior, schema versioning, coverage, and failure visibility matter more than the client library.

## What this demonstrates

- Product judgment about which telemetry supports reliability, evaluation, cost, and user trust.
- Technical fluency with traces, spans, generations, model routes, correlation, ingestion, and delivery health.
- Operational awareness that the observability system can fail silently and must measure its own coverage.
- Clear reasoning about privacy, critical-path isolation, and mixed-cloud infrastructure.

## Public boundary

This repository contains no traces, prompts, model outputs, user or applicant data, credentials, internal endpoints, cloud identifiers, retention settings, private topology, or proprietary Trackly implementation. See [`IP-NOTICE.md`](IP-NOTICE.md), [`llms.txt`](llms.txt), and [`project.json`](project.json).
