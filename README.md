# Home Lab Observability Stack

A self-hosted monitoring and logging stack running on Docker Compose.

## Architecture
- **Grafana (3000):** Visualizes metrics and logs.
- **Prometheus (9090):** Time-series metrics database.
- **Loki (3100):** Log aggregation system.
- **Node Exporter (9100):** Hardware/OS metrics.
- **Promtail (9080):** Ships logs to Loki.
- **OTel Collector (4317-4318):** OpenTelemetry gateway.

## Quick Start
1. Clone the repo: `git clone <your-repo-url>`
2. Start the stack: `sudo docker compose up -d`
3. Access Grafana at `http://<SERVER-IP>:3000` (user admin, password from your .env file).

## Grafana Setup
1. Add Prometheus data source: `http://prometheus:9090`
2. Add Loki data source: `http://loki:3100`
3. Import Dashboard ID `1860` (Node Exporter Full).
4. Explore Loki logs using label filter `job=varlogs`.

## Troubleshooting
If LAN access fails, enable IP forwarding:
`sudo sysctl -w net.ipv4.ip_forward=1`
`sudo systemctl restart docker`
