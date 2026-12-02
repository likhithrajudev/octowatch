# Security Policy

Thank you for helping keep OctoWatch and its users safe. This document explains which versions receive security fixes, how to report a vulnerability privately, and what you can expect in return.

## Supported versions

OctoWatch is in **early development** and has no stable releases yet. Security fixes are applied to the `main` branch only.

| Version                          | Supported |
| -------------------------------- | --------- |
| `main`                           | ✅        |
| Snapshots, forks and older commits | ❌        |

## Reporting a vulnerability

**Please do not report security vulnerabilities through public issues, discussions or pull requests.**

Use GitHub's private vulnerability reporting instead:

1. Open the [Security tab](https://github.com/likhithrajudev/octowatch/security) of this repository.
2. Click **Report a vulnerability**.
3. Fill in the form. Only you and the maintainer can see it.

Direct link: <https://github.com/likhithrajudev/octowatch/security/advisories/new>

### What to include

The more detail you provide, the faster a report can be assessed:

- A description of the vulnerability and its potential impact.
- The affected component and path (for example `services/ingestor` or `deploy/docker/otel-collector/config.yaml`) and the commit or version you tested.
- Steps to reproduce, or a minimal proof of concept.
- Any suggested fix or mitigation.
- Whether you would like to be credited, and under what name.

Please use test data only. Do not include real credentials, tokens or personal data in a report.

## What to expect

OctoWatch is maintained by an individual, so these are best-effort targets rather than guarantees:

| Step                                     | Target                      |
| ---------------------------------------- | --------------------------- |
| Acknowledge your report                  | Within 5 business days      |
| Initial assessment and severity estimate | Within 14 days              |
| Status updates                           | At least every 30 days      |
| Fix or mitigation                        | Depends on severity and complexity |

We follow coordinated disclosure. Please give the maintainer a reasonable time to ship a fix, up to **90 days** from your report, before you disclose publicly. Once a fix is available, the issue is published as a GitHub Security Advisory, and you are credited unless you ask not to be.

## Scope

**In scope**

- The ingestor service (`services/ingestor`).
- Deployment and configuration files under `deploy/`.
- Documentation or CI configuration that could lead users into an insecure setup.

**Out of scope**

- Vulnerabilities in third-party software such as the OpenTelemetry Collector, Spring Boot or container base images. Please report those to the upstream project. If OctoWatch's configuration makes an upstream issue exploitable, do tell us.
- Denial of service through sheer traffic volume.
- Social engineering, or attacks that need physical access to a machine.
- Automated scanner output with no demonstrated impact.

## Known limitations of the local development setup

The Docker setup in `deploy/docker/` is meant for **local development only**. As recorded in [ADR-0001](docs/adr/0001-adopt-opentelemetry-collector-as-telemetry-gateway.md), it currently:

- Binds the Collector's OTLP and health-check endpoints to `0.0.0.0` with **no TLS and no authentication**.
- Uses the `debug` exporter with detailed verbosity, which prints full telemetry payloads, including any sensitive attributes, to the container logs.

Do not expose these ports to an untrusted network, and do not send sensitive production data to this setup. TLS and authentication for shared or production environments are tracked as follow-up work. Reports about these two points are already known, but tell us if you find exposure that goes beyond them.

## Safe harbor

The maintainer will not pursue action against researchers who act in good faith. That means you make a good-faith effort to avoid privacy violations and disruption, you only access data you own or have permission to access, you stop once you have shown the issue exists, and you report it privately and promptly.
