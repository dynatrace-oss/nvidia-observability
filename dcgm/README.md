# NVIDIA DCGM Exporter

GPU metrics (utilization, memory, temperature, power, XID errors) from the [DCGM Exporter](https://docs.nvidia.com/datacenter/cloud-native/gpu-telemetry/latest/dcgm-exporter.html) into Dynatrace.

- Telemetry: Metrics (Prometheus format)
- Official Hub tile: [NVIDIA DCGM Exporter](https://www.dynatrace.com/hub/detail/nvidia-dcgm-exporter)

## Setup

1. Follow one ingest guide:
   - Dynatrace Kubernetes monitoring is deployed: [Prometheus in Kubernetes](prometheus-kubernetes.md)
   - Exporter is reachable by an OpenTelemetry Collector: [OpenTelemetry Collector](otel-collector.md)
1. Upload [NVIDIA-DCGM-dashboard.json](NVIDIA-DCGM-dashboard.json) on the Dashboards page.
