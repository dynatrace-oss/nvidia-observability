# DCGM Exporter: Prometheus in Kubernetes

The Dynatrace ActiveGate scrapes the annotated DCGM Exporter pods. See [Dynatrace docs](https://docs.dynatrace.com/docs/observe/infrastructure-monitoring/container-platform-monitoring/kubernetes-monitoring/monitor-prometheus-metrics).

## Prerequisites

In the Dynatrace Kubernetes settings, enable:
- Monitor Kubernetes namespaces, services, workloads, and pods
- Monitor annotated Prometheus exporters

## Annotate pods

The namespace and selector below are examples; use the ones from your DCGM Exporter deployment.

```
NS=nvidia-gpu-operator
SEL=app=nvidia-dcgm-exporter

kubectl -n $NS get pods --selector=$SEL

kubectl -n $NS annotate pods metrics.dynatrace.com/port=9400 --selector=$SEL
kubectl -n $NS annotate pods metrics.dynatrace.com/scrape=true --selector=$SEL

kubectl -n $NS describe pods --selector=$SEL | grep dynatrace
```

## Validate

Metric names start with `DCGM`. See the [dcgm-exporter](https://github.com/NVIDIA/dcgm-exporter) repo for the list. Query them in a notebook:

```
timeseries avg(DCGM_FI_DEV_GPU_UTIL)
```
