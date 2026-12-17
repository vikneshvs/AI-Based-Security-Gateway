# System Architecture

## Overview

The gateway follows an intermediary architecture: client traffic reaches the gateway before the protected backend. The gateway inspects the request, evaluates security findings, and controls forwarding.

## Component responsibilities

| Component | Responsibility |
|---|---|
| Client | Browser, API consumer, or authorized security-testing tool |
| Nginx | Web access and reverse-proxy layer in the AWS deployment |
| FastAPI gateway | Receives requests and coordinates inspection and security decisions |
| Security detection | Applies configured checks to request paths, parameters, headers, and payload content |
| Risk assessment | Converts detection findings into a risk score/classification |
| AI analysis | Optional supplementary interpretation through the intended Ollama/Qwen3 path |
| Protected backend | Processes requests permitted by gateway policy |
| Logging | Records relevant request and security events |
| Dashboard | Presents available status, request, event, risk, and log information |

## Architecture diagram

```mermaid
flowchart TB
    subgraph External["Client layer"]
      C[Browser / API client / test tool]
    end
    subgraph Access["Web access"]
      N[Nginx reverse proxy]
    end
    subgraph Gateway["Security gateway"]
      G[FastAPI request handler]
      I[Request inspection]
      D[Configured security rules]
      R[Risk assessment]
      AI[Optional Ollama + Qwen3 analysis]
      V[Gateway validation and policy decision]
      G --> I --> D --> R --> AI --> V
    end
    subgraph Protected["Protected application"]
      B[FastAPI backend]
    end
    subgraph Observability["Monitoring"]
      L[Security and application logs]
      U[Dashboard]
    end
    C --> N --> G
    V -->|Allowed| B
    V -->|Flagged / blocked| L
    B --> C
    G --> L
    V --> L
    L --> U
```

## Request decision outcomes

- **Allow:** the request satisfies the configured gateway policy and may be forwarded.
- **Alert / flag:** the request is considered suspicious and is recorded for review; exact behavior depends on implementation.
- **Block:** the gateway rejects the request before backend forwarding when a configured blocking condition is met.

## AI trust boundary

Ollama/Qwen3 is described as an intended supplementary analysis component. Model output can be inaccurate or inconsistent. The gateway's own validation and deterministic security controls must remain authoritative for enforcement. Do not treat a model-generated explanation as proof that a request is safe or malicious.

## Deployment topology

The report describes an Ubuntu EC2 host with Nginx on port 80 and application services intended for ports 8080 (gateway), 9000 (backend), 8081 (dashboard), and 11434 (Ollama). Internal services should be protected from direct public access and exposed only through an intentionally configured access layer.
