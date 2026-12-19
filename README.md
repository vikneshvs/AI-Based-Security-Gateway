# AI-Based Security Gateway

**An intelligent request-inspection layer for protecting web applications.**

The AI-Based Security Gateway is a Python/FastAPI cybersecurity project that sits between clients and a protected backend. It inspects incoming HTTP requests, applies configured security checks, evaluates risk, and determines whether requests should be allowed, flagged, or blocked. Security events are logged for investigation and exposed through a web dashboard.

The project combines deterministic security controls with an AI-assisted analysis design using **Ollama and Qwen3**. The language model is intended to supplement—not replace—the gateway's security rules.

> **Project status:** Prototype / controlled-testing project. The report records successful gateway and backend connectivity checks and one SQL-injection test blocked with HTTP 403 and risk score 80. End-to-end Qwen3 integration, dashboard availability, broad attack coverage, performance, and production readiness require independent validation. This project is not a production-grade WAF.

## Dashboard

![Dashboard](https://raw.githubusercontent.com/vikneshvs/AI-Based-Security-Gateway/refs/heads/main/Screenshot%202026-12-16%20141250.png)

## Key features

- **HTTP request inspection** before traffic reaches the protected backend.
- **Rule-based threat checks** for configured suspicious input patterns, including a tested SQL-injection example.
- **Risk assessment** to support security decisions.
- **Allow / alert / block workflow** based on implemented checks and configured policy.
- **Security event logging** for monitoring, troubleshooting, and investigation.
- **Web dashboard** for gateway status, request information, security events, risk information, and logs.
- **Modular FastAPI architecture** separating gateway, backend, dashboard, and supporting components.
- **AI-assisted analysis pathway** designed around Ollama and Qwen3, with gateway-side validation of model output.
- **Ubuntu / AWS EC2 deployment** supported by Nginx, systemd, SSH, and SCP.

## Diagram

![AI-Based Security Gateway Diagram](https://raw.githubusercontent.com/vikneshvs/AI-Based-Security-Gateway/refs/heads/main/vikneshvs-ai-based-security-gateway-diagram.png)

## Architecture

![AI-Based Security Gateway architecture](./ai-based-security-gateway.png)

Editable Mermaid source:

```mermaid
flowchart TD
    A[Client / API Consumer] --> B[Nginx / Web Access]
    B --> C[FastAPI Security Gateway]
    C --> D[Request Inspection]
    D --> E[Rule-Based Security Detection]
    E --> F[Risk Assessment]
    F --> G[Optional AI-Assisted Analysis<br/>Ollama + Qwen3]
    G --> H[Gateway Validation and Security Decision]
    H -->|Allow| I[Protected FastAPI Backend]
    H -->|Alert / Block| J[Security Event]
    I --> K[Response to Client]
    C --> L[Logging]
    H --> L
    J --> L
    L --> M[Monitoring Dashboard]
```

See [Architecture](ARCHITECTURE.md) and [Working Methodology](WORKING-METHODOLOGY.md) for details.

## How it works

1. A browser, API client, or testing tool sends an HTTP request to the gateway.
2. The FastAPI gateway receives the request and extracts relevant request data.
3. The security component checks configured patterns and suspicious input.
4. The risk logic evaluates the findings and assigns a risk value/classification.
5. The gateway decides whether to allow, flag, or block the request.
6. Requests allowed by policy are forwarded to the protected backend.
7. Relevant request and security information is written to logs.
8. Administrators review available information through the dashboard.
9. The optional AI analysis path can provide additional context; its output must be validated by gateway logic before enforcement.

## Technology stack

| Technology | Role |
|---|---|
| Python | Core implementation language |
| FastAPI | Gateway and protected backend APIs |
| Uvicorn | ASGI application server |
| Ollama + Qwen3 | Intended supplementary AI analysis |
| HTML, CSS, JavaScript | Dashboard interface |
| Nginx | Web access / reverse proxy |
| Ubuntu Server | Deployment operating system |
| AWS EC2 | Cloud hosting environment |
| systemd | Service management |

## Project structure

The following is the simplified structure documented for the project. Confirm the exact contents of your working repository before committing runtime or generated files.

```text
ai-security-gateway/
├── gateway/
│   ├── main.py          # Main FastAPI gateway and request handling
│   ├── security.py      # Security inspection and detection logic
│   ├── ml_engine.py     # ML / risk-analysis support
│   └── logger.py        # Security event logging
├── backend/
│   └── app.py           # Protected backend application
├── dashboard/
│   └── app.py           # Monitoring dashboard
├── data/                # Supporting project data
├── logs/                # Runtime logs (do not commit sensitive logs)
└── quarantine/          # Reserved for quarantined data
```

Do **not** commit `venv/`, credentials, private keys, `.env` files, production logs, or real user/request data.

## Deployment overview

The documented AWS deployment uses an Ubuntu EC2 instance and the following intended service ports:

| Component | Port | Purpose |
|---|---:|---|
| Nginx | 80 | External web access / reverse proxy |
| Security Gateway | 8080 | HTTP request inspection |
| Protected Backend | 9000 | Application processing |
| Dashboard | 8081 | Monitoring interface |
| Ollama | 11434 | Local model API |

These are documented deployment ports, not a guarantee that every service is currently running. Verify service status and network exposure on the target host. Prefer binding internal application services to `127.0.0.1` behind Nginx where appropriate.

### Start the gateway

```bash
cd ~/ai-security-gateway
source venv/bin/activate
python -m uvicorn gateway.main:app --host 127.0.0.1 --port 8080
```

### Start the backend

```bash
cd ~/ai-security-gateway
source venv/bin/activate
python -m uvicorn backend.app:app --host 127.0.0.1 --port 9000
```

For service automation, the deployment report documents systemd units for the gateway, backend, and dashboard, plus Nginx. See [Deployment Notes](DEPLOYMENT.md). Do not publish private IPs, hostnames, credentials, SSH keys, or unredacted configuration.

## Recorded test evidence

The project report records these observations:

| Test | Recorded observation |
|---|---|
| Gateway documentation endpoint | `GET /docs` returned HTTP 200 |
| Backend root endpoint | Returned HTTP 200 and “Request reached the protected backend” |
| SQL-injection example | HTTP 403, risk score 80, request not forwarded |
| Dashboard end-to-end verification | Marked as requiring final independent verification |
| Qwen3 end-to-end integration | Marked as requiring end-to-end validation |

The SQL-injection result demonstrates handling of the tested payload only. It does not establish complete SQL-injection coverage or overall detection accuracy. See [Testing Notes](TESTING.md).

## Security and responsible use

- Use only in systems and environments you own or are explicitly authorized to test.
- Treat AI-generated analysis as advisory; validate it with deterministic controls.
- Do not expose the Ollama API or internal application ports publicly without a deliberate security design.
- Store secrets in environment variables or a secret manager, not in Git.
- Redact tokens, cookies, personal data, and sensitive payloads from logs and screenshots.
- This prototype must undergo security review, broader testing, TLS configuration, and operational hardening before any production use.

Read [SECURITY.md](SECURITY.md) before reporting a vulnerability.


## LEARNING OUTCOMES
This project provided practical experience in several technical areas.

Cybersecurity
- Web application security.
- SQL Injection detection.
- HTTP request analysis.
- Security monitoring.
- Threat identification.

Programming

- Python application development.
- FastAPI implementation.
- Backend integration.
- API request processing.
- Logging mechanisms.

Artificial Intelligence

- Understanding language model integration.
- Ollama configuration.
- Qwen3 model exploration.
- AI-assisted threat analysis.

Cloud Computing

- AWS EC2 deployment.
- Ubuntu server administration.
- SSH and SCP operations.
- Nginx configuration.
- systemd service management.

Security Operations

- Log analysis.
- Attack testing.
- Risk assessment.
- Security event investigation

## Documentation

- [Original Technical Project Report](https://github.com/vikneshvs/AI-Based-Security-Gateway/blob/main/AI%20BASED%20GATEWAY%20PROJECT.pdf)
- [Architecture](ARCHITECTURE.md)
- [Working Methodology](WORKING-METHODOLOGY.md)
- [Deployment Notes](DEPLOYMENT.md)
- [Testing Notes](TESTING.md)
- [GitHub Repository About text and topics](GITHUB-ABOUT.md)

## Future improvements

Potential next steps documented for the project include broader detection coverage (XSS, path traversal, command injection, brute-force patterns, malicious uploads, and API abuse), anomaly detection, improved dashboard analytics and alerting, HTTPS/TLS, controlled incident response, SIEM integration (for example Splunk or Wazuh), and performance optimization.

## Author

**Viknesh V S**

This repository documents an educational cybersecurity prototype demonstrating request inspection, risk-based filtering, logging, dashboard monitoring, and an AI-assisted analysis direction.
