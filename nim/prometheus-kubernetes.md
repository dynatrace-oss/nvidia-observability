# NIM: Prometheus in Kubernetes

The Dynatrace ActiveGate scrapes the annotated NIM pods. See [Dynatrace docs](https://docs.dynatrace.com/docs/observe/infrastructure-monitoring/container-platform-monitoring/kubernetes-monitoring/monitor-prometheus-metrics). To use an OpenTelemetry Collector instead, see [Prometheus via the Collector](https://docs.dynatrace.com/docs/ingest-from/opentelemetry/collector/use-cases/prometheus).

## Prerequisites

In the Dynatrace Kubernetes settings, enable:
- Monitor Kubernetes namespaces, services, workloads, and pods
- Monitor annotated Prometheus exporters

## Annotate pods

The namespace and selector below are examples (a NIM serving `llama-33-70b-instruct`); use the ones from your NIM deployment. In this example the metrics are on `/v1/metrics`, port 8000.

```
NS=nim-service
SEL=app=llama-33-70b-instruct

kubectl -n $NS get pods --selector=$SEL

kubectl -n $NS annotate pods metrics.dynatrace.com/port=8000 --selector=$SEL
kubectl -n $NS annotate pods metrics.dynatrace.com/scrape=true --selector=$SEL
kubectl -n $NS annotate pods metrics.dynatrace.com/path=/v1/metrics --selector=$SEL

kubectl -n $NS describe pods --selector=$SEL | grep dynatrace
```

## Validate

See the [NIM observability docs](https://docs.nvidia.com/nim-operator/latest/observability.html) for metric names, then query them in a notebook.
