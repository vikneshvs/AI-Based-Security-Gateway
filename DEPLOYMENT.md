# Deployment Notes

These notes summarize the deployment approach documented for the project. Confirm the actual server configuration before running commands or changing firewall rules.

## Environment

- Ubuntu Server on AWS EC2
- Project directory documented as `/home/ubuntu/ai-security-gateway`
- Python virtual environment: `venv/`
- Nginx for web access / reverse proxy
- systemd for service management
- SSH for administration and SCP for file transfer

## Intended service ports

| Service | Port |
|---|---:|
| Nginx | 80 |
| Gateway | 8080 |
| Backend | 9000 |
| Dashboard | 8081 |
| Ollama API | 11434 |

The report explicitly notes that these are intended ports and that operational status must be checked independently.

## Start gateway manually

```bash
cd ~/ai-security-gateway
source venv/bin/activate
python -m uvicorn gateway.main:app --host 127.0.0.1 --port 8080
```

## Start backend manually

```bash
cd ~/ai-security-gateway
source venv/bin/activate
python -m uvicorn backend.app:app --host 127.0.0.1 --port 9000
```

## Check documented services

```bash
sudo systemctl status ai-security-gateway
sudo systemctl status ai-gateway-backend
sudo systemctl status ai-security-dashboard
sudo systemctl status nginx
```

## Operational cautions

- Do not assume every service is active because its port appears in documentation.
- Verify the dashboard and Ollama integration end-to-end before describing them as operational.
- Keep internal services bound to localhost where the reverse-proxy design permits.
- Restrict inbound security-group and host-firewall rules to the minimum required.
- Configure HTTPS/TLS before handling real user traffic.
- Never commit `.env`, private keys, access tokens, cloud credentials, or unredacted logs.
- Back up configuration before modifying Nginx or systemd units.
