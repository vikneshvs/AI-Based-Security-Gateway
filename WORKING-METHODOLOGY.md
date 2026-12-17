# Working Methodology

## End-to-end flow

1. **Client request:** a client sends an HTTP request to the gateway.
2. **Request reception:** FastAPI receives the request.
3. **Inspection:** relevant paths, parameters, headers, and payload content are examined.
4. **Threat detection:** configured security rules evaluate suspicious input patterns.
5. **Risk evaluation:** the gateway calculates or assigns a risk value based on its implemented logic.
6. **Security decision:** the gateway determines whether to allow, flag, or block the request.
7. **Backend forwarding:** requests permitted by policy are forwarded to the protected backend.
8. **Logging:** relevant request and security details are recorded.
9. **Dashboard monitoring:** administrators review available gateway and security information.

## Simplified sequence diagram

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant Rules as Security Rules
    participant AI as Optional AI Analysis
    participant Backend
    participant Logs
    participant Dashboard

    Client->>Gateway: HTTP request
    Gateway->>Rules: Inspect request data
    Rules-->>Gateway: Findings
    opt AI assistance enabled
      Gateway->>AI: Suspicious request context
      AI-->>Gateway: Analysis suggestion
    end
    Gateway->>Gateway: Validate findings and apply policy
    alt Request allowed
      Gateway->>Backend: Forward request
      Backend-->>Gateway: Application response
      Gateway-->>Client: Response
    else Request blocked or flagged
      Gateway-->>Client: Reject / controlled response
    end
    Gateway->>Logs: Record relevant event
    Logs-->>Dashboard: Monitoring data
```

## Detection examples documented in the project report

- SQL injection indicator example: `' OR '1'='1`
- XSS indicator example: `<script>alert(1)</script>`

The report documents a successful block for the tested SQL-injection example. XSS is described as a detection focus, but the report does not provide a corresponding observed XSS test result. Detection coverage depends on the actual rules implemented in the source code.
