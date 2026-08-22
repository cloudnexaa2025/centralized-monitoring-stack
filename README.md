<div align="center">

# Centralized Monitoring Stack

### Centralized Monitoring & Alerting Platform

Dockerized infrastructure and container observability using Prometheus, Grafana, Node Exporter, advisor and Alertmanager.

[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)](https://grafana.com/)
[![Alertmanager](https://img.shields.io/badge/Alertmanager-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)](https://prometheus.io/docs/alerting/latest/alertmanager/)

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/cloudnexaa2025/centralized-monitoring-stack)
[![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)](#project-status)
[![Monitoring](https://img.shields.io/badge/Monitoring-Infrastructure-blue?style=for-the-badge)](#what-we-monitor)
[![Alerting](https://img.shields.io/badge/Alerting-Active-orange?style=for-the-badge)](#alerting)

</div>

---

## Project Overview

A fully dockerized, production-grade monitoring and alerting stack designed for real-time observability of host system infrastructure and running Docker containers. The platform ingests telemetry using Prometheus from Node Exporter (host metrics) and advisor (container metrics), visualizes system health via pre-configured Grafana dashboards, and manages alert states through Alertmanager for proactive incident response.

---

## Project Objective

* **Collect Host Metrics:** Track core OS parameters including CPU, Memory, Disk, and Network utilization.
* **Monitor Containers:** Gather per-container resource metrics and runtime health states in real-time.
* **Visualize System Health:** Provide actionable insights through customized Grafana dashboards.
* **Detect Service Failures:** Implement automated PromQL detection rules for system anomalies.
* **Trigger Alerts:** Group, inhibit, and route firing alerts using Alertmanager.
* **Validate Alert Recovery:** Verify end-to-end alert state transitions from FIRING to RESOLVED during simulated failures.

---

## Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'darkMode': true, 'background': '#0d1117', 'primaryColor': '#161b22', 'primaryBorderColor': '#30363d', 'lineColor': '#388bfd', 'tertiaryColor': '#161b22'}}}%%
graph LR
    subgraph EXPORTERS["Exporters & Collectors"]
        NE["<b>NODE EXPORTER</b><br/>• CPU Metrics<br/>• Memory Usage<br/>• Disk I/O & Storage<br/>• Network Interfaces"]
        CA["<b>advisor</b><br/>• Container CPU<br/>• Container Memory<br/>• Container Network<br/>• Runtime Status"]
    end

    subgraph CORE["Core Engine"]
        PROM["<b>PROMETHEUS</b><br/>• Time Series DB Engine<br/>• PromQL Evaluation<br/>• Alert Rule Engine<br/>• Target Health Scraping"]
    end

    subgraph OPS["Visualization & Incident Management"]
        DE["<b>DevOps Engineer</b>"]
        GRAF["<b>GRAFANA</b><br/>• Unified Dashboard<br/>• CPU & Memory Graphs<br/>• Disk & Network Analytics<br/>• Container Performance"]
        AM["<b>ALERTMANAGER</b><br/>• Alert Deduplication<br/>• Grouping & Routing<br/>• Firing / Resolved States"]
    end

    NE -->|Metrics Data Flow| PROM
    CA -->|Container Telemetry| PROM
    PROM -->|Data Source Query| GRAF
    PROM -->|Alert Triggers| AM
    DE -.->|Monitors System| GRAF

    classDef default fill:#161b22,stroke:#30363d,stroke-width:1.5px,color:#f0f6fc;
    classDef prom fill:#161b22,stroke:#e6522c,stroke-width:2px,color:#f0f6fc;
    classDef graf fill:#161b22,stroke:#f46800,stroke-width:2px,color:#f0f6fc;
    classDef alert fill:#161b22,stroke:#f85149,stroke-width:2px,color:#f0f6fc;
    classDef devops fill:#21262d,stroke:#30363d,stroke-width:1px,color:#8b949e;

    class PROM prom;
    class GRAF graf;
    class AM alert;
    class DE devops;
