# ADR-0001: Adopt the OpenTelemetry Collector as the Telemetry Gateway

| Field            | Value                                                                 |
| ---------------- | --------------------------------------------------------------------- |
| **Status**       | Proposed                                                              |
| **Date**         | 2026-12-02                                                            |
| **Author**       | Likhith Raju P                                                        |
| **Deciders**     | _TBD – to be filled in on review_                                     |
| **Consulted**    | _TBD_                                                                 |
| **Informed**     | _TBD_                                                                 |
| **Supersedes**   | None                                                                  |
| **Superseded by**| None                                                                  |
| **Related**      | `deploy/docker/otel-collector/config.yaml`, `deploy/docker/docker-compose.yml` |

---

## 1. Context and Problem Statement

Octowatch needs a uniform way to receive **logs, metrics and traces** from
application workloads and route them to observability backends.

Without a dedicated intake layer, each application would have to embed
backend-specific exporters. That couples application code to vendor SDKs,
duplicates retry/batching/auth logic in every service, and makes changing or
adding a backend a code change across every producer.

We need to decide **what component terminates telemetry from applications and
how it forwards that telemetry onward**.

### Current state (as of this ADR)

The repository contains an initial Collector deployment under `deploy/docker/`:

| Aspect          | Present in `config.yaml`                                              |
| --------------- | --------------------------------------------------------------------- |
| Receivers       | `otlp` over gRPC (`0.0.0.0:4317`) and HTTP (`0.0.0.0:4318`)           |
| Processors      | `batch` (default settings)                                            |
| Exporters       | `debug` with `verbosity: detailed`                                    |
| Service wiring  | **`service:` is empty – no pipelines are defined**                    |

> **Known gaps in the current implementation** (tracked in §9, not decided here):
> the `service:` section defines no pipelines, so the Collector will refuse to
> start; no production exporter exists; `docker-compose.yml` is incomplete (the
> volume mapping is truncated and the image is unpinned).

## 2. Decision Drivers

1. **Vendor neutrality** – avoid lock-in to a single observability backend.
2. **Single ingestion protocol** – applications emit one wire format (OTLP).
3. **Operational decoupling** – retries, batching, sampling and redaction live
   outside application code.
4. **Signal coverage** – logs, metrics and traces through one component.
5. **Local developer experience** – runnable on a 16 GB laptop with a single
   small container.
6. **Open standard / community health** – CNCF-governed, widely adopted,
   permissively licensed (Apache-2.0).
7. **Security** – ability to enforce TLS/auth, scrub sensitive attributes and
   limit resource usage at a central choke point.

## 3. Considered Options

| # | Option                                                                      |
| - | --------------------------------------------------------------------------- |
| 1 | **OpenTelemetry Collector** as a gateway receiving OTLP (chosen)            |
| 2 | Applications export directly to the backend using OpenTelemetry SDKs        |
| 3 | Vendor-specific agent (e.g. Datadog Agent, New Relic agent)                 |
| 4 | Per-signal tooling (e.g. Fluent Bit for logs, Prometheus for metrics, Jaeger agent for traces) |

## 4. Decision Outcome

**Chosen option: Option 1 – deploy the OpenTelemetry Collector as the single
telemetry intake for Octowatch**, accepting OTLP on gRPC (4317) and HTTP (4318),
applying processors, and fanning out through exporters.

Implemented initially as a container defined in
`deploy/docker/docker-compose.yml` with configuration in
`deploy/docker/otel-collector/config.yaml`.

### 4.1 Configuration decisions

| Concern        | Decision                                                                                         | Rationale |
| -------------- | ------------------------------------------------------------------------------------------------ | --------- |
| Receiver       | `otlp` with both `grpc` and `http` protocols                                                     | gRPC is efficient for server-side SDKs; HTTP/protobuf works through proxies and from browsers/constrained runtimes. |
| Bind address   | `0.0.0.0` for both endpoints                                                                     | Required for reachability from other containers. **Acceptable for local dev only** – see Security consequences. |
| Processor      | `batch` with defaults                                                                            | Reduces outbound request count and improves compression. Defaults accepted until measurement justifies tuning. |
| Exporter (dev) | `debug` with `verbosity: detailed`                                                               | Prints full telemetry to stdout for local verification of instrumentation. Not a storage backend. |
| Pipelines      | One pipeline each for `traces`, `metrics`, `logs`: `otlp → batch → debug`                        | Proposed wiring; **not yet present in `config.yaml`** (see §9). |

Target pipeline shape (to be added to `service:`):

```yaml
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
```

## 5. Pros and Cons of the Options

### Option 1 – OpenTelemetry Collector (chosen)

- ✅ Vendor-neutral; backends are swapped by editing exporter config, not application code.
- ✅ One receiver for all three signals; applications only need an OTLP endpoint.
- ✅ Central place for batching, retry, sampling, filtering and attribute redaction.
- ✅ CNCF project, Apache-2.0, large exporter/processor ecosystem.
- ✅ Small footprint; a single container is sufficient for local development.
- ❌ One more component to deploy, upgrade, monitor and secure.
- ❌ A single gateway is a potential bottleneck/SPOF unless scaled horizontally.
- ❌ Component stability varies by signal and component; must track release notes (including deprecations).

