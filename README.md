# VPS DevOps Monitoring Infrastructure

Infrastruktur pemantauan server Linux VPS berbasis container (**Docker Compose**) lengkap dengan visualisasi metrik real-time, manajemen container, pemantauan uptime, dan notifikasi alert otomatis ke Telegram.

## Architecture & Tech Stack

* **Container Orchestration:** Docker & Docker Compose
* **Container Management:** [Portainer CE](https://www.portainer.io/)
* **Uptime Monitoring & Alerting:** [Uptime Kuma](https://github.com/louislam/uptime-kuma) + Telegram Bot API
* **Metrics Collection:** [Prometheus](https://prometheus.io/) & [Node Exporter](https://github.com/prometheus/node_exporter)
* **Data Visualization:** [Grafana](https://grafana.com/) (Dashboard ID `1860` - Node Exporter Full)

## Screenshots

### 1. Grafana — System Metrics (Node Exporter Full)
Menampilkan pemantauan CPU, RAM, Disk I/O, Uptime, dan trafik jaringan secara *real-time*.
![Grafana Dashboard](screenshots/grafana-dashboard.png)

### 2. Uptime Kuma — Service Status & Response Time
Memantau ketersediaan layanan dan waktu respons server.
![Uptime Kuma](screenshots/uptime-kuma.png)

### 3. Telegram Bot — Real-time Down/Up Alerts
Notifikasi instan ketika layanan mengalami *downtime* maupun kembali *online*.
![Telegram Alert](screenshots/telegram-alert.png)

## Project Structure

```text
.
├── docker-compose.yml
├── prometheus.yml
├── screenshots/
└── README.md
