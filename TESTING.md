# Testing and Observed Results

This page separates results recorded in the technical project report from tests that still require validation.

## Recorded observations

| Test | Purpose | Result recorded in report |
|---|---|---|
| Gateway `GET /docs` | Verify gateway API availability | HTTP 200 OK |
| Backend `GET /` | Verify backend availability | HTTP 200; response message: `Request reached the protected backend` |
| SQL-injection request | Verify configured detection and blocking | HTTP 403; risk score 80; not forwarded to backend |
| Dashboard | Verify monitoring interface | Requires final independent verification |
| Qwen3 integration | Verify AI analysis end-to-end | Requires end-to-end validation |

## Reproduce the documented connectivity checks

Run these commands on the server where the services are listening:

```bash
curl -i http://127.0.0.1:8080/docs
curl -i http://127.0.0.1:9000/
```

## SQL-injection test example

Use only against your own local test deployment or an explicitly authorized environment:

```bash
curl -i -G "http://127.0.0.1:8080/" \
  --data-urlencode "id=' OR '1'='1"
```

The report records HTTP 403, risk score 80, and `Backend forwarded: false` for the tested request.

## What these results do and do not prove

The recorded result shows that the configured gateway logic blocked the specific tested SQL-injection example. It does not prove comprehensive SQL-injection detection, complete XSS protection, a low false-positive rate, resilience under load, or production readiness.

## Recommended validation before a public release

- Test allowed traffic and confirm it reaches the backend.
- Test multiple benign inputs to identify false positives.
- Test a controlled set of authorized attack simulations, including encoding and case variations.
- Confirm blocked requests never reach the backend.
- Verify log completeness and ensure secrets and personal data are not exposed.
- Validate dashboard pages, data freshness, and access controls.
- Verify Ollama/Qwen3 request, timeout, failure, and output-validation behavior.
- Measure latency and resource use with AI analysis enabled and disabled.
- Test restart behavior and service recovery.
- Review TLS, reverse-proxy headers, firewall rules, and public exposure.

Do not publish test claims unless they have been reproduced against the version in the repository.