### Option 2 – Direct SDK export to backend

- ✅ No extra infrastructure.
- ❌ Backend credentials and endpoints distributed to every application.
- ❌ Retry/batch behavior and backpressure handled inside business processes.
- ❌ Changing backends requires redeploying every producer.

### Option 3 – Vendor-specific agent

- ✅ Turnkey experience with a single vendor.
- ❌ Proprietary protocol and lock-in; contradicts driver 1.
- ❌ Licensing/cost tied to the vendor.

### Option 4 – Per-signal tooling

- ✅ Mature, best-of-breed for each individual signal.
- ❌ Multiple agents, formats and configurations to operate; no unified correlation story.
- ❌ Contradicts driver 2 (single protocol) and increases operational load on a small team.

## 6. Consequences

### Positive

- Applications depend only on the OpenTelemetry SDK and an OTLP endpoint.
- Adding a backend (e.g. Tempo, Prometheus, Loki, a cloud vendor) is a
  configuration change in the Collector.
- Developers can inspect raw telemetry locally via the `debug` exporter without
  provisioning any backend.

### Negative / Risks

| Risk                                              | Impact | Mitigation (planned) |
| ------------------------------------------------- | ------ | -------------------- |
| Collector is unavailable → telemetry loss         | Medium | Health check extension, restart policy, and SDK-side retry; evaluate `sending_queue`/persistent queue for exporters. |
| `0.0.0.0` binding with no TLS/auth                | High outside local dev | Bind to loopback or an internal network only; add TLS and authentication extensions before any shared/production deployment. |
| `debug` exporter with `detailed` verbosity        | Medium | Logs full payloads, which may include sensitive attributes and generates heavy stdout volume. Restrict to local dev; remove from production profiles. |
| Unbounded memory growth under load                | Medium | Add `memory_limiter` as the first processor and set container memory limits (see Confirmation). |
| Unpinned image tag (`otel/opentelemetry-collector`) | Medium | Pin to a specific version/digest so builds are reproducible and upgrades are deliberate. |
| Config drift / silent misconfiguration            | Low–Medium | Validate config in CI (see Confirmation). |

### Neutral

- The Collector's own telemetry (internal metrics/logs) must be enabled and
  scraped as a follow-up; it is not covered by this decision.

## 7. Confirmation (How compliance will be verified)

1. **Config validation in CI:** run `otelcol validate --config=deploy/docker/otel-collector/config.yaml`
   (using the same pinned image as deployment) on every change.
2. **Smoke test:** `docker compose up` followed by sending a sample trace, metric
   and log via OTLP to `:4317` and `:4318`; assert that the `debug` exporter
   emits each signal.
3. **Health:** add the `health_check` extension and use it for the container
   health check.
4. **Resource limits:** container memory limit set in compose (target ≤ 512 MiB
   for local dev) together with `memory_limiter`.
5. **Review cadence:** revisit this ADR when the first production backend is
   selected or at the next Collector major/minor upgrade, whichever comes first.

## 8. Alternatives Considered but Out of Scope

- **Agent + gateway topology** (a Collector per host/pod forwarding to a central
  Collector). Deferred; a single gateway is sufficient at current scale.
- **Tail-based sampling.** Deferred until trace volume warrants it; requires
  trace-ID-aware load balancing.
- **Choice of storage backends.** Intentionally not decided here; to be covered
  by a separate ADR.

## 9. Open Items / Follow-ups

| #  | Item                                                                                                  | Owner | Status |
| -- | ----------------------------------------------------------------------------------------------------- | ----- | ------ |
| 1  | Define `service.pipelines` for traces, metrics and logs (Collector cannot start without it)           | TBD   | Open   |
| 2  | Complete `docker-compose.yml`: finish the volume mount (currently truncated at `./otel`; the config lives in `./otel-collector/`), publish ports 4317/4318, add `command` pointing at the config | TBD | Open |
| 3  | Pin the Collector image version/digest                                                                | TBD   | Open   |
| 4  | Add `memory_limiter` processor and `health_check` extension                                           | TBD   | Open   |
| 5  | Verify the in-file comment that `batch` is "deprecated" against the pinned version's release notes before relying on it, and migrate to exporter-level batching if confirmed | TBD | Open |
| 6  | Fix typo in `config.yaml` header ("Archiecture" → "Architecture")                                     | TBD   | Open   |
| 7  | Select production backend(s) and record in ADR-0002                                                   | TBD   | Open   |
| 8  | Add TLS/authentication for non-local environments                                                     | TBD   | Open   |

## 10. References

- OpenTelemetry Collector configuration: <https://opentelemetry.io/docs/collector/configuration>
- OTLP specification: <https://opentelemetry.io/docs/specs/otlp/>
- Collector security best practices: <https://opentelemetry.io/docs/security/config-best-practices/>
- Repository files: `deploy/docker/otel-collector/config.yaml`, `deploy/docker/docker-compose.yml`

## 11. Changelog

| Date       | Version | Author          | Change                  |
| ---------- | ------- | --------------- | ----------------------- |
| 2026-12-02 | 0.1     | Likhith Raju P  | Initial draft (Proposed) |
