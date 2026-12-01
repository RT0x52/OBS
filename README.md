
# Home Lab Observability Stack
<img width="1896" height="981" alt="Capture d&#39;écran 2026-12-01 111102" src="https://github.com/user-attachments/assets/8908ac7e-e8ff-4ac8-955c-85a079f4c0f0" />
A self-hosted monitoring and logging stack on Docker Compose, running on an Ubuntu Server VM (Proxmox). It collects CPU, RAM, disk and network metrics from the VM and ships system logs to Grafana.

## Architecture
- **Grafana (3000):** dashboards for metrics and logs.
- **Prometheus (9090):** time-series metrics database.
- **Node Exporter (9100):** hardware and OS metrics of the host.
- **Loki (3100):** log aggregation.
- **Promtail (9080):** ships `/var/log` to Loki.
- **OTel Collector (4317-4318):** OpenTelemetry gateway.

## Quick Start
1. Clone the repo: `git clone https://github.com/RT0x52/OBS.git && cd OBS`
2. Create your env file and set a password: `cp .env.example .env`, then edit it with `nano .env`
3. Start the stack: `sudo docker compose up -d`
4. Check it: `sudo docker compose ps` (all six containers should be `Up`)
5. Open Grafana at `http://<SERVER-IP>:3000` (user `admin`, password from your `.env` file)

## Grafana Setup
1. Add the Prometheus data source: `http://prometheus:9090`
2. Add the Loki data source: `http://loki:3100`
3. Import dashboard ID `1860` (Node Exporter Full).
4. Explore logs in Loki with the label filter `job=varlogs`.

Data sources use service names, not IPs, because containers reach each other by name on the Compose network.

## Verify
- `curl -s localhost:9090/api/v1/targets` should list the `node-exporter` target as `up`.
- Dashboards > Node Exporter Full should show live CPU, RAM, disk and network.

## Troubleshooting
**The browser shows "connection timed out"** (a timeout, not "refused", means packets are not arriving):
1. The VM's IP may have changed because it comes from DHCP. Check it with `ip -4 addr show scope global`, then pin it with a static IP or a DHCP reservation on the router.
2. Docker needs IP forwarding to route LAN traffic to its containers. Check `sysctl net.ipv4.ip_forward` (it must print `1`). To make it permanent:
   `echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-ip-forward.conf`
   `sudo sysctl --system`
   `sudo systemctl restart docker`
3. If `ufw` is active, allow the port: `sudo ufw allow 3000/tcp`
