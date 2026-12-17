# Security Policy

## Scope

This repository describes an educational prototype for inspecting HTTP requests before they reach a protected backend. It is not represented as a production-grade Web Application Firewall.

## Reporting a vulnerability

If you discover a security issue in this project, please report it privately to the repository maintainer using the private contact method configured in the GitHub repository. Include:

- A concise description of the issue.
- The affected component or file.
- Reproduction steps in a controlled environment.
- Potential impact and any suggested mitigation.

Do not publish credentials, private keys, personal data, or exploitable details in a public issue.

## Safe use

- Test only systems you own or have explicit permission to assess.
- Do not use real customer data in test payloads or screenshots.
- Keep secrets and environment-specific configuration out of version control.
- Treat AI model output as untrusted advisory data.
- Validate all security decisions in gateway code rather than relying solely on model-generated text.
- Review and harden the deployment before exposing it to the public internet.
