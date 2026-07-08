# ai-infrastructure-observability
# AI Cloud Telemetry & Reliability Dashboards

## Overview
You cannot enforce Service Level Objectives (SLOs) if you cannot measure them. This repository defines the metrics schema, Prometheus configurations, and Grafana dashboard templates required to monitor heavy AI/ML infrastructure.

This telemetry stack was designed to identify friction points and reliability risks from a developer’s perspective—catching "Silent Degradation" before the customer notices.

## Key Observability Metrics Defined
*   **Time-To-First-Token (TTFT):** The primary SLO for inference APIs.
*   **GPU VRAM Fragmentation (`gpu_cache_usage_perc`):** Tracking PagedAttention block usage to trigger automated Kubernetes scale-up events when memory pressure exceeds 90%.
*   **InfiniBand Packet Drop Rate:** Identifying physical network congestion during massive distributed training bursts.
*   **Bare-Metal Idle Time:** Tracking instances with <5% GPU utilization to trigger cost-saving "Hibernation" lifecycles.

## Contents
*   `prometheus/scrape-configs.yaml`: Targets for `dcgm-exporter` (NVIDIA metrics) and Kube-state-metrics.
*   `grafana/dashboards/ai-cluster-health.json`: A pre-configured Grafana dashboard template visualizing hardware and orchestration health.
